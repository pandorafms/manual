# OpenSearch cluster: security, HAProxy load balancing and data migration

A single OpenSearch node holds more than it looks: with the requirements in
[Installation](../parte-1/1.1-instalacion.md#opensearch-requirements) it stores
1 GB of daily data for 30 days. The problem is not the first month; it is the day
that node stops, or the day the logs no longer fit. This annex explains how to go
from one node to a three-node cluster, how to secure it with your own
certificates and how to move the data from one server to another without losing
the history.

Installing a single node, its requirements and the connection with the console
are covered in [Installation](../parte-1/1.1-instalacion.md). Here we only add
what changes when the log and SIEM engine has to withstand production.

## When you need a cluster and when a node is enough

One node is enough while it fits and while its failure does not hurt. A cluster
is needed when any of these three conditions holds: the daily log volume no
longer fits in one node, losing the node leaves the SIEM without data, or the
maintenance window of the server is not negotiable.

With three nodes you can lose one and keep reading and writing. With two you
cannot: the cluster needs a majority to elect who is in charge, and two nodes
tie. That is the technical reason the minimum is three, not a commercial
preference.

| Requirement | Detail |
|---|---|
| Nodes | Three at least, for high availability. A two-node cluster does not survive the loss of one |
| RAM per node | 8 GB recommended per instance. Estimate according to data volume |
| CPU per node | 4 cores |
| Disk | 50 GB for the system and 100 GB for OpenSearch per node |
| Swap | Disabled on every node |
| Ports | `9200/TCP` from the Pandora FMS server and console; `9300/TCP` between cluster nodes |
| Node name | Unique in the cluster. The installer uses the machine name |
| Separation | OpenSearch, HAProxy and the Pandora FMS server go on different machines |

!!! warning "A cluster is no place to experiment"
    Every node of the cluster stores a copy of the data and takes part in the
    votes. A badly sized node does not stay still: it drags the rest with it.

## Installing the node

Use the same installer as in
[Installation](../parte-1/1.1-instalacion.md#installation-of-opensearch), once
per node and with the same `CLUSTER_NAME` on all three. The installer deploys
OpenSearch 2.19.5, creates the certificates, enables the security plugin and
leaves the `admin` password configured.

```bash
env CLUSTER_NAME='pandora_opensearch' \
OPENSEARCH_PASS='<password>' \
bash -c "$(curl -SsL https://pfms.me/pandorafms-opensearch-el)"
```

The variables that matter in a cluster:

| Variable | Default value | Purpose |
|---|---|---|
| `CLUSTER_NAME` | `pandora_opensearch` | Writes `cluster.name`. All three nodes must share it |
| `OPENSEARCH_PASS` | `P4nd0r4!FMS` | `admin` password. The default is public and must be changed |
| `DNSNAME` | `$HOSTNAME` | Name used by the script |
| `TZ` | `Europe/Madrid` | Node time zone |

The installer checks the system, installs `openssl` and `curl`, downloads the
package, removes the demo configuration, sets `network.host: 0.0.0.0`,
`cluster.name`, `node.name` with the machine name and
`discovery.type: single-node`, creates the certificates in `/etc/opensearch/`,
starts the service, loads the `admin` password with `securityadmin.sh` and opens
`9200` in `firewalld` if it is running.

### System settings before starting

OpenSearch uses memory-mapped files for the indices. Without these settings it
starts and works until the volume brings it down, and then the error message says
nothing useful.

```bash
# Memory maps: 262144 is the recommended value
sysctl -w vm.max_map_count=262144
echo 'vm.max_map_count=262144' > /etc/sysctl.d/99-opensearch.conf

# No swap. If the node has it active, disable it while you decide
swapoff -a

# Open files
cat > /etc/security/limits.d/99-opensearch.conf <<'EOF'
opensearch soft nofile 65535
opensearch hard nofile 65535
EOF
```

Swap is disabled on the OpenSearch node because the engine expects disk access
to be slow and predictable. If the system starts paging, the cluster degrades in
a way no CPU alert detects.

!!! note "Inside a container, `sysctl` is set outside"
    In an unprivileged container, `sysctl -w vm.max_map_count` answers "permission
    denied". The value is set on the host, in its `/etc/sysctl.d/`, and the
    container inherits it.

### The heap, and the container trap

The script comments out the `-Xms1g` and `-Xmx1g` lines in
`/etc/opensearch/jvm.options`. That lets the JVM size the heap from the memory it
sees. On a physical machine it sees the machine; inside a container or a virtual
machine with a memory limit, it sees the host's memory.

In the cluster tests, three 3 GiB containers each saw 29.1 GB. With the heap
unset, OpenSearch would have reserved memory that does not exist and the node
would have died from out-of-memory. Always set both values, equal, and never
above half the node's RAM:

```
-Xms1g
-Xmx1g
```

## Forming the three-node cluster

Each node is installed separately and ends up as a one-node cluster. The process
below joins them. The example names are `node1`, `node2` and `node3`.

### 1. Install on all three nodes

With the same `CLUSTER_NAME` and the same password:

```bash
env CLUSTER_NAME='pandora_opensearch' OPENSEARCH_PASS='<password>' \
bash -c "$(curl -SsL https://pfms.me/pandorafms-opensearch-el)"
```

### 2. Open the cluster for a moment

!!! danger "Security disabled is an open cluster"
    This step leaves the cluster without authentication: anyone who reaches
    `9200` can read and write. It lasts minutes, not days. Do not do it on a
    server exposed to the internet.

On **every** node, edit `/etc/opensearch/opensearch.yml`:

1. Comment out the single-node line:

   ```yaml
   #discovery.type: single-node
   ```

2. Add these lines, with the real IPs and the real node names:

   ```yaml
   plugins.security.disabled: true
   discovery.seed_hosts: ["<IP_NODE1>", "<IP_NODE2>", "<IP_NODE3>"]
   cluster.initial_cluster_manager_nodes: ["node1", "node2", "node3"]
   ```

`discovery.seed_hosts` takes the **addresses**;
`cluster.initial_cluster_manager_nodes`, the **node names**, which are the ones
already in `node.name`.

3. Set the heap in `jvm.options`, as explained above. On a 3 GiB node, `-Xms1g`
   and `-Xmx1g`.

### 3. Wipe the new nodes and start

Stop the service on all three nodes. On nodes **2 and 3**, delete the data
directory. Do not do it on node 1: that is where the security index with the
`admin` password lives.

```bash
systemctl stop opensearch          # on all three nodes
rm -rf /var/lib/opensearch/*       # node2 and node3 only
systemctl start opensearch         # node1 first, then node2 and node3
```

Start node 1 and wait until it answers before starting the other two. Security
is disabled, so query it over plain HTTP:

```bash
curl 'http://127.0.0.1:9200/_cat/nodes?v'
curl 'http://127.0.0.1:9200/_cluster/health?pretty'
```

Three nodes must appear, with a single `*` in the `cluster_manager` column. The
status may stay `yellow` while replicas are assigned; wait for `green` before
continuing.

### 4. Open the ports

```bash
firewall-cmd --zone=public --add-port=9300/tcp --permanent    # node to node
firewall-cmd --zone=public --add-port=9200/tcp --permanent    # from Pandora FMS
firewall-cmd --reload
```

Better still, restrict by source instead of opening the port to anyone:

```bash
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<IP>" port port="9300" protocol="tcp" accept'
```

`9300` is never opened outside the cluster. It is the transport port between
nodes and it has no user authentication: the certificate protects it.

### 5. Turn security back on

On every node, delete `plugins.security.disabled: true` from `opensearch.yml` (or
set it to `false`). Do not add anything else yet: the next step decides which
certificates the cluster uses.

## Certificates: your own CA and one certificate per node

An OpenSearch cluster is protected in three layers, and it is worth having them
clear before touching files:

| Layer | What it protects | Configured in |
|---|---|---|
| HTTPS on `9200` | The connection from the console and the Pandora FMS server | `plugins.security.ssl.http.*` |
| Mutual TLS on `9300` | Traffic between nodes: each node proves who it is | `plugins.security.ssl.transport.*` |
| User authentication | Who queries and who administers | `internal_users.yml` and `securityadmin.sh` |

The installer leaves a CA, an administration certificate and a node certificate
in `/etc/opensearch/`. All of them are ECDSA P-256 with SHA-256 signatures and
730 days of validity. For a cluster they are a starting point, but the node
certificate does not carry the machine's real name, and that matters as soon as
the nodes start talking to each other.

### One certificate per node, not a copy

There are two ways to give certificates to the three nodes, and they are not
worth the same.

| | Shared certificate | One certificate per node |
|---|---|---|
| CA and `admin` key | Copied to every node | Node 1 only |
| Node key | One key, copied to all | Generated on each node, never leaves it |
| Host-name verification | Must be disabled | Enabled |
| `nodes_dn` | One DN, node 1's | One DN per node |
| Compromised node | Can sign certificates, act as `admin` and impersonate any node | Only its own identity |

Copying node 1's PEM files works and is quick: it is the method described by the
LINCE guide and it is fine for a lab. In production it is a problem, because the
CA key ends up on three machines and the whole cluster depends on none of them
being compromised.

**The standard procedure in this annex is the one that follows**: a CA that never
leaves node 1 and one certificate per node, signed by it. The first time costs
more —a key, a request and a signature per machine—; after that, adding a node
means repeating those three steps.

### Generate the key and the request on each node

On all three nodes, as `root`. The private key does not leave the machine:

```bash
H=$(hostname)
IP=$(hostname -I | awk '{print $1}')
FQDN=$(getent hosts "$IP" | awk '{print $2}')
cd /etc/opensearch
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out node-key.pem
chown opensearch:opensearch node-key.pem && chmod 600 node-key.pem
openssl req -new -key node-key.pem \
  -subj "/C=ES/ST=MADRID/L=MADRID/O=PANDORA/OU=IT/CN=$H" \
  -addext "subjectAltName=DNS:$H,DNS:$FQDN,IP:$IP" -out /root/$H.csr
```

!!! warning "The SAN is not `hostname -f`"
    The certificate must list the name **the resolver returns** for the node's
    IP, which you get with `getent hosts <IP>`, not the one `hostname -f`
    returns. In the tests, `hostname -f` said `node3` and the resolver returned
    `node3.incus`; with the short name and the IP, the cluster would not form and
    the log repeated
    `No subject alternative DNS name matching <name> found`. If the cluster does
    not start and the certificate looks right, look here first.

Send each request to node 1:

```bash
scp /root/$H.csr root@<IP_NODE1>:/root/
```

### Sign on node 1 and distribute

Node 1 is the only one that keeps the CA. Sign the three requests, including its
own:

```bash
cat > /root/node-ext.cnf <<'EOF'
basicConstraints=CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth,clientAuth
EOF

cd /etc/opensearch
for H in node1 node2 node3; do
  openssl x509 -req -in /root/$H.csr -CA root-ca.pem -CAkey root-ca-key.pem \
    -CAcreateserial -sha256 -days 730 -copy_extensions copy \
    -extfile /root/node-ext.cnf -out /root/$H.pem
done
```

Each node receives its signed certificate and the public part of the CA. Nothing
else:

```bash
scp /root/node2.pem root@<IP_NODE2>:/etc/opensearch/node.pem
scp /etc/opensearch/root-ca.pem root@<IP_NODE2>:/etc/opensearch/
scp /root/node3.pem root@<IP_NODE3>:/etc/opensearch/node.pem
scp /etc/opensearch/root-ca.pem root@<IP_NODE3>:/etc/opensearch/
cp /root/node1.pem /etc/opensearch/node.pem
```

The `root-ca.pem` copied here replaces the one the installer created on nodes 2
and 3: from now on the only CA in the cluster is node 1's, which is why the next
step deletes the other keys.

### Clean up what is left over

Nodes 2 and 3 must not keep the CA key or the administration certificate. If they
do, the work above was for nothing:

```bash
chown opensearch:opensearch /etc/opensearch/node.pem /etc/opensearch/root-ca.pem
chmod 644 /etc/opensearch/node.pem /etc/opensearch/root-ca.pem
rm -f /etc/opensearch/node1.pem /etc/opensearch/node1-key.pem /root/*.csr

# node2 and node3 only
rm -f /etc/opensearch/root-ca-key.pem /etc/opensearch/admin.pem \
      /etc/opensearch/admin-key.pem /etc/opensearch/root-ca.srl
```

On node 1, `ls /etc/opensearch/*.pem` shows six files. On the other two, three:
`node.pem`, `node-key.pem` and `root-ca.pem`.

### Point `opensearch.yml` at the new files

On each node, replace the installer certificate paths and declare one DN per
node:

```bash
sed -i 's|/etc/opensearch/node1.pem|/etc/opensearch/node.pem|; s|/etc/opensearch/node1-key.pem|/etc/opensearch/node-key.pem|' /etc/opensearch/opensearch.yml
```

```yaml
plugins.security.nodes_dn:
  - 'CN=node1,OU=IT,O=PANDORA,L=MADRID,ST=MADRID,C=ES'
  - 'CN=node2,OU=IT,O=PANDORA,L=MADRID,ST=MADRID,C=ES'
  - 'CN=node3,OU=IT,O=PANDORA,L=MADRID,ST=MADRID,C=ES'
```

Leave `plugins.security.authcz.admin_dn` as it is: that DN is the administration
certificate, which still lives only on node 1. And do not add
`enforce_hostname_verification: false`; with one certificate per node, the
default verification is exactly what you want.

Restart in order and check:

```bash
systemctl restart opensearch       # node1, then node2 and node3
curl -sk -u admin:'<password>' 'https://127.0.0.1:9200/_cat/nodes?v'
curl -sk -u admin:'<password>' 'https://127.0.0.1:9200/_cluster/health?pretty'
```

### Migrating a cluster that already uses the shared certificate

If the cluster was built by copying node 1's PEM files, it can move to the
per-node method without losing data, with a stop. First, back up the
configuration of every node: `cp -a /etc/opensearch /root/opensearch-etc.bak`.

1. Stop OpenSearch on all three nodes.
2. Generate keys and requests, sign, distribute and clean up, exactly as above.
   Here the clean-up matters twice over: remove `node1.pem` and `node1-key.pem`
   from all of them, and the CA and `admin` certificate from nodes 2 and 3.
3. Edit `opensearch.yml` as above and, in addition, delete the line that only
   existed for the shared certificate:

   ```bash
   sed -i '/^plugins.security.ssl.transport.enforce_hostname_verification: false/d' /etc/opensearch/opensearch.yml
   ```

4. Start node 1 and then the other two. Do not wipe the data: the security index
   and the `admin` password stay where they are.
5. Verify as in the previous step.

If you must assume the compromised node could use the old CA, this is not the
path: you need to issue a new CA on node 1, sign the node certificates with it
and redo the `admin` certificate with `securityadmin.sh`. That variant has not
been tested.

## Hardening access

The above protects the identity of the nodes. What remains is protecting the way
in: passwords, protocols and exposed surface. None of it is needed for the
cluster to start, which is exactly why it gets forgotten.

### The `admin` password

The installer's default password is published in this very annex, so it protects
nothing. Change it from node 1, the only one with the administration certificate:

```bash
export OPENSEARCH_JAVA_HOME=/usr/share/opensearch/jdk
/usr/share/opensearch/plugins/opensearch-security/tools/hash.sh -p '<new_password>'
```

The hash is applied with `securityadmin.sh` over `internal_users.yml`, and then
the password is updated in the Pandora FMS console pages. Do not reuse the
Pandora database password: if one leaks, you do not want the other to leak with
it.

!!! note "The password lives in the security index"
    If you wipe the data directory of **every** node, the security index is gone
    and so is the password. Run the installer's password step again from node 1.

### TLS: what to negotiate and what not to

OpenSearch accepts TLS 1.2 and 1.3 by default with a broad set of suites.
Restricting it is cheap and takes off the table the ciphers nobody should accept
any more. On a fresh install, without this block, `9200` negotiates CBC suites
such as `ECDHE-ECDSA-AES128-SHA`.

!!! warning "Apply it after the certificates, not before"
    The suites in the list are `ECDHE_ECDSA` and are only negotiated with ECDSA
    certificates. Applied to an older installation that still uses the
    installer's RSA certificates, `9200` stops accepting connections on restart;
    in that case, use the equivalent `ECDHE_RSA` ones.

```yaml
plugins.security.ssl.http.enabled_protocols: ["TLSv1.3", "TLSv1.2"]
plugins.security.ssl.http.enabled_ciphers:
  - TLS_AES_256_GCM_SHA384
  - TLS_AES_128_GCM_SHA256
  - TLS_CHACHA20_POLY1305_SHA256
  - TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
  - TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
plugins.security.ssl.transport.enabled_protocols: ["TLSv1.3", "TLSv1.2"]
plugins.security.ssl.transport.enabled_ciphers:
  - TLS_AES_256_GCM_SHA384
  - TLS_AES_128_GCM_SHA256
  - TLS_CHACHA20_POLY1305_SHA256
  - TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
  - TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
```

The block is repeated for `http` and for `transport` because they are two
different connections configured separately. The suites in the list are AEAD:
none of them uses CBC. And they are `ECDHE_ECDSA` because the certificates are
ECDSA; with an RSA certificate you would need the equivalent `ECDHE_RSA` ones.

This set matches the one required by Pandora FMS certification, and that is where
the resemblance ends: here it is proposed on technical grounds, not because a
special installer mode is needed. Anyone who has to certify will find the full
set, with its justification, in the certification documentation.

### Exposed surface

- `9300` only between nodes, never from outside the cluster.
- `9200` only from the Pandora FMS server and console, and from the load balancer
  if there is one.
- The HAProxy statistics page (below) has its own credentials, on a port other
  than `9200`, and is turned off if nobody is going to look at it.

!!! warning "None of this replaces the backup"
    A well-secured cluster still loses data if someone deletes an index. The log
    backup is in
    [data migration](#data-migration-between-servers), and the rest of the
    system's, in [Backup and restore](../parte-6/6.8-backup-y-restore.md).

## Checking the cluster and testing high availability

With the cluster formed and security on, this is the minimum set of checks:

```bash
systemctl is-active opensearch
curl -sk -u admin:'<password>' https://127.0.0.1:9200
curl -sk -u admin:'<password>' 'https://127.0.0.1:9200/_cat/nodes?v'
curl -sk -o /dev/null -w '%{http_code}\n' -u admin:wrong https://127.0.0.1:9200   # 401

echo | openssl s_client -connect 127.0.0.1:9200 2>/dev/null \
  | openssl x509 -noout -text | grep 'NIST CURVE'
echo | openssl s_client -connect 127.0.0.1:9200 -tls1_2 -brief 2>&1 \
  | grep -iE 'protocol version|ciphersuite'
echo | openssl s_client -connect 127.0.0.1:9200 -tls1_3 -brief 2>&1 \
  | grep -iE 'protocol version|ciphersuite'
```

Expect a `401` with a wrong password, `NIST CURVE: P-256` when the node
certificates are ECDSA, `TLSv1.2` with a `-GCM-` suite and `TLSv1.3`, and nothing
with TLS 1.0 or 1.1: those two do not even negotiate. Repeat the certificate and
suite check against `9300`, the one that talks between nodes.

!!! note "Do not read the version from `grep '^New,'`"
    With OpenSSL 3.5 that line prints `TLSv1.0` for a session that is really TLS
    1.2, because it shows the record's legacy version field. The line that counts
    is `Protocol version:`, which `-brief` prints. Reading `New,` leads to the
    opposite conclusion of what is happening.

A cluster in `green` does not prove it survives a failure. This does:

```bash
# A test index with one copy on each node
curl -sk -u admin:'<password>' -XPUT https://127.0.0.1:9200/clustertest \
  -H 'Content-Type: application/json' \
  -d '{"settings":{"number_of_shards":1,"number_of_replicas":2}}'
curl -sk -u admin:'<password>' -XPOST 'https://127.0.0.1:9200/clustertest/_doc?refresh=true' \
  -H 'Content-Type: application/json' -d '{"msg":"ha-test"}'
curl -sk -u admin:'<password>' 'https://127.0.0.1:9200/_cat/shards/clustertest?v'
```

Stop the node that is the *cluster manager*. From another node: a new manager is
elected, the status becomes `yellow` with two nodes and reads and writes keep
working. If the primary shard was on that same node, a replica also becomes
primary; if it was on another one, repeat the stop with that node to check shard
allocation, because the two roles need not coincide. When the stopped node starts
again, it returns to `green` with the documents on all three. Delete the test
index when done:
`curl -sk -u admin:'<password>' -XDELETE https://127.0.0.1:9200/clustertest`.

## Load balancing with HAProxy

A three-node cluster is already redundant, but the console only knows how to
point at one address. HAProxy puts that address in front of the three nodes,
spreads the requests, takes a node out if it stops answering and serves as the
single point for encryption. It runs on its own machine: if the balancer falls,
the console is left without a log engine even though the cluster is perfect.

```bash
dnf install -y haproxy
cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.default
```

Minimal configuration, in `/etc/haproxy/haproxy.cfg`:

```haproxy
global
    log /dev/log local1 notice
    maxconn 4096
    user haproxy
    group haproxy
    daemon
    tune.ssl.default-dh-param 2048

defaults
    log     global
    mode    http
    option  dontlognull
    timeout connect 5s
    timeout client  30s
    timeout server  30s
    retries 3

frontend opensearch_frontend
    bind *:9200 ssl crt /etc/haproxy/certs/haproxy.pem
    default_backend opensearch_backend

backend opensearch_backend
    balance roundrobin
    server node1 <IP_NODE1>:9200 ssl verify none check
    server node2 <IP_NODE2>:9200 ssl verify none check
    server node3 <IP_NODE3>:9200 ssl verify none check

listen stats
    bind *:8404
    stats enable
    stats uri /haproxy?stats
    stats refresh 10s
    stats auth admin:<password>
```

`ssl verify none` means HAProxy encrypts towards the nodes but does not check
their certificate. With per-node certificates you can enable verification
pointing at the CA; in a lab it is not worth it, which is why the example leaves
it as is. `check` is what makes balancing useful: without it, HAProxy keeps
sending requests to a stopped node.

The HAProxy certificate goes in a single PEM file with the key and the
certificate together:

```bash
mkdir -p /etc/haproxy/certs && cd /etc/haproxy/certs
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout haproxy.key -out haproxy.crt -subj "/CN=haproxy.local"
cat haproxy.key haproxy.crt > haproxy.pem
systemctl restart haproxy
```

In production, that certificate is issued by a trusted CA: it is the one the
Pandora FMS console sees. Check the spread from the HAProxy machine: two
consecutive calls to `https://127.0.0.1:9200/` need not return the same node. The
statistics page is at `http://<HAPROXY_IP>:8404/haproxy?stats` and shows the
state of each node; if nobody is going to consult it, comment out the
`listen stats` block and close the port.

!!! note "HAProxy and Keepalived are not the same thing"
    HAProxy balances load. Keepalived gives the balancer itself high
    availability, with a virtual IP that moves from one machine to another when
    the main one fails. If the balancer is a single point, you need both.

## Connecting Pandora FMS

The connection is made from the console, and the order matters:

1. Install the SIEM licence in **Management → Settings → License**.
2. **Setup → Log Collector**: activate it, enter the IP of a node or of the
   balancer, port `9200`, *Use https*, user `admin` and its password, and press
   **Update**.
3. **Setup → SIEM**: activate it with the same data and press **Update**.

Those two **Update** presses are not a form that saves settings. They create the
`add_queue_timestamp` pipeline and the `pandorafms` index template in OpenSearch.
The SIEM server finds the logs through the `queue_timestamp` field that pipeline
adds, and it processes nothing if the template does not exist.

!!! danger "Do not enable the collector by writing the tokens by hand"
    If you skip the pages and fill the tokens in the database, the logs are
    indexed without `queue_timestamp` and the SIEM never processes them.
    OpenSearch creates one index per day and the template only affects new
    indices, so in production those logs are not recovered until the next day.
    Do both **Update** presses before sending the first log.

The indices you will see are named `pandorafms-<identifier>-<date>` for the logs,
and `siem-pandorafms-decoded-*` and `siem-pandorafms-events-*` for what the SIEM
processes. In a cluster, point at any node: all of them answer on `9200`.

Shards and replicas are adjusted in the console, not by creating the template by
hand. With three nodes, the right choice is three shards and two replicas: one
copy of each shard on every node.

## Data migration between servers

Moving the history from one OpenSearch to another is done with a file-system
snapshot. It works for changing servers, for rebuilding the cluster or for taking
the logs to a new environment.

### Prepare source and destination

On both servers, declare the backup folder in
`/etc/opensearch/opensearch.yml` and restart:

```yaml
path.repo: ["/var/backups/opensearch"]
```

```bash
systemctl restart opensearch
```

### Phase 1: take the copy on the source

```bash
mkdir -p /var/backups/opensearch
rm -rf /var/backups/opensearch/*
chown -R opensearch:opensearch /var/backups/opensearch/
chmod -R 775 /var/backups/opensearch/
```

Register the repository and launch the snapshot of everything:

```bash
curl -X DELETE "https://localhost:9200/_snapshot/migration" -u 'admin:<password>' -k
curl -X PUT "https://localhost:9200/_snapshot/migration" \
  -u 'admin:<password>' -k -H "Content-Type: application/json" \
  -d '{"type":"fs","settings":{"location":"/var/backups/opensearch","compress":true}}'

curl -X PUT "https://localhost:9200/_snapshot/migration/migration?wait_for_completion=true" \
  -u 'admin:<password>' -k -H "Content-Type: application/json" \
  -d '{"indices":"*","include_global_state":true}'
```

With `wait_for_completion=true` the terminal waits until it finishes. Then pack
and send it:

```bash
du -sh /var/backups/opensearch/
tar -czvf /tmp/opensearch_migration.tar.gz -C /var/backups/opensearch .
scp /tmp/opensearch_migration.tar.gz root@<DESTINATION_IP>:/tmp/
```

### Phase 2: restore on the destination

Stop the Pandora FMS server before touching the log engine, or the console will
keep querying an OpenSearch that is losing its indices:

```bash
systemctl stop pandora_server

mkdir -p /var/backups/opensearch
rm -rf /var/backups/opensearch/*
tar -xzvf /tmp/opensearch_migration.tar.gz -C /var/backups/opensearch/
chown -R opensearch:opensearch /var/backups/opensearch/
chmod -R 755 /var/backups/opensearch/
```

Register the same repository, delete the default indices and restore:

```bash
curl -X PUT "https://localhost:9200/_snapshot/migration" \
  -u 'admin:<password>' -k -H "Content-Type: application/json" \
  -d '{"type":"fs","settings":{"location":"/var/backups/opensearch","compress":true}}'

curl -X DELETE \
  "https://localhost:9200/pandorafms-*,.opensearch-observability,.plugins-ml-config,security-auditlog-*,top_queries-*,.opensearch-sap-*" \
  --cert /etc/opensearch/admin.pem --key /etc/opensearch/admin-key.pem -k

curl -X POST "https://localhost:9200/_snapshot/migration/migration/_restore" \
  --cert /etc/opensearch/admin.pem --key /etc/opensearch/admin-key.pem -k \
  -H "Content-Type: application/json" \
  -d '{"indices":"*,-.opendistro_security","include_global_state":true,"partial":false}'
```

The restore must answer `{"accepted":true}`. The `-` in `-.opendistro_security`
is not a detail: if that index is restored, the security plugin locks itself out
and the node stops answering `securityadmin.sh`. The commands use the
administration certificate because in this annex the cluster runs with per-node
certificates, and that certificate exists only on node 1.

### Phase 3: check

```bash
curl -X GET "https://localhost:9200/_cat/indices?v" \
  --cert /etc/opensearch/admin.pem --key /etc/opensearch/admin-key.pem -k
systemctl start pandora_server
```

The indices must appear with their documents and the console must show the logs
again.

## Common problems

<div class="table-fit" markdown>

| Symptom | Usual cause | What to check |
|---|---|---|
| The cluster does not form | `9300` does not reach, different `cluster.name`, repeated node name or a mistyped `initial_cluster_manager_nodes` | Connectivity between nodes, the three values in each `opensearch.yml` and `/var/log/opensearch/<CLUSTER_NAME>.log` |
| The cluster stays `yellow` and never turns `green` | Disk above 85 %: OpenSearch does not allocate replicas. Inside a container it may be reading the host's disk | `_cluster/allocation/explain` says `disk_threshold`; check `df -h` and the allocation watermark |
| `No subject alternative DNS name matching` | The SAN does not carry the name `getent hosts <IP>` returns | Regenerate the certificate with `DNS:$H,DNS:$FQDN,IP:$IP` |
| A node will not join and holds data from a previous cluster | Its data directory belongs to another cluster | Stop it and wipe `/var/lib/opensearch/*` |
| The `admin` password is lost | The data directory of every node was wiped | Run the password step again with `securityadmin.sh` from node 1 |
| OpenSearch dies without saying why | Heap unset inside a container, or above half the RAM | `-Xms` and `-Xmx` in `jvm.options` |
| The service is running but the console shows no logs | One of the two **Update** presses was missed, or the collector was enabled through tokens | Repeat **Log Collector** and **SIEM**, and check the `pandorafms` template |
| HAProxy keeps sending to a stopped node | `check` is missing on the `server` line | The `backend` block and the statistics page |

</div>
