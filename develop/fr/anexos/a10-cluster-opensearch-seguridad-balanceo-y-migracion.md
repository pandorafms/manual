# Cluster OpenSearch : sécurité, répartition avec HAProxy et migration de données

Un seul nœud OpenSearch encaisse plus qu'il n'y paraît : avec les exigences de
[Installation](../parte-1/1.1-instalacion.md#exigences-dopensearch), il stocke
1 Go de données par jour pendant 30 jours. Le problème n'arrive pas le premier
mois, il arrive le jour où ce nœud s'arrête, ou le jour où les journaux ne
tiennent plus. Cette annexe explique comment passer d'un nœud à un cluster de
trois, comment le sécuriser avec ses propres certificats et comment déplacer les
données d'un serveur à un autre sans perdre l'historique.

L'installation d'un nœud, ses exigences et la connexion avec la console sont
dans [Installation](../parte-1/1.1-instalacion.md). On n'ajoute ici que ce qui
change quand le moteur de journaux et de SIEM doit tenir en production.

## Quand faut-il un cluster, et quand un nœud suffit

Un nœud suffit tant que tout y tient et tant que sa panne ne fait pas mal. Un
cluster est nécessaire dès que l'une de ces trois conditions est remplie : le
volume quotidien de journaux ne tient plus dans un nœud, la perte du nœud laisse
le SIEM sans données, ou la fenêtre de maintenance du serveur n'est pas
négociable.

Avec trois nœuds, on peut en perdre un et continuer à lire et à écrire. Avec
deux, non : le cluster a besoin d'une majorité pour élire celui qui commande, et
deux nœuds sont à égalité. C'est la raison technique pour laquelle le minimum est
de trois, et non une préférence commerciale.

| Exigence | Détail |
|---|---|
| Nœuds | Trois au minimum pour la haute disponibilité. Un cluster de deux nœuds ne survit pas à la panne de l'un |
| RAM par nœud | 8 Go recommandés par instance. À estimer selon le volume de données |
| CPU par nœud | 4 cœurs |
| Disque | 50 Go pour le système et 100 Go pour OpenSearch par nœud |
| Swap | Désactivé sur tous les nœuds |
| Ports | `9200/TCP` depuis le serveur et la console Pandora FMS ; `9300/TCP` entre les nœuds du cluster |
| Nom de nœud | Unique dans le cluster. L'installateur utilise le nom de la machine |
| Séparation | OpenSearch, HAProxy et le serveur Pandora FMS sur des machines différentes |

!!! warning "Un cluster n'est pas un terrain d'essai"
    Chaque nœud du cluster stocke une copie des données et participe aux votes.
    Un nœud mal dimensionné ne reste pas tranquille : il entraîne les autres.

## Installation du nœud

On utilise le même installateur que dans
[Installation](../parte-1/1.1-instalacion.md#installation-dopensearch), une fois
par nœud et avec le même `CLUSTER_NAME` sur les trois. L'installateur déploie
OpenSearch 2.19.5, crée les certificats, active le plugin de sécurité et laisse
le mot de passe de `admin` configuré.

```bash
env CLUSTER_NAME='pandora_opensearch' \
OPENSEARCH_PASS='<mot_de_passe>' \
bash -c "$(curl -SsL https://pfms.me/pandorafms-opensearch-el)"
```

Les variables qui comptent dans un cluster :

| Variable | Valeur par défaut | Rôle |
|---|---|---|
| `CLUSTER_NAME` | `pandora_opensearch` | Écrit `cluster.name`. Les trois nœuds doivent le partager |
| `OPENSEARCH_PASS` | `P4nd0r4!FMS` | Mot de passe de `admin`. Celui par défaut est public et doit être changé |
| `DNSNAME` | `$HOSTNAME` | Nom utilisé par le script |
| `TZ` | `Europe/Madrid` | Fuseau horaire du nœud |

L'installateur vérifie le système, installe `openssl` et `curl`, télécharge le
paquet, retire la configuration de démonstration, fixe `network.host: 0.0.0.0`,
`cluster.name`, `node.name` avec le nom de la machine et
`discovery.type: single-node`, crée les certificats dans `/etc/opensearch/`,
démarre le service, charge le mot de passe de `admin` avec `securityadmin.sh` et
ouvre le `9200` dans `firewalld` s'il tourne.

### Réglages du système avant le démarrage

OpenSearch utilise des fichiers en mémoire mappée pour les index. Sans ces
réglages, il démarre et fonctionne jusqu'à ce que le volume le fasse tomber, et
le message d'erreur ne dit alors rien d'utile.

```bash
# Cartes mémoire : 262144 est la valeur recommandée
sysctl -w vm.max_map_count=262144
echo 'vm.max_map_count=262144' > /etc/sysctl.d/99-opensearch.conf

# Pas de swap. Si le nœud en a déjà, désactivez-la le temps de décider
swapoff -a

# Fichiers ouverts
cat > /etc/security/limits.d/99-opensearch.conf <<'EOF'
opensearch soft nofile 65535
opensearch hard nofile 65535
EOF
```

Le *swap* est désactivé sur le nœud OpenSearch parce que le moteur attend un
accès disque lent et prévisible. Si le système commence à paginer, le cluster se
dégrade d'une manière qu'aucune alerte de CPU ne détecte.

!!! note "Dans un conteneur, `sysctl` se règle à l'extérieur"
    Dans un conteneur non privilégié, `sysctl -w vm.max_map_count` répond
    « permission denied ». La valeur se fixe sur l'hôte, dans son
    `/etc/sysctl.d/`, et le conteneur en hérite.

### Le heap, et le piège du conteneur

Le script commente les lignes `-Xms1g` et `-Xmx1g` de
`/etc/opensearch/jvm.options`. La JVM décide alors de la taille du heap à partir
de la mémoire qu'elle voit. Sur une machine physique, elle voit la machine ; dans
un conteneur ou une machine virtuelle avec une limite de mémoire, elle voit celle
de l'hôte.

Dans les tests du cluster, trois conteneurs de 3 Gio voyaient chacun 29,1 Go.
Avec le heap non fixé, OpenSearch aurait réservé une mémoire inexistante et le
nœud serait mort par manque de mémoire. Fixez toujours les deux valeurs, égales,
et jamais au-delà de la moitié de la RAM du nœud :

```
-Xms1g
-Xmx1g
```

## Former le cluster de trois nœuds

Chaque nœud s'installe séparément et se retrouve comme un cluster d'un seul
nœud. La procédure ci-dessous les réunit. Les noms d'exemple sont `node1`,
`node2` et `node3`.

### 1. Installer sur les trois nœuds

Avec le même `CLUSTER_NAME` et le même mot de passe :

```bash
env CLUSTER_NAME='pandora_opensearch' OPENSEARCH_PASS='<mot_de_passe>' \
bash -c "$(curl -SsL https://pfms.me/pandorafms-opensearch-el)"
```

### 2. Ouvrir le cluster un instant

!!! danger "Sécurité désactivée, c'est un cluster ouvert"
    Cette étape laisse le cluster sans authentification : quiconque atteint le
    `9200` peut lire et écrire. Cela dure quelques minutes, pas des jours. Ne le
    faites pas sur un serveur exposé à internet.

Sur **chaque** nœud, modifiez `/etc/opensearch/opensearch.yml` :

1. Commentez la ligne du nœud unique :

   ```yaml
   #discovery.type: single-node
   ```

2. Ajoutez ces lignes, avec les vraies IP et les vrais noms de nœuds :

   ```yaml
   plugins.security.disabled: true
   discovery.seed_hosts: ["<IP_NODE1>", "<IP_NODE2>", "<IP_NODE3>"]
   cluster.initial_cluster_manager_nodes: ["node1", "node2", "node3"]
   ```

`discovery.seed_hosts` contient les **adresses** ;
`cluster.initial_cluster_manager_nodes`, les **noms** de nœuds, ceux qui
figurent déjà dans `node.name`.

3. Fixez le heap dans `jvm.options`, comme expliqué plus haut. Sur un nœud de
   3 Gio, `-Xms1g` et `-Xmx1g`.

### 3. Effacer les données des nouveaux nœuds et démarrer

Arrêtez le service sur les trois nœuds. Sur les nœuds **2 et 3**, supprimez le
répertoire de données. Ne le faites pas sur le nœud 1 : c'est là que vit l'index
de sécurité avec le mot de passe de `admin`.

```bash
systemctl stop opensearch          # sur les trois nœuds
rm -rf /var/lib/opensearch/*       # node2 et node3 uniquement
systemctl start opensearch         # node1 d'abord, puis node2 et node3
```

Démarrez le nœud 1 et attendez qu'il réponde avant de démarrer les deux autres.
La sécurité est désactivée, on interroge donc en HTTP simple :

```bash
curl 'http://127.0.0.1:9200/_cat/nodes?v'
curl 'http://127.0.0.1:9200/_cluster/health?pretty'
```

Trois nœuds doivent apparaître, avec un seul `*` dans la colonne
`cluster_manager`. L'état peut rester `yellow` le temps que les répliques
s'assignent ; attendez `green` avant de continuer.

### 4. Ouvrir les ports

```bash
firewall-cmd --zone=public --add-port=9300/tcp --permanent    # entre nœuds
firewall-cmd --zone=public --add-port=9200/tcp --permanent    # depuis Pandora FMS
firewall-cmd --reload
```

Mieux encore, limitez par source au lieu d'ouvrir le port à tout le monde :

```bash
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<IP>" port port="9300" protocol="tcp" accept'
```

Le `9300` ne s'ouvre jamais vers l'extérieur du cluster. C'est le port de
transport entre nœuds et il n'a pas d'authentification utilisateur : c'est le
certificat qui le protège.

### 5. Réactiver la sécurité

Sur chaque nœud, supprimez `plugins.security.disabled: true` du `opensearch.yml`
(ou mettez-le à `false`). N'ajoutez rien d'autre pour l'instant : l'étape
suivante décide quels certificats le cluster utilise.

## Certificats : une AC propre et un certificat par nœud

Un cluster OpenSearch se protège en trois couches, et il vaut mieux les avoir
claires avant de toucher aux fichiers :

| Couche | Ce qu'elle protège | Où elle se configure |
|---|---|---|
| HTTPS sur le `9200` | La connexion de la console et du serveur Pandora FMS | `plugins.security.ssl.http.*` |
| TLS mutuel sur le `9300` | Le trafic entre nœuds : chaque nœud prouve qui il est | `plugins.security.ssl.transport.*` |
| Authentification des utilisateurs | Qui interroge et qui administre | `internal_users.yml` et `securityadmin.sh` |

L'installateur laisse une AC, un certificat d'administration et un certificat de
nœud dans `/etc/opensearch/`. Tous sont ECDSA P-256 avec signature SHA-256 et une
validité de 730 jours. Pour un cluster, ils servent de point de départ, mais le
certificat du nœud ne porte pas le vrai nom de la machine, et cela compte dès que
les nœuds commencent à se parler.

### Un certificat par nœud, pas une copie

Il y a deux façons de donner des certificats aux trois nœuds, et elles ne valent
pas la même chose.

| | Certificat partagé | Un certificat par nœud |
|---|---|---|
| Clé de l'AC et de `admin` | Copiée sur tous les nœuds | Sur le nœud 1 uniquement |
| Clé du nœud | Une seule, copiée partout | Générée sur chaque nœud, elle n'en sort pas |
| Vérification du nom | À désactiver | Activée |
| `nodes_dn` | Un seul DN, celui du nœud 1 | Un DN par nœud |
| Nœud compromis | Peut signer des certificats, agir comme `admin` et se faire passer pour n'importe quel nœud | Seulement sa propre identité |

Copier les PEM du nœud 1 fonctionne et c'est rapide : c'est la méthode décrite par
le guide LINCE et elle convient à un laboratoire. En production, c'est un
problème, parce que la clé de l'AC finit sur trois machines et tout le cluster
dépend de ce qu'aucune ne soit compromise.

**La procédure standard de cette annexe est celle qui suit** : une AC qui ne sort
pas du nœud 1 et un certificat par nœud, signé par elle. La première fois coûte
plus cher —une clé, une demande et une signature par machine— ; ensuite, ajouter
un nœud revient à répéter ces trois étapes.

### Générer la clé et la demande sur chaque nœud

Sur les trois nœuds, en `root`. La clé privée ne quitte pas la machine :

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

!!! warning "Le SAN n'est pas `hostname -f`"
    Le certificat doit lister le nom que **renvoie le résolveur** pour l'IP du
    nœud, obtenu avec `getent hosts <IP>`, et non celui que renvoie
    `hostname -f`. Dans les tests, `hostname -f` disait `node3` et le résolveur
    renvoyait `node3.incus` ; avec le nom court et l'IP, le cluster ne se formait
    pas et le journal répétait
    `No subject alternative DNS name matching <nom> found`. Si le cluster ne
    démarre pas et que le certificat semble correct, regardez ici en premier.

Envoyez chaque demande au nœud 1 :

```bash
scp /root/$H.csr root@<IP_NODE1>:/root/
```

### Signer sur le nœud 1 et distribuer

Le nœud 1 est le seul à conserver l'AC. Signez les trois demandes, y compris la
sienne :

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

Chaque nœud reçoit son certificat signé et la partie publique de l'AC. Rien de
plus :

```bash
scp /root/node2.pem root@<IP_NODE2>:/etc/opensearch/node.pem
scp /etc/opensearch/root-ca.pem root@<IP_NODE2>:/etc/opensearch/
scp /root/node3.pem root@<IP_NODE3>:/etc/opensearch/node.pem
scp /etc/opensearch/root-ca.pem root@<IP_NODE3>:/etc/opensearch/
cp /root/node1.pem /etc/opensearch/node.pem
```

Le `root-ca.pem` copié ici remplace celui que l'installateur a créé sur les nœuds
2 et 3 : désormais la seule AC du cluster est celle du nœud 1, et c'est pourquoi
l'étape suivante supprime les clés des autres.

### Nettoyer ce qui reste

Les nœuds 2 et 3 ne doivent pas garder la clé de l'AC ni le certificat
d'administration. S'ils les gardent, le travail précédent n'a servi à rien :

```bash
chown opensearch:opensearch /etc/opensearch/node.pem /etc/opensearch/root-ca.pem
chmod 644 /etc/opensearch/node.pem /etc/opensearch/root-ca.pem
rm -f /etc/opensearch/node1.pem /etc/opensearch/node1-key.pem /root/*.csr

# node2 et node3 uniquement
rm -f /etc/opensearch/root-ca-key.pem /etc/opensearch/admin.pem \
      /etc/opensearch/admin-key.pem /etc/opensearch/root-ca.srl
```

Sur le nœud 1, `ls /etc/opensearch/*.pem` montre six fichiers. Sur les deux
autres, trois : `node.pem`, `node-key.pem` et `root-ca.pem`.

### Pointer `opensearch.yml` vers les nouveaux fichiers

Sur chaque nœud, remplacez les chemins du certificat de l'installateur et
déclarez un DN par nœud :

```bash
sed -i 's|/etc/opensearch/node1.pem|/etc/opensearch/node.pem|; s|/etc/opensearch/node1-key.pem|/etc/opensearch/node-key.pem|' /etc/opensearch/opensearch.yml
```

```yaml
plugins.security.nodes_dn:
  - 'CN=node1,OU=IT,O=PANDORA,L=MADRID,ST=MADRID,C=ES'
  - 'CN=node2,OU=IT,O=PANDORA,L=MADRID,ST=MADRID,C=ES'
  - 'CN=node3,OU=IT,O=PANDORA,L=MADRID,ST=MADRID,C=ES'
```

Laissez `plugins.security.authcz.admin_dn` tel quel : ce DN est celui du
certificat d'administration, qui vit toujours seulement sur le nœud 1. Et
n'ajoutez pas `enforce_hostname_verification: false` ; avec un certificat par
nœud, la vérification par défaut est exactement ce que vous voulez.

Redémarrez dans l'ordre et vérifiez :

```bash
systemctl restart opensearch       # node1, puis node2 et node3
curl -sk -u admin:'<mot_de_passe>' 'https://127.0.0.1:9200/_cat/nodes?v'
curl -sk -u admin:'<mot_de_passe>' 'https://127.0.0.1:9200/_cluster/health?pretty'
```

### Migrer un cluster qui utilise déjà le certificat partagé

Si le cluster a été monté en copiant les PEM du nœud 1, on peut passer à la
méthode par nœud sans perdre de données, avec un arrêt. Avant tout, sauvegardez
la configuration de chaque nœud : `cp -a /etc/opensearch /root/opensearch-etc.bak`.

1. Arrêtez OpenSearch sur les trois nœuds.
2. Générez les clés et les demandes, signez, distribuez et nettoyez, exactement
   comme ci-dessus. Ici le nettoyage compte double : il faut supprimer
   `node1.pem` et `node1-key.pem` partout, et l'AC ainsi que le certificat de
   `admin` sur les nœuds 2 et 3.
3. Modifiez `opensearch.yml` comme ci-dessus et, en plus, supprimez la ligne qui
   n'existait que pour le certificat partagé :

   ```bash
   sed -i '/^plugins.security.ssl.transport.enforce_hostname_verification: false/d' /etc/opensearch/opensearch.yml
   ```

4. Démarrez le nœud 1 puis les deux autres. N'effacez pas les données : l'index
   de sécurité et le mot de passe de `admin` restent en place.
5. Vérifiez comme à l'étape précédente.

S'il faut supposer que le nœud compromis a pu utiliser l'ancienne AC, ce n'est
pas le bon chemin : il faut émettre une nouvelle AC sur le nœud 1, signer les
certificats de nœud avec elle et refaire le certificat de `admin` avec
`securityadmin.sh`. Cette variante n'a pas été testée.

## Durcir l'accès

Ce qui précède protège l'identité des nœuds. Reste à protéger l'entrée : mots de
passe, protocoles et surface exposée. Rien de tout cela n'est nécessaire pour que
le cluster démarre, et c'est précisément pour cela qu'on l'oublie.

### Le mot de passe de `admin`

Le mot de passe par défaut de l'installateur est publié dans cette même annexe,
il ne protège donc rien. On le change depuis le nœud 1, le seul à disposer du
certificat d'administration :

```bash
export OPENSEARCH_JAVA_HOME=/usr/share/opensearch/jdk
/usr/share/opensearch/plugins/opensearch-security/tools/hash.sh -p '<nouveau_mot_de_passe>'
```

Le hachage s'applique avec `securityadmin.sh` sur `internal_users.yml`, puis le
mot de passe est mis à jour dans les écrans de la console Pandora FMS. Ne
réutilisez pas le mot de passe de la base de données Pandora : si l'un fuit,
vous ne voulez pas que l'autre fuie avec lui.

!!! note "Le mot de passe vit dans l'index de sécurité"
    Si vous effacez le répertoire de données de **tous** les nœuds, l'index de
    sécurité disparaît et le mot de passe avec lui. Relancez l'étape de
    configuration du mot de passe de l'installateur depuis le nœud 1.

### TLS : quoi négocier et quoi refuser

OpenSearch accepte TLS 1.2 et 1.3 par défaut avec un ensemble large de suites.
Le restreindre ne coûte rien et retire de la table les chiffrements que plus
personne ne devrait accepter. Sur une installation fraîche, sans ce bloc, le
`9200` négocie des suites CBC comme `ECDHE-ECDSA-AES128-SHA`.

!!! warning "Appliquez-le après les certificats, pas avant"
    Les suites de la liste sont `ECDHE_ECDSA` et ne se négocient qu'avec des
    certificats ECDSA. Appliquées à une installation ancienne qui utilise encore
    les certificats RSA de l'installateur, le `9200` cesse d'accepter des
    connexions au redémarrage ; dans ce cas, utilisez les équivalentes
    `ECDHE_RSA`.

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

Le bloc se répète pour `http` et pour `transport` parce que ce sont deux
connexions distinctes, configurées séparément. Les suites de la liste sont AEAD :
aucune n'utilise CBC. Et ce sont des `ECDHE_ECDSA` parce que les certificats sont
ECDSA ; avec un certificat RSA, il faudrait les équivalentes `ECDHE_RSA`.

Cet ensemble correspond à celui qu'exige la certification de Pandora FMS, et la
ressemblance s'arrête là : ici il est proposé pour des raisons techniques, pas
parce qu'un mode spécial de l'installateur serait nécessaire. Qui doit certifier
trouvera l'ensemble complet, avec sa justification, dans la documentation de la
certification.

### Surface exposée

- Le `9300` uniquement entre nœuds, jamais depuis l'extérieur du cluster.
- Le `9200` uniquement depuis le serveur et la console Pandora FMS, et depuis le
  répartiteur s'il y en a un.
- La page de statistiques de HAProxy (plus bas) a ses propres identifiants, sur
  un port différent du `9200`, et se coupe si personne ne va la consulter.

!!! warning "Rien de tout cela ne remplace la sauvegarde"
    Un cluster bien sécurisé perd quand même des données si quelqu'un supprime un
    index. La sauvegarde des journaux se trouve dans la
    [migration de données](#migration-de-donnees-entre-serveurs), et celle du
    reste du système, dans
    [Sauvegarde et restauration](../parte-6/6.8-backup-y-restore.md).

## Vérifier le cluster et tester la haute disponibilité

Une fois le cluster formé et la sécurité active, voici la batterie minimale :

```bash
systemctl is-active opensearch
curl -sk -u admin:'<mot_de_passe>' https://127.0.0.1:9200
curl -sk -u admin:'<mot_de_passe>' 'https://127.0.0.1:9200/_cat/nodes?v'
curl -sk -o /dev/null -w '%{http_code}\n' -u admin:faux https://127.0.0.1:9200   # 401

echo | openssl s_client -connect 127.0.0.1:9200 2>/dev/null \
  | openssl x509 -noout -text | grep 'NIST CURVE'
echo | openssl s_client -connect 127.0.0.1:9200 -tls1_2 -brief 2>&1 \
  | grep -iE 'protocol version|ciphersuite'
echo | openssl s_client -connect 127.0.0.1:9200 -tls1_3 -brief 2>&1 \
  | grep -iE 'protocol version|ciphersuite'
```

Attendez-vous à un `401` avec un mot de passe incorrect, à `TLSv1.2` avec une
suite `-GCM-` et à `TLSv1.3`, et à rien en TLS 1.0 ou 1.1 : ces deux-là ne
négocient même pas. Répétez la vérification du certificat et des suites contre le
`9300`, celui qui parle entre les nœuds.

!!! note "Ne lisez pas la version avec `grep '^New,'`"
    Avec OpenSSL 3.5, cette ligne affiche `TLSv1.0` pour une session qui est en
    réalité TLS 1.2, parce qu'elle montre le champ de version hérité de
    l'enregistrement. La ligne qui compte est `Protocol version:`, affichée par
    `-brief`. Se fier à `New,` mène à la conclusion inverse de ce qui se passe.

Un cluster en `green` ne prouve pas qu'il résiste à une panne. Ceci, oui :

```bash
# Un index de test avec une copie sur chaque nœud
curl -sk -u admin:'<mot_de_passe>' -XPUT https://127.0.0.1:9200/clustertest \
  -H 'Content-Type: application/json' \
  -d '{"settings":{"number_of_shards":1,"number_of_replicas":2}}'
curl -sk -u admin:'<mot_de_passe>' -XPOST 'https://127.0.0.1:9200/clustertest/_doc?refresh=true' \
  -H 'Content-Type: application/json' -d '{"msg":"ha-test"}'
curl -sk -u admin:'<mot_de_passe>' 'https://127.0.0.1:9200/_cat/shards/clustertest?v'
```

Arrêtez le nœud qui est *cluster manager*. Depuis un autre nœud : un nouveau
manager est élu, l'état passe à `yellow` avec deux nœuds, et la lecture et
l'écriture continuent. Si le shard primaire se trouvait sur ce même nœud, une
réplique devient en plus primaire ; s'il était sur un autre, répétez l'arrêt avec
ce nœud pour vérifier la répartition des shards, car les deux rôles ne coïncident
pas forcément. Au redémarrage du nœud arrêté, on revient à `green` avec les
documents sur les trois. Supprimez l'index de test à la fin :
`curl -sk -u admin:'<mot_de_passe>' -XDELETE https://127.0.0.1:9200/clustertest`.

## Répartition avec HAProxy

Un cluster de trois nœuds est déjà redondant, mais la console ne sait pointer que
vers une adresse. HAProxy place cette adresse devant les trois nœuds, répartit
les requêtes, retire un nœud s'il cesse de répondre et sert de point unique pour
le chiffrement. Il tourne sur sa propre machine : si le répartiteur tombe, la
console se retrouve sans moteur de journaux alors que le cluster est parfait.

```bash
dnf install -y haproxy
cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.default
```

Configuration minimale, dans `/etc/haproxy/haproxy.cfg` :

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
    stats auth admin:<mot_de_passe>
```

`ssl verify none` signifie que HAProxy chiffre vers les nœuds mais ne vérifie pas
leur certificat. Avec des certificats par nœud, on peut activer la vérification
en pointant vers l'AC ; dans un laboratoire, cela ne vaut pas la peine, et
l'exemple le laisse donc tel quel. `check` est ce qui rend la répartition utile :
sans lui, HAProxy continue d'envoyer des requêtes à un nœud arrêté.

Le certificat de HAProxy tient dans un seul fichier PEM, avec la clé et le
certificat ensemble :

```bash
mkdir -p /etc/haproxy/certs && cd /etc/haproxy/certs
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout haproxy.key -out haproxy.crt -subj "/CN=haproxy.local"
cat haproxy.key haproxy.crt > haproxy.pem
systemctl restart haproxy
```

En production, ce certificat est émis par une AC de confiance : c'est celui que
voit la console Pandora FMS. Vérifiez la répartition depuis la machine HAProxy :
deux appels consécutifs à `https://127.0.0.1:9200/` n'ont pas forcément à
renvoyer le même nœud. La page de statistiques se trouve à
`http://<IP_HAPROXY>:8404/haproxy?stats` et montre l'état de chaque nœud ; si
personne ne va la consulter, commentez le bloc `listen stats` et fermez le port.

!!! note "HAProxy et Keepalived ne sont pas la même chose"
    HAProxy répartit la charge. Keepalived donne la haute disponibilité au
    répartiteur lui-même, avec une IP virtuelle qui passe d'une machine à l'autre
    quand la principale tombe. Si le répartiteur est un point unique, il faut les
    deux.

## Connexion avec Pandora FMS

La connexion se fait depuis la console, et l'ordre compte :

1. Installez la licence SIEM dans **Management → Settings → License**.
2. **Setup → Log Collector** : activez-le, indiquez l'IP d'un nœud ou celle du
   répartiteur, le port `9200`, *Use https*, l'utilisateur `admin` et son mot de
   passe, puis cliquez sur **Update**.
3. **Setup → SIEM** : activez-le avec les mêmes données et cliquez sur
   **Update**.

Ces deux **Update** ne sont pas un formulaire qui enregistre des réglages. Ils
créent dans OpenSearch le pipeline `add_queue_timestamp` et le modèle d'index
`pandorafms`. Le serveur SIEM localise les journaux par le champ
`queue_timestamp` qu'ajoute ce pipeline, et il ne traite rien si le modèle
n'existe pas.

!!! danger "N'activez pas le collecteur en écrivant les jetons à la main"
    Si l'on saute les écrans et que l'on remplit les jetons dans la base de
    données, les journaux sont indexés sans `queue_timestamp` et le SIEM ne les
    traite jamais. OpenSearch crée un index par jour et le modèle ne s'applique
    qu'aux index nouveaux ; en production, ces journaux ne sont donc récupérés
    que le lendemain. Faites les deux **Update** avant d'envoyer le premier
    journal.

Les index que vous verrez s'appellent `pandorafms-<identifiant>-<date>` pour les
journaux, et `siem-pandorafms-decoded-*` et `siem-pandorafms-events-*` pour ce que
traite le SIEM. Dans un cluster, pointez vers n'importe quel nœud : tous
répondent sur le `9200`.

La répartition des shards et des répliques se règle dans la console, et non en
créant le modèle à la main. Avec trois nœuds, le bon choix est trois shards et
deux répliques : une copie de chaque shard sur chaque nœud.

## Migration de données entre serveurs

Déplacer l'historique d'un OpenSearch vers un autre se fait avec un instantané
du système de fichiers. Cela sert à changer de serveur, à refaire le cluster ou à
emporter les journaux dans un nouvel environnement.

### Préparer la source et la destination

Sur les deux serveurs, déclarez le dossier de sauvegarde dans
`/etc/opensearch/opensearch.yml` et redémarrez :

```yaml
path.repo: ["/var/backups/opensearch"]
```

```bash
systemctl restart opensearch
```

### Phase 1 : prendre la copie sur la source

```bash
mkdir -p /var/backups/opensearch
rm -rf /var/backups/opensearch/*
chown -R opensearch:opensearch /var/backups/opensearch/
chmod -R 775 /var/backups/opensearch/
```

Enregistrez le dépôt et lancez l'instantané de tout :

```bash
curl -X DELETE "https://localhost:9200/_snapshot/migration" -u 'admin:<mot_de_passe>' -k
curl -X PUT "https://localhost:9200/_snapshot/migration" \
  -u 'admin:<mot_de_passe>' -k -H "Content-Type: application/json" \
  -d '{"type":"fs","settings":{"location":"/var/backups/opensearch","compress":true}}'

curl -X PUT "https://localhost:9200/_snapshot/migration/migration?wait_for_completion=true" \
  -u 'admin:<mot_de_passe>' -k -H "Content-Type: application/json" \
  -d '{"indices":"*","include_global_state":true}'
```

Avec `wait_for_completion=true`, le terminal attend la fin. Ensuite, emballez et
envoyez :

```bash
du -sh /var/backups/opensearch/
tar -czvf /tmp/opensearch_migration.tar.gz -C /var/backups/opensearch .
scp /tmp/opensearch_migration.tar.gz root@<IP_DESTINATION>:/tmp/
```

### Phase 2 : restaurer sur la destination

Arrêtez le serveur Pandora FMS avant de toucher au moteur de journaux, sinon la
console continue d'interroger un OpenSearch qui perd ses index :

```bash
systemctl stop pandora_server

mkdir -p /var/backups/opensearch
rm -rf /var/backups/opensearch/*
tar -xzvf /tmp/opensearch_migration.tar.gz -C /var/backups/opensearch/
chown -R opensearch:opensearch /var/backups/opensearch/
chmod -R 755 /var/backups/opensearch/
```

Enregistrez le même dépôt, supprimez les index par défaut et restaurez :

```bash
curl -X PUT "https://localhost:9200/_snapshot/migration" \
  -u 'admin:<mot_de_passe>' -k -H "Content-Type: application/json" \
  -d '{"type":"fs","settings":{"location":"/var/backups/opensearch","compress":true}}'

curl -X DELETE \
  "https://localhost:9200/pandorafms-*,.opensearch-observability,.plugins-ml-config,security-auditlog-*,top_queries-*,.opensearch-sap-*" \
  --cert /etc/opensearch/admin.pem --key /etc/opensearch/admin-key.pem -k

curl -X POST "https://localhost:9200/_snapshot/migration/migration/_restore" \
  --cert /etc/opensearch/admin.pem --key /etc/opensearch/admin-key.pem -k \
  -H "Content-Type: application/json" \
  -d '{"indices":"*,-.opendistro_security","include_global_state":true,"partial":false}'
```

La restauration doit répondre `{"accepted":true}`. Le `-` de
`-.opendistro_security` n'est pas un détail : si cet index est restauré, le
plugin de sécurité se bloque lui-même et le nœud cesse de répondre à
`securityadmin.sh`. Les commandes utilisent le certificat d'administration parce
que, dans cette annexe, le cluster fonctionne avec des certificats par nœud, et ce
certificat n'existe que sur le nœud 1.

### Phase 3 : vérifier

```bash
curl -X GET "https://localhost:9200/_cat/indices?v" \
  --cert /etc/opensearch/admin.pem --key /etc/opensearch/admin-key.pem -k
systemctl start pandora_server
```

Les index doivent apparaître avec leurs documents et la console doit de nouveau
afficher les journaux.

## Problèmes courants

<div class="table-fit" markdown>

| Symptôme | Cause habituelle | Que regarder |
|---|---|---|
| Le cluster ne se forme pas | Le `9300` ne passe pas, `cluster.name` différent, nom de nœud répété ou `initial_cluster_manager_nodes` mal écrit | La connectivité entre nœuds, les trois valeurs dans chaque `opensearch.yml` et `/var/log/opensearch/<CLUSTER_NAME>.log` |
| Le cluster reste `yellow` et ne passe jamais à `green` | Disque au-dessus de 85 % : OpenSearch n'assigne pas les répliques. Dans un conteneur, il peut lire le disque de l'hôte | `_cluster/allocation/explain` indique `disk_threshold` ; regardez `df -h` et le watermark d'allocation |
| `No subject alternative DNS name matching` | Le SAN ne porte pas le nom que renvoie `getent hosts <IP>` | Régénérez le certificat avec `DNS:$H,DNS:$FQDN,IP:$IP` |
| Un nœud ne rejoint pas et détient les données d'un ancien cluster | Son répertoire de données appartient à un autre cluster | Arrêtez-le et videz `/var/lib/opensearch/*` |
| Le mot de passe de `admin` est perdu | Le répertoire de données de tous les nœuds a été effacé | Relancez l'étape du mot de passe avec `securityadmin.sh` depuis le nœud 1 |
| OpenSearch meurt sans rien dire | Heap non fixé dans un conteneur, ou au-delà de la moitié de la RAM | `-Xms` et `-Xmx` dans `jvm.options` |
| Le service tourne mais la console n'affiche aucun journal | Un des deux **Update** a été manqué, ou le collecteur a été activé par jetons | Refaites **Log Collector** et **SIEM**, et vérifiez le modèle `pandorafms` |
| HAProxy continue d'envoyer vers un nœud arrêté | Il manque `check` sur la ligne du `server` | Le bloc `backend` et la page de statistiques |

</div>
