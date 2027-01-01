# Pandora FMS — Product documentation

!!! info "Running LTS version 777.x or 800.x?"
    This is the new documentation and it is still growing. The one for your version is in the
    [classic manual](https://pandorafms.com/legacy_manual/).

Pandora FMS is a monitoring platform. It watches servers, networks,
applications and services, and raises an alert when something leaves the
normal range before the end user notices. It uses **EndPoints** installed on
the machine, remote checks that do not touch the target, **Discovery**
to find on its own what is on the network, and an event and alert engine that
decides who to bother and when. Dashboards, reports and maps sit on top of
that data, so the information serves the person reading it, not only the
person collecting it.

This documentation covers the product: what to install, how to configure it
and what each piece does. It is not a network architecture manual or a
monitoring guide; it is the Pandora FMS reference.

The documentation is written chapter by chapter from the same outline in both
languages. This English edition translates the approved Spanish text; missing
sections appear as "Pending draft" in both languages.

## Where to start

Nobody reads documentation like this from cover to cover (and rightly so). Find what you want to do and start there.

<div class="grid cards" markdown>

-   :material-download:{ .lg .middle } __Install and maintain__

    ---

    From nothing to running, and staying that way.

    - [Installation](parte-1/1.1-instalacion.md)
    - [Upgrades](parte-1/1.4-actualizaciones.md)
    - [Licensing](parte-1/1.5-licenciamiento.md)

-   :material-monitor-dashboard:{ .lg .middle } __Monitor__

    ---

    From inside the machine or over the network.

    - [EndPoints](parte-2/2.1-monitorizacion-con-endpoints.md)
    - [Discovery](parte-2/2.3-monitorizacion-y-descubrimiento-automatico-con-discovery.md)
    - [Network monitoring](parte-2/2.6-monitorizacion-de-redes.md)

-   :material-bell-ring:{ .lg .middle } __Find out and report__

    ---

    Data on its own warns nobody.

    - [Events](parte-5/5.4-consola-de-eventos-centralizada.md)
    - [Alerts and notifications](parte-5/5.5-alertas-y-notificaciones.md)
    - [Reports](parte-5/5.2-informes.md)

-   :material-arrow-expand-all:{ .lg .middle } __Grow__

    ---

    When a single server is not enough.

    - [Distributed architectures](parte-6/6.1-arquitecturas-distribuidas.md)
    - [Satellite servers](parte-6/6.2-servidores-satelite.md)
    - [Command Center](parte-6/6.3-command-center.md)

-   :material-shield-lock:{ .lg .middle } __Secure__

    ---

    What you watch, and the platform itself.

    - [SIEM](parte-7/7.2-siem.md)
    - [Vulnerability analysis](parte-7/7.4-analisis-de-vulnerabilidades.md)
    - [Hardening](parte-7/7.5-hardening.md)
    - [Secure configuration](parte-7/7.11-configuracion-segura.md)

-   :material-api:{ .lg .middle } __Automate and integrate__

    ---

    Let the machine do it, not you.

    - [Remote script execution](parte-3/3.4-ejecucion-remota-de-scripts-y-comandos.md)
    - [Discovery plugins](parte-9/9.7-creacion-de-plugins-de-discovery.md)
    - [API v2](parte-13/13.1-primeros-pasos-y-autenticacion.md)
    - [API CLI](parte-13/13.5-cli-de-la-api-v2-pandora-cli.md)

-   :material-lifebuoy:{ .lg .middle } __Solve a problem__

    ---

    Someone has already fought with it.

    - [FAQ](parte-12/12.1-que-es-este-faq.md)
    - [Server and database](parte-12/12.2-servidor-y-base-de-datos.md)
    - [Agents that do not show up](parte-12/12.3-agentes-y-sistemas.md)
    - [Alerts that do not fire](parte-12/12.6-alertas-y-eventos.md)

-   :material-book-open-variant:{ .lg .middle } __Look up the reference__

    ---

    For when you need the exact detail.

    - [Configuration reference](parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md)
    - [API reference](parte-13/13.4-referencia-de-endpoints/index.md)
    - [Database tables](parte-10/10.2-referencia-de-tablas.md)
    - [Glossary](anexos/a2-glosario-de-terminos.md)

</div>

## Documentation map

| Part | Content |
|---|---|
| [01. Quick start](parte-1/1.1-instalacion.md) | Installation, architecture, version and support policy, upgrades and licensing |
| [02. Monitoring with Pandora FMS](parte-2/2.1-monitorizacion-con-endpoints.md) | EndPoints, credentials, Discovery, networks, SNMP traps, NetFlow, collections, policies, bulk operations and monitoring by domain (applications, containers, UX, web, Cloud, virtualisation, IoT, APIs, logs) |
| [03. IT asset management and automation](parte-3/3.1-inventario.md) | Inventory, remote control, software distribution, script execution, patch management, NCM, IPAM, scheduled downtimes, ITSM |
| [04. User and permission management](parte-4/4.1-grupos-perfiles-y-tags.md) | Groups, profiles, tags, external authentication, ACL |
| [05. Getting value from monitoring](parte-5/5.2-informes.md) | Dashboards, reports, services, events, alerts, visual consoles, network and GIS maps, ITSM, capacity planning, mobile app |
| [06. Scalability and complex environments](parte-6/6.1-arquitecturas-distribuidas.md) | Distributed architectures, satellites, Command Center, historical database, backup, high availability |
| [07. Security and monitoring](parte-7/7.2-siem.md) | SIEM, SOAR, vulnerabilities, hardening, FIM, audit, compliance, secure configuration |
| [08. Pandora AI](parte-8/8.1-introduccion-e-instalacion.md) | Introduction, installation, chat usage, scheduled tasks, security and audit |
| [09. Other advanced aspects](parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md) | Configuration references (EndPoint, console, server, Tentacle), encryption, clusters, plugins, console extensions, administration CLI, troubleshooting, high capacity |
| [10. Database](parte-10/10.1-esquema-de-la-base-de-datos.md) | Database schema and full table reference |
| [11. Technical appendices](anexos/a1-actualizacion-de-versiones-de-php.md) | One-off procedures and glossary of terms |
| [12. Frequently asked questions (FAQ)](parte-12/12.1-que-es-este-faq.md) | The most recurring questions, checked and ordered by topic |
| [13. API v2](parte-13/13.1-primeros-pasos-y-autenticacion.md) | Authentication, conventions, examples, endpoint reference and CLI (pandora-cli) |
| [14. Extensions](parte-14/14.1-introduccion-e-instalacion-de-extensiones.md) | Introduction, installation and usage manuals for the console extensions: AI Summary and SNMP MIB Browser |

!!! note "Documentation in progress"
    Not all chapters are written yet. The missing ones will be completed over
    time; if you reach one without content, come back later.
