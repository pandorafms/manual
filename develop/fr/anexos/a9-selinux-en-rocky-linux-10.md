# Activer SELinux sur une installation de Pandora FMS sous EL10

## Avant de commencer

L'installation de Pandora FMS sous EL10 laisse SELinux désactivé. Cette annexe
explique comment le passer en mode restrictif (`enforcing`) sans perdre la
console en chemin : on l'active en mode permissif, on déclare ce dont
Pandora FMS a besoin et seulement ensuite on commence à bloquer. Dans cet ordre.
L'ordre inverse fonctionne aussi, mais alors c'est le téléphone qui fait le
diagnostic.

Les étapes ont été testées sur Rocky Linux 10.2, installé avec l'ISO de
Pandora FMS 800.6, avec la console, le serveur et la base de données sur la même
machine. Elles ne couvrent ni Enterprise Linux 8 ni 9.

| Prérequis | Détail |
|---|---|
| Système | Rocky Linux ou RHEL 10 avec Pandora FMS installé. Le test a été fait sur Rocky Linux 10.2 avec l'ISO 800.6. |
| Accès | Utilisateur `root` et accès à la console de la machine (physique ou de l'hyperviseur), au cas où le démarrage demanderait une intervention. |
| Outils | `semanage` (`policycoreutils-python-utils`), `checkmodule` (`checkpolicy`), `semodule_package` et `semodule` (`policycoreutils`) et `ausearch` (`audit`). |
| Redémarrages | Au moins deux. Le premier comprend un réétiquetage de tout le système de fichiers, dont la durée dépend du nombre de fichiers. |
| Sauvegarde | Sauvegarde ou instantané de la machine avant de commencer. |

N'ont pas été testés avec SELinux en mode restrictif : Warp Update, les tâches
Discovery et les paquets `.disco`, l'assistant WMI face à un équipement réel,
l'envoi de plugins, la haute disponibilité, la base de données sur une autre
machine, SIEM, les agents distants ni l'envoi de courrier vers un serveur SMTP
externe. Si l'installation utilise l'une de ces fonctions, laissez-la quelques
jours en mode permissif avec la fonction en marche et examinez les refus avant
de passer en mode restrictif.

Vérifiez le point de départ et les outils :

```sh
getenforce
cat /proc/cmdline
rpm -q policycoreutils-python-utils checkpolicy policycoreutils audit
```

Si `rpm` signale un paquet manquant, installez-le avec `dnf install`. Si
`/proc/cmdline` contient `selinux=0`, ce qui est le cas d'une installation
depuis l'ISO, SELinux est coupé dès le démarrage du noyau et modifier
`/etc/selinux/config` ne suffit pas.

## Activer SELinux en mode permissif

En mode permissif SELinux ne bloque rien : il note seulement ce qu'il aurait
bloqué. Retirez `selinux=0` du démarrage, définissez le mode permissif dans la
configuration, programmez le réétiquetage et redémarrez :

```bash
grubby --update-kernel ALL --remove-args selinux
sed -i "s/^SELINUX=.*/SELINUX=permissive/" /etc/selinux/config
fixfiles -F onboot
systemctl reboot
```

Le réétiquetage est nécessaire parce que les fichiers créés avec SELinux coupé
n'ont pas l'étiquette qui leur revient. N'interrompez pas la machine pendant
qu'il s'exécute. Au retour, vérifiez l'état :

```sh
sestatus
```

La sortie doit afficher `SELinux status: enabled` et `Current mode: permissive`.

## Booléens

Un booléen est un interrupteur de la politique : il ouvre une permission déjà
prévue sans écrire de règles. Pandora FMS a besoin de ces cinq :

| Booléen | Ce qu'il permet au serveur web | À quoi il sert à Pandora FMS |
|---|---|---|
| `httpd_can_network_connect_db` | Se connecter à des serveurs de base de données par le réseau. | Accès de la console à sa base de données. |
| `httpd_can_network_connect` | Ouvrir des connexions réseau sortantes vers n'importe quel port. | Connexions HTTPS sortantes de la console, sa connexion à QuickShell (port 8080) et les outils lancés depuis le web, comme `nmap`. |
| `httpd_can_sendmail` | Envoyer du courrier. | Envoi de courrier depuis la console. |
| `httpd_tmp_exec` | Exécuter des fichiers temporaires. | Le client WMI (`pandorawmic`) et, dans les versions avec le paquet `pandora_gotty` 1.0, le processus de QuickShell : ils se décompressent dans `/tmp` et s'exécutent depuis là. |
| `httpd_execmem` | Utiliser de la mémoire à la fois inscriptible et exécutable. | Chromium lors de la génération de PDF. Sans lui, la génération échoue. |

Activez-les de façon permanente :

```bash
setsebool -P httpd_can_network_connect_db=on httpd_can_network_connect=on httpd_can_sendmail=on httpd_tmp_exec=on httpd_execmem=on
```

Chacun élargit ce que peut faire le serveur web. En particulier,
`httpd_execmem` et `httpd_tmp_exec` assouplissent des protections contre
l'exécution de code : c'est le prix des fonctions qui en dépendent.

## Contextes de fichiers

Le contexte est l'étiquette qui dit ce qu'est chaque fichier et, par conséquent,
qui peut y toucher. `semanage fcontext` enregistre la règle dans la politique et
`restorecon` l'applique. `chcon`, en revanche, change l'étiquette d'un fichier
sans rien enregistrer : cela dure jusqu'au prochain réétiquetage, qui arrive
généralement quand plus personne ne se souvient de ce qui a été touché.

| Chemin | Type | Motif |
|---|---|---|
| `/var/www/html/pandora_console` | `httpd_sys_rw_content_t` | La console écrit dans sa propre arborescence. |
| `/var/spool/pandora/data_in` | `httpd_sys_rw_content_t` | Collections et configuration distante écrites par la console. |
| `.../extras/pandora_netflow_wrapper.sh` | `bin_t` | La console l'exécute pour interroger les données NetFlow. |
| `/var/log/pandora` | `httpd_log_t` | Journaux de Pandora FMS lisibles depuis le web. |
| `/usr/share/httpd/.ssh` | `httpd_sys_rw_content_t` | QuickShell y enregistre les hôtes connus par SSH. |

Déclarez les règles et appliquez-les :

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

Si `semanage` répond qu'une règle est déjà définie, répétez cette commande avec
`-m` au lieu de `-a`. Si la console ou le répertoire `data_in` se trouvent dans
d'autres chemins, changez-les dans toutes les commandes.

## Module de politique de Pandora FMS

Ce que ne couvrent ni les booléens ni les contextes va dans un petit module
propre. Il se lit en entier en une minute, ce qui est justement à faire avant
d'installer n'importe quel module.

Créez le code source du module :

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

Compilez-le et installez-le :

```bash
cd /root
checkmodule -M -m -o pandora_fms.mod pandora_fms.te
semodule_package -o pandora_fms.pp -m pandora_fms.mod
semodule -i pandora_fms.pp
```

| Règle | Si on la retire |
|---|---|
| `ptmx_t` et `devpts_t` | Le terminal web de QuickShell ne peut pas s'ouvrir. |
| `icmp_socket` | `ping` cesse de fonctionner lorsqu'il est lancé depuis la console. |
| `logrotate_t` | Les journaux de la console ne tournent plus. |

Qui n'utilise pas l'une de ces fonctions peut retirer sa règle avant de
compiler, avec les types et classes de `require` devenus inutiles. Le module se
désinstalle avec `semodule -r pandora_fms`.

## Passer en mode restrictif et vérifier

Une fois la recette appliquée, laissez la machine en mode permissif pendant que
vous utilisez les fonctions habituelles et examinez les refus, comme expliqué
dans la section suivante. Quand aucun nouveau refus n'apparaît, fixez le mode
restrictif et redémarrez :

```bash
sed -i "s/^SELINUX=.*/SELINUX=enforcing/" /etc/selinux/config
systemctl reboot
```

Au retour, vérifiez le mode et les services :

```sh
getenforce
systemctl --failed
```

`getenforce` doit répondre `Enforcing` et il ne doit pas y avoir de nouveaux
services en échec. Vérifiez ensuite, parmi les suivantes, les fonctions que vous
utilisez :

| Fonction | Vérification |
|---|---|
| Console | Ouvrir une session et parcourir les menus habituels. |
| Collections et configuration distante | Enregistrer un changement et vérifier que les fichiers sont mis à jour dans `data_in`. |
| Courrier | Envoyer un message de test et confirmer qu'il arrive. |
| Outils réseau | Exécuter `ping`, `nmap` et `traceroute` depuis la console. |
| PDF | Générer un rapport en PDF. |
| NetFlow | Ouvrir une vue avec des données de flux récentes. |
| Traps SNMP | Envoyer un trap de test et le voir dans la console. |
| QuickShell | Ouvrir le terminal web. |
| Rotation des journaux | Après la prochaine rotation planifiée, `ausearch -m AVC -c logrotate -ts today -i` ne doit montrer aucun refus. |

Si quelque chose échoue et qu'il faut rétablir le service immédiatement,
`setenforce 0` revient au mode permissif jusqu'au prochain redémarrage. Pour que
le changement persiste, écrivez `SELINUX=permissive` dans
`/etc/selinux/config`. Il n'est pas nécessaire de le désactiver à nouveau.

## Diagnostiquer un refus

Reproduisez l'échec et cherchez les refus récents :

```sh
ausearch -m AVC,USER_AVC -ts recent -i
```

Chaque entrée indique le processus (`comm`), le contexte source (`scontext`), le
contexte cible (`tcontext`), la classe de l'objet et la permission refusée.
Avant d'écrire une règle, écartez le moins coûteux : une étiquette erronée
(`restorecon -Rnv <chemin>` montre ce qui changerait) ou un booléen qui prévoit
déjà cette permission.

Si quelque chose échoue et qu'aucun refus n'apparaît, une règle `dontaudit` peut
le masquer. Affichez-les temporairement :

```sh
semodule -DB
```

Reproduisez l'échec, cherchez de nouveau les refus et masquez-les à nouveau :

```sh
semodule -B
```

`audit2allow` génère le code d'un module à partir des refus :

```sh
ausearch -m AVC,USER_AVC -ts recent | audit2allow -m mymodule > mymodule.te
```

C'est un brouillon, pas un verdict. Lisez-le et ne conservez que les règles qui
correspondent à une fonction qui échoue réellement : envoyer tout le journal
d'audit à `audit2allow` et installer le résultat autorise, avec le même zèle,
l'usage légitime et tout le reste. Ne supprimez pas les journaux d'audit pour
« faire le ménage » : ils sont la seule preuve de ce qui s'est passé.

Ces refus sont apparus pendant les tests sans effet observé sur les fonctions
vérifiées, et le module ne les autorise pas :

| Processus | Accès refusé |
|---|---|
| Chromium (`chromium-browse`, fils `ThreadPool*`) | `nsfs` (également depuis `systemd-detect-virt`), surveillance de fichiers (`watch`), D-Bus, `sysctl_fs`, `dri`, UDP et écriture dans son répertoire `fd` de `/proc`. |
| `top` | Interrogation de `systemd-logind`. |
| `pgrep` | `getattr` sur des entrées de `/proc`. |
| `ssh` | Lecture de fichiers `selinux_config_t`. |

Une mise à jour de Pandora FMS peut ajouter des fichiers ou des chemins. Après
la mise à jour, appliquez de nouveau les étiquettes et examinez les refus :

```sh
restorecon -R /var/www/html/pandora_console /var/spool/pandora/data_in /var/log/pandora /usr/share/httpd/.ssh
```
