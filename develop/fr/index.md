# Pandora FMS — Documentation produit

!!! info "Vous utilisez la version LTS 777.x ou 800.x ?"
    Voici la nouvelle documentation, et elle est encore en train de grandir. Celle de votre version se trouve dans le
    [manuel classique](https://pandorafms.com/legacy_manual/).

Pandora FMS est une plateforme de supervision : elle surveille des serveurs, des
réseaux, des applications et des services, et prévient quand quelque chose sort
de la normale avant que l'utilisateur final ne le remarque. Pour cela, elle
s'appuie sur des **EndPoints** installés dans la machine, sur des contrôles
distants qui ne touchent pas la cible, sur **Discovery** pour trouver seul ce qui
vit sur le réseau, et sur un moteur d'événements et d'alertes qui décide qui
déranger et quand. Au-dessus de ces données se montent des tableaux de bord, des
rapports et des cartes pour que l'information serve à celui qui la regarde, pas
seulement à celui qui la collecte.

Cette documentation couvre le produit : quoi installer, comment le configurer et
ce que fait chaque pièce. Ce n'est ni un manuel d'architecture réseau ni un guide
général de supervision ; c'est la référence de Pandora FMS.

## Par où commencer

Personne ne lit une documentation pareille du début à la fin (et vous avez bien raison). Cherchez ce que vous voulez faire et entrez par là.

<div class="grid cards" markdown>

-   :material-download:{ .lg .middle } __Installer et maintenir__

    ---

    De zéro à en service, et que cela dure.

    - [Installation](parte-1/1.1-instalacion.md)
    - [Mises à jour](parte-1/1.4-actualizaciones.md)
    - [Licences](parte-1/1.5-licenciamiento.md)

-   :material-monitor-dashboard:{ .lg .middle } __Superviser__

    ---

    Depuis la machine ou par le réseau.

    - [EndPoints](parte-2/2.1-monitorizacion-con-endpoints.md)
    - [Discovery](parte-2/2.3-monitorizacion-y-descubrimiento-automatico-con-discovery.md)
    - [Supervision des réseaux](parte-2/2.6-monitorizacion-de-redes.md)

-   :material-bell-ring:{ .lg .middle } __Être averti et rendre compte__

    ---

    Les données seules ne préviennent personne.

    - [Événements](parte-5/5.4-consola-de-eventos-centralizada.md)
    - [Alertes et notifications](parte-5/5.5-alertas-y-notificaciones.md)
    - [Rapports](parte-5/5.2-informes.md)

-   :material-arrow-expand-all:{ .lg .middle } __Grandir__

    ---

    Quand un seul serveur ne suffit plus.

    - [Architectures distribuées](parte-6/6.1-arquitecturas-distribuidas.md)
    - [Serveurs satellite](parte-6/6.2-servidores-satelite.md)
    - [Command Center](parte-6/6.3-command-center.md)

-   :material-shield-lock:{ .lg .middle } __Sécuriser__

    ---

    Ce que vous surveillez, et la plateforme elle-même.

    - [SIEM](parte-7/7.2-siem.md)
    - [Analyse des vulnérabilités](parte-7/7.4-analisis-de-vulnerabilidades.md)
    - [Durcissement](parte-7/7.5-hardening.md)
    - [Configuration sécurisée](parte-7/7.11-configuracion-segura.md)

-   :material-api:{ .lg .middle } __Automatiser et intégrer__

    ---

    Que la machine le fasse, pas vous.

    - [Exécution de scripts à distance](parte-3/3.4-ejecucion-remota-de-scripts-y-comandos.md)
    - [Plugins de Discovery](parte-9/9.7-creacion-de-plugins-de-discovery.md)
    - [API v2](parte-13/13.1-primeros-pasos-y-autenticacion.md)
    - [CLI de l'API](parte-13/13.5-cli-de-la-api-v2-pandora-cli.md)

-   :material-lifebuoy:{ .lg .middle } __Résoudre un problème__

    ---

    Quelqu'un s'est déjà battu avec.

    - [FAQ](parte-12/12.1-que-es-este-faq.md)
    - [Serveur et base de données](parte-12/12.2-servidor-y-base-de-datos.md)
    - [Agents qui n'apparaissent pas](parte-12/12.3-agentes-y-sistemas.md)
    - [Alertes qui ne se déclenchent pas](parte-12/12.6-alertas-y-eventos.md)

-   :material-book-open-variant:{ .lg .middle } __Consulter la référence__

    ---

    Quand il vous faut le détail exact.

    - [Référence de configuration](parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md)
    - [Référence de l'API](parte-13/13.4-referencia-de-endpoints/index.md)
    - [Tables de la base de données](parte-10/10.2-referencia-de-tablas.md)
    - [Glossaire](anexos/a2-glosario-de-terminos.md)

</div>

## Carte de la documentation

| Partie | Contenu |
|---|---|
| [01. Démarrage rapide](parte-1/1.1-instalacion.md) | Installation, architecture, politique de versions et support, mises à jour et licences |
| [02. Supervision avec Pandora FMS](parte-2/2.1-monitorizacion-con-endpoints.md) | EndPoints, identifiants, Discovery, réseaux, traps SNMP, netflow, collections, politiques, opérations massives et supervision par domaine (applications, conteneurs, UX, web, Cloud, virtualisation, IoT, API, logs) |
| [03. Gestion des actifs et automatisation IT](parte-3/3.1-inventario.md) | Inventaire, contrôle à distance, distribution de logiciels, exécution de scripts, mise à jour corrective, NCM, IPAM, arrêts planifiés, ITSM |
| [04. Gestion des utilisateurs et des permissions](parte-4/4.1-grupos-perfiles-y-tags.md) | Groupes, profils, tags, authentification externe, ACL |
| [05. Apporter de la valeur à la supervision](parte-5/5.2-informes.md) | Tableaux de bord, rapports, services, événements, alertes, consoles visuelles, cartes réseau et GIS, ITSM, capacity planning, application mobile |
| [06. Évolutivité et environnements complexes](parte-6/6.1-arquitecturas-distribuidas.md) | Architectures distribuées, satellites, Command Center, base de données d'historique, sauvegarde, haute disponibilité |
| [07. Sécurité et supervision](parte-7/7.2-siem.md) | SIEM, SOAR, vulnérabilités, durcissement, FIM, audit, conformité, configuration sécurisée |
| [08. Pandora AI](parte-8/8.1-introduccion-e-instalacion.md) | Introduction, installation, utilisation du chat, tâches programmées, sécurité et audit |
| [09. Autres aspects avancés](parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md) | Références de configuration (EndPoint, console, serveur, Tentacle), chiffrement, clusters, plugins, extensions de console, CLI d'administration, dépannage, haute capacité |
| [10. Base de données](parte-10/10.1-esquema-de-la-base-de-datos.md) | Schéma de la base de données et référence complète des tables |
| [11. Annexes techniques](anexos/a1-actualizacion-de-versiones-de-php.md) | Procédures ponctuelles et glossaire des termes |
| [12. Questions fréquentes (FAQ)](parte-12/12.1-que-es-este-faq.md) | Les questions les plus fréquentes, vérifiées et classées par thème |
| [13. API v2](parte-13/13.1-primeros-pasos-y-autenticacion.md) | Authentification, conventions, exemples, référence des endpoints et CLI (pandora-cli) |
| [14. Extensions](parte-14/14.1-introduccion-e-instalacion-de-extensiones.md) | Introduction, installation et manuels d'utilisation des extensions de console : AI Summary et SNMP MIB Browser |

!!! note "Documentation en cours"
    Tous les chapitres ne sont pas encore rédigés. Ceux qui manquent seront
    complétés au fur et à mesure ; si vous tombez sur une page sans contenu,
    revenez plus tard.
