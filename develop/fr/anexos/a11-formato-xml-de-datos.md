# Format XML des fichiers de données

Un agent Pandora FMS n'envoie pas « des données » : il envoie un fichier XML
par cycle et par agent. Ce fichier est le contrat entre l'agent et le serveur de
données, et tout ce qui arrive dans la base de données passe par lui. Le
connaître sert à écrire un plugin d'agent, à monter son propre agent dans
n'importe quel langage ou à injecter des données à la main quand il n'y a pas
d'agent.

Cet annexe décrit le format tel que le serveur le traite aujourd'hui. Chaque
attribut, chaque élément et chaque valeur par défaut a été vérifié dans le
serveur de données et dans le reste du code.

Si vous voulez pousser des données sans écrire de XML, l'API v2 dispose d'un
point de terminaison équivalent qui accepte le même contenu en JSON. Il se
trouve dans [la section de l'API v2 équivalente](#lapi-v2-equivalente), avec son
tableau d'équivalence et son exemple.

## Qu'est-ce qu'un fichier de données

Le fichier s'appelle « XML de données » et possède une racine `agent_data`. À
l'intérieur se trouvent un ou plusieurs `module` et, éventuellement, des blocs
supplémentaires : inventaire, événements, logs, traps SNMP, découverte, données
étendues et réponses de commande.

L'agent l'écrit dans le répertoire d'entrée du serveur
(`/var/spool/pandora/data_in` par défaut) ou l'envoie via Tentacle, SSH, FTP ou
un répertoire local. Le serveur de données le met en file d'attente, le traite
et le supprime. Tout ce qu'il faut savoir sur la file, le tampon et l'ordre de
traitement se trouve dans
[9.3](../parte-9/9.3-referencia-completa-de-configuracion-del-servidor.md) ; ce
que fait l'agent et comment il le livre, dans
[9.1](../parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md).

Un fichier peut contenir plusieurs modules et un module peut contenir plusieurs
valeurs, mais il appartient toujours à un seul agent. Si vous avez des données
de deux agents, vous avez deux fichiers.

Dans le même répertoire d'entrée, le serveur reçoit d'autres XML du produit
—serveurs, IPAM, cartes réseau— avec des racines différentes. Cet annexe ne
couvre que celui des agents, celui qui commence par `agent_data`.

## En-tête et structure minimale

Tout XML de données commence par la déclaration de document et se termine par la
fermeture de `agent_data`. Entre les deux, les modules.

```xml
<?xml version='1.0' encoding='UTF-8'?>
<agent_data agent_name="srv-db-01" interval="300">
  <module>
    <name>CPU</name>
    <type>generic_data</type>
    <data>21</data>
  </module>
</agent_data>
```

Le parseur est `XML::Simple` avec `forcearray` pour `module`. Cela signifie que
les attributs et les éléments enfants aboutissent dans la même structure :
`agent_name` est identique qu'il soit écrit comme attribut de `agent_data` ou
comme `<agent_name>srv-db-01</agent_name>`. La forme canonique, celle
qu'utilisent `PluginTools` et les agents, est celle de l'exemple : attributs
dans l'en-tête, éléments dans le module.

Deux détails qui évitent des ennuis :

- Fermez `agent_data`. Sans la fermeture, le fichier n'est pas un XML valide et
  le serveur le met de côté avec le suffixe `_BADXML`.
- Utilisez `CDATA` pour toute valeur susceptible de contenir `&`, `<` ou des
  sauts de ligne. Les noms de module avec un `&` non protégé sont la cause la
  plus fréquente d'un fichier rejeté.

L'ordre des modules n'a pas d'importance. Celui des attributs non plus, même
s'il est pratique de garder un ordre fixe pour pouvoir comparer les fichiers.

## Attributs de `agent_data`

L'en-tête porte l'identité de l'agent. La plupart de ces attributs ne sont lus
que lorsque l'agent n'existe pas encore ; s'il existe et qu'il est en mode
normal, le serveur ne les écrase pas.

<div class="table-attributes" markdown>

| Attribut | Rôle | Valeur | Remarques |
|---|---|---|---|
| `agent_name` | Nom de l'agent | Texte | Obligatoire. Sans nom, le fichier est rejeté et l'événement est journalisé |
| `description` | Description de l'agent | Texte | Utilisée uniquement à la création de l'agent |
| `group` | Groupe de l'agent, par nom | Texte | Doit exister. S'il manque, le groupe par défaut du serveur est utilisé ; sans groupe valide, l'agent n'est pas créé |
| `group_password` | Mot de passe du groupe | Texte | Nécessaire si le groupe l'exige |
| `os_name` | Système d'exploitation, par nom | Texte | Doit exister dans la base de données |
| `os_version` | Version du système | Texte libre | |
| `interval` | Intervalle de l'agent | Secondes | Par défaut `300` |
| `version` | Version de l'agent | Texte | |
| `timestamp` | Horodatage du fichier | `YYYY/MM/DD HH:MM:SS` ou `AUTO` | `AUTO` utilise l'heure du serveur |
| `timezone_offset` | Décalage horaire | Entier entre `-12` et `+12` | Une valeur non numérique vaut `0`. Il est ignoré quand `use_xml_timestamp` vaut `0` |
| `address` | Adresse de l'agent | Liste séparée par des virgules | La première est l'adresse principale ; les autres sont ajoutées comme adresses alternatives |
| `parent_agent_name` | Agent parent | Texte | Appliqué uniquement en mode apprentissage et avec `update_parent` actif |
| `agent_alias` | Alias de l'agent | Texte | Par défaut, le nom |
| `agent_mode` | Mode de travail | `0` normal, `1` apprentissage, `2` autodésactivé | Par défaut `1`. En `0`, le serveur ignore les changements de configuration apportés par le XML |
| `secondary_groups` | Groupes secondaires | Liste par nom | Nécessite Enterprise |
| `custom_id` | Identifiant propre | Texte | |
| `url_address` | URL de l'agent | Texte | |
| `satellite_server` | Serveur satellite | Nom | Doit exister |
| `extra_data` | Donnée supplémentaire de l'agent | Texte | Remplace la valeur enregistrée |
| `custom_fields` | Champs personnalisés | Bloc `<custom_fields>` | Les champs doivent exister au préalable |
| `longitude`, `latitude`, `altitude`, `position_description` | Position GIS | Nombre ou texte | Uniquement avec GIS actif et `update_gis_data` sur l'agent |

</div>

Les champs personnalisés vont dans leur propre bloc, `<custom_fields>`, avec un
`<field>` par champ et deux éléments à l'intérieur : `<name>` et `<value>`. Le
serveur de données ne crée pas de champs : si le nom n'existe pas dans
`tagent_custom_fields`, il est rejeté et consigné dans le log à verbosité
élevée. Définissez d'abord le champ dans la console ; ensuite envoyez sa valeur.
Un exemple complet se trouve dans
[Événements et champs personnalisés](#evenements-et-champs-personnalises).

## Éléments d'un module

Chaque `module` décrit un module et porte sa donnée. `name`, `type` et `data`
sont le minimum ; `type` a une valeur par défaut, donc en pratique le nom et la
valeur suffisent. Le type doit exister dans la base de données : un
`generic_data_qui_n_existe_pas` ne crée rien et laisse une erreur dans le log.

<div class="table-attributes" markdown>

| Élément | Rôle | Valeur | Remarques |
|---|---|---|---|
| `name` | Nom du module | Texte | Obligatoire. Sans nom, le module est ignoré |
| `type` | Type de module | Identifiant de type | Par défaut `generic_data` |
| `data` | Valeur du module | Texte ou nombre | Pour une seule valeur |
| `description` | Description | Texte | |
| `tags` | Étiquettes | Noms séparés par des virgules | Seules les étiquettes existantes sont affectées |
| `unit` | Unité | Texte libre | Enregistrée telle quelle. `_timeticks_` est une valeur de la console, pas une transformation du serveur |
| `post_process` | Post-traitement | Expression | Accepte la virgule comme séparateur décimal |
| `timestamp` | Horodatage de la valeur | `YYYY-MM-DD HH:MM:SS` | Dans un module avec `datalist`, chaque `<data>` peut porter le sien. Dans un module simple, l'horodatage du fichier est utilisé |
| `datalist` | Liste de valeurs | Bloc `<data><value>…</value><timestamp>…</timestamp></data>` | Une entrée par valeur. C'est la façon d'envoyer plusieurs échantillons dans un cycle |
| `module_interval` | Intervalle du module | Multiplicateur | Multiplié par l'intervalle de l'agent. `2` sur un agent de 300 s donne 600 s |
| `cron_interval` | Intervalle au format cron | Expression | Remplace `module_interval` sans multiplication |
| `crontab` | Expression cron | Expression | Si elle est valide, elle devient `cron_interval` |
| `min_warning`, `max_warning` | Seuil d'avertissement | Nombre | |
| `min_critical`, `max_critical` | Seuil critique | Nombre | |
| `str_warning`, `str_critical` | Seuils pour chaînes | Texte | |
| `min_warning_forced`, `max_warning_forced`, `min_critical_forced`, `max_critical_forced`, `str_warning_forced`, `str_critical_forced` | Forcent le seuil même si le module existe | Nombre ou texte | Ils sont prioritaires sur leur équivalent sans `_forced` |
| `status` | État imposé | `NORMAL`, `WARNING` ou `CRITICAL` | Insensible à la casse. Quand une valeur reconnue est fournie, les seuils ne sont pas évalués |
| `disabled` | Désactive le module | `0` ou `1` | Un module désactivé ne traite pas l'échantillon |
| `min_ff_event` | Seuil FLIP-FLOP | Nombre | |
| `min_ff_event_normal`, `min_ff_event_warning`, `min_ff_event_critical` | Seuil FLIP-FLOP par état | Nombre | |
| `module_ff_interval` | Intervalle FLIP-FLOP | Secondes | |
| `ff_timeout` | Délai FLIP-FLOP | Secondes | |
| `each_ff` | Change le compteur à chaque état | `0` ou `1` | |
| `ff_type` | Conserve les compteurs | `0` ou `1` | |
| `critical_inverse`, `warning_inverse` | Inverse l'intervalle du seuil | `0` ou `1` | |
| `quiet` | Mode silencieux | `0` ou `1` | |
| `module_group` | Groupe de modules | Nom | Doit exister ; sinon il est ignoré |
| `custom_id` | Identifiant propre | Texte | |
| `critical_instructions`, `warning_instructions`, `unknown_instructions` | Instructions par état | Texte | |
| `alert_template` | Modèle d'alerte | Nom | Peut être répété. Le modèle doit exister |
| `module_parent` | Module parent | Nom d'un autre module du même agent | Le lien est appliqué après le traitement de tous les modules |
| `module_parent_unlink` | Annule le lien | `1` | |
| `extra_data` | Donnée supplémentaire du module | Texte | |
| `dynamic_interval`, `dynamic_min`, `dynamic_max`, `dynamic_two_tailed` | Ajustement dynamique | Nombre ou `0`/`1` | |

</div>

Tout élément absent du tableau n'est pas rejeté : il est enregistré dans les
informations étendues du module (`extended_info`) sous la forme
`élément: valeur`. Cela permet de transporter ses propres métadonnées sans
casser le parseur, mais cela ne les transforme pas en colonnes.

Le type `log4x` est hérité : il n'est plus proposé comme type de module et n'est
conservé que pour interpréter d'anciennes données. Les logs s'envoient avec le
bloc [`log_module`](#logs-avec-log_module).

Deux règles de création à garder en tête :

- Un nouveau module n'est créé que si l'agent est en mode apprentissage (`1`) ou
  autodésactivé (`2`), ou si le traitement est forcé. Un agent en mode normal
  (`0`) avec un module inexistant ne le crée pas.
- Un module existant ne met à jour sa configuration que lorsque l'agent est en
  apprentissage ou autodésactivé. En mode normal, l'échantillon est traité mais
  la description, l'intervalle et le `extra_data` apportés par le XML sont
  ignorés.

## Exemples de XML de données

Les exemples vont du plus simple au plus complet. Tous peuvent être copiés dans
un fichier et déposés dans `data_in`.

### Agent et un module

```xml
<?xml version='1.0' encoding='UTF-8'?>
<agent_data agent_name="srv-db-01" description="Base de données de facturation"
            group="Databases" os_name="Linux" os_version="Rocky Linux 9.4"
            interval="300" version="800" timestamp="2026-12-02 09:15:00"
            address="10.10.4.21">
  <module>
    <name>CPU usage</name>
    <description>Pourcentage de CPU utilisé</description>
    <type>generic_data</type>
    <data>21</data>
  </module>
</agent_data>
```

### Seuils, unité et étiquettes

```xml
<module>
  <name><![CDATA[Cache memory free]]></name>
  <description><![CDATA[Mémoire cache libre]]></description>
  <tags>linux,memory</tags>
  <type>generic_data</type>
  <module_interval>2</module_interval>
  <min_critical>100</min_critical>
  <max_critical>499</max_critical>
  <min_warning>500</min_warning>
  <max_warning>600</max_warning>
  <unit><![CDATA[MB]]></unit>
  <data><![CDATA[3866]]></data>
</module>
```

`module_interval` à `2` sur un agent de 300 secondes signifie que le module est
évalué toutes les 600 secondes. Ce ne sont pas deux secondes.

### Plusieurs valeurs avec leur propre horodatage

`datalist` envoie une liste de valeurs dans un seul module. Chaque `data` peut
porter son propre horodatage ; s'il n'en a pas, celui du fichier est utilisé.

```xml
<module>
  <name>Login attempts</name>
  <type>async_string</type>
  <datalist>
    <data>
      <value><![CDATA[user=ana result=ok]]></value>
      <timestamp>2026-12-02 09:10:00</timestamp>
    </data>
    <data>
      <value><![CDATA[user=luis result=fail]]></value>
      <timestamp>2026-12-02 09:11:00</timestamp>
    </data>
    <data>
      <value><![CDATA[user=ana result=ok]]></value>
      <timestamp>2026-12-02 09:12:00</timestamp>
    </data>
  </datalist>
</module>
```

### Événements et champs personnalisés

Le bloc `events` se place au même niveau que les modules. Chaque événement est
un JSON encodé en base64 avec `data`, `severity` et, éventuellement,
`custom_data`.

```xml
<agent_data agent_name="srv-web-02" interval="300" agent_mode="1">
  <custom_fields>
    <field>
      <name>rack</name>
      <value>B-12</value>
    </field>
  </custom_fields>
  <module>
    <name>Disk /var</name>
    <type>generic_data</type>
    <data>91</data>
  </module>
  <events>
    <event><![CDATA[eyJkYXRhIjoiRGlzY28gL3ZhciBhbCA5MSUiLCJzZXZlcml0eSI6NCwiY3VzdG9tX2RhdGEiOnsicGFydGljaW9uIjoiL3ZhciJ9fQ==]]></event>
  </events>
</agent_data>
```

Ce base64, décodé, donne :

```json
{"data":"Disco /var al 91%","severity":4,"custom_data":{"particion":"/var"}}
```

`severity` suit l'échelle des événements : `0` maintenance, `1` informatif, `2`
normal, `3` avertissement, `4` critique, `5` mineur et `6` majeur. Dans
l'exemple, `4` marque l'événement comme critique. `custom_data` est enregistré
au format JSON dans l'événement.

## Autres blocs du fichier

Le serveur de données traite d'autres blocs dans le même `agent_data`. Tous ne
sont pas disponibles dans toutes les éditions : l'inventaire et les modules
ordinaires relèvent de la partie communautaire ; les logs, les traps, la
découverte et les commandes distantes passent par des hooks Enterprise.

<div class="table-reference" markdown>

| Bloc | Rôle | Forme |
|---|---|---|
| `inventory` | Inventaire de l'agent | `<inventory><inventory_module><name>…</name><datalist><data>…</data></datalist></inventory_module></inventory>` |
| `events` | Événements de l'agent | `<events><event>base64(JSON)</event></events>` |
| `extended_data` | Données étendues par catégorie | `<extended_data><extended_data_module><name>…</name><category>…</category><datalist><data><field name="…">…</field></data></datalist></extended_data_module></extended_data>` |
| `log_module` | Entrées de log | `<log_module><source>…</source><source_type>…</source_type><encoding>base64</encoding><data>base64(…)</data></log_module>`. `source_type`, `encoding` et `metadata` sont facultatifs |
| `trap_data` | Trap SNMP compressé | `<trap_data>base64(zip)</trap_data>` |
| `discovery` | Résultat de découverte | `<discovery>base64(JSON)</discovery>` |
| `cmd_report` | Réponse de commande distante | `<cmd_report><cmd_response><cmd_name>…</cmd_name><cmd_key>…</cmd_key><cmd_errorlevel>…</cmd_errorlevel><cmd_stdout>…</cmd_stdout><cmd_stderr>…</cmd_stderr></cmd_response></cmd_report>` |

</div>

Les exemples suivants montrent la forme minimale acceptée par le serveur pour
chaque bloc. Tous se placent dans `<agent_data>`, au même niveau que les
`<module>`.

### Inventaire avec `inventory`

Chaque `inventory_module` porte un nom et une liste d'entrées. Le contenu de
chaque `<data>` est défini par le module d'inventaire ; le serveur l'enregistre
comme une ligne de texte.

```xml
<inventory>
  <inventory_module>
    <name><![CDATA[CPU]]></name>
    <datalist>
      <data><![CDATA[modèle=Intel Xeon; cœurs=8]]></data>
      <data><![CDATA[modèle=Intel Xeon; cœurs=16]]></data>
    </datalist>
  </inventory_module>
</inventory>
```

### Événements avec `events`

Chaque événement est un JSON encodé en base64 avec `data` (le message),
`severity` et, éventuellement, `custom_data`. L'exemple complet, avec champs
personnalisés, se trouve dans
[Événements et champs personnalisés](#evenements-et-champs-personnalises).

```xml
<events>
  <event><![CDATA[eyJkYXRhIjoiRGlzY28gL3ZhciBhbCA5MSUiLCJzZXZlcml0eSI6NCwiY3VzdG9tX2RhdGEiOnsicGFydGljaW9uIjoiL3ZhciJ9fQ==]]></event>
</events>
```

### Données étendues avec `extended_data`

Elles sont regroupées par catégorie et remplacent l'état précédent de cette
catégorie pour l'agent : si vous envoyez deux enregistrements, les deux
précédents disparaissent. Ce n'est pas un historique, c'est une photo de l'état
courant.

```xml
<extended_data>
  <extended_data_module>
    <name><![CDATA[Software]]></name>
    <category><![CDATA[software]]></category>
    <datalist>
      <data>
        <field name="name"><![CDATA[openssl]]></field>
        <field name="current_version"><![CDATA[3.0.7-1]]></field>
        <field name="available_version"><![CDATA[3.0.13-1]]></field>
        <field name="manager"><![CDATA[apt]]></field>
        <field name="fms_object_unique_id"><![CDATA[apt:openssl]]></field>
      </data>
    </datalist>
  </extended_data_module>
</extended_data>
```

### Logs avec `log_module`

Un module de type `log` de l'EndPoint génère ce bloc tout seul ; un plugin peut
l'émettre directement avec la même forme. `source` est le nom de l'origine,
`source_type` le type enregistré avec chaque entrée (par défaut `syslog`) et
`data` l'entrée. Avec `<encoding>base64</encoding>`, le serveur décode le contenu
avant de l'indexer ; sans cet élément, il le prend tel quel. Le base64 évite les
problèmes de sauts de ligne, de guillemets et de caractères non ASCII, et c'est
ce qu'utilisent les EndPoints.

```xml
<log_module>
  <source><![CDATA[Syslog]]></source>
  <type><![CDATA[log]]></type>
  <source_type><![CDATA[syslog]]></source_type>
  <encoding>base64</encoding>
  <data><![CDATA[MjAyNi0xMi0wMiAwOToxNTowMSBFUlJPUiBubyBzZSBwdWRvIGFicmlyIGxhIGNvbmV4aW9uIGNvbiBlbCBFUlA=]]></data>
</log_module>
```

Ce base64, décodé, donne
`2026-12-02 09:15:01 ERROR no se pudo abrir la conexion con el ERP`. La
configuration du module `log` dans l'EndPoint (`module_regexp`,
`module_pattern`, `module_source_type`) se trouve dans
[2.19](../parte-2/2.19-recoleccion-y-monitorizacion-de-logs.md).

### Traps avec `trap_data`

`trap_data` porte, en base64, un ZIP avec le contenu du trap tel que l'écrit
`snmptrapd`. Le serveur le décompresse et l'ajoute au fichier de traps du
système. L'exemple ci-dessous contient une seule ligne.

```xml
<trap_data><![CDATA[UEsDBBQAAAAAAOBJgl2cCGZGOgAAADoAAAAIAAAAdHJhcC5sb2dEZWMgIDIgMDk6MTU6MDEgc3J2LWZ3IHNubXB0cmFwZFsxMjM0XTogTGluayBkb3duIG9uIGV0aDAKUEsBAhQDFAAAAAAA4EmCXZwIZkY6AAAAOgAAAAgAAAAAAAAAAAAAAIABAAAAAHRyYXAubG9nUEsFBgAAAAABAAEANgAAAGAAAAAAAA==]]></trap_data>
```

La réception et le traitement des traps SNMP sont expliqués dans
[2.7](../parte-2/2.7-monitorizacion-de-traps-snmp.md).

### Découverte avec `discovery`

`discovery` porte, en base64, un JSON avec le résultat de la découverte. Le bloc
est traité par Enterprise ; l'exemple est un IPAM avec un réseau DHCP.

```xml
<discovery><![CDATA[eyJpcGFtIjp7ImRoY3AiOnsibmV0d29ya3MiOlt7Im5ldF9hZGRyZXNzIjoiMTkyLjE2OC4xLjAvMjQiLCJmcm9tIjoiMTkyLjE2OC4xLjEwMCIsInRvIjoiMTkyLjE2OC4xLjIwMCIsImxlYXNlcyI6W3siaXAiOiIxOTIuMTY4LjEuMTAxIiwibWFjIjoiNTI6NTQ6MDA6ZGY6Y2U6M2UiLCJob3N0bmFtZSI6InBjLTAxIn1dLCJyZXNlcnZhdGlvbnMiOltdLCJleGNsdXNpb25fcmFuZ2VzIjpbXSwidXNhZ2VfcGVyY2VudCI6IjEwIn1dfX19]]></discovery>
```

Ce base64, décodé, donne :

```json
{"ipam":{"dhcp":{"networks":[{"net_address":"192.168.1.0/24","from":"192.168.1.100","to":"192.168.1.200","leases":[{"ip":"192.168.1.101","mac":"52:54:00:df:ce:3e","hostname":"pc-01"}],"reservations":[],"exclusion_ranges":[],"usage_percent":"10"}]}}}
```

La gestion de l'IPAM se trouve dans
[3.7](../parte-3/3.7-gestion-de-ip-ipam.md).

### Réponses de commande avec `cmd_report`

Chaque `cmd_response` renvoie le résultat d'une commande distante. `cmd_key`
identifie l'exécution et `cmd_errorlevel`, `cmd_stdout` et `cmd_stderr` portent
le résultat.

```xml
<cmd_report>
  <cmd_response>
    <cmd_name><![CDATA[uptime]]></cmd_name>
    <cmd_key><![CDATA[<clé de l'exécution>]]></cmd_key>
    <cmd_errorlevel><![CDATA[0]]></cmd_errorlevel>
    <cmd_stdout><![CDATA[ 09:15:01 up 4 days,  2:13,  1 user,  load average: 0.08, 0.03, 0.01]]></cmd_stdout>
    <cmd_stderr><![CDATA[]]></cmd_stderr>
  </cmd_response>
</cmd_report>
```

L'exécution distante de commandes et de scripts se trouve dans
[3.4](../parte-3/3.4-ejecucion-remota-de-scripts-y-comandos.md).

## Du fichier au serveur de données

Le parcours complet comporte quatre décisions qui changent le résultat.

**La livraison.** L'agent écrit dans `data_in` du serveur ou envoie le fichier
via Tentacle, SSH, FTP ou un répertoire local. Les quatre modes transportent le
même fichier ; ce qui change, c'est l'authentification et le chiffrement. Dans
un EndPoint, le tampon XML conserve les envois échoués et les réessaie. Tout
cela est décrit dans
[9.1](../parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md).

**Le nom du fichier.** Le serveur ne lit pas n'importe quel fichier du
répertoire d'entrée : le nom doit se terminer par `.<chiffres>.data`, avec un
point ou un trait de soulignement avant les chiffres. Les agents utilisent
`<md5 du nom de l'agent>.<epoch>.data` ; par exemple,
`38945154f3fd2aeaaf54a81446a5ffea.1796202900.data` pour l'agent `srv-db-01`.
Les chiffres sont l'horodatage de l'agent et ne changent pas celui de la
donnée : le serveur trie par date de modification. Le préfixe n'a pas besoin de
correspondre au `agent_name` du XML, mais il sert à ne pas traiter deux fichiers
du même agent à la fois et à compter la file ; suivez donc la convention de
l'agent. Un fichier nommé `donnees.xml` ou `test.data` n'est jamais traité.

**L'analyse.** Le serveur tente de lire le fichier deux fois, avec une attente
de deux secondes entre les tentatives. S'il n'y parvient pas, il le renomme avec
le suffixe `_BADXML`, génère un événement d'erreur et passe au suivant. Les
fichiers `_BADXML` s'accumulent dans le répertoire d'entrée et sont comptés
comme tels par la supervision du serveur.

**L'agent.** Si l'agent n'existe pas et que `autocreate` vaut `0`, le fichier
est rejeté avec une erreur dans le log. Si la création automatique est active,
un groupe valide est nécessaire : celui apporté par `group`, ou le groupe par
défaut du serveur. Sans groupe, il n'y a pas d'agent. En mode normal (`0`), le
serveur ne met pas à jour la configuration de l'agent ; en apprentissage (`1`)
et autodésactivé (`2`), oui, et un agent autodésactivé qui renvoie des données
se réactive seul.

**L'horodatage.** Avec `use_xml_timestamp` à `1` (valeur par défaut), c'est
l'horodatage du XML qui fait foi, ajusté par `timezone_offset` ; si le XML n'en
porte pas, la date de modification du fichier est utilisée. Avec `0`,
l'horodatage du XML est ignoré et c'est toujours la date de modification du
fichier qui est utilisée. La valeur `AUTO` remplace l'horodatage du fichier par
l'heure du serveur au moment du traitement. Dans un module avec `datalist`,
chaque valeur peut porter son propre horodatage et celui-ci est respecté.

Ensuite, le serveur applique le cycle de vie normal de la donnée : état, seuils,
FLIP-FLOP, alertes et écriture dans l'historique. La configuration de la file
(`dataserver_threads`, `dataserver_smart_queue`, `dataserver_lifo`,
`too_many_xml`) se trouve dans
[9.3](../parte-9/9.3-referencia-completa-de-configuracion-del-servidor.md), et
les symptômes d'un agent qui ne remonte plus, dans
[12.3](../parte-12/12.3-agentes-y-sistemas.md).

## L'API v2 équivalente

L'API v2 dispose d'un point de terminaison qui fait la même chose que le fichier
XML, avec du JSON au lieu de XML : `POST /api/v2/monitoring`. Il accepte un
tableau de lots, et chaque lot porte `agent_data`, `module_data` et les mêmes
blocs supplémentaires.

| XML | JSON |
|---|---|
| `agent_data` (attributs) | `agent_data` (objet) |
| `module` | `module_data[]` |
| `datalist > data` | `module_data[].datalist[]` avec `value` et `timestamp` |
| `events > event` | `events[]` avec le JSON en base64 |
| `inventory > inventory_module` | `inventory_data[]` |
| `log_module` | `log_data[]` |
| `trap_data` | `trap_data` |
| `discovery` | `discovery_data` |
| `cmd_report` | `cmd_data[]` |

Les données étendues (`extended_data`) n'ont pas d'équivalent dans l'API v2 :
si vous les utilisez, ce bloc passe toujours par XML.

L'authentification est celle de l'API v2 : un en-tête
`Authorization: Bearer <token>`. Si vous n'avez pas de jeton,
[13.1](../parte-13/13.1-primeros-pasos-y-autenticacion.md) explique comment en
obtenir un. Les conventions de pagination, de filtres et d'erreurs sont dans
[13.2](../parte-13/13.2-convenciones-de-la-api.md). La référence complète du
point de terminaison est dans
[13.4](../parte-13/13.4-referencia-de-endpoints/bulk-operations-and-data.md#post-monitoring).

```bash
curl -s -X POST "$PANDORA/monitoring" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "agent_data": {
        "agent_name": "srv-db-01",
        "address": "10.10.4.21",
        "interval": 300,
        "id_group": 2
      },
      "module_data": [
        {
          "name": "CPU usage",
          "type": "generic_data",
          "data": 21
        },
        {
          "name": "Login attempts",
          "type": "async_string",
          "datalist": [
            {"value": "user=ana result=ok", "timestamp": "2026-12-02 09:10:00"},
            {"value": "user=luis result=fail", "timestamp": "2026-12-02 09:11:00"}
          ]
        }
      ]
    }
  ]'
```

Quatre différences méritent d'être gardées en tête avant de remplacer le XML par
l'API :

- Le lot entier est validé et autorisé avant l'écriture. Un module mal formé
  rejette toute la requête, pas seulement ce module.
- `agent_name`, `address` et `interval` sont obligatoires. En XML, `interval` a
  une valeur par défaut ; ici, non.
- Un nouvel agent sans `id_group` exige le droit d'écriture sur *All*. Si
  l'agent existe déjà, ses groupes réels sont utilisés.
- Dans `datalist`, chaque point nécessite `value` et `timestamp`. En XML,
  l'horodatage est facultatif et hérite de celui du fichier.

L'API ne passe pas par le parseur XML : elle écrit dans la file
`tqueue_monitoring_data`, que consomme le serveur de données lourdes.
L'échantillon arrive donc dans les mêmes tables et dans le même format final. Ce
qui change, c'est le chemin : du JSON validé par la console au lieu du XML
analysé par le serveur.

## Vérifier et dépanner

Quand une donnée n'apparaît pas, l'ordre de vérification est toujours le même.

1. Le fichier est-il dans `data_in` ? S'il n'y est pas, le problème vient de la
   livraison, pas du format. Vérifiez la configuration de transfert de l'agent.
2. Y a-t-il un `_BADXML` du même nom ? Ce fichier n'a pas pu être analysé. La
   cause habituelle est un `&` non protégé, une balise non fermée ou un attribut
   vide sans guillemets.
3. Que dit le log du serveur ? Avec `verbosity` à `10` apparaissent les lignes
   d'agent introuvable, de module sans nom, de type invalide, de groupe
   inexistant, de champ personnalisé rejeté et de module désactivé.
4. L'agent existe-t-il, et dans quel mode ? Un agent en mode normal ignore la
   nouvelle configuration apportée par le XML. Si vous attendiez que le fichier
   crée des modules, l'agent doit être en apprentissage ou autodésactivé.
5. Le module existe-t-il mais ne se met pas à jour ? Vérifiez s'il appartient à
   une politique. Les modules liés à une politique ne sont pas mis à jour depuis
   le XML.

Pour compter la charge et tester le parseur, deux utilitaires se trouvent dans
`pandora_server/util/` : `pandora_xml_count.pl` compte les fichiers d'un
répertoire et `pandora_xml_stress.pl` génère de la charge avec des agents et des
modules synthétiques. Ils servent à reproduire un problème de volume sans
toucher à la production.

| Symptôme | Cause probable |
|---|---|
| L'agent n'est pas créé | `autocreate` désactivé, groupe inexistant ou absence de groupe par défaut |
| Le module n'est pas créé | Agent en mode normal, type inexistant ou module dans une politique |
| La donnée arrive avec la date du fichier | `use_xml_timestamp` à `0`, `timestamp` absent ou `AUTO` |
| Le fichier finit en `_BADXML` | XML mal formé ou `CDATA` absent |
| Le champ personnalisé n'apparaît pas | Le champ n'est pas défini dans la console |
| L'événement n'est pas enregistré | Base64 invalide ou JSON sans la clé `data` |
