# Clúster de OpenSearch: seguridad, balanceo con HAProxy y migración de datos

Un solo nodo de OpenSearch aguanta más de lo que parece: con los requisitos de
[Instalación](../parte-1/1.1-instalacion.md#requisitos-de-opensearch) almacena
1 GB de datos diarios durante 30 días. El problema no llega el primer mes, llega
el día que ese nodo se para, o el día que los logs dejan de caber. Este anexo
cuenta cómo pasar de un nodo a un clúster de tres, cómo asegurarlo con
certificados propios y cómo mover los datos de un servidor a otro sin perder el
histórico.

La instalación de un nodo, sus requisitos y la conexión con la consola están en
[Instalación](../parte-1/1.1-instalacion.md). Aquí solo se añade lo que cambia
cuando el motor de logs y SIEM tiene que aguantar producción.

## Cuándo un clúster y cuándo un nodo

Un nodo es suficiente mientras quepa y mientras su caída no duela. Un clúster
hace falta cuando se cumple alguna de estas tres condiciones: el volumen diario
de logs ya no cabe en un nodo, la pérdida del nodo deja el SIEM sin datos, o la
ventana de mantenimiento del servidor no es negociable.

Con tres nodos se puede perder uno y seguir leyendo y escribiendo. Con dos no:
el clúster necesita mayoría para elegir quién manda, y dos nodos empatan.
Ese es el motivo técnico de que el mínimo sean tres, no una preferencia
comercial.

| Requisito | Detalle |
|---|---|
| Nodos | Tres como mínimo para alta disponibilidad. Un clúster de dos nodos no sobrevive a la caída de uno |
| RAM por nodo | 8 GB recomendados por instancia. Hay que estimar según el volumen de datos |
| CPU por nodo | 4 núcleos |
| Disco | 50 GB de sistema y 100 GB para OpenSearch por nodo |
| Swap | Desactivado en todos los nodos |
| Puertos | `9200/TCP` desde el servidor y la consola de Pandora FMS; `9300/TCP` entre nodos del clúster |
| Nombre de nodo | Único en el clúster. El instalador usa el nombre de la máquina |
| Separación | OpenSearch, HAProxy y el servidor de Pandora FMS van en máquinas distintas |

!!! warning "El clúster no es un sitio para probar"
    Cada nodo del clúster guarda una copia de los datos y participa en las
    votaciones. Un nodo mal dimensionado no se queda quieto: arrastra al resto.

## Instalación del nodo

Se usa el mismo instalador que en
[Instalación](../parte-1/1.1-instalacion.md#instalacion-de-opensearch), una vez
por nodo y con el mismo `CLUSTER_NAME` en los tres. El instalador despliega
OpenSearch 2.19.5, crea los certificados, activa el plugin de seguridad y deja la
contraseña de `admin` configurada.

```bash
env CLUSTER_NAME='pandora_opensearch' \
OPENSEARCH_PASS='<contraseña>' \
bash -c "$(curl -SsL https://pfms.me/pandorafms-opensearch-el)"
```

Las variables que importan en un clúster:

| Variable | Valor por defecto | Para qué |
|---|---|---|
| `CLUSTER_NAME` | `pandora_opensearch` | Escribe `cluster.name`. Los tres nodos tienen que compartirlo |
| `OPENSEARCH_PASS` | `P4nd0r4!FMS` | Contraseña del usuario `admin`. La de por defecto es pública y hay que cambiarla |
| `DNSNAME` | `$HOSTNAME` | Nombre que usa el script |
| `TZ` | `Europe/Madrid` | Zona horaria del nodo |

El instalador comprueba el sistema, instala `openssl` y `curl`, descarga el
paquete, quita la configuración de demostración, fija `network.host: 0.0.0.0`,
`cluster.name`, `node.name` con el nombre de la máquina y
`discovery.type: single-node`, crea los certificados en `/etc/opensearch/`,
arranca el servicio, carga la contraseña de `admin` con `securityadmin.sh` y
abre el `9200` en `firewalld` si está corriendo.

### Ajustes del sistema antes de arrancar

OpenSearch usa memoria mapeada para los índices. Sin estos ajustes arranca y
funciona hasta que el volumen lo tumba, y entonces el error no dice nada útil.

```bash
# Mapas de memoria: 262144 es el valor recomendado
sysctl -w vm.max_map_count=262144
echo 'vm.max_map_count=262144' > /etc/sysctl.d/99-opensearch.conf

# Sin swap. Si el nodo ya la tiene activa, desactívala mientras decidas
swapoff -a

# Ficheros abiertos
cat > /etc/security/limits.d/99-opensearch.conf <<'EOF'
opensearch soft nofile 65535
opensearch hard nofile 65535
EOF
```

El *swap* se desactiva en el nodo de OpenSearch porque el motor espera que el
acceso a disco sea lento y predecible. Si el sistema empieza a paginar, el
clúster se degrada de una forma que ninguna alerta de CPU detecta.

!!! note "En un contenedor, `sysctl` se toca fuera"
    Dentro de un contenedor sin privilegios, `sysctl -w vm.max_map_count`
    responde «permission denied». El valor se fija en el anfitrión, en su
    `/etc/sysctl.d/`, y el contenedor lo hereda.

### El heap, y la trampa del contenedor

El script comenta las líneas `-Xms1g` y `-Xmx1g` de
`/etc/opensearch/jvm.options`. Eso deja que la JVM decida el tamaño del heap a
partir de la memoria que ve. En una máquina física ve la máquina; en un
contenedor o una máquina virtual con límite de memoria, ve la del anfitrión.

En las pruebas del clúster, tres contenedores de 3 GiB veían 29,1 GB cada uno.
Con el heap sin fijar, OpenSearch habría reservado memoria que no existe y el
nodo habría muerto por falta de memoria. Fija siempre los dos valores, iguales,
y nunca por encima de la mitad de la RAM del nodo:

```
-Xms1g
-Xmx1g
```

## Formar el clúster de tres nodos

Cada nodo se instala por separado y queda como un clúster de uno. El proceso que
sigue los une. Los nombres de ejemplo son `node1`, `node2` y `node3`.

### 1. Instalar en los tres nodos

Con el mismo `CLUSTER_NAME` y la misma contraseña:

```bash
env CLUSTER_NAME='pandora_opensearch' OPENSEARCH_PASS='<contraseña>' \
bash -c "$(curl -SsL https://pfms.me/pandorafms-opensearch-el)"
```

### 2. Abrir el clúster un momento

!!! danger "Seguridad desactivada es un clúster abierto"
    Este paso deja el clúster sin autenticación: cualquiera que llegue al `9200`
    puede leer y escribir. Dura minutos, no días. No lo hagas en un servidor
    expuesto a internet.

En **cada** nodo, edita `/etc/opensearch/opensearch.yml`:

1. Comenta la línea de nodo único:

   ```yaml
   #discovery.type: single-node
   ```

2. Añade estas líneas, con las IP reales y los nombres reales de los nodos:

   ```yaml
   plugins.security.disabled: true
   discovery.seed_hosts: ["<IP_NODE1>", "<IP_NODE2>", "<IP_NODE3>"]
   cluster.initial_cluster_manager_nodes: ["node1", "node2", "node3"]
   ```

`discovery.seed_hosts` lleva las **direcciones**; `cluster.initial_cluster_manager_nodes`,
los **nombres** de nodo, que son los que ya figuran en `node.name`.

3. Fija el heap en `jvm.options`, como se explica más arriba. En un nodo de
   3 GiB, `-Xms1g` y `-Xmx1g`.

### 3. Borrar los datos de los nodos nuevos y arrancar

Para el servicio en los tres nodos. En los nodos **2 y 3**, borra el directorio
de datos. No lo hagas en el nodo 1: ahí vive el índice de seguridad con la
contraseña de `admin`.

```bash
systemctl stop opensearch          # en los tres nodos
rm -rf /var/lib/opensearch/*       # solo en node2 y node3
systemctl start opensearch         # primero node1, después node2 y node3
```

Arranca el nodo 1 y espera a que responda antes de arrancar los otros dos. Como
la seguridad está desactivada, se consulta por HTTP plano:

```bash
curl 'http://127.0.0.1:9200/_cat/nodes?v'
curl 'http://127.0.0.1:9200/_cluster/health?pretty'
```

Tienen que aparecer tres nodos y un solo `*` en la columna `cluster_manager`. El
estado puede quedarse en `yellow` mientras se asignan las réplicas; espera a
`green` antes de seguir.

### 4. Abrir los puertos

```bash
firewall-cmd --zone=public --add-port=9300/tcp --permanent    # entre nodos
firewall-cmd --zone=public --add-port=9200/tcp --permanent    # desde Pandora FMS
firewall-cmd --reload
```

Mejor aún, limita por origen en lugar de abrir el puerto a cualquiera:

```bash
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<IP>" port port="9300" protocol="tcp" accept'
```

El `9300` no se abre nunca hacia fuera del clúster. Es el puerto de transporte
entre nodos y no tiene autenticación de usuarios: lo protege el certificado.

### 5. Volver a activar la seguridad

En cada nodo, borra `plugins.security.disabled: true` del `opensearch.yml` (o
ponlo a `false`). Y no añadas nada más todavía: el paso siguiente decide qué
certificados usa el clúster.

## Certificados: una CA propia y un certificado por nodo

Un clúster de OpenSearch se protege en tres capas, y conviene tenerlas claras
antes de tocar ficheros:

| Capa | Qué protege | Se configura en |
|---|---|---|
| HTTPS en el `9200` | La conexión de la consola y del servidor de Pandora FMS | `plugins.security.ssl.http.*` |
| TLS mutuo en el `9300` | El tráfico entre nodos: cada nodo demuestra quién es | `plugins.security.ssl.transport.*` |
| Autenticación de usuarios | Quién consulta y quién administra | `internal_users.yml` y `securityadmin.sh` |

El instalador deja una CA, un certificado de administración y un certificado de
nodo en `/etc/opensearch/`. Todos son ECDSA P-256 con firma SHA-256 y validez de
730 días. Para un clúster sirven de punto de partida, pero el certificado del
nodo no lleva el nombre real de la máquina, y eso importa en cuanto los nodos
empiezan a hablar entre ellos.

### Un certificado por nodo, no una copia

Hay dos maneras de dar certificados a los tres nodos, y no valen lo mismo.

| | Certificado compartido | Un certificado por nodo |
|---|---|---|
| Clave de la CA y de `admin` | Copiada a todos los nodos | Solo en el nodo 1 |
| Clave del nodo | Una sola, copiada a todos | Generada en cada nodo, no sale de él |
| Verificación de nombre | Hay que desactivarla | Activada |
| `nodes_dn` | Un DN, el del nodo 1 | Un DN por nodo |
| Nodo comprometido | Puede firmar certificados, actuar como `admin` y hacerse pasar por cualquier nodo | Solo puede usar su propia identidad |

Copiar los PEM del nodo 1 funciona y es rápido: es el método que describe la
guía LINCE y sirve para un laboratorio. En producción es un problema, porque la
clave de la CA acaba en tres máquinas y el clúster entero depende de que
ninguna se vea comprometida.

**El procedimiento estándar de este anexo es el que sigue**: una CA que no sale
del nodo 1 y un certificado por nodo, firmado por ella. Cuesta más la primera
vez —una clave, una petición y una firma por máquina—; a partir de ahí, añadir un
nodo es repetir esos tres pasos.

### Generar la clave y la petición en cada nodo

En los tres nodos, con `root`. La clave privada no sale de la máquina:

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

!!! warning "El SAN no es `hostname -f`"
    El certificado tiene que listar el nombre que **devuelve el resolver** para
    la IP del nodo, que se obtiene con `getent hosts <IP>`, no el que devuelve
    `hostname -f`. En las pruebas, `hostname -f` decía `node3` y el resolver
    devolvía `node3.incus`; con el nombre corto y la IP, el clúster no se
    formaba y el log repetía
    `No subject alternative DNS name matching <nombre> found`. Si el clúster no
    arranca y el certificado parece correcto, mira primero aquí.

Envía cada petición al nodo 1:

```bash
scp /root/$H.csr root@<IP_NODE1>:/root/
```

### Firmar en el nodo 1 y repartir

El nodo 1 es el único que conserva la CA. Firma las tres peticiones, incluida la
suya:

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

Cada nodo recibe su certificado firmado y la parte pública de la CA. Nada más:

```bash
scp /root/node2.pem root@<IP_NODE2>:/etc/opensearch/node.pem
scp /etc/opensearch/root-ca.pem root@<IP_NODE2>:/etc/opensearch/
scp /root/node3.pem root@<IP_NODE3>:/etc/opensearch/node.pem
scp /etc/opensearch/root-ca.pem root@<IP_NODE3>:/etc/opensearch/
cp /root/node1.pem /etc/opensearch/node.pem
```

El `root-ca.pem` que se copia sustituye al que el instalador creó en los nodos 2
y 3: a partir de aquí la única CA del clúster es la del nodo 1, y por eso el paso
siguiente borra las claves de las otras.

### Limpiar lo que sobra

Los nodos 2 y 3 no pueden quedarse con la clave de la CA ni con el certificado
de administración. Si se quedan, el trabajo anterior no ha servido de nada:

```bash
chown opensearch:opensearch /etc/opensearch/node.pem /etc/opensearch/root-ca.pem
chmod 644 /etc/opensearch/node.pem /etc/opensearch/root-ca.pem
rm -f /etc/opensearch/node1.pem /etc/opensearch/node1-key.pem /root/*.csr

# solo en node2 y node3
rm -f /etc/opensearch/root-ca-key.pem /etc/opensearch/admin.pem \
      /etc/opensearch/admin-key.pem /etc/opensearch/root-ca.srl
```

En el nodo 1, `ls /etc/opensearch/*.pem` muestra seis ficheros. En los otros dos,
tres: `node.pem`, `node-key.pem` y `root-ca.pem`.

### Apuntar el `opensearch.yml` a los ficheros nuevos

En cada nodo, sustituye las rutas del certificado del instalador y declara un DN
por nodo:

```bash
sed -i 's|/etc/opensearch/node1.pem|/etc/opensearch/node.pem|; s|/etc/opensearch/node1-key.pem|/etc/opensearch/node-key.pem|' /etc/opensearch/opensearch.yml
```

```yaml
plugins.security.nodes_dn:
  - 'CN=node1,OU=IT,O=PANDORA,L=MADRID,ST=MADRID,C=ES'
  - 'CN=node2,OU=IT,O=PANDORA,L=MADRID,ST=MADRID,C=ES'
  - 'CN=node3,OU=IT,O=PANDORA,L=MADRID,ST=MADRID,C=ES'
```

Deja `plugins.security.authcz.admin_dn` como está: ese DN es el del certificado
de administración, que sigue viviendo solo en el nodo 1. Y no añadas
`enforce_hostname_verification: false`; con un certificado por nodo, la
verificación por defecto es justo lo que quieres.

Reinicia en orden y comprueba:

```bash
systemctl restart opensearch       # node1, después node2 y node3
curl -sk -u admin:'<contraseña>' 'https://127.0.0.1:9200/_cat/nodes?v'
curl -sk -u admin:'<contraseña>' 'https://127.0.0.1:9200/_cluster/health?pretty'
```

### Migrar un clúster que ya usa el certificado compartido

Si el clúster se montó copiando los PEM del nodo 1, se puede pasar al método por
nodo sin perder datos, con una parada. Antes de nada, copia la configuración de
cada nodo: `cp -a /etc/opensearch /root/opensearch-etc.bak`.

1. Para OpenSearch en los tres nodos.
2. Genera claves y peticiones, firma, reparte y limpia, exactamente como arriba.
   Aquí la limpieza importa el doble: hay que borrar `node1.pem` y `node1-key.pem`
   de todos, y la CA y el certificado de `admin` de los nodos 2 y 3.
3. Edita el `opensearch.yml` como arriba y, además, borra la línea que solo
   existía por el certificado compartido:

   ```bash
   sed -i '/^plugins.security.ssl.transport.enforce_hostname_verification: false/d' /etc/opensearch/opensearch.yml
   ```

4. Arranca el nodo 1 y después los otros dos. No borres los datos: el índice de
   seguridad y la contraseña de `admin` se quedan donde están.
5. Verifica como en el paso anterior.

Si hay que asumir que el nodo comprometido pudo usar la CA antigua, el camino no
es este: hay que emitir una CA nueva en el nodo 1, firmar con ella los
certificados de nodo y rehacer el certificado de `admin` con `securityadmin.sh`.
Esa variante no se ha probado.

## Endurecer el acceso

Lo anterior protege la identidad de los nodos. Falta lo que protege la entrada:
contraseñas, protocolos y superficie expuesta. Nada de esto hace falta para que
el clúster arranque, y por eso mismo se olvida.

### La contraseña de `admin`

La contraseña por defecto del instalador está publicada en este mismo anexo, así
que no protege nada. Se cambia desde el nodo 1, que es el único con el
certificado de administración:

```bash
export OPENSEARCH_JAVA_HOME=/usr/share/opensearch/jdk
/usr/share/opensearch/plugins/opensearch-security/tools/hash.sh -p '<contraseña_nueva>'
```

El hash se aplica con `securityadmin.sh` sobre `internal_users.yml`, y después
se actualiza la contraseña en las pantallas de la consola de Pandora FMS. No
reutilices la contraseña de la base de datos de Pandora: si se filtra una, no
quieres que se filtre la otra.

!!! note "La contraseña vive en el índice de seguridad"
    Si borras el directorio de datos de **todos** los nodos, el índice de
    seguridad desaparece y con él la contraseña. Vuelve a ejecutar el paso de
    configuración de contraseña del instalador desde el nodo 1.

### TLS: qué negociar y qué no

OpenSearch acepta TLS 1.2 y 1.3 por defecto con un conjunto amplio de suites.
Restringirlo es barato y quita de la mesa los cifrados que ya nadie debería
aceptar. En la instalación recién hecha, sin este bloque, el `9200` negocia
suites CBC como `ECDHE-ECDSA-AES128-SHA`.

!!! warning "Aplícalo después de los certificados, no antes"
    Las suites de la lista son `ECDHE_ECDSA` y solo se negocian con certificados
    ECDSA. Si se aplican en una instalación antigua que todavía usa los
    certificados RSA del instalador, el `9200` deja de aceptar conexiones al
    reiniciar; en ese caso, usa las `ECDHE_RSA` equivalentes.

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

El bloque se repite para `http` y para `transport` porque son dos conexiones
distintas y se configuran por separado. Las suites de la lista son AEAD: ninguna
lleva CBC. Y son `ECDHE_ECDSA` porque los certificados son ECDSA; con un
certificado RSA habría que usar las `ECDHE_RSA` equivalentes.

Este conjunto coincide con el que exige la certificación de Pandora FMS, y ahí
acaba el parecido: aquí se propone por criterio técnico, no porque haga falta un
modo especial del instalador. Quien tenga que certificar encontrará el conjunto
completo, con su justificación, en la documentación de la certificación.

### Superficie expuesta

- El `9300` solo entre nodos, nunca desde fuera del clúster.
- El `9200` solo desde el servidor y la consola de Pandora FMS, y desde el
  balanceador si lo hay.
- La página de estadísticas de HAProxy (más abajo) lleva credenciales propias,
  en un puerto distinto del `9200`, y se apaga si no se va a mirar.

!!! warning "Nada de esto sustituye a la copia de seguridad"
    Un clúster bien asegurado sigue perdiendo datos si alguien borra un índice.
    La copia de seguridad de los logs está en la
    [migración de datos](#migracion-de-datos-entre-servidores), y la del resto
    del sistema, en [Backup y restore](../parte-6/6.8-backup-y-restore.md).

## Comprobar el clúster y probar la alta disponibilidad

Con el clúster formado y la seguridad activa, esta es la batería mínima:

```bash
systemctl is-active opensearch
curl -sk -u admin:'<contraseña>' https://127.0.0.1:9200
curl -sk -u admin:'<contraseña>' 'https://127.0.0.1:9200/_cat/nodes?v'
curl -sk -o /dev/null -w '%{http_code}\n' -u admin:mal https://127.0.0.1:9200   # 401

echo | openssl s_client -connect 127.0.0.1:9200 2>/dev/null \
  | openssl x509 -noout -text | grep 'NIST CURVE'
echo | openssl s_client -connect 127.0.0.1:9200 -tls1_2 -brief 2>&1 \
  | grep -iE 'protocol version|ciphersuite'
echo | openssl s_client -connect 127.0.0.1:9200 -tls1_3 -brief 2>&1 \
  | grep -iE 'protocol version|ciphersuite'
```

Espera un `401` con contraseña incorrecta, `TLSv1.2` con una suite `-GCM-` y
`TLSv1.3`, y nada con TLS 1.0 o 1.1: esos dos ni siquiera llegan a negociar.
Repite la comprobación de certificado y suites contra el `9300`, que es el que
habla entre nodos.

!!! note "No uses `grep '^New,'` para leer la versión"
    Con OpenSSL 3.5 esa línea imprime `TLSv1.0` en una sesión que en realidad es
    TLS 1.2, porque muestra el campo de versión heredado del registro. La línea
    que manda es `Protocol version:`, que sale con `-brief`. Con `New,` se
    concluye justo lo contrario de lo que está pasando.

Que el clúster esté en `green` no demuestra que aguante una caída. Esto sí:

```bash
# Un índice de prueba con una copia en cada nodo
curl -sk -u admin:'<contraseña>' -XPUT https://127.0.0.1:9200/clustertest \
  -H 'Content-Type: application/json' \
  -d '{"settings":{"number_of_shards":1,"number_of_replicas":2}}'
curl -sk -u admin:'<contraseña>' -XPOST 'https://127.0.0.1:9200/clustertest/_doc?refresh=true' \
  -H 'Content-Type: application/json' -d '{"msg":"ha-test"}'
curl -sk -u admin:'<contraseña>' 'https://127.0.0.1:9200/_cat/shards/clustertest?v'
```

Para el nodo que es *cluster manager*. Desde otro nodo: se elige un manager
nuevo, el estado pasa a `yellow` con dos nodos y se sigue leyendo y escribiendo.
Si el *shard* primario estaba en ese mismo nodo, además una réplica pasa a
primaria; si estaba en otro, repite la parada con ese nodo para comprobar el
reparto de *shards*, porque los dos papeles no tienen por qué coincidir. Al
arrancar de nuevo el nodo parado, vuelve `green` con los documentos en los tres.
Borra el índice de prueba al terminar: `curl -sk -u admin:'<contraseña>' -XDELETE https://127.0.0.1:9200/clustertest`.

## Balanceo con HAProxy

Un clúster de tres nodos ya es redundante, pero la consola solo sabe apuntar a
una dirección. HAProxy pone esa dirección delante de los tres nodos, reparte las
peticiones, las aparta si un nodo deja de responder y sirve de punto único para
el cifrado. Va en su propia máquina: si cae el balanceador, la consola se queda
sin motor de logs aunque el clúster esté perfecto.

```bash
dnf install -y haproxy
cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.default
```

Configuración mínima, en `/etc/haproxy/haproxy.cfg`:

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
    stats auth admin:<contraseña>
```

`ssl verify none` significa que HAProxy cifra hacia los nodos pero no comprueba
su certificado. Con certificados por nodo se puede activar la verificación
apuntando a la CA; en un laboratorio no compensa, y por eso queda como está en el
ejemplo. `check` es lo que hace útil el balanceo: sin él, HAProxy sigue enviando
peticiones a un nodo parado.

El certificado de HAProxy va en un único fichero PEM con la clave y el
certificado juntos:

```bash
mkdir -p /etc/haproxy/certs && cd /etc/haproxy/certs
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout haproxy.key -out haproxy.crt -subj "/CN=haproxy.local"
cat haproxy.key haproxy.crt > haproxy.pem
systemctl restart haproxy
```

En producción, ese certificado lo emite una CA de confianza: es el que ve la
consola de Pandora FMS. Comprueba el reparto desde la máquina de HAProxy: dos
llamadas seguidas a `https://127.0.0.1:9200/` no tienen por qué devolver el mismo
nodo. La página de estadísticas queda en `http://<IP_DE_HAPROXY>:8404/haproxy?stats`
y muestra el estado de cada nodo; si no se va a consultar, se comenta el bloque
`listen stats` y se cierra el puerto.

!!! note "HAProxy y Keepalived no son lo mismo"
    HAProxy reparte carga. Keepalived da alta disponibilidad al propio
    balanceador, con una IP virtual que salta de una máquina a otra cuando la
    principal falla. Si el balanceador es un punto único, hacen falta los dos.

## Conectar Pandora FMS

La conexión se hace desde la consola, y el orden importa:

1. Instala la licencia **Pandora SIEM** en **Management → Settings → License**.
2. **Setup → Log Collector**: actívalo, pon la IP de un nodo o la del
   balanceador, el puerto `9200`, *Use https*, el usuario `admin` y su
   contraseña, y pulsa **Update**.
3. **Setup → SIEM**: actívalo con los mismos datos y pulsa **Update**.

Esos dos **Update** no son un formulario que guarda ajustes. Crean en OpenSearch
el *pipeline* `add_queue_timestamp` y la plantilla de índice `pandorafms`. El
servidor de SIEM localiza los logs por el campo `queue_timestamp` que añade ese
*pipeline*, y no procesa nada si la plantilla no existe.

!!! danger "No actives el colector escribiendo los *tokens* a mano"
    Si se saltan las pantallas y se rellenan los *tokens* en la base de datos,
    los logs se indexan sin `queue_timestamp` y el SIEM no los procesa nunca.
    OpenSearch crea un índice por día y la plantilla solo afecta a los índices
    nuevos, así que en producción esos logs no se recuperan hasta el día
    siguiente. Haz los dos **Update** antes de enviar el primer log.

Los índices que verás se llaman `pandorafms-<identificador>-<fecha>` para los
logs, y `siem-pandorafms-decoded-*` y `siem-pandorafms-events-*` para lo que
procesa el SIEM. En un clúster se apunta a cualquier nodo: todos responden en el
`9200`.

El reparto de *shards* y réplicas se ajusta en la consola, no creando la
plantilla a mano. Con tres nodos, lo correcto es tres *shards* y dos réplicas:
una copia de cada *shard* en cada nodo.

## Migración de datos entre servidores

Mover el histórico de un OpenSearch a otro se hace con un *snapshot* del sistema
de ficheros. Sirve para cambiar de servidor, para rehacer el clúster o para
llevarse los logs a un entorno nuevo.

### Preparar origen y destino

En los dos servidores, declara la carpeta de *backups* en
`/etc/opensearch/opensearch.yml` y reinicia:

```yaml
path.repo: ["/var/backups/opensearch"]
```

```bash
systemctl restart opensearch
```

### Fase 1: sacar la copia en el origen

```bash
mkdir -p /var/backups/opensearch
rm -rf /var/backups/opensearch/*
chown -R opensearch:opensearch /var/backups/opensearch/
chmod -R 775 /var/backups/opensearch/
```

Registra el repositorio y lanza el *snapshot* de todo:

```bash
curl -X DELETE "https://localhost:9200/_snapshot/migration" -u 'admin:<contraseña>' -k
curl -X PUT "https://localhost:9200/_snapshot/migration" \
  -u 'admin:<contraseña>' -k -H "Content-Type: application/json" \
  -d '{"type":"fs","settings":{"location":"/var/backups/opensearch","compress":true}}'

curl -X PUT "https://localhost:9200/_snapshot/migration/migration?wait_for_completion=true" \
  -u 'admin:<contraseña>' -k -H "Content-Type: application/json" \
  -d '{"indices":"*","include_global_state":true}'
```

Con `wait_for_completion=true` la terminal se queda esperando hasta que termina.
Después, empaqueta y envía:

```bash
du -sh /var/backups/opensearch/
tar -czvf /tmp/opensearch_migration.tar.gz -C /var/backups/opensearch .
scp /tmp/opensearch_migration.tar.gz root@<IP_DESTINO>:/tmp/
```

### Fase 2: restaurar en el destino

Para el servidor de Pandora FMS antes de tocar el motor de logs, o la consola
seguirá consultando un OpenSearch que se está quedando sin índices:

```bash
systemctl stop pandora_server

mkdir -p /var/backups/opensearch
rm -rf /var/backups/opensearch/*
tar -xzvf /tmp/opensearch_migration.tar.gz -C /var/backups/opensearch/
chown -R opensearch:opensearch /var/backups/opensearch/
chmod -R 755 /var/backups/opensearch/
```

Registra el mismo repositorio, borra los índices por defecto y restaura:

```bash
curl -X PUT "https://localhost:9200/_snapshot/migration" \
  -u 'admin:<contraseña>' -k -H "Content-Type: application/json" \
  -d '{"type":"fs","settings":{"location":"/var/backups/opensearch","compress":true}}'

curl -X DELETE \
  "https://localhost:9200/pandorafms-*,.opensearch-observability,.plugins-ml-config,security-auditlog-*,top_queries-*,.opensearch-sap-*" \
  --cert /etc/opensearch/admin.pem --key /etc/opensearch/admin-key.pem -k

curl -X POST "https://localhost:9200/_snapshot/migration/migration/_restore" \
  --cert /etc/opensearch/admin.pem --key /etc/opensearch/admin-key.pem -k \
  -H "Content-Type: application/json" \
  -d '{"indices":"*,-.opendistro_security","include_global_state":true,"partial":false}'
```

La restauración tiene que responder `{"accepted":true}`. El `-` de
`-.opendistro_security` no es un detalle: si se restaura ese índice, el plugin de
seguridad se bloquea a sí mismo y el nodo deja de responder a `securityadmin.sh`.
Los comandos usan el certificado de administración porque en este anexo el clúster
va con certificados por nodo, y ese certificado solo existe en el nodo 1.

### Fase 3: comprobar

```bash
curl -X GET "https://localhost:9200/_cat/indices?v" \
  --cert /etc/opensearch/admin.pem --key /etc/opensearch/admin-key.pem -k
systemctl start pandora_server
```

Los índices tienen que aparecer con sus documentos y la consola tiene que volver
a mostrar los logs.

## Problemas habituales

<div class="table-fit" markdown>

| Síntoma | Causa habitual | Qué mirar |
|---|---|---|
| El clúster no se forma | El `9300` no llega, `cluster.name` distinto, nombre de nodo repetido o `initial_cluster_manager_nodes` mal escrito | Conectividad entre nodos, los tres valores en cada `opensearch.yml` y `/var/log/opensearch/<CLUSTER_NAME>.log` |
| El clúster está en `yellow` y no pasa a `green` | Disco por encima del 85 %: OpenSearch no asigna réplicas. En un contenedor puede estar leyendo el disco del anfitrión | `_cluster/allocation/explain` dice `disk_threshold`; mira `df -h` y el watermark de asignación |
| `No subject alternative DNS name matching` | El SAN no lleva el nombre que devuelve `getent hosts <IP>` | Regenera el certificado con `DNS:$H,DNS:$FQDN,IP:$IP` |
| Un nodo no se une y tiene datos de un clúster anterior | Su directorio de datos pertenece a otro clúster | Páralo y vacía `/var/lib/opensearch/*` |
| Se perdió la contraseña de `admin` | Se borró el directorio de datos de todos los nodos | Vuelve a ejecutar el paso de contraseña con `securityadmin.sh` desde el nodo 1 |
| OpenSearch muere sin decir por qué | Heap sin fijar dentro de un contenedor, o por encima de la mitad de la RAM | `-Xms` y `-Xmx` en `jvm.options` |
| El servicio está activo pero la consola no muestra logs | Faltó uno de los dos **Update**, o se activó el colector por *tokens* | Repite **Log Collector** y **SIEM**, y comprueba la plantilla `pandorafms` |
| HAProxy sigue enviando a un nodo parado | Falta `check` en la línea del `server` | Bloque `backend` y página de estadísticas |

</div>
