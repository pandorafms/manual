# Enabling SELinux on a Pandora FMS installation on EL10

## Before you start

A Pandora FMS installation on EL10 leaves SELinux disabled. This annex shows how
to take it to enforcing mode without losing the console on the way: enable it in
permissive mode, declare what Pandora FMS needs and only then start blocking. In
that order. The other order also works, but then the one doing the diagnosis is
the phone.

The steps were tested on Rocky Linux 10.2, installed with the Pandora FMS 800.6
ISO, with console, server and database on the same machine. They do not cover
Enterprise Linux 8 or 9.

| Requirement | Detail |
|---|---|
| System | Rocky Linux or RHEL 10 with Pandora FMS installed. The test used Rocky Linux 10.2 with the 800.6 ISO. |
| Access | `root` user and access to the machine console (physical or hypervisor), in case the boot needs intervention. |
| Tools | `semanage` (`policycoreutils-python-utils`), `checkmodule` (`checkpolicy`), `semodule_package` and `semodule` (`policycoreutils`) and `ausearch` (`audit`). |
| Reboots | At least two. The first one includes a relabel of the whole file system, which takes longer the more files there are. |
| Backup | A backup or snapshot of the machine before starting. |

The following have not been tested with SELinux in enforcing mode: Warp Update,
Discovery tasks and `.disco` packages, the WMI wizard against a real host,
plugin upload, high availability, a database on another machine, SIEM, remote
agents or sending mail to an external SMTP server. If the installation uses any
of these, leave it in permissive mode for a few days with the feature running
and review the denials before switching to enforcing mode.

Check the starting point and the tools:

```sh
getenforce
cat /proc/cmdline
rpm -q policycoreutils-python-utils checkpolicy policycoreutils audit
```

If `rpm` reports a missing package, install it with `dnf install`. If
`/proc/cmdline` contains `selinux=0`, which is how an installation from the ISO
ends up, SELinux is switched off at kernel boot and editing
`/etc/selinux/config` is not enough.

## Enable SELinux in permissive mode

In permissive mode SELinux blocks nothing: it only records what it would have
blocked. Remove `selinux=0` from the boot arguments, set permissive mode in the
configuration, schedule the relabel and reboot:

```bash
grubby --update-kernel ALL --remove-args selinux
sed -i "s/^SELINUX=.*/SELINUX=permissive/" /etc/selinux/config
fixfiles -F onboot
systemctl reboot
```

The relabel is needed because files created while SELinux was off do not carry
the label they should. Do not interrupt the machine while it runs. When it comes
back, check the status:

```sh
sestatus
```

The output must show `SELinux status: enabled` and `Current mode: permissive`.

## Booleans

A boolean is a policy switch: it opens a permission already provided for,
without writing rules. Pandora FMS needs these five:

| Boolean | What it allows the web server to do | What Pandora FMS uses it for |
|---|---|---|
| `httpd_can_network_connect_db` | Connect to database servers over the network. | Console access to its database. |
| `httpd_can_network_connect` | Open outgoing network connections to any port. | Outgoing HTTPS connections from the console, its connection to QuickShell (port 8080) and tools launched from the web, such as `nmap`. |
| `httpd_can_sendmail` | Send mail. | Mail sent from the console. |
| `httpd_tmp_exec` | Execute temporary files. | The WMI client (`pandorawmic`) and, in versions with the `pandora_gotty` 1.0 package, the QuickShell process: they unpack into `/tmp` and run from there. |
| `httpd_execmem` | Use memory that is both writable and executable. | Chromium when generating PDF. Without it, generation fails. |

Enable them permanently:

```bash
setsebool -P httpd_can_network_connect_db=on httpd_can_network_connect=on httpd_can_sendmail=on httpd_tmp_exec=on httpd_execmem=on
```

Each one widens what the web server can do. In particular, `httpd_execmem` and
`httpd_tmp_exec` relax protections against code execution: that is the price of
the features that depend on them.

## File contexts

The context is the label that says what each file is and, therefore, who can
touch it. `semanage fcontext` stores the rule in the policy and `restorecon`
applies it. `chcon`, on the other hand, changes the label of a file without
storing anything: it lasts until the next relabel, which tends to arrive when
nobody remembers what was touched.

| Path | Type | Reason |
|---|---|---|
| `/var/www/html/pandora_console` | `httpd_sys_rw_content_t` | The console writes inside its own tree. |
| `/var/spool/pandora/data_in` | `httpd_sys_rw_content_t` | Collections and remote configuration written by the console. |
| `.../extras/pandora_netflow_wrapper.sh` | `bin_t` | The console runs it to query NetFlow data. |
| `/var/log/pandora` | `httpd_log_t` | Pandora FMS logs readable from the web. |
| `/usr/share/httpd/.ssh` | `httpd_sys_rw_content_t` | QuickShell stores the SSH known hosts there. |

Declare the rules and apply them:

```bash
semanage fcontext -a -t httpd_sys_rw_content_t '/var/www/html/pandora_console(/.*)?'
semanage fcontext -a -t httpd_sys_rw_content_t '/var/spool/pandora/data_in(/.*)?'
semanage fcontext -a -t bin_t '/var/www/html/pandora_console/extras/pandora_netflow_wrapper\.sh'
semanage fcontext -a -t httpd_log_t '/var/log/pandora(/.*)?'
restorecon -R /var/www/html/pandora_console /var/spool/pandora/data_in /var/log/pandora

install -d -o apache -g apache -m 700 /usr/share/httpd/.ssh
semanage fcontext -a -t httpd_sys_rw_content_t '/usr/share/httpd/\.ssh(/.*)?'
restorecon -R /usr/share/httpd/.ssh
```

If `semanage` answers that a rule is already defined, repeat that command with
`-m` instead of `-a`. If the console or the `data_in` directory are in other
paths, change them in every command.

## Pandora FMS policy module

What booleans and contexts do not cover goes into a small module of its own. It
can be read in full in a minute, which is exactly what should be done before
installing any module.

Create the module source:

```bash
cat > /root/pandora_fms.te <<'EOF'
module pandora_fms 1.0;

require {
    type httpd_t;
    type ptmx_t;
    type devpts_t;
    type logrotate_t;
    type httpd_sys_rw_content_t;
    class chr_file { getattr ioctl open read write };
    class icmp_socket { create getopt setopt read write };
    class file { create getattr ioctl open read rename setattr unlink write };
    class dir { add_name remove_name write };
}

# QuickShell: the web terminal allocates a pseudo-terminal.
allow httpd_t ptmx_t:chr_file { getattr ioctl open read write };
allow httpd_t devpts_t:chr_file { getattr ioctl open read write };

# ping run from the console.
allow httpd_t self:icmp_socket { create getopt setopt read write };

# logrotate rotates the console logs kept inside the web tree.
allow logrotate_t httpd_sys_rw_content_t:file { create getattr ioctl open read rename setattr unlink write };
allow logrotate_t httpd_sys_rw_content_t:dir { add_name remove_name write };
EOF
```

Compile and install it:

```bash
cd /root
checkmodule -M -m -o pandora_fms.mod pandora_fms.te
semodule_package -o pandora_fms.pp -m pandora_fms.mod
semodule -i pandora_fms.pp
```

| Rule | If removed |
|---|---|
| `ptmx_t` and `devpts_t` | The QuickShell web terminal cannot open. |
| `icmp_socket` | `ping` stops working when launched from the console. |
| `logrotate_t` | The console logs do not rotate. |

Anyone who does not use one of these features can remove its rule before
compiling, along with the `require` types and classes left unused. The module is
uninstalled with `semodule -r pandora_fms`.

## Switch to enforcing mode and verify

With the recipe applied, leave the machine in permissive mode while using the
usual features and review the denials, as explained in the next section. When no
new denials appear, set enforcing mode and reboot:

```bash
sed -i "s/^SELINUX=.*/SELINUX=enforcing/" /etc/selinux/config
systemctl reboot
```

When it comes back, check the mode and the services:

```sh
getenforce
systemctl --failed
```

`getenforce` must answer `Enforcing` and there must be no new failed services.
Then check, among the following, the features in use:

| Feature | Check |
|---|---|
| Console | Log in and go through the usual menus. |
| Collections and remote configuration | Save a change and verify that the files are updated in `data_in`. |
| Mail | Send a test message and confirm that it arrives. |
| Network tools | Run `ping`, `nmap` and `traceroute` from the console. |
| PDF | Generate a report in PDF. |
| NetFlow | Open a view with recent flow data. |
| SNMP traps | Send a test trap and see it in the console. |
| QuickShell | Open the web terminal. |
| Log rotation | After the next scheduled rotation, `ausearch -m AVC -c logrotate -ts today -i` must show no denials. |

If something fails and the service has to be recovered at once, `setenforce 0`
returns to permissive mode until the next reboot. To make the change persist,
write `SELINUX=permissive` in `/etc/selinux/config`. There is no need to disable
it again.

## Diagnose a denial

Reproduce the failure and search for recent denials:

```sh
ausearch -m AVC,USER_AVC -ts recent -i
```

Each entry shows the process (`comm`), the source context (`scontext`), the
target context (`tcontext`), the object class and the denied permission. Before
writing a rule, rule out the cheapest causes: a wrong label
(`restorecon -Rnv <path>` shows what would change) or a boolean that already
provides that permission.

If something fails and no denial appears, a `dontaudit` rule may be hiding it.
Show them temporarily:

```sh
semodule -DB
```

Reproduce the failure, search for the denials again and hide them once more:

```sh
semodule -B
```

`audit2allow` generates the source of a module from the denials:

```sh
ausearch -m AVC,USER_AVC -ts recent | audit2allow -m mymodule > mymodule.te
```

It is a draft, not a verdict. Read it and keep only the rules that match a
feature that actually fails: piping the whole audit log into `audit2allow` and
installing the result authorises, with equal diligence, the legitimate use and
everything else. Do not delete the audit logs to "clean up": they are the only
evidence of what happened.

These denials appeared during testing with no observed effect on the features
checked, and the module does not authorise them:

| Process | Denied access |
|---|---|
| Chromium (`chromium-browse`, `ThreadPool*` threads) | `nsfs` (also from `systemd-detect-virt`), file watching (`watch`), D-Bus, `sysctl_fs`, `dri`, UDP and writing to its `fd` directory in `/proc`. |
| `top` | Query to `systemd-logind`. |
| `pgrep` | `getattr` on `/proc` entries. |
| `ssh` | Reading `selinux_config_t` files. |

A Pandora FMS update can add files or paths. After updating, apply the labels
again and review the denials:

```sh
restorecon -R /var/www/html/pandora_console /var/spool/pandora/data_in /var/log/pandora /usr/share/httpd/.ssh
```
