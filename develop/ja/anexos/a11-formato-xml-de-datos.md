# XML データファイル形式

Pandora FMS のエージェントは「データ」を送信しません。サイクルごと、エージェント
ごとに 1 つの XML ファイルを送信します。このファイルはエージェントとデータ
サーバーの間の契約であり、データベースに届くものはすべてここを通ります。その
形式を知っておくと、エージェントプラグインを書くとき、任意の言語で独自の
エージェントを組み立てるとき、あるいはエージェントがないときに手動でデータを
注入するときに役立ちます。

この付録では、サーバーが現在処理しているとおりの形式を説明します。各属性、
各要素、各デフォルト値は、dataserver とその他のコードに照らして確認済みです。

XML を書かずにデータを入れたい場合は、同じ内容を JSON で受け付ける同等の
エンドポイントが API v2 にあります。[API v2 での同等機能](#api-v2-での同等機能)
の節に、対応表と例とともに記載しています。

## データファイルとは

ファイルは「データ XML」と呼ばれ、ルート要素は `agent_data` です。その中に
1 つまたは複数の `module` があり、さらに任意で追加のブロックが入ります。
インベントリ、イベント、ログ、SNMP トラップ、ディスカバリ、拡張データ、そして
コマンド応答です。

エージェントは、サーバーの入力ディレクトリ（デフォルトでは
`/var/spool/pandora/data_in`）にこれを書き込むか、Tentacle、SSH、FTP、または
ローカルディレクトリ経由で送信します。データサーバーはキューに入れ、処理し、
削除します。キュー、バッファ、処理順序について知っておくべきことは
[9.3](../parte-9/9.3-referencia-completa-de-configuracion-del-servidor.md) に、
エージェントが何をするか、どのように届けるかは
[9.1](../parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md) に
あります。

1 つのファイルに複数のモジュールを含められ、1 つのモジュールに複数の値を入れ
られますが、ファイルは常に 1 つのエージェントに属します。2 つのエージェントの
データがあるなら、ファイルも 2 つです。

同じ入力ディレクトリには、製品の他の XML（サーバー、IPAM、ネットワークマップ）
も異なるルート要素で届きます。この付録で扱うのはエージェントのファイル、
`agent_data` で始まるものだけです。

## ヘッダーと最小構成

すべてのデータ XML は文書宣言で始まり、`agent_data` の終了で終わります。その間
にモジュールが入ります。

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

パーサーは `module` に `forcearray` を指定した `XML::Simple` です。つまり、
属性と子要素は同じ構造に収まります。`agent_name` は、`agent_data` の属性として
書いても `<agent_name>srv-db-01</agent_name>` として書いても同じものです。
`PluginTools` とエージェントが使う正規の形式は、例にあるとおり、ヘッダーに
属性、モジュールに要素を置く形です。

面倒を避けるための細かい点が 2 つあります。

- `agent_data` を閉じてください。終了タグがないとファイルは有効な XML ではなく
  なり、サーバーは接尾辞 `_BADXML` を付けて脇に退けます。
- `&`、`<`、改行を含む可能性のある値には `CDATA` を使ってください。保護されて
  いない `&` を含むモジュール名は、ファイルが拒否される最も一般的な原因です。

モジュールの順序は関係ありません。属性の順序も同様ですが、ファイルを比較できる
よう、決まった順序を保つとよいでしょう。

## `agent_data` の属性

ヘッダーはエージェントの身元を持ちます。これらの属性のほとんどは、エージェント
がまだ存在しないときだけ読み込まれます。エージェントが存在し通常モードにある
場合、サーバーは上書きしません。

<div class="table-attributes" markdown>

| 属性 | 用途 | 値 | 備考 |
|---|---|---|---|
| `agent_name` | エージェント名 | テキスト | 必須。名前がないとファイルは破棄され、ログに残る |
| `description` | エージェントの説明 | テキスト | エージェントの作成時にのみ使われる |
| `group` | エージェントのグループ（名前で指定） | テキスト | 存在している必要がある。なければサーバーのデフォルトグループが使われ、有効なグループがなければエージェントは作成されない |
| `group_password` | グループのパスワード | テキスト | グループが要求する場合に必要 |
| `os_name` | オペレーティングシステム（名前で指定） | テキスト | データベースに存在している必要がある |
| `os_version` | オペレーティングシステムのバージョン | 自由テキスト | |
| `interval` | エージェントの間隔 | 秒 | デフォルトは `300` |
| `version` | エージェントのバージョン | テキスト | |
| `timestamp` | ファイルのタイムスタンプ | `YYYY/MM/DD HH:MM:SS` または `AUTO` | `AUTO` はサーバーの時刻を使う |
| `timezone_offset` | タイムゾーンのずれ | `-12` から `+12` の整数 | 数値でない値は `0` として扱われる。`use_xml_timestamp` が `0` の場合は無効になる |
| `address` | エージェントのアドレス | カンマ区切りのリスト | 最初がメイン。残りは代替アドレスとして追加される |
| `parent_agent_name` | 親エージェント | テキスト | 学習モードで `update_parent` が有効な場合にのみ適用される |
| `agent_alias` | エージェントの別名 | テキスト | デフォルトは同じ名前 |
| `agent_mode` | 動作モード | `0` 通常、`1` 学習、`2` 自己無効 | デフォルトは `1`。`0` の場合、サーバーは XML が持つ設定変更を無視する |
| `secondary_groups` | セカンダリグループ | 名前のリスト | Enterprise が必要 |
| `custom_id` | 独自の識別子 | テキスト | |
| `url_address` | エージェントの URL | テキスト | |
| `satellite_server` | サテライトサーバー | 名前 | 存在している必要がある |
| `extra_data` | エージェントの追加データ | テキスト | 保存されている値を置き換える |
| `custom_fields` | カスタムフィールド | `<custom_fields>` ブロック | フィールドは事前に存在している必要がある |
| `longitude`、`latitude`、`altitude`、`position_description` | GIS の位置 | 数値またはテキスト | GIS が有効で、エージェントに `update_gis_data` がある場合のみ |

</div>

カスタムフィールドは独自のブロック `<custom_fields>` に入り、フィールドごとに
1 つの `<field>` と、その中に `<name>` と `<value>` の 2 つの要素を持ちます。
dataserver はフィールドを作成しません。名前が `tagent_custom_fields` にない場合は
破棄し、詳細度の高いログに記録します。まずコンソールでフィールドを定義し、
次にその値を送信します。完全な例は
[イベントとカスタムフィールド](#イベントとカスタムフィールド) にあります。

## モジュールの要素

各 `module` はモジュールを記述し、そのデータを持ちます。最小限は `name`、`type`、
`data` です。`type` にはデフォルト値があるので、実際には名前と値だけで足ります。
タイプはデータベースに存在している必要があります。`generic_data_que_no_existe`
は何も作成せず、ログにエラーを残します。

<div class="table-attributes" markdown>

| 要素 | 用途 | 値 | 備考 |
|---|---|---|---|
| `name` | モジュール名 | テキスト | 必須。名前がないとモジュールは飛ばされる |
| `type` | モジュールのタイプ | タイプ識別子 | デフォルトは `generic_data` |
| `data` | モジュールの値 | テキストまたは数値 | 単一の値用 |
| `description` | 説明 | テキスト | |
| `tags` | タグ | カンマ区切りの名前 | すでに存在するタグだけが割り当てられる |
| `unit` | 単位 | 自由テキスト | そのまま保存される。`_timeticks_` はコンソールの値であり、サーバーによる変換ではない |
| `post_process` | 後処理 | 式 | 小数点記号としてカンマを使用できる |
| `timestamp` | 値のタイムスタンプ | `YYYY-MM-DD HH:MM:SS` | `datalist` を持つモジュールでは、各 `<data>` が自前のタイムスタンプを持てる。単純なモジュールではファイルのタイムスタンプを使う |
| `datalist` | 値のリスト | `<data><value>…</value><timestamp>…</timestamp></data>` ブロック | 値ごとに 1 エントリ。1 サイクルで複数のデータを送る方法 |
| `module_interval` | モジュールの間隔 | 乗数 | エージェントの間隔に掛けられる。300 秒のエージェントで `2` なら 600 秒 |
| `cron_interval` | cron 形式の間隔 | 式 | 掛けずにそのまま `module_interval` を置き換える |
| `crontab` | cron 式 | 式 | 有効であれば `cron_interval` になる |
| `min_warning`、`max_warning` | 警告しきい値 | 数値 | |
| `min_critical`、`max_critical` | 障害しきい値 | 数値 | |
| `str_warning`、`str_critical` | 文字列用のしきい値 | テキスト | |
| `min_warning_forced`、`max_warning_forced`、`min_critical_forced`、`max_critical_forced`、`str_warning_forced`、`str_critical_forced` | モジュールがすでに存在してもしきい値を強制する | 数値またはテキスト | `_forced` のない同等の項目より優先される |
| `status` | 強制する状態 | `NORMAL`、`WARNING`、`CRITICAL` | 大文字と小文字を区別しない。認識できる値が指定されるとしきい値は評価されない |
| `disabled` | モジュールを無効にする | `0` または `1` | 無効なモジュールはデータを処理しない |
| `min_ff_event` | FLIP-FLOP のしきい値 | 数値 | |
| `min_ff_event_normal`、`min_ff_event_warning`、`min_ff_event_critical` | 状態ごとの FLIP-FLOP のしきい値 | 数値 | |
| `module_ff_interval` | FLIP-FLOP の間隔 | 秒 | |
| `ff_timeout` | FLIP-FLOP のタイムアウト | 秒 | |
| `each_ff` | 状態ごとにカウンタを変える | `0` または `1` | |
| `ff_type` | カウンタを保持する | `0` または `1` | |
| `critical_inverse`、`warning_inverse` | しきい値の範囲を反転する | `0` または `1` | |
| `quiet` | サイレントモード | `0` または `1` | |
| `module_group` | モジュールグループ | 名前 | 存在している必要があり、なければ無視される |
| `custom_id` | 独自の識別子 | テキスト | |
| `critical_instructions`、`warning_instructions`、`unknown_instructions` | 状態ごとの指示 | テキスト | |
| `alert_template` | アラートテンプレート | 名前 | 繰り返し指定できる。テンプレートは存在している必要がある |
| `module_parent` | 親モジュール | 同じエージェントの別モジュールの名前 | 関連付けはすべてのモジュールを処理した後に適用される |
| `module_parent_unlink` | 関連付けを解除する | `1` | |
| `extra_data` | モジュールの追加データ | テキスト | |
| `dynamic_interval`、`dynamic_min`、`dynamic_max`、`dynamic_two_tailed` | 動的調整 | 数値または `0`/`1` | |

</div>

表にない要素も破棄されません。モジュールの拡張情報（`extended_info`）に
`要素: 値` の形式で保存されます。これにより、パーサーを壊さずに独自のメタデータを
持ち回れますが、列になるわけではありません。

タイプ `log4x` は旧来のものです。モジュールのタイプとしてはもう提供されておらず、
古いデータを解釈するためだけに残されています。ログは
[`log_module`](#log_module-によるログ) ブロックで送信します。

押さえておきたい作成のルールが 2 つあります。

- 新しいモジュールが作成されるのは、エージェントが学習モード（`1`）または
  自己無効（`2`）にある場合、あるいは処理が強制されている場合だけです。通常
  モード（`0`）のエージェントは、存在しないモジュールを作成しません。
- 既存のモジュールが設定を更新するのは、エージェントが学習または自己無効の
  場合だけです。通常モードでは、データは処理されますが、XML が持つ説明、間隔、
  `extra_data` は無視されます。

## データ XML の例

例は簡単なものから順に並んでいます。いずれもファイルにコピーして `data_in` に
置けます。

### エージェントと 1 つのモジュール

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

### しきい値、単位、タグ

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

300 秒のエージェントで `module_interval` を `2` にすると、モジュールは 600 秒
ごとに評価されます。2 秒ではありません。

### タイムスタンプ付きの複数の値

`datalist` は 1 つのモジュールで値のリストを送信します。各 `data` は自前の
タイムスタンプを持て、なければファイルのタイムスタンプが使われます。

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

### イベントとカスタムフィールド

`events` ブロックはモジュールと同じ階層に置きます。各イベントは `data`、
`severity`、そして任意で `custom_data` を持つ base64 の JSON です。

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

この base64 をデコードすると次のとおりです。

```json
{"data":"Disco /var al 91%","severity":4,"custom_data":{"particion":"/var"}}
```

`severity` はイベントの尺度を使います。`0` メンテナンス、`1` 情報、`2` 通常、
`3` 警告、`4` 障害、`5` 軽微、`6` 重大です。例では `4` がイベントを障害として
記録します。`custom_data` は JSON としてイベントに保存されます。

## ファイルのその他のブロック

dataserver は同じ `agent_data` 内でさらに多くのブロックを処理します。すべての
ブロックがどのエディションでも使えるわけではありません。インベントリと通常の
モジュールはコミュニティ版に含まれ、ログ、トラップ、ディスカバリ、リモート
コマンドは Enterprise のフックを通ります。

<div class="table-reference" markdown>

| ブロック | 用途 | 形式 |
|---|---|---|
| `inventory` | エージェントのインベントリ | `<inventory><inventory_module><name>…</name><datalist><data>…</data></datalist></inventory_module></inventory>` |
| `events` | エージェントのイベント | `<events><event>base64(JSON)</event></events>` |
| `extended_data` | カテゴリ別の拡張データ | `<extended_data><extended_data_module><name>…</name><category>…</category><datalist><data><field name="…">…</field></data></datalist></extended_data_module></extended_data>` |
| `log_module` | ログのエントリ | `<log_module><source>…</source><source_type>…</source_type><encoding>base64</encoding><data>base64(…)</data></log_module>`。`source_type`、`encoding`、`metadata` は任意 |
| `trap_data` | 圧縮された SNMP トラップ | `<trap_data>base64(zip)</trap_data>` |
| `discovery` | ディスカバリの結果 | `<discovery>base64(JSON)</discovery>` |
| `cmd_report` | リモートコマンドの応答 | `<cmd_report><cmd_response><cmd_name>…</cmd_name><cmd_key>…</cmd_key><cmd_errorlevel>…</cmd_errorlevel><cmd_stdout>…</cmd_stdout><cmd_stderr>…</cmd_stderr></cmd_response></cmd_report>` |

</div>

以下の例は、各ブロックについてサーバーが受け付ける最小の形式を示します。いずれ
も `<agent_data>` の中、`<module>` と同じ階層に置きます。

### `inventory` によるインベントリ

各 `inventory_module` は名前とエントリのリストを持ちます。各 `<data>` の内容は
インベントリモジュールが定義し、サーバーはそれを 1 行のテキストとして保存します。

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

### `events` によるイベント

各イベントは `data`（メッセージ）、`severity`、任意で `custom_data` を持つ
base64 の JSON です。カスタムフィールドを含む完全な例は
[イベントとカスタムフィールド](#イベントとカスタムフィールド) にあります。

```xml
<events>
  <event><![CDATA[eyJkYXRhIjoiRGlzY28gL3ZhciBhbCA5MSUiLCJzZXZlcml0eSI6NCwiY3VzdG9tX2RhdGEiOnsicGFydGljaW9uIjoiL3ZhciJ9fQ==]]></event>
</events>
```

### `extended_data` による拡張データ

カテゴリごとにまとめられ、そのカテゴリのエージェントに対する以前の状態を置き
換えます。2 つのレコードを送ると、以前の 2 つは消えます。履歴ではなく、現在の
状態のスナップショットです。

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

### `log_module` によるログ

EndPoint のタイプ `log` のモジュールはこのブロックを自動で生成します。プラグイン
も同じ形式で直接出力できます。`source` はソースの名前、`source_type` は各エントリ
とともに保存されるタイプ（デフォルトは `syslog`）、`data` はエントリです。
`<encoding>base64</encoding>` があると、サーバーは内容をデコードしてから
インデックスを作成します。この要素がなければそのまま扱います。base64 は改行、
引用符、非 ASCII 文字の問題を避けるもので、EndPoints が使っているのはこれです。

```xml
<log_module>
  <source><![CDATA[Syslog]]></source>
  <type><![CDATA[log]]></type>
  <source_type><![CDATA[syslog]]></source_type>
  <encoding>base64</encoding>
  <data><![CDATA[MjAyNi0xMi0wMiAwOToxNTowMSBFUlJPUiBubyBzZSBwdWRvIGFicmlyIGxhIGNvbmV4aW9uIGNvbiBlbCBFUlA=]]></data>
</log_module>
```

この base64 をデコードすると
`2026-12-02 09:15:01 ERROR no se pudo abrir la conexion con el ERP` です。
EndPoint での `log` モジュールの設定（`module_regexp`、`module_pattern`、
`module_source_type`）は
[2.19](../parte-2/2.19-recoleccion-y-monitorizacion-de-logs.md) にあります。

### `trap_data` によるトラップ

`trap_data` は、`snmptrapd` が書き出すとおりのトラップの内容を ZIP にして base64
で持ちます。サーバーは展開し、システムのトラップファイルに追加します。次の例に
は 1 行だけが入っています。

```xml
<trap_data><![CDATA[UEsDBBQAAAAAAOBJgl2cCGZGOgAAADoAAAAIAAAAdHJhcC5sb2dEZWMgIDIgMDk6MTU6MDEgc3J2LWZ3IHNubXB0cmFwZFsxMjM0XTogTGluayBkb3duIG9uIGV0aDAKUEsBAhQDFAAAAAAA4EmCXZwIZkY6AAAAOgAAAAgAAAAAAAAAAAAAAIABAAAAAHRyYXAubG9nUEsFBgAAAAABAAEANgAAAGAAAAAAAA==]]></trap_data>
```

SNMP トラップの受信と処理は
[2.7](../parte-2/2.7-monitorizacion-de-traps-snmp.md) で説明しています。

### `discovery` によるディスカバリ

`discovery` はディスカバリの結果を JSON にして base64 で持ちます。このブロック
を処理するのは Enterprise です。例は DHCP ネットワークを持つ IPAM です。

```xml
<discovery><![CDATA[eyJpcGFtIjp7ImRoY3AiOnsibmV0d29ya3MiOlt7Im5ldF9hZGRyZXNzIjoiMTkyLjE2OC4xLjAvMjQiLCJmcm9tIjoiMTkyLjE2OC4xLjEwMCIsInRvIjoiMTkyLjE2OC4xLjIwMCIsImxlYXNlcyI6W3siaXAiOiIxOTIuMTY4LjEuMTAxIiwibWFjIjoiNTI6NTQ6MDA6ZGY6Y2U6M2UiLCJob3N0bmFtZSI6InBjLTAxIn1dLCJyZXNlcnZhdGlvbnMiOltdLCJleGNsdXNpb25fcmFuZ2VzIjpbXSwidXNhZ2VfcGVyY2VudCI6IjEwIn1dfX19]]></discovery>
```

この base64 をデコードすると次のとおりです。

```json
{"ipam":{"dhcp":{"networks":[{"net_address":"192.168.1.0/24","from":"192.168.1.100","to":"192.168.1.200","leases":[{"ip":"192.168.1.101","mac":"52:54:00:df:ce:3e","hostname":"pc-01"}],"reservations":[],"exclusion_ranges":[],"usage_percent":"10"}]}}}
```

IPAM の管理は [3.7](../parte-3/3.7-gestion-de-ip-ipam.md) にあります。

### `cmd_report` によるコマンド応答

各 `cmd_response` はリモートコマンドの結果を返します。`cmd_key` が実行を識別し、
`cmd_errorlevel`、`cmd_stdout`、`cmd_stderr` が結果を持ちます。

```xml
<cmd_report>
  <cmd_response>
    <cmd_name><![CDATA[uptime]]></cmd_name>
    <cmd_key><![CDATA[<実行キー>]]></cmd_key>
    <cmd_errorlevel><![CDATA[0]]></cmd_errorlevel>
    <cmd_stdout><![CDATA[ 09:15:01 up 4 days,  2:13,  1 user,  load average: 0.08, 0.03, 0.01]]></cmd_stdout>
    <cmd_stderr><![CDATA[]]></cmd_stderr>
  </cmd_response>
</cmd_report>
```

コマンドとスクリプトのリモート実行は
[3.4](../parte-3/3.4-ejecucion-remota-de-scripts-y-comandos.md) にあります。

## ファイルからデータサーバーまで

全体の流れには、結果を変える 4 つの判断があります。

**送信。** エージェントはサーバーの `data_in` に書き込むか、Tentacle、SSH、FTP、
ローカルディレクトリで送ります。4 つのどれも同じファイルを運び、変わるのは認証
と暗号化です。EndPoint では、XML のバッファが送信に失敗したものを保持して再送
します。詳しくは
[9.1](../parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md) に
あります。

**ファイル名。** サーバーは入力ディレクトリのどのファイルでも読むわけではありません。
名前は `.<数字>.data` で終わっている必要があり、数字の前はピリオドかアンダースコア
です。エージェントは
`<エージェント名の md5>.<epoch>.data` を使います。たとえばエージェント
`srv-db-01` なら
`38945154f3fd2aeaaf54a81446a5ffea.1796202900.data` です。数字はエージェントの
タイムスタンプで、データのタイムスタンプを変えるものではありません。サーバーは
更新日時で並べ替えます。接頭辞は XML の `agent_name` と一致している必要はあり
ませんが、同じエージェントの 2 つのファイルを同時に処理しないため、またキュー
を数えるために使われるので、エージェントの慣習に従うとよいでしょう。
`datos.xml` や `prueba.data` という名前のファイルは決して処理されません。

**パース。** サーバーはファイルを 2 回読もうとし、試行の間に 2 秒待ちます。それ
でも読めない場合は接尾辞 `_BADXML` を付けて名前を変え、エラーイベントを生成して
次に進みます。`_BADXML` ファイルは入力ディレクトリにたまり、サーバーの
モニタリングでもそのように数えられます。

**エージェント。** エージェントがなく `autocreate` が `0` の場合、ファイルは
ログにエラーを残して破棄されます。自動登録が有効な場合は、有効なグループが必要
です。`group` が持つグループか、サーバーのデフォルトグループです。グループが
なければエージェントはできません。通常モード（`0`）ではサーバーはエージェント
の設定を更新しません。学習（`1`）と自己無効（`2`）では更新し、自己無効の
エージェントが再びデータを送ると自動で復帰します。

**タイムスタンプ。** `use_xml_timestamp` が `1`（デフォルト値）の場合、XML の
タイムスタンプが優先され、`timezone_offset` で調整されます。XML にタイムスタンプ
がなければファイルの更新日時を使います。`0` の場合は XML のタイムスタンプを無視
し、常にファイルの更新日時を使います。`AUTO` はファイルのタイムスタンプを、処理
時点のサーバーの時刻に置き換えます。`datalist` を持つモジュールでは各値が自前の
タイムスタンプを持て、それが尊重されます。

その後、サーバーはデータの通常のライフサイクルを適用します。状態、しきい値、
FLIP-FLOP、アラート、ヒストリカルへの書き込みです。キューの設定
（`dataserver_threads`、`dataserver_smart_queue`、`dataserver_lifo`、
`too_many_xml`）は
[9.3](../parte-9/9.3-referencia-completa-de-configuracion-del-servidor.md) に、
報告しないエージェントの症状は
[12.3](../parte-12/12.3-agentes-y-sistemas.md) にあります。

## API v2 での同等機能

API v2 には、XML ファイルと同じことを JSON で行うエンドポイントがあります。
`POST /api/v2/monitoring` です。バッチの配列を受け付け、各バッチは `agent_data`、
`module_data`、そして同じ追加ブロックを持ちます。

| XML | JSON |
|---|---|
| `agent_data`（属性） | `agent_data`（オブジェクト） |
| `module` | `module_data[]` |
| `datalist > data` | `value` と `timestamp` を持つ `module_data[].datalist[]` |
| `events > event` | base64 の JSON を持つ `events[]` |
| `inventory > inventory_module` | `inventory_data[]` |
| `log_module` | `log_data[]` |
| `trap_data` | `trap_data` |
| `discovery` | `discovery_data` |
| `cmd_report` | `cmd_data[]` |

拡張データ（`extended_data`）には API v2 での同等機能がありません。これを使う
場合、そのブロックは XML で送り続けます。

認証は API v2 のものです。`Authorization: Bearer <token>` です。トークンがない
場合の取得方法は
[13.1](../parte-13/13.1-primeros-pasos-y-autenticacion.md) にあります。
ページネーション、フィルタ、エラーの規約は
[13.2](../parte-13/13.2-convenciones-de-la-api.md) にあります。エンドポイントの
完全なリファレンスは
[13.4](../parte-13/13.4-referencia-de-endpoints/bulk-operations-and-data.md#post-monitoring)
にあります。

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

XML を API に置き換える前に押さえておきたい違いが 4 つあります。

- バッチは書き込む前に全体が検証され、認可されます。形式の誤ったモジュールが
  1 つあると、そのモジュールだけでなくリクエスト全体が失敗します。
- `agent_name`、`address`、`interval` は必須です。XML では `interval` に
  デフォルト値がありますが、ここにはありません。
- `id_group` のない新しいエージェントには、*All* への書き込み権限が必要です。
  エージェントがすでに存在する場合は、実際のグループが使われます。
- `datalist` では各ポイントに `value` と `timestamp` が必要です。XML では
  `timestamp` は任意で、ファイルのタイムスタンプを引き継ぎます。

API は XML のパーサーを通りません。`tqueue_monitoring_data` キューに書き込み、
それをヘビーデータサーバーが消費します。データは同じテーブルに、同じ最終形式で
届きます。変わるのは経路です。サーバーがパースする XML の代わりに、コンソールが
検証する JSON になります。

## 確認とデバッグ

データが表示されないとき、確認の順序はいつも同じです。

1. ファイルは `data_in` にあるか。なければ問題は形式ではなく送信にあります。
   エージェントの転送設定を見直してください。
2. 同じ名前の `_BADXML` はあるか。そのファイルはパースできていません。よくある
   原因は、`CDATA` のない `&`、閉じられていないタグ、引用符のない空の属性です。
3. サーバーのログには何と出ているか。`verbosity` が `10` のとき、エージェント
   が見つからない、名前のないモジュール、無効なタイプ、存在しないグループ、
   破棄されたカスタムフィールド、無効なモジュールといった行が現れます。
4. エージェントは存在するか、どのモードか。通常モードのエージェントは XML の
   新しい設定を無視します。ファイルからモジュールを作成するつもりなら、エージェント
   は学習モードか自己無効でなければなりません。
5. モジュールは存在するが更新されない場合は。ポリシーに入っていないか確認して
   ください。ポリシーに関連付けられたモジュールは、XML からは更新されません。

負荷をかけてパーサーを試すためのユーティリティが `pandora_server/util/` に 2 つ
あります。`pandora_xml_count.pl` はディレクトリ内のファイルを数え、
`pandora_xml_stress.pl` は合成のエージェントとモジュールで負荷を作ります。
本番に触れずにボリュームの問題を再現するのに役立ちます。

| 症状 | 考えられる原因 |
|---|---|
| エージェントが作成されない | `autocreate` が無効、グループが存在しない、またはデフォルトグループがない |
| モジュールが作成されない | エージェントが通常モード、タイプが存在しない、またはモジュールがポリシー内にある |
| データがファイルの日付で届く | `use_xml_timestamp` が `0`、`timestamp` がない、または `AUTO` |
| ファイルが `_BADXML` になる | XML が不正、または `CDATA` がない |
| カスタムフィールドが現れない | フィールドがコンソールで定義されていない |
| イベントが記録されない | Base64 が無効、または `data` キーのない JSON |
