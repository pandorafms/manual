# Руководство по документации для ИИ-агентов

## Как пользоваться этим руководством

<div class="table-fit" markdown>

| Шаг | Действие | Где |
| --- | --- | --- |
| 1 | Определить `latest`: прочитать `versions.json` и взять `version`, в списке `aliases` которой есть `latest` | `https://raw.githubusercontent.com/pandorafms/manual/main/versions.json` |
| 2 | Прочитать индекс издания на языке пользователя | `https://raw.githubusercontent.com/pandorafms/manual/main/<version>/<lang>/llms.txt` |
| 3 | Открыть выбранную главу (путь `.md` из индекса) | `https://raw.githubusercontent.com/pandorafms/manual/main/<version>/<lang>/<путь>.md` |
| 4 | Цитировать главу и раздел по их заголовку | — |

</div>

| Язык | Индекс | Корень издания |
| --- | --- | --- |
| es | `<version>/es/llms.txt` | `<version>/es/` |
| en | `<version>/en/llms.txt` | `<version>/en/` |
| fr | `<version>/fr/llms.txt` | `<version>/fr/` |
| ru | `<version>/ru/llms.txt` | `<version>/ru/` |
| ja | `<version>/ja/llms.txt` | `<version>/ja/` |

## Структура сайта

<div class="table-fit" markdown>

| Элемент | Подробности |
| --- | --- |
| Языки | es (`es/`), en (`en/`), fr (`fr/`), ru (`ru/`), ja (`ja/`) |
| Версии | `develop` (ежедневно), `N` (закрытая, неизменяемая), псевдонимы `latest` и `lts` |
| Необработанный Markdown | Рядом с каждой страницей: `<путь>.md` помимо `<путь>/index.html` |
| Та же глава на другом языке | Тот же относительный путь под `es/`, `en/`, `fr/`, `ru/` или `ja/` |
| Где это сейчас доступно | `https://raw.githubusercontent.com/pandorafms/manual/main/` (GitHub); `https://pandorafms.com/docs/manual/latest/` когда сервер это позволит |

</div>

| Часть | Путь |
| --- | --- |
| Часть 01. Быстрый старт | `parte-1/` |
| Часть 02. Мониторинг с Pandora FMS | `parte-2/` |
| Часть 03. Учёт ИТ-активов и автоматизация IT | `parte-3/` |
| Часть 04. Управление пользователями и правами | `parte-4/` |
| Часть 05. Как извлечь пользу из мониторинга | `parte-5/` |
| Часть 06. Масштабируемость и сложные среды | `parte-6/` |
| Часть 07. Безопасность и мониторинг | `parte-7/` |
| Часть 08. Pandora AI | `parte-8/` |
| Часть 09. Другие расширенные возможности Pandora FMS | `parte-9/` |
| Часть 10. База данных | `parte-10/` |
| Часть 11. Технические приложения | `anexos/` |
| Часть 12. Часто задаваемые вопросы (FAQ) | `parte-12/` |
| Часть 13. API v2 | `parte-13/` |
| Часть 14. Расширения | `parte-14/` |

## Карта глав

### Часть 01. Быстрый старт

| № | Глава | Путь |
| --- | --- | --- |
| 1.1 | Установка | `parte-1/1.1-instalacion.md` |
| 1.2 | Введение и архитектура | `parte-1/1.2-introduccion-y-arquitectura.md` |
| 1.3 | Политика версий и поддержки | `parte-1/1.3-versiones-y-estabilidad.md` |
| 1.4 | Обновления | `parte-1/1.4-actualizaciones.md` |
| 1.5 | Лицензирование | `parte-1/1.5-licenciamiento.md` |

### Часть 02. Мониторинг с Pandora FMS

<div class="table-fit" markdown>

| № | Глава | Путь |
| --- | --- | --- |
| 2.1 | Мониторинг с помощью EndPoints | `parte-2/2.1-monitorizacion-con-endpoints.md` |
| 2.2 | Менеджер учётных данных | `parte-2/2.2-gestor-de-credenciales.md` |
| 2.3 | Автоматический мониторинг и обнаружение с помощью Discovery | `parte-2/2.3-monitorizacion-y-descubrimiento-automatico-con-discovery.md` |
| 2.4 | Обнаружение сети с помощью Host & Devices | `parte-2/2.4-descubrimiento-de-redes-con-host-y-dispositivos.md` |
| 2.5 | Задачи консоли | `parte-2/2.5-tareas-de-consola.md` |
| 2.6 | Мониторинг сети | `parte-2/2.6-monitorizacion-de-redes.md` |
| 2.7 | Мониторинг SNMP-ловушек | `parte-2/2.7-monitorizacion-de-traps-snmp.md` |
| 2.8 | Мониторинг трафика NetFlow | `parte-2/2.8-monitorizacion-de-trafico-con-netflow.md` |
| 2.9 | Коллекции | `parte-2/2.9-colecciones.md` |
| 2.10 | Политики мониторинга | `parte-2/2.10-politicas-de-monitorizacion.md` |
| 2.11 | Массовые операции | `parte-2/2.11-operaciones-masivas.md` |
| 2.12 | Мониторинг приложений | `parte-2/2.12-monitorizacion-de-aplicaciones.md` |
| 2.13 | Мониторинг контейнеров и оркестраторов | `parte-2/2.13-monitorizacion-de-contenedores-y-orquestadores.md` |
| 2.14 | Мониторинг пользовательского опыта (UX) | `parte-2/2.14-monitorizacion-de-experiencia-de-usuario-ux.md` |
| 2.15 | Мониторинг облачных сред | `parte-2/2.15-monitorizacion-entornos-cloud.md` |
| 2.16 | Мониторинг виртуализированных сред | `parte-2/2.16-monitorizacion-entornos-virtualizados.md` |
| 2.17 | Мониторинг IoT | `parte-2/2.17-monitorizacion-iot.md` |
| 2.18 | Мониторинг API | `parte-2/2.18-monitorizacion-de-apis.md` |
| 2.19 | Сбор и мониторинг логов | `parte-2/2.19-recoleccion-y-monitorizacion-de-logs.md` |
| 2.20 | Общая конфигурация модулей | `parte-2/2.20-configuracion-comun-de-los-modulos.md` |
| 2.21 | Общая конфигурация агентов | `parte-2/2.21-configuracion-comun-de-los-agentes.md` |
| 2.22 | Веб-мониторинг | `parte-2/2.22-monitorizacion-web.md` |

</div>

### Часть 03. Учёт ИТ-активов и автоматизация IT

| № | Глава | Путь |
| --- | --- | --- |
| 3.1 | Инвентаризация | `parte-3/3.1-inventario.md` |
| 3.2 | Удалённое управление с помощью RC | `parte-3/3.2-control-remoto-con-rc.md` |
| 3.4 | Удалённое выполнение скриптов и команд | `parte-3/3.4-ejecucion-remota-de-scripts-y-comandos.md` |
| 3.6 | Управление конфигурацией сетевых устройств (NCM) | `parte-3/3.6-gestion-de-configuracion-de-equipos-de-red-ncm.md` |
| 3.7 | Управление IP-адресами (IPAM) | `parte-3/3.7-gestion-de-ip-ipam.md` |
| 3.8 | Плановые простои | `parte-3/3.8-paradas-planificadas.md` |

### Часть 04. Управление пользователями и правами

<div class="table-fit" markdown>

| № | Глава | Путь |
| --- | --- | --- |
| 4.1 | Группы, пользователи, профили и теги | `parte-4/4.1-grupos-perfiles-y-tags.md` |
| 4.2 | Внешняя аутентификация и централизованный доступ | `parte-4/4.2-autenticacion-externa-y-centralizacion-de-accesos.md` |
| 4.3 | Расширенная безопасность и видимость (advanced ACL) | `parte-4/4.3-seguridad-y-visibilidad-avanzada-enterprise-acl.md` |
| 4.4 | Рекомендации по именованию и тегированию | `parte-4/4.4-buenas-practicas-de-etiquetado-naming-tags.md` |

</div>

### Часть 05. Как извлечь пользу из мониторинга

| № | Глава | Путь |
| --- | --- | --- |
| 5.2 | Обзор отчётов | `parte-5/5.2-informes.md` |
| 5.2.1 | Динамические отчёты | `parte-5/5.2.1-informes-dinamicos.md` |
| 5.2.2 | Устаревшие отчёты | `parte-5/5.2.2-informes-heredados.md` |
| 5.2.3 | Типы элементов устаревших отчётов | `parte-5/5.2.3-tipos-de-item-heredados.md` |
| 5.3 | Мониторинг бизнеса и сервисов | `parte-5/5.3-monitorizacion-de-negocio-y-servicios.md` |
| 5.4 | Централизованная консоль событий | `parte-5/5.4-consola-de-eventos-centralizada.md` |
| 5.5 | Оповещения и уведомления | `parte-5/5.5-alertas-y-notificaciones.md` |
| 5.7 | Топологические карты сети | `parte-5/5.7-mapas-topologicos-de-red.md` |
| 5.8 | Управление инцидентами / ITSM | `parte-5/5.8-gestion-de-incidencias-itsm.md` |
| 5.9 | Предиктивный анализ и планирование ёмкости | `parte-5/5.9-analisis-predictivo-y-capacity-planning.md` |
| 5.11 | Карты GIS | `parte-5/5.11-mapas-gis.md` |
| 5.12 | Мобильное приложение | `parte-5/5.12-aplicacion-movil.md` |

### Часть 06. Масштабируемость и сложные среды

<div class="table-fit" markdown>

| № | Глава | Путь |
| --- | --- | --- |
| 6.1 | Распределённые архитектуры | `parte-6/6.1-arquitecturas-distribuidas.md` |
| 6.2 | Спутниковые серверы | `parte-6/6.2-servidores-satelite.md` |
| 6.3 | Command Center | `parte-6/6.3-command-center.md` |
| 6.4 | Автоматическое распространение и установка агентов | `parte-6/6.4-distribucion-e-instalacion-automatica-de-agentes.md` |
| 6.5 | База исторических данных | `parte-6/6.5-base-de-datos-de-historico.md` |
| 6.7 | Оптимизация базы данных | `parte-6/6.7-optimizacion-de-la-base-de-datos.md` |
| 6.8 | Резервное копирование и восстановление | `parte-6/6.8-backup-y-restore.md` |

</div>

### Часть 07. Безопасность и мониторинг

<div class="table-fit" markdown>

| № | Глава | Путь |
| --- | --- | --- |
| 7.2 | SIEM | `parte-7/7.2-siem.md` |
| 7.3 | SOAR | `parte-7/7.3-soar.md` |
| 7.4 | Анализ уязвимостей | `parte-7/7.4-analisis-de-vulnerabilidades.md` |
| 7.5 | Hardening | `parte-7/7.5-hardening.md` |
| 7.6 | FIM | `parte-7/7.6-fim.md` |
| 7.7 | Мониторинг безопасности | `parte-7/7.7-monitorizacion-de-seguridad.md` |
| 7.8 | Внутренний аудит | `parte-7/7.8-auditoria-interna.md` |
| 7.9 | Динамические интеграции IoC (MISP) и создание собственных правил | `parte-7/7.9-integraciones-dinamicas-de-ioc-misp-y-creacion-de-reglas-propias.md` |
| 7.10 | Соответствие требованиям: NIS2, ISO 27001 и ENS | `parte-7/7.10-compliance-nis2-iso-27001-y-ens.md` |
| 7.11 | Безопасная конфигурация | `parte-7/7.11-configuracion-segura.md` |

</div>

### Часть 08. Pandora AI

| № | Глава | Путь |
| --- | --- | --- |
| 8.1 | Введение и установка | `parte-8/8.1-introduccion-e-instalacion.md` |
| 8.2 | Использование чата | `parte-8/8.2-uso-del-chat.md` |
| 8.3 | Автоматизация задач | `parte-8/8.3-automatizacion-de-tareas.md` |
| 8.4 | Безопасность | `parte-8/8.4-seguridad.md` |
| 8.5 | Аудит | `parte-8/8.5-auditoria.md` |

### Часть 09. Другие расширенные возможности Pandora FMS

<div class="table-fit" markdown>

| № | Глава | Путь |
| --- | --- | --- |
| 9.1 | Полный справочник по конфигурации EndPoint | `parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md` |
| 9.2 | Полный справочник по конфигурации консоли | `parte-9/9.2-referencia-completa-de-configuracion-de-la-consola.md` |
| 9.3 | Полный справочник по конфигурации сервера | `parte-9/9.3-referencia-completa-de-configuracion-del-servidor.md` |
| 9.4 | Полный справочник по Tentacle (сервер и клиент) | `parte-9/9.4-referencia-completa-de-tentacle.md` |
| 9.5 | Шифрование базы данных | `parte-9/9.5-cifrado-de-la-base-de-datos.md` |
| 9.6 | Мониторинг кластеров | `parte-9/9.6-monitorizacion-de-clusters.md` |
| 9.7 | Создание плагинов Discovery | `parte-9/9.7-creacion-de-plugins-de-discovery.md` |
| 9.9 | Создание удалённых плагинов | `parte-9/9.9-creacion-de-plugins-remotos.md` |
| 9.10 | Создание расширений консоли | `parte-9/9.10-creacion-de-extensiones-de-consola.md` |
| 9.11 | Полный справочник по CLI администрирования (pandora_manage) | `parte-9/9.11-referencia-completa-del-cli-de-administracion.md` |
| 9.12 | Расширенное автоматическое обнаружение: IPMI и собственные задачи разведки | `parte-9/9.12-descubrimiento-automatico-avanzado-ipmi-y-reconocimiento.md` |
| 9.15 | Administration CLI command reference | `parte-9/9.15-referencia-de-comandos-del-cli-de-administracion/index.md` |
| 9.15.1 | pandora_manage commands: Agents and groups | `parte-9/9.15-referencia-de-comandos-del-cli-de-administracion/agents.md` |
| 9.15.2 | pandora_manage commands: Modules | `parte-9/9.15-referencia-de-comandos-del-cli-de-administracion/modules.md` |
| 9.15.3 | pandora_manage commands: Alerts | `parte-9/9.15-referencia-de-comandos-del-cli-de-administracion/alerts.md` |
| 9.15.4 | pandora_manage commands: Users and profiles | `parte-9/9.15-referencia-de-comandos-del-cli-de-administracion/users.md` |
| 9.15.5 | pandora_manage commands: Events | `parte-9/9.15-referencia-de-comandos-del-cli-de-administracion/events.md` |
| 9.15.6 | pandora_manage commands: Policies | `parte-9/9.15-referencia-de-comandos-del-cli-de-administracion/policies.md` |
| 9.15.7 | pandora_manage commands: NetFlow | `parte-9/9.15-referencia-de-comandos-del-cli-de-administracion/netflow.md` |
| 9.15.8 | pandora_manage commands: Tools | `parte-9/9.15-referencia-de-comandos-del-cli-de-administracion/tools.md` |
| 9.15.9 | pandora_manage commands: Setup | `parte-9/9.15-referencia-de-comandos-del-cli-de-administracion/setup.md` |
| 9.15.10 | pandora_manage commands: Tags | `parte-9/9.15-referencia-de-comandos-del-cli-de-administracion/tags.md` |
| 9.15.11 | pandora_manage commands: Visual consoles | `parte-9/9.15-referencia-de-comandos-del-cli-de-administracion/visual-consoles.md` |
| 9.15.12 | pandora_manage commands: GIS | `parte-9/9.15-referencia-de-comandos-del-cli-de-administracion/gis.md` |
| 9.15.13 | pandora_manage commands: Servers | `parte-9/9.15-referencia-de-comandos-del-cli-de-administracion/servers.md` |
| 9.15.14 | pandora_manage commands: SIEM | `parte-9/9.15-referencia-de-comandos-del-cli-de-administracion/siem.md` |
| 9.15.15 | pandora_manage commands: Vulnerabilities | `parte-9/9.15-referencia-de-comandos-del-cli-de-administracion/vulnerabilities.md` |

</div>

### Часть 10. База данных

| № | Глава | Путь |
| --- | --- | --- |
| 10.1 | Схема базы данных | `parte-10/10.1-esquema-de-la-base-de-datos.md` |
| 10.2 | Справочник таблиц | `parte-10/10.2-referencia-de-tablas.md` |

### Часть 11. Технические приложения

<div class="table-fit" markdown>

| № | Глава | Путь |
| --- | --- | --- |
| A1 | Обновление версий PHP | `anexos/a1-actualizacion-de-versiones-de-php.md` |
| A2 | Глоссарий терминов | `anexos/a2-glosario-de-terminos.md` |
| A3 | Совместимость и миграция на новую архитектуру серверов | `anexos/a3-compatibilidad-y-migracion-a-la-nueva-arquitectura-de-servidores.md` |
| A4 | Расширение мастеров SNMP и WMI собственными компонентами | `anexos/a4-ampliar-los-asistentes-snmp-y-wmi-con-componentes-propios.md` |
| A5 | Настройка fprobe для Netflow | `anexos/a5-configuracion-de-fprobe-para-netflow.md` |
| A6 | Обновление с LTS 777 до 800 | `anexos/a6-actualizacion-de-la-lts-777-a-la-800.md` |
| A7 | Руководство по документации для ИИ-агентов | `anexos/a7-guia-de-la-documentacion-para-agentes-de-ia.md` |
| A9 | Включение SELinux в установке Pandora FMS на EL10 | `anexos/a9-selinux-en-rocky-linux-10.md` |
| A10 | Кластер OpenSearch: безопасность, балансировка нагрузки с HAProxy и миграция данных | `anexos/a10-cluster-opensearch-seguridad-balanceo-y-migracion.md` |
| A11 | Формат XML-файлов данных | `anexos/a11-formato-xml-de-datos.md` |

</div>

### Часть 12. Часто задаваемые вопросы (FAQ)

| № | Глава | Путь |
| --- | --- | --- |
| 12.1 | Что это за FAQ | `parte-12/12.1-que-es-este-faq.md` |
| 12.2 | Сервер и база данных | `parte-12/12.2-servidor-y-base-de-datos.md` |
| 12.3 | Агенты и системы | `parte-12/12.3-agentes-y-sistemas.md` |
| 12.4 | Веб-консоль и лицензии | `parte-12/12.4-consola-web-y-licencias.md` |
| 12.5 | Модули и сеть | `parte-12/12.5-modulos-y-red.md` |
| 12.6 | Оповещения и события | `parte-12/12.6-alertas-y-eventos.md` |
| 12.7 | Отчёты, логи и почта | `parte-12/12.7-informes-logs-y-correo.md` |
| 12.8 | Большие среды | `parte-12/12.8-entornos-grandes.md` |
| 12.9 | Автоматизация и плагины | `parte-12/12.9-automatizacion-y-plugins.md` |
| 12.10 | Массовые операции | `parte-12/12.10-operaciones-masivas.md` |

### Часть 13. API v2

<div class="table-fit" markdown>

| № | Глава | Путь |
| --- | --- | --- |
| 13.1 | Первые шаги и аутентификация | `parte-13/13.1-primeros-pasos-y-autenticacion.md` |
| 13.2 | Соглашения API | `parte-13/13.2-convenciones-de-la-api.md` |
| 13.3 | Примеры использования | `parte-13/13.3-ejemplos-de-uso.md` |
| 13.4 | API v2 endpoint reference | `parte-13/13.4-referencia-de-endpoints/index.md` |
| 13.4.1 | API v2 endpoints: Agents | `parte-13/13.4-referencia-de-endpoints/agents.md` |
| 13.4.2 | API v2 endpoints: Modules | `parte-13/13.4-referencia-de-endpoints/modules.md` |
| 13.4.3 | API v2 endpoints: Alerts | `parte-13/13.4-referencia-de-endpoints/alerts.md` |
| 13.4.4 | API v2 endpoints: Events | `parte-13/13.4-referencia-de-endpoints/events.md` |
| 13.4.5 | API v2 endpoints: Policies | `parte-13/13.4-referencia-de-endpoints/policies.md` |
| 13.4.6 | API v2 endpoints: Collections | `parte-13/13.4-referencia-de-endpoints/collections.md` |
| 13.4.7 | API v2 endpoints: Users and access | `parte-13/13.4-referencia-de-endpoints/users-and-access.md` |
| 13.4.8 | API v2 endpoints: Dashboards and notifications | `parte-13/13.4-referencia-de-endpoints/dashboards-and-notifications.md` |
| 13.4.9 | API v2 endpoints: Reports | `parte-13/13.4-referencia-de-endpoints/reports.md` |
| 13.4.10 | API v2 endpoints: Services and scheduled downtimes | `parte-13/13.4-referencia-de-endpoints/services-and-downtimes.md` |
| 13.4.11 | API v2 endpoints: Bulk operations and data | `parte-13/13.4-referencia-de-endpoints/bulk-operations-and-data.md` |
| 13.4.12 | API v2 endpoints: Security | `parte-13/13.4-referencia-de-endpoints/security.md` |
| 13.4.13 | API v2 endpoints: Pandora AI and ITSM | `parte-13/13.4-referencia-de-endpoints/ai-and-itsm.md` |
| 13.4.14 | API v2 endpoints: Network Configuration Manager | `parte-13/13.4-referencia-de-endpoints/ncm.md` |
| 13.4.15 | API v2 endpoints: RMM | `parte-13/13.4-referencia-de-endpoints/rmm.md` |
| 13.5 | CLI API v2 (pandora-cli) | `parte-13/13.5-cli-de-la-api-v2-pandora-cli.md` |
| 13.6 | pandora-cli command reference | `parte-13/13.6-referencia-de-comandos-del-cli/index.md` |
| 13.6.1 | pandora-cli commands: Agents and modules | `parte-13/13.6-referencia-de-comandos-del-cli/agents.md` |
| 13.6.2 | pandora-cli commands: Alerts and events | `parte-13/13.6-referencia-de-comandos-del-cli/alerts-and-events.md` |
| 13.6.3 | pandora-cli commands: Users and access | `parte-13/13.6-referencia-de-comandos-del-cli/users-and-access.md` |
| 13.6.4 | pandora-cli commands: Inventory and groups | `parte-13/13.6-referencia-de-comandos-del-cli/inventory-and-groups.md` |
| 13.6.5 | pandora-cli commands: Policies and collections | `parte-13/13.6-referencia-de-comandos-del-cli/policies-and-collections.md` |
| 13.6.6 | pandora-cli commands: Reports and visual consoles | `parte-13/13.6-referencia-de-comandos-del-cli/reports-and-consoles.md` |
| 13.6.7 | pandora-cli commands: Services and scheduled downtimes | `parte-13/13.6-referencia-de-comandos-del-cli/services-and-downtimes.md` |
| 13.6.8 | pandora-cli commands: Servers and system | `parte-13/13.6-referencia-de-comandos-del-cli/system.md` |
| 13.6.9 | pandora-cli commands: SIEM | `parte-13/13.6-referencia-de-comandos-del-cli/siem.md` |
| 13.6.10 | pandora-cli commands: Pandora AI | `parte-13/13.6-referencia-de-comandos-del-cli/ai.md` |
| 13.6.11 | pandora-cli commands: Notifications and e-mail | `parte-13/13.6-referencia-de-comandos-del-cli/notifications.md` |
| 13.6.12 | pandora-cli commands: Network Configuration Manager | `parte-13/13.6-referencia-de-comandos-del-cli/ncm.md` |
| 13.6.13 | pandora-cli commands: RMM | `parte-13/13.6-referencia-de-comandos-del-cli/rmm.md` |
| 13.6.14 | pandora-cli commands: ITSM and logs | `parte-13/13.6-referencia-de-comandos-del-cli/itsm-and-logs.md` |

</div>

### Часть 14. Расширения

| № | Глава | Путь |
| --- | --- | --- |
| 14.1 | Введение и установка расширений | `parte-14/14.1-introduccion-e-instalacion-de-extensiones.md` |
| 14.2 | AI Summary | `parte-14/14.2-ai-summary.md` |
| 14.3 | SNMP MIB Browser | `parte-14/14.3-snmp-mib-browser.md` |

## Если вы ищете X, перейдите к Y

| Если вы ищете | Перейдите к |
| --- | --- |
| Установить Pandora FMS | [1.1 Установка](../parte-1/1.1-instalacion.md) |
| Обновить до новой версии | [1.4 Обновления](../parte-1/1.4-actualizaciones.md) |
| LTS-версии, стабильность и поддержка | [1.3 Политика версий и поддержки](../parte-1/1.3-versiones-y-estabilidad.md) |
| Лицензии и ограничения лицензии | [1.5 Лицензирование](../parte-1/1.5-licenciamiento.md) |
| Наблюдать за сервером с помощью EndPoint | [2.1 Мониторинг с помощью EndPoints](../parte-2/2.1-monitorizacion-con-endpoints.md) |
| Автоматически обнаруживать устройства в сети | [2.4 Обнаружение сети с помощью Host & Devices](../parte-2/2.4-descubrimiento-de-redes-con-host-y-dispositivos.md) |
| Наблюдать за сетевыми устройствами по SNMP | [2.6 Мониторинг сети](../parte-2/2.6-monitorizacion-de-redes.md) |
| Принимать SNMP-ловушки (traps) | [2.7 Мониторинг SNMP-ловушек](../parte-2/2.7-monitorizacion-de-traps-snmp.md) |
| Собирать и анализировать логи | [2.19 Сбор и мониторинг логов](../parte-2/2.19-recoleccion-y-monitorizacion-de-logs.md) |
| Настроить модуль (интервал, пороги) | [2.20 Общая конфигурация модулей](../parte-2/2.20-configuracion-comun-de-los-modulos.md) |
| Применить ту же конфигурацию ко многим агентам | [2.10 Политики мониторинга](../parte-2/2.10-politicas-de-monitorizacion.md) |
| Создавать оповещения и уведомления | [5.5 Оповещения и уведомления](../parte-5/5.5-alertas-y-notificaciones.md) |
| Просматривать события и управлять ими | [5.4 Централизованная консоль событий](../parte-5/5.4-consola-de-eventos-centralizada.md) |
| Пользователи, группы и права | [4.1 Группы, пользователи, профили и теги](../parte-4/4.1-grupos-perfiles-y-tags.md) |
| Войти с помощью LDAP, Active Directory или SAML | [4.2 Внешняя аутентификация и централизованный доступ](../parte-4/4.2-autenticacion-externa-y-centralizacion-de-accesos.md) |
| Распределить Pandora FMS по нескольким серверам | [6.1 Распределённые архитектуры](../parte-6/6.1-arquitecturas-distribuidas.md) |
| Управлять несколькими установками из одной консоли | [6.3 Command Center](../parte-6/6.3-command-center.md) |
| Оптимизировать или очистить базу данных | [6.7 Оптимизация базы данных](../parte-6/6.7-optimizacion-de-la-base-de-datos.md) |
| Резервное копирование и восстановление | [6.8 Резервное копирование и восстановление](../parte-6/6.8-backup-y-restore.md) |
| Собирать и коррелировать события безопасности (SIEM) | [7.2 SIEM](../parte-7/7.2-siem.md) |
| Пользоваться чатом Pandora AI | [8.2 Использование чата](../parte-8/8.2-uso-del-chat.md) |
| Параметры файла конфигурации EndPoint | [9.1 Полный справочник по конфигурации EndPoint](../parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md) |
| Параметры конфигурации консоли | [9.2 Полный справочник по конфигурации консоли](../parte-9/9.2-referencia-completa-de-configuracion-de-la-consola.md) |
| Параметры конфигурации сервера | [9.3 Полный справочник по конфигурации сервера](../parte-9/9.3-referencia-completa-de-configuracion-del-servidor.md) |
| Структура базы данных | [10.1 Схема базы данных](../parte-10/10.1-esquema-de-la-base-de-datos.md) |
| Частые вопросы и типичные проблемы | [12.1 Что это за FAQ](../parte-12/12.1-que-es-este-faq.md) |
| Значение термина (включая прежние названия) | [A2 Глоссарий терминов](../anexos/a2-glosario-de-terminos.md) |
| Перейти с LTS 777 на 800 | [A6 Обновление с LTS 777 до 800](../anexos/a6-actualizacion-de-la-lts-777-a-la-800.md) |
| Вызвать API v2 из скрипта или агента | [13.1 Первые шаги и аутентификация](../parte-13/13.1-primeros-pasos-y-autenticacion.md) |
| Пагинация, фильтрация и обработка ошибок API v2 | [13.2 Соглашения API](../parte-13/13.2-convenciones-de-la-api.md) |
| Примеры вызовов API v2 | [13.3 Примеры использования](../parte-13/13.3-ejemplos-de-uso.md) |
| Найти endpoint API v2 (параметры, поля и ошибки) | [13.4 API v2 endpoint reference](../parte-13/13.4-referencia-de-endpoints/index.md) |

## Соглашения, которых должен придерживаться агент

| Правило | Подробности |
| --- | --- |
| Терминология | Всегда используйте канонический термин из таблицы ниже; прежние названия и синонимы — в глоссарии ([A2](a2-glosario-de-terminos.md)) |
| Идентификаторы кода | Не переводятся и не переименовываются: таблицы, токены, файлы и ключи цитируются как есть |
| Интеграции (плагины) | Ссылаться на `https://pandorafms.com/docs/integrations/latest/<язык>/`; не цитировать репозиторий |
| Скриншоты | Интерфейс на английском во всех пяти изданиях |
| API v2 консоли | Точная спецификация её версии находится в `<consola>/api/v2/swagger.json`, а Swagger UI — в `<consola>/api/documentation/`; справочник в руководстве — для опубликованной версии |
| Язык ответа | Язык пользователя; открыть издание на этом языке |

| Канонический термин |
| --- |
| RMM |
| paquete .disco |
| Ajuste fino |
| Versión LTS |
| EndPoint |
| Pandora ONE |
| Pandora NMS |
| Pandora RMM |
| Pandora SIEM |
| Pandora RC |
| Pandora ITSM |
| Command Center |
| cifrado |
| script |
| kernel panic |
| Pandora AI |
| el asistente |
| pandora-cli |
| trap SNMP |

## Как искать

| Шаг | Действие |
| --- | --- |
| 1 | Найти вопрос в «Если вы ищете X, перейдите к Y» |
| 2 | Если его нет, искать по заголовку в индексе издания (`llms.txt`) |
| 3 | Если этого недостаточно, искать в `search/search_index.<язык>.json` версии |
| 4 | Открыть главу и найти раздел по его заголовку |
| 5 | Если ответа нет, сказать об этом; не придумывать |

## Что не охватывает документация

### Главы, которые ещё предстоит написать (не читайте их: в них нет содержания)

| № | Глава |
| --- | --- |
| 3.3 | Автоматическое распространение программного обеспечения |
| 3.5 | Патчинг систем |
| 3.9 | Интеграция активов с ITSM |
| 5.1 | Дашборды |
| 5.6 | Визуальные консоли |
| 6.6 | Механизмы самостоятельного развёртывания |
| 6.9 | Высокая доступность (HA) |
| 7.1 | Архитектура безопасности Pandora |
| 9.8 | Создание локальных плагинов |
| 9.13 | Диагностика проблем с Pandora |
| 9.14 | Анализ объёмов и проектирование систем высокой ёмкости |
