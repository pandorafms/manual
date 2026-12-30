# Formato XML de datos

Un agente de Pandora FMS no envía «datos»: envía un fichero XML por ciclo y por
agente. Ese fichero es el contrato entre el agente y el servidor de datos, y
todo lo que llega a la base de datos pasa por ahí. Conocerlo sirve para escribir
un plugin de agente, para montar un agente propio en cualquier lenguaje o para
inyectar datos a mano cuando no hay agente.

Este anexo describe el formato tal y como lo procesa hoy el servidor. Cada
atributo, cada elemento y cada valor por defecto se ha comprobado contra el
dataserver y el resto del código.

Si lo que buscas es meter datos sin escribir XML, la API v2 tiene un endpoint
equivalente que acepta el mismo contenido en JSON. Está en
[la sección de la API v2 equivalente](#la-api-v2-equivalente), con su tabla de
equivalencia y su ejemplo.

## Qué es un fichero de datos

El fichero se llama «XML de datos» y tiene una raíz `agent_data`. Dentro van
uno o varios `module`, y opcionalmente bloques adicionales: inventario,
eventos, logs, traps SNMP, descubrimiento, datos extendidos y respuestas de
comando.

El agente lo escribe en el directorio de entrada del servidor
(`/var/spool/pandora/data_in` por defecto) o lo envía por Tentacle, SSH, FTP o
directorio local. El servidor de datos lo pone en cola, lo procesa y lo borra.
Todo lo que hay que saber sobre la cola, el búfer y el orden de procesado está
en [9.3](../parte-9/9.3-referencia-completa-de-configuracion-del-servidor.md);
lo que hace el agente y cómo lo entrega, en
[9.1](../parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md).

Un fichero puede llevar varios módulos y un módulo puede llevar varios valores,
pero siempre pertenece a un único agente. Si tienes datos de dos agentes,
tienes dos ficheros.

En el mismo directorio de entrada el servidor recibe otros XML del producto
—servidores, IPAM, mapas de red— con raíces distintas. Este anexo cubre solo el
de agentes, el que empieza por `agent_data`.

## La cabecera y la estructura mínima

Todo XML de datos empieza con la declaración de documento y termina con el
cierre de `agent_data`. Entre medias, los módulos.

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

El parser es `XML::Simple` con `forcearray` para `module`. Eso significa que
los atributos y los elementos hijos acaban en la misma estructura: `agent_name`
es lo mismo escrito como atributo de `agent_data` que como
`<agent_name>srv-db-01</agent_name>`. La forma canónica, la que usan
`PluginTools` y los agentes, es la del ejemplo: atributos en la cabecera,
elementos en el módulo.

Dos detalles que ahorran disgustos:

- Cierra `agent_data`. Sin el cierre, el fichero no es XML válido y el servidor
  lo aparta con el sufijo `_BADXML`.
- Usa `CDATA` en cualquier valor que pueda llevar `&`, `<` o saltos de línea.
  Los nombres de módulo con `&` sin proteger son la causa más común de fichero
  rechazado.

El orden de los módulos no importa. El orden de los atributos tampoco, aunque
conviene mantener un orden fijo para que los ficheros se puedan comparar.

## Atributos de `agent_data`

La cabecera lleva la identidad del agente. La mayoría de estos atributos solo
se leen cuando el agente todavía no existe; si existe y está en modo normal, el
servidor no los sobrescribe.

<div class="table-attributes" markdown>

| Atributo | Para qué | Valor | Notas |
|---|---|---|---|
| `agent_name` | Nombre del agente | Texto | Obligatorio. Sin nombre, el fichero se descarta y queda en el log |
| `description` | Descripción del agente | Texto | Solo se usa al crear el agente |
| `group` | Grupo del agente, por nombre | Texto | Debe existir. Si falta, se usa el grupo por defecto del servidor; sin grupo válido no se crea el agente |
| `group_password` | Contraseña del grupo | Texto | Necesaria si el grupo la exige |
| `os_name` | Sistema operativo, por nombre | Texto | Debe existir en la base de datos |
| `os_version` | Versión del sistema operativo | Texto libre | |
| `interval` | Intervalo del agente | Segundos | Por defecto `300` |
| `version` | Versión del agente | Texto | |
| `timestamp` | Marca del fichero | `YYYY/MM/DD HH:MM:SS` o `AUTO` | `AUTO` usa la hora del servidor |
| `timezone_offset` | Desfase horario | Entero entre `-12` y `+12` | Un valor no numérico vale `0`. Se anula si `use_xml_timestamp` es `0` |
| `address` | Dirección del agente | Lista separada por comas | La primera es la principal; las demás se añaden como direcciones alternativas |
| `parent_agent_name` | Agente padre | Texto | Solo se aplica en modo aprendizaje y con `update_parent` activo |
| `agent_alias` | Alias del agente | Texto | Por defecto, el mismo nombre |
| `agent_mode` | Modo de trabajo | `0` normal, `1` aprendizaje, `2` autodeshabilitado | Por defecto `1`. En `0` el servidor ignora los cambios de configuración que traiga el XML |
| `secondary_groups` | Grupos secundarios | Lista por nombre | Requiere Enterprise |
| `custom_id` | Identificador propio | Texto | |
| `url_address` | URL del agente | Texto | |
| `satellite_server` | Servidor satélite | Nombre | Debe existir |
| `extra_data` | Dato adicional del agente | Texto | Sustituye el valor guardado |
| `custom_fields` | Campos personalizados | Bloque `<custom_fields>` | Los campos deben existir de antemano |
| `longitude`, `latitude`, `altitude`, `position_description` | Posición GIS | Número o texto | Solo con GIS activo y `update_gis_data` en el agente |

</div>

Los campos personalizados van en su propio bloque, `<custom_fields>`, con un
`<field>` por campo y dos elementos dentro: `<name>` y `<value>`. El dataserver
no crea campos: si el nombre no existe en `tagent_custom_fields`, lo descarta y
lo anota en el log con verbosidad alta. Primero se define el campo en la consola;
después se envía su valor. Hay un ejemplo completo en
[Eventos y campos personalizados](#eventos-y-campos-personalizados).

## Elementos de un módulo

Cada `module` describe un módulo y trae su dato. `name`, `type` y `data` son lo
mínimo; `type` tiene valor por defecto, así que en la práctica bastan el nombre
y el valor. El tipo tiene que existir en la base de datos: un
`generic_data_que_no_existe` no crea nada y deja un error en el log.

<div class="table-attributes" markdown>

| Elemento | Para qué | Valor | Notas |
|---|---|---|---|
| `name` | Nombre del módulo | Texto | Obligatorio. Sin nombre, el módulo se salta |
| `type` | Tipo de módulo | Identificador de tipo | Por defecto `generic_data` |
| `data` | Valor del módulo | Texto o número | Para un solo valor |
| `description` | Descripción | Texto | |
| `tags` | Etiquetas | Nombres separados por comas | Solo se asignan las etiquetas que ya existen |
| `unit` | Unidad | Texto libre | Se guarda tal cual. `_timeticks_` es un valor de la consola, no una transformación del servidor |
| `post_process` | Posprocesado | Expresión | Admite coma como separador decimal |
| `timestamp` | Marca del valor | `YYYY-MM-DD HH:MM:SS` | En un módulo con `datalist`, cada `<data>` puede llevar la suya. En un módulo simple se usa la marca del fichero |
| `datalist` | Lista de valores | Bloque `<data><value>…</value><timestamp>…</timestamp></data>` | Una entrada por valor. Es la forma de enviar varios datos en un ciclo |
| `module_interval` | Intervalo del módulo | Multiplicador | Se multiplica por el intervalo del agente. `2` en un agente de 300 s son 600 s |
| `cron_interval` | Intervalo en formato cron | Expresión | Sustituye a `module_interval` sin multiplicar |
| `crontab` | Expresión cron | Expresión | Si es válida, pasa a `cron_interval` |
| `min_warning`, `max_warning` | Umbral de aviso | Número | |
| `min_critical`, `max_critical` | Umbral crítico | Número | |
| `str_warning`, `str_critical` | Umbral para cadenas | Texto | |
| `min_warning_forced`, `max_warning_forced`, `min_critical_forced`, `max_critical_forced`, `str_warning_forced`, `str_critical_forced` | Fuerzan el umbral aunque el módulo ya exista | Número o texto | Tienen prioridad sobre su equivalente sin `_forced` |
| `status` | Estado impuesto | `NORMAL`, `WARNING` o `CRITICAL` | No distingue mayúsculas. Si se indica un valor reconocido, los umbrales no se evalúan |
| `disabled` | Deshabilita el módulo | `0` o `1` | Un módulo deshabilitado no procesa el dato |
| `min_ff_event` | Umbral de FLIP-FLOP | Número | |
| `min_ff_event_normal`, `min_ff_event_warning`, `min_ff_event_critical` | Umbral de FLIP-FLOP por estado | Número | |
| `module_ff_interval` | Intervalo de FLIP-FLOP | Segundos | |
| `ff_timeout` | Tiempo de espera de FLIP-FLOP | Segundos | |
| `each_ff` | Cambia el contador en cada estado | `0` o `1` | |
| `ff_type` | Conserva contadores | `0` o `1` | |
| `critical_inverse`, `warning_inverse` | Invierte el intervalo del umbral | `0` o `1` | |
| `quiet` | Modo silencioso | `0` o `1` | |
| `module_group` | Grupo de módulos | Nombre | Debe existir; si no, se ignora |
| `custom_id` | Identificador propio | Texto | |
| `critical_instructions`, `warning_instructions`, `unknown_instructions` | Instrucciones por estado | Texto | |
| `alert_template` | Plantilla de alerta | Nombre | Se puede repetir. La plantilla debe existir |
| `module_parent` | Módulo padre | Nombre de otro módulo del mismo agente | El enlace se aplica después de procesar todos los módulos |
| `module_parent_unlink` | Deshace el enlace | `1` | |
| `extra_data` | Dato adicional del módulo | Texto | |
| `dynamic_interval`, `dynamic_min`, `dynamic_max`, `dynamic_two_tailed` | Ajuste dinámico | Número o `0`/`1` | |

</div>

Cualquier elemento que no esté en la tabla no se descarta: se guarda en la
información extendida del módulo (`extended_info`) con el formato
`elemento: valor`. Eso permite arrastrar metadatos propios sin romper el
parser, pero no los convierte en columnas.

El tipo `log4x` es heredado: ya no se ofrece como tipo de módulo y solo se
conserva para interpretar datos antiguos. Los logs se envían con el bloque
[`log_module`](#logs-con-log_module).

Dos reglas de creación que conviene tener claras:

- Un módulo nuevo solo se crea si el agente está en modo aprendizaje (`1`) o
  autodeshabilitado (`2`), o si el procesado viene forzado. Un agente en modo
  normal (`0`) con un módulo que no existe no lo crea.
- Un módulo existente solo actualiza su configuración cuando el agente está en
  aprendizaje o autodeshabilitado. Si está en modo normal, el dato se procesa
  pero la descripción, el intervalo y el `extra_data` que traiga el XML se
  ignoran.

## Ejemplos de XML de datos

Los ejemplos van de menos a más. Todos se pueden copiar en un fichero y dejar
caer en `data_in`.

### Agente y un módulo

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

### Umbrales, unidad y etiquetas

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

`module_interval` a `2` en un agente de 300 segundos significa que el módulo se
evalúa cada 600 segundos. No son dos segundos.

### Varios valores con su marca de tiempo

`datalist` envía una lista de valores en un solo módulo. Cada `data` puede
llevar su propia marca; si no la lleva, se usa la del fichero.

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

### Eventos y campos personalizados

El bloque `events` va al mismo nivel que los módulos. Cada evento es un JSON en
base64 con `data`, `severity` y, opcionalmente, `custom_data`.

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

Ese base64, decodificado, es:

```json
{"data":"Disco /var al 91%","severity":4,"custom_data":{"particion":"/var"}}
```

`severity` usa la escala de eventos: `0` mantenimiento, `1` informativo, `2`
normal, `3` aviso, `4` crítico, `5` menor y `6` mayor. En el ejemplo, `4` marca
el evento como crítico. El `custom_data` se guarda como JSON en el evento.

## Otros bloques del fichero

El dataserver procesa más bloques en el mismo `agent_data`. No todos están
disponibles en cualquier edición: el inventario y los módulos normales están en
la parte comunitaria; los logs, los traps, el descubrimiento y los comandos
remotos pasan por ganchos de Enterprise.

<div class="table-reference" markdown>

| Bloque | Para qué | Forma |
|---|---|---|
| `inventory` | Inventario del agente | `<inventory><inventory_module><name>…</name><datalist><data>…</data></datalist></inventory_module></inventory>` |
| `events` | Eventos del agente | `<events><event>base64(JSON)</event></events>` |
| `extended_data` | Datos extendidos por categoría | `<extended_data><extended_data_module><name>…</name><category>…</category><datalist><data><field name="…">…</field></data></datalist></extended_data_module></extended_data>` |
| `log_module` | Entradas de log | `<log_module><source>…</source><source_type>…</source_type><encoding>base64</encoding><data>base64(…)</data></log_module>`. `source_type`, `encoding` y `metadata` son opcionales |
| `trap_data` | Trap SNMP comprimida | `<trap_data>base64(zip)</trap_data>` |
| `discovery` | Resultado de descubrimiento | `<discovery>base64(JSON)</discovery>` |
| `cmd_report` | Respuesta de un comando remoto | `<cmd_report><cmd_response><cmd_name>…</cmd_name><cmd_key>…</cmd_key><cmd_errorlevel>…</cmd_errorlevel><cmd_stdout>…</cmd_stdout><cmd_stderr>…</cmd_stderr></cmd_response></cmd_report>` |

</div>

Los ejemplos siguientes muestran la forma mínima que acepta el servidor para
cada bloque. Todos van dentro de `<agent_data>`, al mismo nivel que los
`<module>`.

### Inventario con `inventory`

Cada `inventory_module` lleva un nombre y una lista de entradas. El contenido de
cada `<data>` lo define el módulo de inventario; el servidor lo guarda como una
línea de texto.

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

### Eventos con `events`

Cada evento es un JSON en base64 con `data` (el mensaje), `severity` y,
opcionalmente, `custom_data`. El ejemplo completo, con campos personalizados,
está en [Eventos y campos personalizados](#eventos-y-campos-personalizados).

```xml
<events>
  <event><![CDATA[eyJkYXRhIjoiRGlzY28gL3ZhciBhbCA5MSUiLCJzZXZlcml0eSI6NCwiY3VzdG9tX2RhdGEiOnsicGFydGljaW9uIjoiL3ZhciJ9fQ==]]></event>
</events>
```

### Datos extendidos con `extended_data`

Se agrupan por categoría y sustituyen el estado anterior de esa categoría para el
agente: si envías dos registros, los dos anteriores desaparecen. No es un
histórico; es una foto del estado actual.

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

### Logs con `log_module`

Un módulo de tipo `log` del EndPoint genera este bloque solo; un plugin puede
emitirlo directamente con la misma forma. `source` es el nombre del origen,
`source_type` el tipo que se guarda con cada entrada (por defecto `syslog`) y
`data` la entrada. Con `<encoding>base64</encoding>` el servidor decodifica el
contenido antes de indexarlo; sin ese elemento, lo toma tal cual. El base64
evita problemas con saltos de línea, comillas y caracteres no ASCII, y es lo que
usan los EndPoints.

```xml
<log_module>
  <source><![CDATA[Syslog]]></source>
  <type><![CDATA[log]]></type>
  <source_type><![CDATA[syslog]]></source_type>
  <encoding>base64</encoding>
  <data><![CDATA[MjAyNi0xMi0wMiAwOToxNTowMSBFUlJPUiBubyBzZSBwdWRvIGFicmlyIGxhIGNvbmV4aW9uIGNvbiBlbCBFUlA=]]></data>
</log_module>
```

Ese base64 decodificado es
`2026-12-02 09:15:01 ERROR no se pudo abrir la conexion con el ERP`. La
configuración del módulo `log` en el EndPoint (`module_regexp`,
`module_pattern`, `module_source_type`) está en
[2.19](../parte-2/2.19-recoleccion-y-monitorizacion-de-logs.md).

### Traps con `trap_data`

`trap_data` lleva en base64 un ZIP con el contenido del trap tal y como lo
escribe `snmptrapd`. El servidor lo descomprime y lo añade al fichero de traps
del sistema. El ejemplo siguiente contiene una sola línea.

```xml
<trap_data><![CDATA[UEsDBBQAAAAAAOBJgl2cCGZGOgAAADoAAAAIAAAAdHJhcC5sb2dEZWMgIDIgMDk6MTU6MDEgc3J2LWZ3IHNubXB0cmFwZFsxMjM0XTogTGluayBkb3duIG9uIGV0aDAKUEsBAhQDFAAAAAAA4EmCXZwIZkY6AAAAOgAAAAgAAAAAAAAAAAAAAIABAAAAAHRyYXAubG9nUEsFBgAAAAABAAEANgAAAGAAAAAAAA==]]></trap_data>
```

La recepción y el procesado de traps SNMP se explican en
[2.7](../parte-2/2.7-monitorizacion-de-traps-snmp.md).

### Descubrimiento con `discovery`

`discovery` lleva en base64 un JSON con el resultado del descubrimiento. El
bloque lo procesa Enterprise; el ejemplo es un IPAM con una red DHCP.

```xml
<discovery><![CDATA[eyJpcGFtIjp7ImRoY3AiOnsibmV0d29ya3MiOlt7Im5ldF9hZGRyZXNzIjoiMTkyLjE2OC4xLjAvMjQiLCJmcm9tIjoiMTkyLjE2OC4xLjEwMCIsInRvIjoiMTkyLjE2OC4xLjIwMCIsImxlYXNlcyI6W3siaXAiOiIxOTIuMTY4LjEuMTAxIiwibWFjIjoiNTI6NTQ6MDA6ZGY6Y2U6M2UiLCJob3N0bmFtZSI6InBjLTAxIn1dLCJyZXNlcnZhdGlvbnMiOltdLCJleGNsdXNpb25fcmFuZ2VzIjpbXSwidXNhZ2VfcGVyY2VudCI6IjEwIn1dfX19]]></discovery>
```

Ese base64 decodificado es:

```json
{"ipam":{"dhcp":{"networks":[{"net_address":"192.168.1.0/24","from":"192.168.1.100","to":"192.168.1.200","leases":[{"ip":"192.168.1.101","mac":"52:54:00:df:ce:3e","hostname":"pc-01"}],"reservations":[],"exclusion_ranges":[],"usage_percent":"10"}]}}}
```

La gestión de IPAM está en [3.7](../parte-3/3.7-gestion-de-ip-ipam.md).

### Respuestas de comando con `cmd_report`

Cada `cmd_response` devuelve el resultado de un comando remoto. `cmd_key`
identifica la ejecución y `cmd_errorlevel`, `cmd_stdout` y `cmd_stderr` llevan
el resultado.

```xml
<cmd_report>
  <cmd_response>
    <cmd_name><![CDATA[uptime]]></cmd_name>
    <cmd_key><![CDATA[<clave de la ejecución>]]></cmd_key>
    <cmd_errorlevel><![CDATA[0]]></cmd_errorlevel>
    <cmd_stdout><![CDATA[ 09:15:01 up 4 days,  2:13,  1 user,  load average: 0.08, 0.03, 0.01]]></cmd_stdout>
    <cmd_stderr><![CDATA[]]></cmd_stderr>
  </cmd_response>
</cmd_report>
```

La ejecución remota de comandos y scripts está en
[3.4](../parte-3/3.4-ejecucion-remota-de-scripts-y-comandos.md).

## Del fichero al servidor de datos

El recorrido completo tiene cuatro decisiones que cambian el resultado.

**La entrega.** El agente escribe en `data_in` del servidor o lo manda por
Tentacle, SSH, FTP o directorio local. Los cuatro modos transportan el mismo
fichero; lo que cambia es la autenticación y el cifrado. En un EndPoint, el
búfer de XML guarda los envíos fallidos y los reintenta. Todo eso está en
[9.1](../parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md).

**El nombre del fichero.** El servidor no lee cualquier fichero del directorio
de entrada: el nombre tiene que acabar en `.<dígitos>.data`, con un punto o un
guion bajo antes de los dígitos. Los agentes usan
`<md5 del nombre del agente>.<epoch>.data`; por ejemplo,
`38945154f3fd2aeaaf54a81446a5ffea.1796202900.data` para el agente
`srv-db-01`. Los dígitos son la marca de tiempo del agente y no cambian la del
dato: el servidor ordena por fecha de modificación. El prefijo no tiene que
coincidir con el `agent_name` del XML, pero se usa para no procesar dos
ficheros del mismo agente a la vez y para contar la cola, así que conviene
seguir la convención del agente. Un fichero llamado `datos.xml` o `prueba.data`
no se procesa nunca.

**El parseo.** El servidor intenta leer el fichero dos veces, con dos segundos
de espera entre intentos. Si no lo consigue, lo renombra con el sufijo
`_BADXML`, genera un evento de error y sigue con el siguiente. Los ficheros
`_BADXML` se acumulan en el directorio de entrada y cuentan como tales en la
monitorización del servidor.

**El agente.** Si el agente no existe y `autocreate` está a `0`, el fichero se
descarta con un error en el log. Si la autocreación está activa, hace falta un
grupo válido: el que traiga `group`, o el grupo por defecto del servidor. Sin
grupo no hay agente. En modo normal (`0`) el servidor no actualiza la
configuración del agente; en aprendizaje (`1`) y autodeshabilitado (`2`) sí, y
un agente autodeshabilitado que vuelve a enviar datos se reactiva solo.

**La marca de tiempo.** Con `use_xml_timestamp` a `1` (valor por defecto) manda
la marca del XML, ajustada por `timezone_offset`; si el XML no la trae, se usa
la fecha de modificación del fichero. Con `0` se ignora la marca del XML y se
usa siempre la fecha de modificación del fichero. La marca `AUTO` sustituye la
del fichero por la hora del servidor en el momento de procesar. En un módulo con
`datalist`, cada valor puede llevar su propia marca y se respeta.

Después, el servidor aplica el ciclo de vida normal del dato: estado, umbrales,
FLIP-FLOP, alertas y escritura en el histórico. La configuración de la cola
(`dataserver_threads`, `dataserver_smart_queue`, `dataserver_lifo`,
`too_many_xml`) está en
[9.3](../parte-9/9.3-referencia-completa-de-configuracion-del-servidor.md), y
los síntomas de un agente que no reporta, en
[12.3](../parte-12/12.3-agentes-y-sistemas.md).

## La API v2 equivalente

La API v2 tiene un endpoint que hace lo mismo que el fichero XML, con JSON en
lugar de XML: `POST /api/v2/monitoring`. Acepta un array de lotes y cada lote
lleva `agent_data`, `module_data` y los mismos bloques adicionales.

| XML | JSON |
|---|---|
| `agent_data` (atributos) | `agent_data` (objeto) |
| `module` | `module_data[]` |
| `datalist > data` | `module_data[].datalist[]` con `value` y `timestamp` |
| `events > event` | `events[]` con el JSON en base64 |
| `inventory > inventory_module` | `inventory_data[]` |
| `log_module` | `log_data[]` |
| `trap_data` | `trap_data` |
| `discovery` | `discovery_data` |
| `cmd_report` | `cmd_data[]` |

Los datos extendidos (`extended_data`) no tienen equivalente en la API v2: si
los usas, ese bloque sigue yendo por XML.

La autenticación es la de la API v2: un `Authorization: Bearer <token>`. Si no
tienes token, en [13.1](../parte-13/13.1-primeros-pasos-y-autenticacion.md)
está cómo pedirlo. Las convenciones de paginación, filtros y errores, en
[13.2](../parte-13/13.2-convenciones-de-la-api.md). La referencia completa del
endpoint, en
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

Hay cuatro diferencias que conviene tener presentes antes de cambiar el XML por
la API:

- El lote se valida y se autoriza entero antes de escribir. Un módulo mal
  formado tumba la petición completa, no solo ese módulo.
- `agent_name`, `address` e `interval` son obligatorios. En el XML, `interval`
  tiene valor por defecto; aquí no.
- Un agente nuevo sin `id_group` exige permiso de escritura sobre *All*. Si el
  agente ya existe, se usan sus grupos reales.
- En `datalist`, cada punto necesita `value` y `timestamp`. En el XML el
  `timestamp` es opcional y hereda el del fichero.

La API no pasa por el parser de XML: escribe en la cola
`tqueue_monitoring_data`, que consume el servidor de datos pesados. El dato
acaba en las mismas tablas y con el mismo formato final. Lo que cambia es el
camino: JSON validado por la consola en lugar de XML parseado por el servidor.

## Comprobar y depurar

Cuando un dato no aparece, el orden de comprobación es siempre el mismo.

1. ¿Está el fichero en `data_in`? Si no está, el problema es de entrega, no de
   formato. Revisa la configuración de transferencia del agente.
2. ¿Hay un `_BADXML` con el mismo nombre? Ese fichero no se pudo parsear. La
   causa habitual es un `&` sin `CDATA`, una etiqueta sin cerrar o un atributo
   vacío sin comillas.
3. ¿Qué dice el log del servidor? Con `verbosity` a `10` aparecen las líneas de
   agente no encontrado, módulo sin nombre, tipo inválido, grupo inexistente,
   campo personalizado descartado y módulo deshabilitado.
4. ¿El agente existe y en qué modo está? Un agente en modo normal ignora la
   configuración nueva del XML. Si esperabas crear módulos desde el fichero, el
   agente tiene que estar en aprendizaje o autodeshabilitado.
5. ¿El módulo existe pero no se actualiza? Comprueba si está en una política.
   Los módulos enlazados a una política no se actualizan desde el XML.

Para contar carga y probar el parser hay dos utilidades en
`pandora_server/util/`: `pandora_xml_count.pl` cuenta los ficheros de un
directorio y `pandora_xml_stress.pl` genera carga con agentes y módulos
sintéticos. Sirven para reproducir un problema de volumen sin tocar producción.

| Síntoma | Causa probable |
|---|---|
| El agente no se crea | `autocreate` desactivado, grupo inexistente o sin grupo por defecto |
| El módulo no se crea | Agente en modo normal, tipo inexistente o módulo en política |
| El dato llega con la fecha del fichero | `use_xml_timestamp` a `0`, `timestamp` ausente o `AUTO` |
| El fichero acaba en `_BADXML` | XML mal formado o `CDATA` ausente |
| El campo personalizado no aparece | El campo no está definido en la consola |
| El evento no se registra | Base64 inválido o JSON sin la clave `data` |
