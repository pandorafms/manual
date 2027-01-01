# Pandora FMS — Documentación de producto

!!! info "¿Usas la versión LTS 777.x u 800.x?"
    Esta es la documentación nueva y todavía está creciendo. La de tu versión está en el
    [manual clásico](https://pandorafms.com/legacy_manual/).

Pandora FMS es una plataforma de monitorización: vigila servidores, redes,
aplicaciones y servicios, y avisa cuando algo se sale de lo normal antes de
que lo note el usuario final. Lo hace con **EndPoints** instalados dentro de
la máquina, con comprobaciones remotas que no tocan el destino, con
**Discovery** para encontrar por sí solo lo que hay en la red y con un motor de eventos y
alertas que decide a quién molestar y cuándo. Encima de esos datos se montan
dashboards, informes y mapas para que la información sirva a quien la mira,
no solo a quien la recoge.

Esta documentación cubre el producto: qué instalar, cómo configurarlo y qué
hace cada pieza. No es un manual de arquitectura de red ni una guía general
de monitorización; es la referencia de Pandora FMS.

## Por dónde empezar

Nadie se lee una documentación así de principio a fin (y haces bien). Busca lo que quieres hacer y entra por ahí.

<div class="grid cards" markdown>

-   :material-download:{ .lg .middle } __Instalar y mantener__

    ---

    De cero a en marcha, y que siga así.

    - [Instalación](parte-1/1.1-instalacion.md)
    - [Actualizaciones](parte-1/1.4-actualizaciones.md)
    - [Licenciamiento](parte-1/1.5-licenciamiento.md)

-   :material-monitor-dashboard:{ .lg .middle } __Monitorizar__

    ---

    Desde dentro de la máquina o desde la red.

    - [EndPoints](parte-2/2.1-monitorizacion-con-endpoints.md)
    - [Discovery](parte-2/2.3-monitorizacion-y-descubrimiento-automatico-con-discovery.md)
    - [Monitorización de redes](parte-2/2.6-monitorizacion-de-redes.md)

-   :material-bell-ring:{ .lg .middle } __Enterarte y contarlo__

    ---

    Los datos solos no avisan a nadie.

    - [Eventos](parte-5/5.4-consola-de-eventos-centralizada.md)
    - [Alertas y notificaciones](parte-5/5.5-alertas-y-notificaciones.md)
    - [Informes](parte-5/5.2-informes.md)

-   :material-arrow-expand-all:{ .lg .middle } __Crecer__

    ---

    Cuando un solo servidor se queda corto.

    - [Arquitecturas distribuidas](parte-6/6.1-arquitecturas-distribuidas.md)
    - [Servidores satélite](parte-6/6.2-servidores-satelite.md)
    - [Command Center](parte-6/6.3-command-center.md)

-   :material-shield-lock:{ .lg .middle } __Securizar__

    ---

    Lo que vigilas, y la propia plataforma.

    - [SIEM](parte-7/7.2-siem.md)
    - [Análisis de vulnerabilidades](parte-7/7.4-analisis-de-vulnerabilidades.md)
    - [Hardening](parte-7/7.5-hardening.md)
    - [Configuración segura](parte-7/7.11-configuracion-segura.md)

-   :material-api:{ .lg .middle } __Automatizar e integrar__

    ---

    Que lo haga la máquina y no tú.

    - [Ejecución remota de scripts](parte-3/3.4-ejecucion-remota-de-scripts-y-comandos.md)
    - [Plugins de Discovery](parte-9/9.7-creacion-de-plugins-de-discovery.md)
    - [API v2](parte-13/13.1-primeros-pasos-y-autenticacion.md)
    - [CLI de la API](parte-13/13.5-cli-de-la-api-v2-pandora-cli.md)

-   :material-lifebuoy:{ .lg .middle } __Resolver un problema__

    ---

    Alguien ya se ha peleado con él antes.

    - [FAQ](parte-12/12.1-que-es-este-faq.md)
    - [Servidor y base de datos](parte-12/12.2-servidor-y-base-de-datos.md)
    - [Agentes que no aparecen](parte-12/12.3-agentes-y-sistemas.md)
    - [Alertas que no saltan](parte-12/12.6-alertas-y-eventos.md)

-   :material-book-open-variant:{ .lg .middle } __Consultar la referencia__

    ---

    Para cuando buscas el dato exacto.

    - [Referencia de configuración](parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md)
    - [Referencia de la API](parte-13/13.4-referencia-de-endpoints/index.md)
    - [Tablas de la base de datos](parte-10/10.2-referencia-de-tablas.md)
    - [Glosario](anexos/a2-glosario-de-terminos.md)

</div>

## Mapa de la documentación

| Parte | Contenido |
|---|---|
| [01. Arranque rápido](parte-1/1.1-instalacion.md) | Instalación, arquitectura, política de versiones y soporte, actualizaciones y licenciamiento |
| [02. Monitorización con Pandora FMS](parte-2/2.1-monitorizacion-con-endpoints.md) | EndPoints, credenciales, Discovery, redes, traps SNMP, netflow, colecciones, políticas, operaciones masivas y monitorización por dominio (aplicaciones, contenedores, UX, web, Cloud, virtualización, IoT, APIs, logs) |
| [03. Gestión de activos y automatización IT](parte-3/3.1-inventario.md) | Inventario, control remoto, distribución de software, ejecución de scripts, parcheado, NCM, IPAM, paradas planificadas, ITSM |
| [04. Gestión de usuarios y permisos](parte-4/4.1-grupos-perfiles-y-tags.md) | Grupos, perfiles, tags, autenticación externa, ACL |
| [05. Dando valor a la monitorización](parte-5/5.2-informes.md) | Dashboards, informes, servicios, eventos, alertas, consolas visuales, mapas de red y GIS, ITSM, capacity planning, aplicación móvil |
| [06. Escalabilidad y entornos complejos](parte-6/6.1-arquitecturas-distribuidas.md) | Arquitecturas distribuidas, satélites, Command Center, base de datos de histórico, backup, alta disponibilidad |
| [07. Seguridad y monitorización](parte-7/7.2-siem.md) | SIEM, SOAR, vulnerabilidades, hardening, FIM, auditoría, compliance, configuración segura |
| [08. Pandora AI](parte-8/8.1-introduccion-e-instalacion.md) | Introducción, instalación, uso del chat, tareas programadas, seguridad y auditoría |
| [09. Otros aspectos avanzados](parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md) | Referencias de configuración (EndPoint, consola, servidor, Tentacle), cifrado, clusters, plugins, extensiones de consola, CLI de administración, troubleshooting, alta capacidad |
| [10. Base de datos](parte-10/10.1-esquema-de-la-base-de-datos.md) | Esquema de la base de datos y referencia completa de tablas |
| [11. Anexos técnicos](anexos/a1-actualizacion-de-versiones-de-php.md) | Procedimientos puntuales y glosario de términos |
| [12. Preguntas frecuentes (FAQ)](parte-12/12.1-que-es-este-faq.md) | Las dudas que más se repiten, contrastadas y ordenadas por tema |
| [13. API v2](parte-13/13.1-primeros-pasos-y-autenticacion.md) | Autenticación, convenciones, ejemplos, referencia de endpoints y CLI (pandora-cli) |
| [14. Extensiones](parte-14/14.1-introduccion-e-instalacion-de-extensiones.md) | Introducción, instalación y manuales de uso de las extensiones de consola: AI Summary y SNMP MIB Browser |

!!! note "Documentación en curso"
    No todos los capítulos están redactados todavía. Los que faltan se irán
    completando; si llegas a uno sin contenido, vuelve más adelante.
