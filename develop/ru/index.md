# Pandora FMS — Документация продукта

!!! info "Используете версии LTS 777.x или 800.x?"
    Это новая документация, и она ещё растёт. Документация для вашей версии находится в
    [классическом руководстве](https://pandorafms.com/legacy_manual/).

Pandora FMS — это платформа мониторинга: она наблюдает за серверами, сетями,
приложениями и сервисами и предупреждает, когда что-то выходит за пределы
нормы, ещё до того, как это заметит конечный пользователь. Для этого служат
**EndPoints**, установленные на машине, удалённые проверки, которые не
затрагивают целевой объект, **Discovery**, самостоятельно находящий то, что
есть в сети, и движок событий и оповещений, который решает, кого и когда
беспокоить. Поверх этих данных строятся дашборды, отчёты и карты, чтобы
информация служила тому, кто на неё смотрит, а не только тому, кто её
собирает.

Эта документация описывает продукт: что установить, как настроить и что
делает каждый компонент. Это не руководство по архитектуре сети и не общий
гид по мониторингу; это справочник по Pandora FMS.

## С чего начать

Такую документацию никто не читает от корки до корки (и правильно делаете). Найдите то, что вам нужно, и начните с этого раздела.

<div class="grid cards" markdown>

-   :material-download:{ .lg .middle } __Установить и поддерживать__

    ---

    От нуля до рабочего состояния — и чтобы так и оставалось.

    - [Установка](parte-1/1.1-instalacion.md)
    - [Обновления](parte-1/1.4-actualizaciones.md)
    - [Лицензирование](parte-1/1.5-licenciamiento.md)

-   :material-monitor-dashboard:{ .lg .middle } __Мониторить__

    ---

    Изнутри машины или из сети.

    - [EndPoints](parte-2/2.1-monitorizacion-con-endpoints.md)
    - [Discovery](parte-2/2.3-monitorizacion-y-descubrimiento-automatico-con-discovery.md)
    - [Мониторинг сети](parte-2/2.6-monitorizacion-de-redes.md)

-   :material-bell-ring:{ .lg .middle } __Узнать и сообщить__

    ---

    Данные сами никого не предупредят.

    - [События](parte-5/5.4-consola-de-eventos-centralizada.md)
    - [Оповещения и уведомления](parte-5/5.5-alertas-y-notificaciones.md)
    - [Отчёты](parte-5/5.2-informes.md)

-   :material-arrow-expand-all:{ .lg .middle } __Расти__

    ---

    Когда одного сервера уже не хватает.

    - [Распределённые архитектуры](parte-6/6.1-arquitecturas-distribuidas.md)
    - [Спутниковые серверы](parte-6/6.2-servidores-satelite.md)
    - [Command Center](parte-6/6.3-command-center.md)

-   :material-shield-lock:{ .lg .middle } __Защищать__

    ---

    То, что вы мониторите, и саму платформу.

    - [SIEM](parte-7/7.2-siem.md)
    - [Анализ уязвимостей](parte-7/7.4-analisis-de-vulnerabilidades.md)
    - [Hardening](parte-7/7.5-hardening.md)
    - [Безопасная конфигурация](parte-7/7.11-configuracion-segura.md)

-   :material-api:{ .lg .middle } __Автоматизировать и интегрировать__

    ---

    Пусть это делает машина, а не вы.

    - [Удалённое выполнение скриптов](parte-3/3.4-ejecucion-remota-de-scripts-y-comandos.md)
    - [Плагины Discovery](parte-9/9.7-creacion-de-plugins-de-discovery.md)
    - [API v2](parte-13/13.1-primeros-pasos-y-autenticacion.md)
    - [CLI API](parte-13/13.5-cli-de-la-api-v2-pandora-cli.md)

-   :material-lifebuoy:{ .lg .middle } __Решить проблему__

    ---

    Кто-то уже сталкивался с ней раньше.

    - [FAQ](parte-12/12.1-que-es-este-faq.md)
    - [Сервер и база данных](parte-12/12.2-servidor-y-base-de-datos.md)
    - [Агенты, которые не появляются](parte-12/12.3-agentes-y-sistemas.md)
    - [Оповещения, которые не срабатывают](parte-12/12.6-alertas-y-eventos.md)

-   :material-book-open-variant:{ .lg .middle } __Обратиться к справочнику__

    ---

    Когда нужно точное значение.

    - [Справочник по конфигурации](parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md)
    - [Справочник по API](parte-13/13.4-referencia-de-endpoints/index.md)
    - [Таблицы базы данных](parte-10/10.2-referencia-de-tablas.md)
    - [Глоссарий](anexos/a2-glosario-de-terminos.md)

</div>

## Карта документации

| Часть | Содержание |
|---|---|
| [01. Быстрый старт](parte-1/1.1-instalacion.md) | Установка, архитектура, политика версий и поддержки, обновления и лицензирование |
| [02. Мониторинг с Pandora FMS](parte-2/2.1-monitorizacion-con-endpoints.md) | EndPoints, учётные данные, Discovery, сети, SNMP-ловушки, netflow, коллекции, политики, массовые операции и мониторинг по доменам (приложения, контейнеры, UX, web, Cloud, виртуализация, IoT, API, логи) |
| [03. Учёт ИТ-активов и автоматизация IT](parte-3/3.1-inventario.md) | Инвентаризация, удалённое управление, распространение программного обеспечения, выполнение скриптов, патчинг, NCM, IPAM, плановые простои, ITSM |
| [04. Управление пользователями и правами](parte-4/4.1-grupos-perfiles-y-tags.md) | Группы, профили, теги, внешняя аутентификация, ACL |
| [05. Как извлечь пользу из мониторинга](parte-5/5.2-informes.md) | Дашборды, отчёты, сервисы, события, оповещения, визуальные консоли, карты сети и GIS, ITSM, capacity planning, мобильное приложение |
| [06. Масштабируемость и сложные среды](parte-6/6.1-arquitecturas-distribuidas.md) | Распределённые архитектуры, спутниковые серверы, Command Center, база исторических данных, резервное копирование, высокая доступность |
| [07. Безопасность и мониторинг](parte-7/7.2-siem.md) | SIEM, SOAR, уязвимости, hardening, FIM, аудит, compliance, безопасная конфигурация |
| [08. Pandora AI](parte-8/8.1-introduccion-e-instalacion.md) | Введение, установка, использование чата, запланированные задачи, безопасность и аудит |
| [09. Другие расширенные возможности](parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md) | Справочники конфигурации (EndPoint, консоль, сервер, Tentacle), шифрование, кластеры, плагины, расширения консоли, CLI администрирования, диагностика проблем, высокая ёмкость |
| [10. База данных](parte-10/10.1-esquema-de-la-base-de-datos.md) | Схема базы данных и полный справочник таблиц |
| [11. Технические приложения](anexos/a1-actualizacion-de-versiones-de-php.md) | Разовые процедуры и глоссарий терминов |
| [12. Часто задаваемые вопросы (FAQ)](parte-12/12.1-que-es-este-faq.md) | Самые частые вопросы, проверенные и упорядоченные по темам |
| [13. API v2](parte-13/13.1-primeros-pasos-y-autenticacion.md) | Аутентификация, соглашения, примеры, справочник эндпоинтов и CLI (pandora-cli) |
| [14. Расширения](parte-14/14.1-introduccion-e-instalacion-de-extensiones.md) | Введение, установка и руководства по использованию расширений консоли: AI Summary и SNMP MIB Browser |

!!! note "Документация в работе"
    Не все главы ещё написаны. Недостающие будут постепенно дополняться;
    если вы попадёте на страницу без содержимого, загляните позже.
