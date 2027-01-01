# Pandora FMS — 製品ドキュメント

!!! info "LTS バージョン 777.x または 800.x をお使いですか？"
    これは新しいドキュメントであり、まだ成長を続けています。お使いのバージョンのドキュメントは
    [クラシックマニュアル](https://pandorafms.com/legacy_manual/) にあります。

Pandora FMS はモニタリングプラットフォームです。サーバー、ネットワーク、
アプリケーション、サービスを監視し、何かが正常範囲から外れたときに、エンド
ユーザーが気づく前に警告を発します。そのために、マシン内にインストールされた
**EndPoints**、対象に触れないリモートチェック、ネットワーク上にあるものを自ら
見つける **Discovery**、そして誰にいつ通知するかを決めるイベントと
アラートのエンジンを使います。そのデータの上にダッシュボード、レポート、マップを
重ね、情報が収集する人だけでなく、それを見る人の役に立つようにします。

このドキュメントは製品を扱います。何をインストールし、どのように設定し、各要素が
何をするのかを説明します。ネットワークアーキテクチャのマニュアルでも一般的な
モニタリングのガイドでもありません。Pandora FMS のリファレンスです。

## はじめに

このようなドキュメントを最初から最後まで読む人はいません（それで正解です）。やりたいことを探して、そこから始めてください。

<div class="grid cards" markdown>

-   :material-download:{ .lg .middle } __インストールと保守__

    ---

    ゼロから稼働まで、そしてその状態を保つために。

    - [インストール](parte-1/1.1-instalacion.md)
    - [アップデート](parte-1/1.4-actualizaciones.md)
    - [ライセンス](parte-1/1.5-licenciamiento.md)

-   :material-monitor-dashboard:{ .lg .middle } __モニタリングする__

    ---

    マシンの内側から、またはネットワーク越しに。

    - [EndPoints](parte-2/2.1-monitorizacion-con-endpoints.md)
    - [Discovery](parte-2/2.3-monitorizacion-y-descubrimiento-automatico-con-discovery.md)
    - [ネットワークのモニタリング](parte-2/2.6-monitorizacion-de-redes.md)

-   :material-bell-ring:{ .lg .middle } __気づいて伝える__

    ---

    データだけでは誰にも知らせられません。

    - [イベント](parte-5/5.4-consola-de-eventos-centralizada.md)
    - [アラートと通知](parte-5/5.5-alertas-y-notificaciones.md)
    - [レポート](parte-5/5.2-informes.md)

-   :material-arrow-expand-all:{ .lg .middle } __成長させる__

    ---

    1 台のサーバーでは足りなくなったときに。

    - [分散アーキテクチャ](parte-6/6.1-arquitecturas-distribuidas.md)
    - [サテライトサーバー](parte-6/6.2-servidores-satelite.md)
    - [Command Center](parte-6/6.3-command-center.md)

-   :material-shield-lock:{ .lg .middle } __セキュリティを確保する__

    ---

    監視しているもの、そしてプラットフォーム自体を。

    - [SIEM](parte-7/7.2-siem.md)
    - [脆弱性分析](parte-7/7.4-analisis-de-vulnerabilidades.md)
    - [ハードニング](parte-7/7.5-hardening.md)
    - [セキュアな設定](parte-7/7.11-configuracion-segura.md)

-   :material-api:{ .lg .middle } __自動化と連携__

    ---

    人ではなくマシンにやらせましょう。

    - [スクリプトのリモート実行](parte-3/3.4-ejecucion-remota-de-scripts-y-comandos.md)
    - [Discovery プラグイン](parte-9/9.7-creacion-de-plugins-de-discovery.md)
    - [API v2](parte-13/13.1-primeros-pasos-y-autenticacion.md)
    - [API CLI](parte-13/13.5-cli-de-la-api-v2-pandora-cli.md)

-   :material-lifebuoy:{ .lg .middle } __問題を解決する__

    ---

    誰かがすでに同じ問題と向き合っています。

    - [FAQ](parte-12/12.1-que-es-este-faq.md)
    - [サーバーとデータベース](parte-12/12.2-servidor-y-base-de-datos.md)
    - [エージェントが表示されない](parte-12/12.3-agentes-y-sistemas.md)
    - [アラートが発報しない](parte-12/12.6-alertas-y-eventos.md)

-   :material-book-open-variant:{ .lg .middle } __リファレンスを調べる__

    ---

    正確な値を確認したいときに。

    - [設定リファレンス](parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md)
    - [API リファレンス](parte-13/13.4-referencia-de-endpoints/index.md)
    - [データベースのテーブル](parte-10/10.2-referencia-de-tablas.md)
    - [用語集](anexos/a2-glosario-de-terminos.md)

</div>

## ドキュメントマップ

| パート | 内容 |
|---|---|
| [01. クイックスタート](parte-1/1.1-instalacion.md) | インストール、アーキテクチャ、バージョンとサポートのポリシー、アップデート、ライセンス |
| [02. Pandora FMS によるモニタリング](parte-2/2.1-monitorizacion-con-endpoints.md) | EndPoints、認証情報、Discovery、ネットワーク、SNMP トラップ、NetFlow、コレクション、ポリシー、一括操作、およびドメイン別のモニタリング（アプリケーション、コンテナ、UX、Web、Cloud、仮想化、IoT、API、ログ） |
| [03. IT 資産管理と自動化](parte-3/3.1-inventario.md) | インベントリ、リモート制御、ソフトウェアの配布、スクリプトの実行、パッチ適用、NCM、IPAM、計画停止、ITSM |
| [04. ユーザーと権限の管理](parte-4/4.1-grupos-perfiles-y-tags.md) | グループ、プロファイル、タグ、外部認証、ACL |
| [05. モニタリングから価値を引き出す](parte-5/5.2-informes.md) | ダッシュボード、レポート、サービス、イベント、アラート、ビジュアルコンソール、ネットワークマップと GIS マップ、ITSM、キャパシティプランニング、モバイルアプリ |
| [06. スケーラビリティと複雑な環境](parte-6/6.1-arquitecturas-distribuidas.md) | 分散アーキテクチャ、サテライトサーバー、Command Center、履歴データベース、バックアップ、高可用性 |
| [07. セキュリティとモニタリング](parte-7/7.2-siem.md) | SIEM、SOAR、脆弱性、ハードニング、FIM、監査、コンプライアンス、セキュアな設定 |
| [08. Pandora AI](parte-8/8.1-introduccion-e-instalacion.md) | 概要、インストール、チャットの使い方、スケジュールタスク、セキュリティと監査 |
| [09. Pandora FMS のその他の高度な機能](parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md) | 設定リファレンス（EndPoint、コンソール、サーバー、Tentacle）、暗号化、クラスター、プラグイン、コンソール拡張、管理 CLI、トラブルシューティング、大容量環境向け設計 |
| [10. データベース](parte-10/10.1-esquema-de-la-base-de-datos.md) | データベーススキーマとテーブルの完全なリファレンス |
| [11. テクニカル付録](anexos/a1-actualizacion-de-versiones-de-php.md) | 個別の手順と用語集 |
| [12. よくある質問（FAQ）](parte-12/12.1-que-es-este-faq.md) | よく寄せられる質問を確認し、テーマ別に整理したもの |
| [13. API v2](parte-13/13.1-primeros-pasos-y-autenticacion.md) | 認証、規約、使用例、エンドポイントリファレンス、CLI（pandora-cli） |
| [14. 拡張機能](parte-14/14.1-introduccion-e-instalacion-de-extensiones.md) | コンソール拡張の概要、インストール、使用マニュアル：AI Summary と SNMP MIB Browser |

!!! note "ドキュメントは作成中です"
    すべての章がまだ書き終わっているわけではありません。未完成の章は順次
    追加されます。内容のないページにたどり着いた場合は、後ほどもう一度ご確認ください。
