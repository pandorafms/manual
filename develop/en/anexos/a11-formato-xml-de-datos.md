# XML data file format

A Pandora FMS agent does not send "data": it sends one XML file per cycle and
per agent. That file is the contract between the agent and the data server, and
everything that reaches the database goes through it. Knowing it is useful to
write an agent plugin, to build your own agent in any language, or to inject
data by hand when there is no agent.

This annex describes the format as the server processes it today. Every
attribute, every element and every default value has been checked against the
data server and the rest of the code.

If you want to push data without writing XML, the v2 API has an equivalent
endpoint that accepts the same content in JSON. It is in
[the equivalent v2 API section](#the-equivalent-v2-api), with its equivalence
table and its example.

## What a data file is

The file is called a "data XML" and has an `agent_data` root. Inside there are
one or more `module` elements and, optionally, additional blocks: inventory,
events, logs, SNMP traps, discovery, extended data and command responses.

The agent writes it to the server input directory
(`/var/spool/pandora/data_in` by default) or sends it over Tentacle, SSH, FTP or
a local directory. The data server queues it, processes it and deletes it.
Everything about the queue, the buffer and the processing order is in
[9.3](../parte-9/9.3-referencia-completa-de-configuracion-del-servidor.md); what
the agent does and how it delivers the file is in
[9.1](../parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md).

One file can carry several modules, and one module can carry several values,
but it always belongs to a single agent. If you have data from two agents, you
have two files.

In the same input directory the server receives other XML files from the product
—servers, IPAM, network maps— with different roots. This annex covers only the
agent one, the one that starts with `agent_data`.

## Header and minimum structure

Every data XML starts with the document declaration and ends with the closing
`agent_data` tag. In between, the modules.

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

The parser is `XML::Simple` with `forcearray` for `module`. That means
attributes and child elements end up in the same structure: `agent_name` is the
same whether it is written as an `agent_data` attribute or as
`<agent_name>srv-db-01</agent_name>`. The canonical form, the one `PluginTools`
and the agents use, is the one in the example: attributes in the header,
elements in the module.

Two details that save trouble:

- Close `agent_data`. Without the closing tag the file is not valid XML and the
  server sets it aside with the `_BADXML` suffix.
- Use `CDATA` for any value that may contain `&`, `<` or line breaks. Module
  names with an unprotected `&` are the most common cause of a rejected file.

Module order does not matter. Attribute order does not matter either, although
keeping a fixed order makes files comparable.

## `agent_data` attributes

The header carries the agent identity. Most of these attributes are only read
when the agent does not exist yet; if it exists and is in normal mode, the
server does not overwrite them.

<div class="table-attributes" markdown>

| Attribute | Purpose | Value | Notes |
|---|---|---|---|
| `agent_name` | Agent name | Text | Required. Without a name, the file is discarded and the event is logged |
| `description` | Agent description | Text | Only used when the agent is created |
| `group` | Agent group, by name | Text | Must exist. If missing, the server default group is used; without a valid group the agent is not created |
| `group_password` | Group password | Text | Required if the group demands it |
| `os_name` | Operating system, by name | Text | Must exist in the database |
| `os_version` | Operating system version | Free text | |
| `interval` | Agent interval | Seconds | Defaults to `300` |
| `version` | Agent version | Text | |
| `timestamp` | File timestamp | `YYYY/MM/DD HH:MM:SS` or `AUTO` | `AUTO` uses the server time |
| `timezone_offset` | Time zone offset | Integer between `-12` and `+12` | A non-numeric value becomes `0`. It is ignored when `use_xml_timestamp` is `0` |
| `address` | Agent address | Comma-separated list | The first one is the main address; the rest are added as alternative addresses |
| `parent_agent_name` | Parent agent | Text | Only applied in learning mode and with `update_parent` enabled |
| `agent_alias` | Agent alias | Text | Defaults to the name |
| `agent_mode` | Working mode | `0` normal, `1` learning, `2` autodisabled | Defaults to `1`. In `0` the server ignores the configuration changes carried by the XML |
| `secondary_groups` | Secondary groups | List by name | Requires Enterprise |
| `custom_id` | Custom identifier | Text | |
| `url_address` | Agent URL | Text | |
| `satellite_server` | Satellite server | Name | Must exist |
| `extra_data` | Additional agent data | Text | Replaces the stored value |
| `custom_fields` | Custom fields | `<custom_fields>` block | The fields must exist beforehand |
| `longitude`, `latitude`, `altitude`, `position_description` | GIS position | Number or text | Only with GIS enabled and `update_gis_data` on the agent |

</div>

Custom fields go in their own block, `<custom_fields>`, with one `<field>` per
field and two elements inside: `<name>` and `<value>`. The data server does not
create fields: if the name does not exist in `tagent_custom_fields`, it is
discarded and logged at high verbosity. Define the field in the console first;
then send its value. There is a complete example in
[Events and custom fields](#events-and-custom-fields).

## Module elements

Each `module` describes a module and carries its data. `name`, `type` and `data`
are the minimum; `type` has a default value, so in practice the name and the
value are enough. The type must exist in the database: a
`generic_data_that_does_not_exist` creates nothing and leaves an error in the
log.

<div class="table-attributes" markdown>

| Element | Purpose | Value | Notes |
|---|---|---|---|
| `name` | Module name | Text | Required. Without a name, the module is skipped |
| `type` | Module type | Type identifier | Defaults to `generic_data` |
| `data` | Module value | Text or number | For a single value |
| `description` | Description | Text | |
| `tags` | Tags | Comma-separated names | Only tags that already exist are assigned |
| `unit` | Unit | Free text | Stored as is. `_timeticks_` is a console value, not a server transformation |
| `post_process` | Post-processing | Expression | Accepts a comma as decimal separator |
| `timestamp` | Value timestamp | `YYYY-MM-DD HH:MM:SS` | In a module with `datalist`, each `<data>` may carry its own. In a simple module the file timestamp is used |
| `datalist` | Value list | `<data><value>…</value><timestamp>…</timestamp></data>` block | One entry per value. It is how several samples are sent in one cycle |
| `module_interval` | Module interval | Multiplier | Multiplied by the agent interval. `2` on a 300 s agent means 600 s |
| `cron_interval` | Interval in cron form | Expression | Replaces `module_interval` without multiplication |
| `crontab` | Cron expression | Expression | If valid, it becomes `cron_interval` |
| `min_warning`, `max_warning` | Warning threshold | Number | |
| `min_critical`, `max_critical` | Critical threshold | Number | |
| `str_warning`, `str_critical` | String thresholds | Text | |
| `min_warning_forced`, `max_warning_forced`, `min_critical_forced`, `max_critical_forced`, `str_warning_forced`, `str_critical_forced` | Force the threshold even if the module exists | Number or text | They take precedence over their non-`_forced` counterpart |
| `status` | Imposed status | `NORMAL`, `WARNING` or `CRITICAL` | Case-insensitive. When a recognised value is supplied, thresholds are not evaluated |
| `disabled` | Disables the module | `0` or `1` | A disabled module does not process the sample |
| `min_ff_event` | FLIP-FLOP threshold | Number | |
| `min_ff_event_normal`, `min_ff_event_warning`, `min_ff_event_critical` | FLIP-FLOP threshold per status | Number | |
| `module_ff_interval` | FLIP-FLOP interval | Seconds | |
| `ff_timeout` | FLIP-FLOP timeout | Seconds | |
| `each_ff` | Change the counter on every status | `0` or `1` | |
| `ff_type` | Keep counters | `0` or `1` | |
| `critical_inverse`, `warning_inverse` | Invert the threshold interval | `0` or `1` | |
| `quiet` | Quiet mode | `0` or `1` | |
| `module_group` | Module group | Name | Must exist; otherwise it is ignored |
| `custom_id` | Custom identifier | Text | |
| `critical_instructions`, `warning_instructions`, `unknown_instructions` | Instructions per status | Text | |
| `alert_template` | Alert template | Name | May be repeated. The template must exist |
| `module_parent` | Parent module | Name of another module on the same agent | The link is applied after all modules are processed |
| `module_parent_unlink` | Removes the link | `1` | |
| `extra_data` | Additional module data | Text | |
| `dynamic_interval`, `dynamic_min`, `dynamic_max`, `dynamic_two_tailed` | Dynamic adjustment | Number or `0`/`1` | |

</div>

Any element not in the table is not discarded: it is stored in the module
extended information (`extended_info`) as `element: value`. That lets you carry
your own metadata without breaking the parser, but it does not turn it into
columns.

The `log4x` type is legacy: it is no longer offered as a module type and is only
kept to interpret old data. Logs are sent with the
[`log_module`](#logs-with-log_module) block.

Two creation rules worth keeping in mind:

- A new module is only created if the agent is in learning mode (`1`) or
  autodisabled (`2`), or if processing is forced. A normal-mode (`0`) agent with
  a module that does not exist will not create it.
- An existing module only updates its configuration when the agent is in
  learning or autodisabled mode. In normal mode the sample is processed, but the
  description, interval and `extra_data` carried by the XML are ignored.

## XML data examples

The examples go from less to more. All of them can be copied into a file and
dropped into `data_in`.

### Agent and one module

```xml
<?xml version='1.0' encoding='UTF-8'?>
<agent_data agent_name="srv-db-01" description="Billing database"
            group="Databases" os_name="Linux" os_version="Rocky Linux 9.4"
            interval="300" version="800" timestamp="2026-12-02 09:15:00"
            address="10.10.4.21">
  <module>
    <name>CPU usage</name>
    <description>CPU usage percentage</description>
    <type>generic_data</type>
    <data>21</data>
  </module>
</agent_data>
```

### Thresholds, unit and tags

```xml
<module>
  <name><![CDATA[Cache memory free]]></name>
  <description><![CDATA[Free cache memory]]></description>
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

`module_interval` set to `2` on a 300-second agent means the module is evaluated
every 600 seconds. It does not mean two seconds.

### Several values with their own timestamp

`datalist` sends a list of values in a single module. Each `data` can carry its
own timestamp; if it does not, the file timestamp is used.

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

### Events and custom fields

The `events` block sits at the same level as the modules. Each event is a
base64-encoded JSON object with `data`, `severity` and, optionally,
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

That base64, decoded, is:

```json
{"data":"Disco /var al 91%","severity":4,"custom_data":{"particion":"/var"}}
```

`severity` follows the event scale: `0` maintenance, `1` informational, `2`
normal, `3` warning, `4` critical, `5` minor and `6` major. In the example, `4`
marks the event as critical. `custom_data` is stored as JSON in the event.

## Other blocks in the file

The data server processes more blocks in the same `agent_data`. Not all of them
are available in every edition: inventory and regular modules belong to the
community part; logs, traps, discovery and remote commands go through
Enterprise hooks.

<div class="table-reference" markdown>

| Block | Purpose | Shape |
|---|---|---|
| `inventory` | Agent inventory | `<inventory><inventory_module><name>…</name><datalist><data>…</data></datalist></inventory_module></inventory>` |
| `events` | Agent events | `<events><event>base64(JSON)</event></events>` |
| `extended_data` | Extended data by category | `<extended_data><extended_data_module><name>…</name><category>…</category><datalist><data><field name="…">…</field></data></datalist></extended_data_module></extended_data>` |
| `log_module` | Log entries | `<log_module><source>…</source><source_type>…</source_type><encoding>base64</encoding><data>base64(…)</data></log_module>`. `source_type`, `encoding` and `metadata` are optional |
| `trap_data` | Compressed SNMP trap | `<trap_data>base64(zip)</trap_data>` |
| `discovery` | Discovery result | `<discovery>base64(JSON)</discovery>` |
| `cmd_report` | Remote command response | `<cmd_report><cmd_response><cmd_name>…</cmd_name><cmd_key>…</cmd_key><cmd_errorlevel>…</cmd_errorlevel><cmd_stdout>…</cmd_stdout><cmd_stderr>…</cmd_stderr></cmd_response></cmd_report>` |

</div>

The following examples show the minimum shape the server accepts for each
block. All of them go inside `<agent_data>`, at the same level as the
`<module>` elements.

### Inventory with `inventory`

Each `inventory_module` carries a name and a list of entries. The content of
each `<data>` is defined by the inventory module; the server stores it as a
text line.

```xml
<inventory>
  <inventory_module>
    <name><![CDATA[CPU]]></name>
    <datalist>
      <data><![CDATA[model=Intel Xeon; cores=8]]></data>
      <data><![CDATA[model=Intel Xeon; cores=16]]></data>
    </datalist>
  </inventory_module>
</inventory>
```

### Events with `events`

Each event is a base64 JSON with `data` (the message), `severity` and, optionally,
`custom_data`. The complete example, with custom fields, is in
[Events and custom fields](#events-and-custom-fields).

```xml
<events>
  <event><![CDATA[eyJkYXRhIjoiRGlzY28gL3ZhciBhbCA5MSUiLCJzZXZlcml0eSI6NCwiY3VzdG9tX2RhdGEiOnsicGFydGljaW9uIjoiL3ZhciJ9fQ==]]></event>
</events>
```

### Extended data with `extended_data`

They are grouped by category and replace the previous state of that category for
the agent: if you send two records, the previous two disappear. It is not a
history; it is a snapshot of the current state.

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

### Logs with `log_module`

An EndPoint module of type `log` generates this block on its own; a plugin can
emit it directly with the same shape. `source` is the source name, `source_type`
the type stored with each entry (default `syslog`) and `data` the entry. With
`<encoding>base64</encoding>` the server decodes the content before indexing it;
without it, it takes it as is. Base64 avoids problems with line breaks, quotes
and non-ASCII characters, and it is what EndPoints use.

```xml
<log_module>
  <source><![CDATA[Syslog]]></source>
  <type><![CDATA[log]]></type>
  <source_type><![CDATA[syslog]]></source_type>
  <encoding>base64</encoding>
  <data><![CDATA[MjAyNi0xMi0wMiAwOToxNTowMSBFUlJPUiBubyBzZSBwdWRvIGFicmlyIGxhIGNvbmV4aW9uIGNvbiBlbCBFUlA=]]></data>
</log_module>
```

That base64, decoded, is
`2026-12-02 09:15:01 ERROR no se pudo abrir la conexion con el ERP`. The `log`
module configuration on the EndPoint (`module_regexp`, `module_pattern`,
`module_source_type`) is in
[2.19](../parte-2/2.19-recoleccion-y-monitorizacion-de-logs.md).

### Traps with `trap_data`

`trap_data` carries, in base64, a ZIP with the trap content as `snmptrapd`
writes it. The server decompresses it and appends it to the system trap file.
The example below contains a single line.

```xml
<trap_data><![CDATA[UEsDBBQAAAAAAOBJgl2cCGZGOgAAADoAAAAIAAAAdHJhcC5sb2dEZWMgIDIgMDk6MTU6MDEgc3J2LWZ3IHNubXB0cmFwZFsxMjM0XTogTGluayBkb3duIG9uIGV0aDAKUEsBAhQDFAAAAAAA4EmCXZwIZkY6AAAAOgAAAAgAAAAAAAAAAAAAAIABAAAAAHRyYXAubG9nUEsFBgAAAAABAAEANgAAAGAAAAAAAA==]]></trap_data>
```

SNMP trap reception and processing is explained in
[2.7](../parte-2/2.7-monitorizacion-de-traps-snmp.md).

### Discovery with `discovery`

`discovery` carries, in base64, a JSON with the discovery result. Enterprise
processes the block; the example is an IPAM with one DHCP network.

```xml
<discovery><![CDATA[eyJpcGFtIjp7ImRoY3AiOnsibmV0d29ya3MiOlt7Im5ldF9hZGRyZXNzIjoiMTkyLjE2OC4xLjAvMjQiLCJmcm9tIjoiMTkyLjE2OC4xLjEwMCIsInRvIjoiMTkyLjE2OC4xLjIwMCIsImxlYXNlcyI6W3siaXAiOiIxOTIuMTY4LjEuMTAxIiwibWFjIjoiNTI6NTQ6MDA6ZGY6Y2U6M2UiLCJob3N0bmFtZSI6InBjLTAxIn1dLCJyZXNlcnZhdGlvbnMiOltdLCJleGNsdXNpb25fcmFuZ2VzIjpbXSwidXNhZ2VfcGVyY2VudCI6IjEwIn1dfX19]]></discovery>
```

That base64, decoded, is:

```json
{"ipam":{"dhcp":{"networks":[{"net_address":"192.168.1.0/24","from":"192.168.1.100","to":"192.168.1.200","leases":[{"ip":"192.168.1.101","mac":"52:54:00:df:ce:3e","hostname":"pc-01"}],"reservations":[],"exclusion_ranges":[],"usage_percent":"10"}]}}}
```

IPAM management is in [3.7](../parte-3/3.7-gestion-de-ip-ipam.md).

### Command responses with `cmd_report`

Each `cmd_response` returns the result of a remote command. `cmd_key` identifies
the execution and `cmd_errorlevel`, `cmd_stdout` and `cmd_stderr` carry the
result.

```xml
<cmd_report>
  <cmd_response>
    <cmd_name><![CDATA[uptime]]></cmd_name>
    <cmd_key><![CDATA[<execution key>]]></cmd_key>
    <cmd_errorlevel><![CDATA[0]]></cmd_errorlevel>
    <cmd_stdout><![CDATA[ 09:15:01 up 4 days,  2:13,  1 user,  load average: 0.08, 0.03, 0.01]]></cmd_stdout>
    <cmd_stderr><![CDATA[]]></cmd_stderr>
  </cmd_response>
</cmd_report>
```

Remote execution of commands and scripts is in
[3.4](../parte-3/3.4-ejecucion-remota-de-scripts-y-comandos.md).

## From the file to the data server

The full path has four decisions that change the result.

**Delivery.** The agent writes to the server `data_in` directory or sends the
file over Tentacle, SSH, FTP or a local directory. All four modes transport the
same file; what changes is authentication and encryption. In an EndPoint, the
XML buffer keeps failed deliveries and retries them. All of that is in
[9.1](../parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md).

**The file name.** The server does not read every file in the input directory:
the name must end in `.<digits>.data`, with a dot or an underscore before the
digits. Agents use `<md5 of the agent name>.<epoch>.data`; for example,
`38945154f3fd2aeaaf54a81446a5ffea.1796202900.data` for the agent `srv-db-01`.
The digits are the agent timestamp and do not change the sample one: the server
sorts by modification time. The prefix does not have to match the `agent_name`
in the XML, but it is used to avoid processing two files from the same agent at
once and to count the queue, so follow the agent convention. A file named
`data.xml` or `test.data` is never processed.

**Parsing.** The server tries to read the file twice, with a two-second wait
between attempts. If it cannot, it renames the file with the `_BADXML` suffix,
raises an error event and moves on to the next one. `_BADXML` files accumulate
in the input directory and are counted as such by server monitoring.

**The agent.** If the agent does not exist and `autocreate` is `0`, the file is
discarded with an error in the log. If autocreation is enabled, a valid group is
required: the one carried by `group`, or the server default group. Without a
group there is no agent. In normal mode (`0`) the server does not update the
agent configuration; in learning (`1`) and autodisabled (`2`) it does, and an
autodisabled agent that sends data again re-enables itself.

**The timestamp.** With `use_xml_timestamp` set to `1` (the default), the XML
timestamp wins, adjusted by `timezone_offset`; if the XML does not carry one,
the file modification time is used. With `0` the XML timestamp is ignored and
the file modification time is always used. The `AUTO` value replaces the file
timestamp with the server time at processing time. In a module with `datalist`,
each value can carry its own timestamp and it is respected.

After that, the server applies the normal data lifecycle: status, thresholds,
FLIP-FLOP, alerts and writing to history. Queue settings
(`dataserver_threads`, `dataserver_smart_queue`, `dataserver_lifo`,
`too_many_xml`) are in
[9.3](../parte-9/9.3-referencia-completa-de-configuracion-del-servidor.md), and
the symptoms of an agent that stops reporting are in
[12.3](../parte-12/12.3-agentes-y-sistemas.md).

## The equivalent v2 API

The v2 API has an endpoint that does the same as the XML file, with JSON instead
of XML: `POST /api/v2/monitoring`. It accepts an array of batches, and each
batch carries `agent_data`, `module_data` and the same additional blocks.

| XML | JSON |
|---|---|
| `agent_data` (attributes) | `agent_data` (object) |
| `module` | `module_data[]` |
| `datalist > data` | `module_data[].datalist[]` with `value` and `timestamp` |
| `events > event` | `events[]` with the base64 JSON |
| `inventory > inventory_module` | `inventory_data[]` |
| `log_module` | `log_data[]` |
| `trap_data` | `trap_data` |
| `discovery` | `discovery_data` |
| `cmd_report` | `cmd_data[]` |

Extended data (`extended_data`) has no equivalent in the v2 API: if you use it,
that block still goes through XML.

Authentication is the standard v2 API one: an `Authorization: Bearer <token>`
header. If you do not have a token,
[13.1](../parte-13/13.1-primeros-pasos-y-autenticacion.md) explains how to get
one. Pagination, filters and error conventions are in
[13.2](../parte-13/13.2-convenciones-de-la-api.md). The full endpoint reference
is in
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

There are four differences worth keeping in mind before switching from XML to
the API:

- The whole batch is validated and authorised before writing. One malformed
  module rejects the entire request, not just that module.
- `agent_name`, `address` and `interval` are required. In XML, `interval` has a
  default value; here it does not.
- A new agent without `id_group` requires write permission on *All*. If the
  agent already exists, its real groups are used.
- In `datalist`, every point requires `value` and `timestamp`. In XML the
  timestamp is optional and inherits the file one.

The API does not go through the XML parser: it writes to the
`tqueue_monitoring_data` queue, which the heavy data server consumes. The sample
ends up in the same tables and in the same final format. What changes is the
path: JSON validated by the console instead of XML parsed by the server.

## Checking and troubleshooting

When a sample does not appear, the checking order is always the same.

1. Is the file in `data_in`? If it is not, the problem is delivery, not format.
   Check the agent transfer configuration.
2. Is there a `_BADXML` file with the same name? That file could not be parsed.
   The usual cause is an unprotected `&`, an unclosed tag or an empty attribute
   without quotes.
3. What does the server log say? With `verbosity` at `10` you see agent not
   found, module without a name, invalid type, nonexistent group, discarded
   custom field and disabled module lines.
4. Does the agent exist, and in which mode? A normal-mode agent ignores the new
   configuration carried by the XML. If you expected the file to create modules,
   the agent must be in learning or autodisabled mode.
5. Does the module exist but does not update? Check whether it belongs to a
   policy. Modules linked to a policy are not updated from the XML.

To count load and test the parser there are two utilities in
`pandora_server/util/`: `pandora_xml_count.pl` counts the files in a directory
and `pandora_xml_stress.pl` generates load with synthetic agents and modules.
They are useful to reproduce a volume problem without touching production.

| Symptom | Likely cause |
|---|---|
| The agent is not created | `autocreate` disabled, nonexistent group or no default group |
| The module is not created | Agent in normal mode, nonexistent type or module in a policy |
| The sample arrives with the file date | `use_xml_timestamp` set to `0`, missing `timestamp` or `AUTO` |
| The file ends up in `_BADXML` | Malformed XML or missing `CDATA` |
| The custom field does not appear | The field is not defined in the console |
| The event is not recorded | Invalid base64 or JSON without the `data` key |
