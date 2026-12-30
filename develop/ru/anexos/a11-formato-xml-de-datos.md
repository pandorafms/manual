# Формат XML-файлов данных

Агент Pandora FMS не отправляет «данные»: он отправляет XML-файл за каждый цикл и
по каждому агенту. Этот файл — контракт между агентом и сервером данных, и всё,
что попадает в базу данных, проходит через него. Знать его полезно, чтобы
написать плагин агента, собрать собственный агент на любом языке или вставить
данные вручную, когда агента нет.

В этом приложении формат описан так, как его обрабатывает сервер сегодня. Каждый
атрибут, каждый элемент и каждое значение по умолчанию проверены по dataserver и
по остальному коду.

Если вам нужно отправить данные, не сочиняя XML, в API v2 есть эквивалентная
конечная точка, которая принимает то же содержимое в JSON. Она описана в
[разделе об эквиваленте в API v2](#эквивалент-в-api-v2), вместе с таблицей
соответствий и примером.

## Что такое файл данных

Файл называется «XML данных» и имеет корневой элемент `agent_data`. Внутри идёт
один или несколько `module` и, необязательно, дополнительные блоки:
инвентаризация, события, журналы, SNMP-ловушки, обнаружение, расширенные данные и
ответы команд.

Агент записывает его в каталог входа сервера (`/var/spool/pandora/data_in` по
умолчанию) или отправляет через Tentacle, SSH, FTP либо локальный каталог. Сервер
данных ставит его в очередь, обрабатывает и удаляет. Всё, что нужно знать об
очереди, буфере и порядке обработки, есть в
[9.3](../parte-9/9.3-referencia-completa-de-configuracion-del-servidor.md); о том,
что делает агент и как он доставляет файл, — в
[9.1](../parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md).

Один файл может нести несколько модулей, а один модуль — несколько значений, но
всегда принадлежит одному агенту. Если у вас данные двух агентов, у вас два файла.

В том же каталоге входа сервер получает и другие XML продукта — серверов, IPAM,
сетевых карт — с другими корневыми элементами. Это приложение охватывает только
файл агентов, тот, что начинается с `agent_data`.

## Заголовок и минимальная структура

Любой XML данных начинается с объявления документа и заканчивается закрытием
`agent_data`. Между ними — модули.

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

Парсер — это `XML::Simple` с `forcearray` для `module`. Значит, атрибуты и
дочерние элементы попадают в одну и ту же структуру: `agent_name` — это одно и то
же, записанное как атрибут `agent_data` или как
`<agent_name>srv-db-01</agent_name>`. Каноническая форма, та, которой пользуются
`PluginTools` и агенты, — форма из примера: атрибуты в заголовке, элементы в
модуле.

Две мелочи, которые избавляют от неприятностей:

- Закрывайте `agent_data`. Без закрывающего тега файл не является корректным XML,
  и сервер откладывает его с суффиксом `_BADXML`.
- Используйте `CDATA` в любом значении, где могут встретиться `&`, `<` или
  переносы строк. Имена модулей с незащищённым `&` — самая частая причина
  отклонения файла.

Порядок модулей не важен. Порядок атрибутов тоже, хотя стоит придерживаться
фиксированного порядка, чтобы файлы можно было сравнивать.

## Атрибуты `agent_data`

Заголовок несёт личность агента. Большинство этих атрибутов читаются только
тогда, когда агента ещё нет; если он есть и находится в обычном режиме, сервер их
не перезаписывает.

<div class="table-attributes" markdown>

| Атрибут | Для чего | Значение | Примечания |
|---|---|---|---|
| `agent_name` | Имя агента | Текст | Обязателен. Без имени файл отбрасывается и остаётся в журнале |
| `description` | Описание агента | Текст | Используется только при создании агента |
| `group` | Группа агента, по имени | Текст | Должна существовать. Если её нет, берётся группа по умолчанию сервера; без корректной группы агент не создаётся |
| `group_password` | Пароль группы | Текст | Нужен, если группа его требует |
| `os_name` | Операционная система, по имени | Текст | Должна существовать в базе данных |
| `os_version` | Версия операционной системы | Свободный текст | |
| `interval` | Интервал агента | Секунды | По умолчанию `300` |
| `version` | Версия агента | Текст | |
| `timestamp` | Метка файла | `YYYY/MM/DD HH:MM:SS` или `AUTO` | `AUTO` берёт время сервера |
| `timezone_offset` | Смещение часового пояса | Целое от `-12` до `+12` | Нечисловое значение считается `0`. Обнуляется, если `use_xml_timestamp` равен `0` |
| `address` | Адрес агента | Список через запятую | Первый — основной; остальные добавляются как альтернативные адреса |
| `parent_agent_name` | Родительский агент | Текст | Применяется только в режиме обучения и при активном `update_parent` |
| `agent_alias` | Псевдоним агента | Текст | По умолчанию — то же имя |
| `agent_mode` | Режим работы | `0` обычный, `1` обучение, `2` самоотключённый | По умолчанию `1`. При `0` сервер игнорирует изменения конфигурации, которые приносит XML |
| `secondary_groups` | Вторичные группы | Список по имени | Требует Enterprise |
| `custom_id` | Собственный идентификатор | Текст | |
| `url_address` | URL агента | Текст | |
| `satellite_server` | Спутниковый сервер | Имя | Должен существовать |
| `extra_data` | Дополнительные данные агента | Текст | Заменяет сохранённое значение |
| `custom_fields` | Пользовательские поля | Блок `<custom_fields>` | Поля должны существовать заранее |
| `longitude`, `latitude`, `altitude`, `position_description` | Позиция GIS | Число или текст | Только при активном GIS и `update_gis_data` у агента |

</div>

Пользовательские поля идут в собственном блоке, `<custom_fields>`, с одним
`<field>` на поле и двумя элементами внутри: `<name>` и `<value>`. Dataserver не
создаёт поля: если имени нет в `tagent_custom_fields`, он его отбрасывает и
отмечает это в журнале при высокой подробности. Сначала поле определяется в
консоли, потом отправляется его значение. Полный пример есть в разделе
[События и пользовательские поля](#события-и-пользовательские-поля).

## Элементы модуля

Каждый `module` описывает модуль и приносит своё данное. `name`, `type` и `data` —
минимум; у `type` есть значение по умолчанию, так что на практике достаточно имени
и значения. Тип должен существовать в базе данных: `generic_data_que_no_existe` не
создаёт ничего и оставляет ошибку в журнале.

<div class="table-attributes" markdown>

| Элемент | Для чего | Значение | Примечания |
|---|---|---|---|
| `name` | Имя модуля | Текст | Обязателен. Без имени модуль пропускается |
| `type` | Тип модуля | Идентификатор типа | По умолчанию `generic_data` |
| `data` | Значение модуля | Текст или число | Для одного значения |
| `description` | Описание | Текст | |
| `tags` | Теги | Имена через запятую | Назначаются только теги, которые уже существуют |
| `unit` | Единица измерения | Свободный текст | Сохраняется как есть. `_timeticks_` — это значение консоли, а не преобразование сервера |
| `post_process` | Постобработка | Выражение | Допускает запятую как десятичный разделитель |
| `timestamp` | Метка значения | `YYYY-MM-DD HH:MM:SS` | В модуле с `datalist` каждый `<data>` может нести свою метку. В простом модуле используется метка файла |
| `datalist` | Список значений | Блок `<data><value>…</value><timestamp>…</timestamp></data>` | По одной записи на значение. Это способ отправить несколько данных за один цикл |
| `module_interval` | Интервал модуля | Множитель | Умножается на интервал агента. `2` у агента с 300 с — это 600 с |
| `cron_interval` | Интервал в формате cron | Выражение | Заменяет `module_interval` без умножения |
| `crontab` | Выражение cron | Выражение | Если оно корректно, переходит в `cron_interval` |
| `min_warning`, `max_warning` | Порог предупреждения | Число | |
| `min_critical`, `max_critical` | Критический порог | Число | |
| `str_warning`, `str_critical` | Порог для строк | Текст | |
| `min_warning_forced`, `max_warning_forced`, `min_critical_forced`, `max_critical_forced`, `str_warning_forced`, `str_critical_forced` | Форсируют порог, даже если модуль уже существует | Число или текст | Имеют приоритет над своим эквивалентом без `_forced` |
| `status` | Принудительное состояние | `NORMAL`, `WARNING` или `CRITICAL` | Регистр не различается. Если указано распознаваемое значение, пороги не вычисляются |
| `disabled` | Отключает модуль | `0` или `1` | Отключённый модуль не обрабатывает данное |
| `min_ff_event` | Порог FLIP-FLOP | Число | |
| `min_ff_event_normal`, `min_ff_event_warning`, `min_ff_event_critical` | Порог FLIP-FLOP по состоянию | Число | |
| `module_ff_interval` | Интервал FLIP-FLOP | Секунды | |
| `ff_timeout` | Время ожидания FLIP-FLOP | Секунды | |
| `each_ff` | Меняет счётчик в каждом состоянии | `0` или `1` | |
| `ff_type` | Сохраняет счётчики | `0` или `1` | |
| `critical_inverse`, `warning_inverse` | Инвертирует интервал порога | `0` или `1` | |
| `quiet` | Тихий режим | `0` или `1` | |
| `module_group` | Группа модулей | Имя | Должна существовать; иначе игнорируется |
| `custom_id` | Собственный идентификатор | Текст | |
| `critical_instructions`, `warning_instructions`, `unknown_instructions` | Инструкции по состоянию | Текст | |
| `alert_template` | Шаблон оповещения | Имя | Можно повторять. Шаблон должен существовать |
| `module_parent` | Родительский модуль | Имя другого модуля того же агента | Связь применяется после обработки всех модулей |
| `module_parent_unlink` | Разрывает связь | `1` | |
| `extra_data` | Дополнительные данные модуля | Текст | |
| `dynamic_interval`, `dynamic_min`, `dynamic_max`, `dynamic_two_tailed` | Динамическая настройка | Число или `0`/`1` | |

</div>

Любой элемент, которого нет в таблице, не отбрасывается: он сохраняется в
расширенной информации модуля (`extended_info`) в формате `элемент: значение`. Это
позволяет протащить собственные метаданные, не ломая парсер, но не превращает их в
столбцы.

Тип `log4x` — унаследованный: как тип модуля он больше не предлагается и
сохраняется только для интерпретации старых данных. Журналы отправляются блоком
[`log_module`](#журналы-с-log_module).

Два правила создания, которые стоит усвоить:

- Новый модуль создаётся только тогда, когда агент находится в режиме обучения
  (`1`) или в самоотключённом режиме (`2`), либо когда обработка форсирована. Агент
  в обычном режиме (`0`) с несуществующим модулем его не создаёт.
- Существующий модуль обновляет свою конфигурацию только тогда, когда агент
  находится в обучении или самоотключён. В обычном режиме данное обрабатывается,
  но описание, интервал и `extra_data`, которые принёс XML, игнорируются.

## Примеры XML данных

Примеры идут от простого к сложному. Все их можно скопировать в файл и положить в
`data_in`.

### Агент и один модуль

```xml
<?xml version='1.0' encoding='UTF-8'?>
<agent_data agent_name="srv-db-01" description="Base de datos de facturación"
            group="Databases" os_name="Linux" os_version="Rocky Linux 9.4"
            interval="300" version="800" timestamp="2026-12-02 09:15:00"
            address="10.10.4.21">
  <module>
    <name>CPU usage</name>
    <description>Porcentaje de CPU usado</description>
    <type>generic_data</type>
    <data>21</data>
  </module>
</agent_data>
```

### Пороги, единица измерения и теги

```xml
<module>
  <name><![CDATA[Cache memory free]]></name>
  <description><![CDATA[Memoria caché libre]]></description>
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

`module_interval` со значением `2` у агента с интервалом 300 секунд означает, что
модуль вычисляется каждые 600 секунд. Это не две секунды.

### Несколько значений со своей меткой времени

`datalist` отправляет список значений в одном модуле. Каждый `data` может нести
свою метку; если её нет, используется метка файла.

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

### События и пользовательские поля

Блок `events` находится на одном уровне с модулями. Каждое событие — это JSON в
base64 с `data`, `severity` и, необязательно, `custom_data`.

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

Этот base64 в раскодированном виде:

```json
{"data":"Disco /var al 91%","severity":4,"custom_data":{"particion":"/var"}}
```

`severity` использует шкалу событий: `0` обслуживание, `1` информативное, `2`
обычное, `3` предупреждение, `4` критическое, `5` малое и `6` большое. В примере
`4` отмечает событие как критическое. `custom_data` сохраняется как JSON в
событии.

## Другие блоки файла

Dataserver обрабатывает в том же `agent_data` и другие блоки. Не все они доступны
в любой редакции: инвентаризация и обычные модули есть в общедоступной части;
журналы, ловушки, обнаружение и удалённые команды проходят через обработчики
Enterprise.

<div class="table-reference" markdown>

| Блок | Для чего | Форма |
|---|---|---|
| `inventory` | Инвентаризация агента | `<inventory><inventory_module><name>…</name><datalist><data>…</data></datalist></inventory_module></inventory>` |
| `events` | События агента | `<events><event>base64(JSON)</event></events>` |
| `extended_data` | Расширенные данные по категории | `<extended_data><extended_data_module><name>…</name><category>…</category><datalist><data><field name="…">…</field></data></datalist></extended_data_module></extended_data>` |
| `log_module` | Записи журнала | `<log_module><source>…</source><source_type>…</source_type><encoding>base64</encoding><data>base64(…)</data></log_module>`. `source_type`, `encoding` и `metadata` необязательны |
| `trap_data` | Сжатая SNMP-ловушка | `<trap_data>base64(zip)</trap_data>` |
| `discovery` | Результат обнаружения | `<discovery>base64(JSON)</discovery>` |
| `cmd_report` | Ответ удалённой команды | `<cmd_report><cmd_response><cmd_name>…</cmd_name><cmd_key>…</cmd_key><cmd_errorlevel>…</cmd_errorlevel><cmd_stdout>…</cmd_stdout><cmd_stderr>…</cmd_stderr></cmd_response></cmd_report>` |

</div>

Следующие примеры показывают минимальную форму, которую сервер принимает для
каждого блока. Все они идут внутри `<agent_data>`, на одном уровне с `<module>`.

### Инвентаризация с `inventory`

Каждый `inventory_module` несёт имя и список записей. Содержимое каждого `<data>`
определяет модуль инвентаризации; сервер сохраняет его как строку текста.

```xml
<inventory>
  <inventory_module>
    <name><![CDATA[CPU]]></name>
    <datalist>
      <data><![CDATA[modelo=Intel Xeon; nucleos=8]]></data>
      <data><![CDATA[modelo=Intel Xeon; nucleos=16]]></data>
    </datalist>
  </inventory_module>
</inventory>
```

### События с `events`

Каждое событие — это JSON в base64 с `data` (сообщение), `severity` и,
необязательно, `custom_data`. Полный пример, с пользовательскими полями, есть в
разделе [События и пользовательские поля](#события-и-пользовательские-поля).

```xml
<events>
  <event><![CDATA[eyJkYXRhIjoiRGlzY28gL3ZhciBhbCA5MSUiLCJzZXZlcml0eSI6NCwiY3VzdG9tX2RhdGEiOnsicGFydGljaW9uIjoiL3ZhciJ9fQ==]]></event>
</events>
```

### Расширенные данные с `extended_data`

Они группируются по категории и заменяют предыдущее состояние этой категории для
агента: если вы отправите две записи, обе предыдущие исчезнут. Это не история, а
снимок текущего состояния.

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

### Журналы с `log_module`

Модуль типа `log` у EndPoint порождает этот блок сам; плагин может выдавать его
напрямую в той же форме. `source` — имя источника, `source_type` — тип, который
сохраняется с каждой записью (по умолчанию `syslog`), а `data` — сама запись. С
`<encoding>base64</encoding>` сервер декодирует содержимое перед индексацией; без
этого элемента он берёт его как есть. Base64 избавляет от проблем с переносами
строк, кавычками и символами не из ASCII, и именно его используют EndPoints.

```xml
<log_module>
  <source><![CDATA[Syslog]]></source>
  <type><![CDATA[log]]></type>
  <source_type><![CDATA[syslog]]></source_type>
  <encoding>base64</encoding>
  <data><![CDATA[MjAyNi0xMi0wMiAwOToxNTowMSBFUlJPUiBubyBzZSBwdWRvIGFicmlyIGxhIGNvbmV4aW9uIGNvbiBlbCBFUlA=]]></data>
</log_module>
```

Этот base64 в раскодированном виде —
`2026-12-02 09:15:01 ERROR no se pudo abrir la conexion con el ERP`. Настройка
модуля `log` в EndPoint (`module_regexp`, `module_pattern`,
`module_source_type`) описана в
[2.19](../parte-2/2.19-recoleccion-y-monitorizacion-de-logs.md).

### Ловушки с `trap_data`

`trap_data` несёт в base64 ZIP с содержимым ловушки в том виде, в каком его
записывает `snmptrapd`. Сервер распаковывает его и добавляет в файл ловушек
системы. Следующий пример содержит одну строку.

```xml
<trap_data><![CDATA[UEsDBBQAAAAAAOBJgl2cCGZGOgAAADoAAAAIAAAAdHJhcC5sb2dEZWMgIDIgMDk6MTU6MDEgc3J2LWZ3IHNubXB0cmFwZFsxMjM0XTogTGluayBkb3duIG9uIGV0aDAKUEsBAhQDFAAAAAAA4EmCXZwIZkY6AAAAOgAAAAgAAAAAAAAAAAAAAIABAAAAAHRyYXAubG9nUEsFBgAAAAABAAEANgAAAGAAAAAAAA==]]></trap_data>
```

Приём и обработка SNMP-ловушек описаны в
[2.7](../parte-2/2.7-monitorizacion-de-traps-snmp.md).

### Обнаружение с `discovery`

`discovery` несёт в base64 JSON с результатом обнаружения. Блок обрабатывает
Enterprise; в примере — IPAM с сетью DHCP.

```xml
<discovery><![CDATA[eyJpcGFtIjp7ImRoY3AiOnsibmV0d29ya3MiOlt7Im5ldF9hZGRyZXNzIjoiMTkyLjE2OC4xLjAvMjQiLCJmcm9tIjoiMTkyLjE2OC4xLjEwMCIsInRvIjoiMTkyLjE2OC4xLjIwMCIsImxlYXNlcyI6W3siaXAiOiIxOTIuMTY4LjEuMTAxIiwibWFjIjoiNTI6NTQ6MDA6ZGY6Y2U6M2UiLCJob3N0bmFtZSI6InBjLTAxIn1dLCJyZXNlcnZhdGlvbnMiOltdLCJleGNsdXNpb25fcmFuZ2VzIjpbXSwidXNhZ2VfcGVyY2VudCI6IjEwIn1dfX19]]></discovery>
```

Этот base64 в раскодированном виде:

```json
{"ipam":{"dhcp":{"networks":[{"net_address":"192.168.1.0/24","from":"192.168.1.100","to":"192.168.1.200","leases":[{"ip":"192.168.1.101","mac":"52:54:00:df:ce:3e","hostname":"pc-01"}],"reservations":[],"exclusion_ranges":[],"usage_percent":"10"}]}}}
```

Управление IPAM описано в [3.7](../parte-3/3.7-gestion-de-ip-ipam.md).

### Ответы команд с `cmd_report`

Каждый `cmd_response` возвращает результат удалённой команды. `cmd_key`
идентифицирует запуск, а `cmd_errorlevel`, `cmd_stdout` и `cmd_stderr` несут
результат.

```xml
<cmd_report>
  <cmd_response>
    <cmd_name><![CDATA[uptime]]></cmd_name>
    <cmd_key><![CDATA[<ключ запуска>]]></cmd_key>
    <cmd_errorlevel><![CDATA[0]]></cmd_errorlevel>
    <cmd_stdout><![CDATA[ 09:15:01 up 4 days,  2:13,  1 user,  load average: 0.08, 0.03, 0.01]]></cmd_stdout>
    <cmd_stderr><![CDATA[]]></cmd_stderr>
  </cmd_response>
</cmd_report>
```

Удалённое выполнение команд и скриптов описано в
[3.4](../parte-3/3.4-ejecucion-remota-de-scripts-y-comandos.md).

## От файла к серверу данных

Весь путь состоит из четырёх решений, которые меняют результат.

**Доставка.** Агент пишет в `data_in` сервера или отправляет файл через Tentacle,
SSH, FTP либо локальный каталог. Все четыре способа переносят один и тот же файл;
меняются аутентификация и шифрование. У EndPoint буфер XML хранит неудачные
отправки и повторяет их. Всё это описано в
[9.1](../parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md).

**Имя файла.** Сервер читает не любой файл из каталога входа: имя должно
заканчиваться на `.<цифры>.data`, с точкой или подчёркиванием перед цифрами.
Агенты используют `<md5 имени агента>.<epoch>.data`; например,
`38945154f3fd2aeaaf54a81446a5ffea.1796202900.data` для агента `srv-db-01`. Цифры —
это метка времени агента, и она не меняет метку данного: сервер сортирует по дате
изменения. Префикс не обязан совпадать с `agent_name` из XML, но он используется,
чтобы не обрабатывать два файла одного агента одновременно и чтобы считать очередь,
поэтому стоит следовать соглашению агента. Файл с именем `datos.xml` или
`prueba.data` не обработается никогда.

**Разбор.** Сервер пытается прочитать файл дважды, с паузой в две секунды между
попытками. Если не получается, он переименовывает его с суффиксом `_BADXML`,
создаёт событие ошибки и переходит к следующему. Файлы `_BADXML` накапливаются в
каталоге входа и учитываются как таковые в мониторинге сервера.

**Агент.** Если агента нет и `autocreate` равен `0`, файл отбрасывается с ошибкой
в журнале. Если автосоздание включено, нужна корректная группа: та, что приходит в
`group`, или группа по умолчанию сервера. Без группы агента нет. В обычном режиме
(`0`) сервер не обновляет конфигурацию агента; в режиме обучения (`1`) и
самоотключённом (`2`) обновляет, а самоотключённый агент, снова присылающий
данные, реактивируется сам.

**Метка времени.** При `use_xml_timestamp` равном `1` (значение по умолчанию)
решает метка из XML, скорректированная по `timezone_offset`; если XML её не
приносит, берётся дата изменения файла. При `0` метка из XML игнорируется и всегда
используется дата изменения файла. Метка `AUTO` заменяет метку файла временем
сервера на момент обработки. В модуле с `datalist` каждое значение может нести
свою метку, и она соблюдается.

После этого сервер применяет обычный жизненный цикл данного: состояние, пороги,
FLIP-FLOP, оповещения и запись в историю. Настройка очереди (`dataserver_threads`,
`dataserver_smart_queue`, `dataserver_lifo`, `too_many_xml`) описана в
[9.3](../parte-9/9.3-referencia-completa-de-configuracion-del-servidor.md), а
симптомы агента, который не отчитывается, — в
[12.3](../parte-12/12.3-agentes-y-sistemas.md).

## Эквивалент в API v2

В API v2 есть конечная точка, которая делает то же, что XML-файл, но с JSON вместо
XML: `POST /api/v2/monitoring`. Она принимает массив пакетов, и каждый пакет несёт
`agent_data`, `module_data` и те же дополнительные блоки.

| XML | JSON |
|---|---|
| `agent_data` (атрибуты) | `agent_data` (объект) |
| `module` | `module_data[]` |
| `datalist > data` | `module_data[].datalist[]` с `value` и `timestamp` |
| `events > event` | `events[]` с JSON в base64 |
| `inventory > inventory_module` | `inventory_data[]` |
| `log_module` | `log_data[]` |
| `trap_data` | `trap_data` |
| `discovery` | `discovery_data` |
| `cmd_report` | `cmd_data[]` |

У расширенных данных (`extended_data`) эквивалента в API v2 нет: если вы ими
пользуетесь, этот блок по-прежнему идёт через XML.

Аутентификация та же, что и в API v2: `Authorization: Bearer <token>`. Если токена
у вас нет, в [13.1](../parte-13/13.1-primeros-pasos-y-autenticacion.md) объяснено,
как его запросить. Соглашения о страницах, фильтрах и ошибках — в
[13.2](../parte-13/13.2-convenciones-de-la-api.md). Полная справка по конечной
точке — в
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

Есть четыре различия, о которых стоит помнить, прежде чем менять XML на API:

- Пакет проверяется и авторизуется целиком до записи. Один неверно оформленный
  модуль обрушивает весь запрос, а не только этот модуль.
- `agent_name`, `address` и `interval` обязательны. В XML у `interval` есть
  значение по умолчанию; здесь нет.
- Новый агент без `id_group` требует прав на запись поверх *All*. Если агент уже
  существует, используются его реальные группы.
- В `datalist` каждая точка требует `value` и `timestamp`. В XML `timestamp`
  необязателен и наследует метку файла.

API не проходит через парсер XML: она пишет в очередь `tqueue_monitoring_data`,
которую потребляет сервер больших данных. Данное оказывается в тех же таблицах и
в том же конечном формате. Меняется путь: JSON, проверенный консолью, вместо XML,
разобранного сервером.

## Проверка и отладка

Когда данное не появляется, порядок проверки всегда один и тот же.

1. Есть ли файл в `data_in`? Если его нет, проблема в доставке, а не в формате.
   Проверьте настройки передачи агента.
2. Есть ли `_BADXML` с тем же именем? Этот файл не удалось разобрать. Обычная
   причина — `&` без `CDATA`, незакрытый тег или пустой атрибут без кавычек.
3. Что говорит журнал сервера? При `verbosity` равном `10` появляются строки об
   агенте не найденном, модуле без имени, некорректном типе, несуществующей
   группе, отброшенном пользовательском поле и отключённом модуле.
4. Агент существует и в каком он режиме? Агент в обычном режиме игнорирует новую
   конфигурацию из XML. Если вы ожидали создание модулей из файла, агент должен
   быть в режиме обучения или самоотключённом.
5. Модуль существует, но не обновляется? Проверьте, не входит ли он в политику.
   Модули, привязанные к политике, из XML не обновляются.

Чтобы создавать нагрузку и проверять парсер, есть две утилиты в
`pandora_server/util/`: `pandora_xml_count.pl` считает файлы в каталоге, а
`pandora_xml_stress.pl` создаёт нагрузку синтетическими агентами и модулями. Они
помогают воспроизвести проблему объёма, не трогая рабочую среду.

| Симптом | Вероятная причина |
|---|---|
| Агент не создаётся | `autocreate` отключён, группа несуществующая или нет группы по умолчанию |
| Модуль не создаётся | Агент в обычном режиме, тип несуществующий или модуль в политике |
| Данное приходит с датой файла | `use_xml_timestamp` равен `0`, `timestamp` отсутствует или `AUTO` |
| Файл оказывается в `_BADXML` | Неверно оформленный XML или отсутствует `CDATA` |
| Пользовательское поле не появляется | Поле не определено в консоли |
| Событие не регистрируется | Некорректный Base64 или JSON без ключа `data` |
