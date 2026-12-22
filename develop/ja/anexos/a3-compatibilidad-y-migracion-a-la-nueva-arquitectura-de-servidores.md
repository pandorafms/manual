# 新しいサーバーアーキテクチャとの互換性と移行

`Pandora Server` は、特殊化されたサーバー群を 1 つのマルチスレッドアプリケーション
にまとめたものです。それぞれが、自分のスレッド数で自分のタスクキュー（処理す
べきモジュール、スキャンすべきエージェント、評価すべきアラート）を処理します。
この付録では、リモートモニタリングが現在どのように分担されているか、そして
チェックの種類ごとに特殊化されたインスタンスという前世代から何が残っている
のかを説明します。システム上のプロセス数がその分担から導かれるわけではあり
ません。

## なぜサーバーが減ったのか

前世代はより多くの特殊化されたインスタンスを区別していました。ICMP、SNMP、
WMI、リモートプラグイン、リモートインベントリなどです。wiki はモジュールを処理
する前からメモリ消費が高いと述べていますが、各サブタイプがオペレーティングシ
ステムの独立したプロセスに相当するとまでは述べていません。

この変更は複数の種類のチェックを 1 つのサーバーにまとめ、内部のスレッドを増や
します。`networkhpserver` が無効のときは、ネットワークのコンシューマーが WMI
と ICMP を扱えるので、種類ごとに特殊化されたインスタンスは必要ありません。各
チェックは独自の待ち時間を保持します。サーバーをまとめることは、タイムアウト
を同じにすることではありません。

## サーバーの歴史的な一覧

wiki は**前世代の 21 の名称**を列挙しています。これは歴史的な一覧であり、現在の
設定が起動するサーバーの一覧でも、他のバージョンに存在するサーバーの予測でも
ありません。

Data Server · SNMP Console · Syslog Server · Export Server · Sync Server ·
Discovery Server · WEB Server · Network Server · WMI Server · Plugins Server ·
Inventory Server · ICMP Server · SNMP Server · Event Server · Log Server ·
SIEM Server · NetFlow Server（sFlow を含む） · NCM Server ·
Policy Manager Server · WUX Server · MADE Server。

この一覧では、**SNMP Server** は SNMP モジュールのチェックを指し、**SNMP
Console** は traps を受け取っていました。古い名称がそれだけで現在の起動時の
特殊化されたインスタンスと同等になるわけではありません。

## 現在の各サーバーの役割

存在していたサーバー群のうち、現在リモートモニタリングを分担しているのは 3 つ
だけです（EndPoint を持たないエージェント、または外側からも確認される
EndPoint）。

| サーバー | トークン | 実行する内容 |
|---|---|---|
| ネットワーク（`Network Server`） | `networkserver` | TCP、リモートコマンド（SSH とリモート Windows）、WMI、予測モジュール、Web モジュール。`networkhpserver` が明示的に無効な場合は通常の ICMP と SNMP も |
| 高性能ネットワーク（`Network HP Server`） | `networkhpserver` | `fping` によるバッチ ICMP と `pandorafsnmp` によるバッチ SNMP（v1、v2c、v3） |
| Heavy（`Heavy Server`） | `heavyserver` | サーバーのリモートプラグイン、リモートインベントリ、ネットワーク機器の設定管理（[NCM](../parte-3/3.6-gestion-de-configuracion-de-equipos-de-red-ncm.md)）、別の Pandora FMS へのデータのエクスポート |

最初の 2 つの間での ICMP と SNMP の分担は、モジュールごとに管理者が選ぶもので
はありません。高性能ネットワークサーバーが有効（工場出荷時から有効）のとき、
ネットワークサーバーは ICMP と SNMP を譲り、残りを担当します。`networkhpserver`
を明示的に無効にすると、ネットワークサーバーが再び両方をチェックごとに引き受
け、バッチ処理の代わりにシステムのツールを使います。例外は 1 つだけです。再試
行の許容回数（`braa_retries`）を超えるエラーを蓄積した SNMP モジュールは、高性
能サーバーが有効なままであってもネットワークサーバーに落ちます。`fping` や
`braa` がないために高性能サーバーが起動しない場合、そのコンストラクターは
`networkhpserver` を無効にしません。ICMP と SNMP の自動切り替えを済んだものと
してはいけません。分担の詳細は
[ネットワークのモニタリング](../parte-2/2.6-monitorizacion-de-redes.md) にあり
ます。

前のバージョンの一覧にあった 2 つのサーバーは、独自の代替を残さずに消えました。
予測サーバーと Web サーバーです。その機能を引き受けたのは新しいサーバーではな
く、ネットワークサーバー自身です。ネットワークサーバーは実行前にモジュールの
種類を識別し、必要に応じて予測のルーチンまたは Web チェックのルーチンを呼び出
します。別の特殊化されたインスタンスを経由することはありません。

この 3 つに加えて、wiki はマスターに関連するサーバーを説明しています。ノードの
ポリシーマネージャーと、Command Center での移行およびプロビジョニングの自動化
です。ポリシーマネージャーは別個のサーバーではありません。独立したサーバープ
ロセスとしてではなく、コンソール自身から実行されます。Command Center の移行と
プロビジョニングの自動化は、独自のサーバースイッチに依存しています（トークン
`provisioningserver` を
[完全なリファレンス](../parte-9/9.3-referencia-completa-de-configuracion-del-servidor.md#2-サーバーの有効化とスレッド数)
で参照）。同期サーバーは工場出荷時から無効です。起動するには `syncserver` が
有効で `sync_address` が定義されている必要があります。そのコンストラクターは
マスターであることを要求しません。

## 既定で有効になっているサーバー

テンプレートは 5 つのサーバーを有効にし、以下に示す 11 のスイッチを無効のまま
にします。実際の起動は各コンポーネントの要件にも依存します。これらは**テンプ
レート**の値であり、オプションが欠けているときにアナライザーが使う内部の値でも、
製品のすべての機能の網羅的な一覧でもありません（各トークンの
[完全なリファレンス](../parte-9/9.3-referencia-completa-de-configuracion-del-servidor.md#2-サーバーの有効化とスレッド数)
を参照）。

| テンプレートで有効 | テンプレートで無効 |
|---|---|
| データ（`dataserver`） | SNMP コンソール（`snmpconsole`） |
| ネットワーク（`networkserver`） | イベント（`eventserver`） |
| 高性能ネットワーク（`networkhpserver`） | ログ（`logserver`） |
| Heavy（`heavyserver`） | WUX（`wuxserver`） |
| Discovery（`discoveryserver`） | Syslog（`syslogserver`） |
| — | RMM（`rmmserver`） |
| — | アラート（`alertserver`） |
| — | NetFlow（`netflowserver`） |
| — | MADE（`madeserver`） |
| — | SIEM（`siemserver`） |
| — | SIEM イベント（`siemevents`） |

wiki の無効の一覧には **Mainframe Server** が含まれていますが、このテンプレート
のトークンにも、調査したチェックアウトで `Config.pm` が解析するオプションにも、
同等のスイッチはありません。そのため既定値が割り当てられることも、他のコンポ
ーネントに存在しないと推測されることもありません。wiki は前の分担で
**Export Server** を既定で無効と記していましたが、`heavyserver 1` からエクスポ
ートの現在の状態を推測することはできません。

## 廃止されたトークンとその代替

調査したサーバーのパッケージによるインストールは、通常の設定を
`/etc/pandora/pandora_server.conf` に置きます。実行可能ファイルはファイルのパス
を引数として受け取るので、その場所はすべてのインストールで必須ではありません。
有効化やスレッドを変更するには、**自分の**サービスが使っているファイルを編集
してください。

継承されたスイッチは `pandora_server.conf` で引き続き読み込まれますが、現在の
起動経路で古いサーバーをインスタンス化することはありません。古いスレッドのト
ークンも解析されますが、今日その作業を行うサーバーの**スレッドを調整することは
ありません**。各行に示す新しいスレッドのトークンを設定する必要があります。

| 継承されたトークン（有効化 / スレッド） | 現在の機能 | 有効化 / スレッドの代替 |
|---|---|---|
| `predictionserver` / `prediction_threads` | 予測 | `networkserver` / `network_threads` |
| `webserver` / `web_threads` | Web | `networkserver` / `network_threads` |
| `wmiserver` / `wmi_threads` | WMI | `networkserver` / `network_threads` |
| `icmpserver` / `icmp_threads` | ICMP | `networkhpserver` / `networkhpserver_threads`。HP が無効の場合は `networkserver` / `network_threads` |
| `snmpserver` / `snmp_threads` | SNMP | `networkhpserver` / `networkhpserver_threads`。HP が無効の場合、または `braa_retries` を超えた場合は `networkserver` / `network_threads` |
| `pluginserver` / `plugin_threads` | リモートプラグイン | `heavyserver` / `heavyserver_threads` |
| `inventoryserver` / `inventory_threads` | リモートインベントリ | `heavyserver` / `heavyserver_threads` |
| `exportserver` / `export_threads` | エクスポート | `heavyserver` / `heavyserver_threads` |
| `ncmserver` / `ncmserver_threads` | NCM | `heavyserver` / `heavyserver_threads` |

`snmpserver` はさらに、`snmptrapd` の活動を確認するための専用の読み取りを保持
しています。SNMP モジュールの処理を有効にするものではありません。

`reconserver` と `recon_threads` は単純な対応ではなく、別のケースです。Discovery
とは別個のネットワーク認識サーバーはこれまで存在しませんでした。`reconserver`
は今日、Discovery Server 自身のための 2 つ目の電源スイッチであり、`discoveryserver`
の代替です（どちらか一方が有効であれば足ります）。また `recon_threads` は引き
続き効果を持ちます。Discovery が使うスレッド数は `discovery_threads` と
`recon_threads` のうち大きい方で、どちらか一方だけに限られません。効果のない
残骸と考えて、闇雲に触らないようにしてください。

## 短い間隔でのチェック

通常のチェック間隔は 300 秒（5 分）です。Web コンソールのモジュールエディター
では、ICMP の可用性と遅延、および数値と増分値の SNMP に対して 15 秒の間隔が
許可されています。エディターは 15 秒未満の値を拒否し、警告とともに修正します。
同じ検証が、非同期の種類 21、22、23 には 300 秒を、その他のチェック対象の種類
には 60 秒を固定します。これらの最小値を適用する前に Data Server のモジュール
を除外します。これはすべてのモジュールに対する普遍的な禁止でもなく、サーバー
側で同等の検証があることの証明でもありません。

300 秒のしきい値は他に 2 つの挙動にも影響します。

- **不明状態は生成されません。** データを長時間受け取っていないモジュールを不
  明として印付ける定期チェックは、300 秒以上の間隔を要求します。より短い間隔
  では、そのモジュールはこの非活動チェックによって不明には移行しません。
- **データの精度が変わります。** `process_data` は、`module_interval` が 300 秒
  以下のときは数値データを小数点以下 5 桁で整形し、300 秒を超えるときは 1 桁で
  整形します。wiki は逆の順序で説明しています。

## 短い間隔データの圧縮と削除

[履歴](../parte-6/6.5-base-de-datos-de-historico.md) 用のデータベースへの接続
が有効で動作している場合、保守処理は `module_interval` が 0 より大きく 300 秒未
満のモジュールに対して、**7 日間**の期限で `pandora_historydb_smallint` を呼び
出します。フックはそれらのモジュールを選択し、モジュールごとの履歴への移動を呼
び出します。その前にパージと全般の移動が実行されるため、この 7 日間は普遍的な
1 週間の保持を保証するものではなく、履歴への接続がない場合は移動も保証しませ
ん。これは
[パフォーマンス](../parte-9/9.2-referencia-completa-de-configuracion-de-la-consola.md#3-パフォーマンス)
から設定できる期限ではありません。

数値データの履歴への移動では、時間間隔ごとの
[圧縮](../parte-6/6.7-optimizacion-de-la-base-de-datos.md) が適用されることが
あります。テキストデータはこの分岐に入りません。工場出荷時は無効です
（`days_compact=0`）。`step_compact` は工場出荷時で 1 時間あたり `1` サンプルで、
wiki に示された 5 ではありません。Web コンソールでは 1 から 12 の間で設定でき、
ルーチンもその範囲外の値を制限します。圧縮は数値サンプルをモジュールと間隔ごと
にまとめ、平均を計算するか、`_proc` 型の場合はゼロが現れていればゼロを保持しま
す。すべての場合において、保持される 1 時間あたりのサンプル数を正確に約束する
ことと同等ではありません。このオプションは
`セットアップ → システム設定 → パフォーマンス` にあり、他のパージと並んでい
ます。
