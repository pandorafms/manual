# AI エージェントのためのドキュメントガイド

## このガイドの使い方

<div class="table-fit" markdown>

| 手順 | 操作 | 場所 |
| --- | --- | --- |
| 1 | `latest` を解決する：`versions.json` を読み、`aliases` リストに `latest` を含む `version` を取る | `https://raw.githubusercontent.com/pandorafms/manual/main/versions.json` |
| 2 | ユーザーの言語の版のインデックスを読む | `https://raw.githubusercontent.com/pandorafms/manual/main/<version>/<lang>/llms.txt` |
| 3 | 選んだ章を開く（インデックスの `.md` パス） | `https://raw.githubusercontent.com/pandorafms/manual/main/<version>/<lang>/<パス>.md` |
| 4 | 章と節をそのタイトルで引用する | — |

</div>

| 言語 | インデックス | 版のルート |
| --- | --- | --- |
| es | `<version>/es/llms.txt` | `<version>/es/` |
| en | `<version>/en/llms.txt` | `<version>/en/` |
| fr | `<version>/fr/llms.txt` | `<version>/fr/` |
| ru | `<version>/ru/llms.txt` | `<version>/ru/` |
| ja | `<version>/ja/llms.txt` | `<version>/ja/` |

## サイトの構成

| 項目 | 詳細 |
| --- | --- |
| 言語 | es（`es/`）、en（`en/`）、fr（`fr/`）、ru（`ru/`）、ja（`ja/`） |
| バージョン | `develop`（日次）、`N`（確定済み・不変）、エイリアス `latest` と `lts` |
| 生の Markdown | 各ページの隣に `<パス>.md` が `<パス>/index.html` と並んでいます |
| 別言語の同じ章 | `es/`、`en/`、`fr/`、`ru/`、`ja/` の下の同じ相対パス |
| 現在の公開場所 | `https://raw.githubusercontent.com/pandorafms/manual/main/`（GitHub）、サーバーが許可すれば `https://pandorafms.com/docs/manual/latest/` |

| パート | パス |
| --- | --- |
| パート 01. クイックスタート | `parte-1/` |
| パート 02. Pandora FMS によるモニタリング | `parte-2/` |
| パート 03. IT 資産管理と自動化 | `parte-3/` |
| パート 04. ユーザーと権限の管理 | `parte-4/` |
| パート 05. モニタリングから価値を引き出す | `parte-5/` |
| パート 06. スケーラビリティと複雑な環境 | `parte-6/` |
| パート 07. セキュリティとモニタリング | `parte-7/` |
| パート 08. Pandora AI | `parte-8/` |
| パート 09. Pandora FMS のその他の高度な機能 | `parte-9/` |
| パート 10. データベース | `parte-10/` |
| パート 11. テクニカル付録 | `anexos/` |
| パート 12. よくある質問（FAQ） | `parte-12/` |
| パート 13. API v2 | `parte-13/` |
| パート 14. 拡張機能 | `parte-14/` |

## 章の一覧

### パート 01. クイックスタート

| 番号 | 章 | パス |
| --- | --- | --- |
| 1.1 | インストール | `parte-1/1.1-instalacion.md` |
| 1.2 | 概要とアーキテクチャ | `parte-1/1.2-introduccion-y-arquitectura.md` |
| 1.3 | バージョンとサポートのポリシー | `parte-1/1.3-versiones-y-estabilidad.md` |
| 1.4 | アップデート | `parte-1/1.4-actualizaciones.md` |
| 1.5 | ライセンス | `parte-1/1.5-licenciamiento.md` |

### パート 02. Pandora FMS によるモニタリング

<div class="table-fit" markdown>

| 番号 | 章 | パス |
| --- | --- | --- |
| 2.1 | EndPoints によるモニタリング | `parte-2/2.1-monitorizacion-con-endpoints.md` |
| 2.2 | 認証情報マネージャー | `parte-2/2.2-gestor-de-credenciales.md` |
| 2.3 | Discovery による自動モニタリングと検出 | `parte-2/2.3-monitorizacion-y-descubrimiento-automatico-con-discovery.md` |
| 2.4 | Host & Devices によるネットワーク検出 | `parte-2/2.4-descubrimiento-de-redes-con-host-y-dispositivos.md` |
| 2.5 | コンソールタスク | `parte-2/2.5-tareas-de-consola.md` |
| 2.6 | ネットワークのモニタリング | `parte-2/2.6-monitorizacion-de-redes.md` |
| 2.7 | SNMP トラップのモニタリング | `parte-2/2.7-monitorizacion-de-traps-snmp.md` |
| 2.8 | NetFlow トラフィックのモニタリング | `parte-2/2.8-monitorizacion-de-trafico-con-netflow.md` |
| 2.9 | コレクション | `parte-2/2.9-colecciones.md` |
| 2.10 | モニタリングポリシー | `parte-2/2.10-politicas-de-monitorizacion.md` |
| 2.11 | 一括操作 | `parte-2/2.11-operaciones-masivas.md` |
| 2.12 | アプリケーションのモニタリング | `parte-2/2.12-monitorizacion-de-aplicaciones.md` |
| 2.13 | コンテナとオーケストレーターのモニタリング | `parte-2/2.13-monitorizacion-de-contenedores-y-orquestadores.md` |
| 2.14 | ユーザーエクスペリエンス（UX）のモニタリング | `parte-2/2.14-monitorizacion-de-experiencia-de-usuario-ux.md` |
| 2.15 | クラウド環境のモニタリング | `parte-2/2.15-monitorizacion-entornos-cloud.md` |
| 2.16 | 仮想化環境のモニタリング | `parte-2/2.16-monitorizacion-entornos-virtualizados.md` |
| 2.17 | IoT のモニタリング | `parte-2/2.17-monitorizacion-iot.md` |
| 2.18 | API のモニタリング | `parte-2/2.18-monitorizacion-de-apis.md` |
| 2.19 | ログの収集とモニタリング | `parte-2/2.19-recoleccion-y-monitorizacion-de-logs.md` |
| 2.20 | モジュールの共通設定 | `parte-2/2.20-configuracion-comun-de-los-modulos.md` |
| 2.21 | エージェントの共通設定 | `parte-2/2.21-configuracion-comun-de-los-agentes.md` |
| 2.22 | Web モニタリング | `parte-2/2.22-monitorizacion-web.md` |

</div>

### パート 03. IT 資産管理と自動化

<div class="table-fit" markdown>

| 番号 | 章 | パス |
| --- | --- | --- |
| 3.1 | インベントリ | `parte-3/3.1-inventario.md` |
| 3.2 | RC によるリモート制御 | `parte-3/3.2-control-remoto-con-rc.md` |
| 3.4 | スクリプトとコマンドのリモート実行 | `parte-3/3.4-ejecucion-remota-de-scripts-y-comandos.md` |
| 3.6 | ネットワーク構成管理（NCM） | `parte-3/3.6-gestion-de-configuracion-de-equipos-de-red-ncm.md` |
| 3.7 | IP アドレス管理（IPAM） | `parte-3/3.7-gestion-de-ip-ipam.md` |
| 3.8 | 計画停止 | `parte-3/3.8-paradas-planificadas.md` |

</div>

### パート 04. ユーザーと権限の管理

<div class="table-fit" markdown>

| 番号 | 章 | パス |
| --- | --- | --- |
| 4.1 | グループ、ユーザー、プロファイル、タグ | `parte-4/4.1-grupos-perfiles-y-tags.md` |
| 4.2 | 外部認証とアクセスの集中化 | `parte-4/4.2-autenticacion-externa-y-centralizacion-de-accesos.md` |
| 4.3 | 高度なセキュリティと可視性（advanced ACL） | `parte-4/4.3-seguridad-y-visibilidad-avanzada-enterprise-acl.md` |
| 4.4 | 命名とタグ付けのベストプラクティス | `parte-4/4.4-buenas-practicas-de-etiquetado-naming-tags.md` |

</div>

### パート 05. モニタリングから価値を引き出す

| 番号 | 章 | パス |
| --- | --- | --- |
| 5.2 | レポートの概要 | `parte-5/5.2-informes.md` |
| 5.2.1 | 動的レポート | `parte-5/5.2.1-informes-dinamicos.md` |
| 5.2.2 | 従来のレポート | `parte-5/5.2.2-informes-heredados.md` |
| 5.2.3 | 従来のレポートの項目タイプ | `parte-5/5.2.3-tipos-de-item-heredados.md` |
| 5.3 | ビジネスとサービスのモニタリング | `parte-5/5.3-monitorizacion-de-negocio-y-servicios.md` |
| 5.4 | 集中イベントコンソール | `parte-5/5.4-consola-de-eventos-centralizada.md` |
| 5.5 | アラートと通知 | `parte-5/5.5-alertas-y-notificaciones.md` |
| 5.7 | ネットワークトポロジーマップ | `parte-5/5.7-mapas-topologicos-de-red.md` |
| 5.8 | インシデント管理 / ITSM | `parte-5/5.8-gestion-de-incidencias-itsm.md` |
| 5.9 | 予測分析とキャパシティプランニング | `parte-5/5.9-analisis-predictivo-y-capacity-planning.md` |
| 5.11 | GIS マップ | `parte-5/5.11-mapas-gis.md` |
| 5.12 | モバイルアプリ | `parte-5/5.12-aplicacion-movil.md` |

### パート 06. スケーラビリティと複雑な環境

<div class="table-fit" markdown>

| 番号 | 章 | パス |
| --- | --- | --- |
| 6.1 | 分散アーキテクチャ | `parte-6/6.1-arquitecturas-distribuidas.md` |
| 6.2 | サテライトサーバー | `parte-6/6.2-servidores-satelite.md` |
| 6.3 | Command Center | `parte-6/6.3-command-center.md` |
| 6.4 | エージェントの自動配布とインストール | `parte-6/6.4-distribucion-e-instalacion-automatica-de-agentes.md` |
| 6.5 | 履歴データベース | `parte-6/6.5-base-de-datos-de-historico.md` |
| 6.7 | データベースの最適化 | `parte-6/6.7-optimizacion-de-la-base-de-datos.md` |
| 6.8 | バックアップと復元 | `parte-6/6.8-backup-y-restore.md` |

</div>

### パート 07. セキュリティとモニタリング

<div class="table-fit" markdown>

| 番号 | 章 | パス |
| --- | --- | --- |
| 7.2 | SIEM | `parte-7/7.2-siem.md` |
| 7.3 | SOAR | `parte-7/7.3-soar.md` |
| 7.4 | 脆弱性分析 | `parte-7/7.4-analisis-de-vulnerabilidades.md` |
| 7.5 | ハードニング | `parte-7/7.5-hardening.md` |
| 7.6 | FIM | `parte-7/7.6-fim.md` |
| 7.7 | セキュリティモニタリング | `parte-7/7.7-monitorizacion-de-seguridad.md` |
| 7.8 | 内部監査 | `parte-7/7.8-auditoria-interna.md` |
| 7.9 | 動的 IoC 連携（MISP）と独自ルールの作成 | `parte-7/7.9-integraciones-dinamicas-de-ioc-misp-y-creacion-de-reglas-propias.md` |
| 7.10 | コンプライアンス: NIS2、ISO 27001、ENS | `parte-7/7.10-compliance-nis2-iso-27001-y-ens.md` |
| 7.11 | セキュアな設定 | `parte-7/7.11-configuracion-segura.md` |

</div>

### パート 08. Pandora AI

| 番号 | 章 | パス |
| --- | --- | --- |
| 8.1 | 概要とインストール | `parte-8/8.1-introduccion-e-instalacion.md` |
| 8.2 | チャットの使い方 | `parte-8/8.2-uso-del-chat.md` |
| 8.3 | タスクの自動化 | `parte-8/8.3-automatizacion-de-tareas.md` |
| 8.4 | セキュリティ | `parte-8/8.4-seguridad.md` |
| 8.5 | 監査 | `parte-8/8.5-auditoria.md` |

### パート 09. Pandora FMS のその他の高度な機能

<div class="table-fit" markdown>

| 番号 | 章 | パス |
| --- | --- | --- |
| 9.1 | EndPoint の全設定リファレンス | `parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md` |
| 9.2 | コンソールの全設定リファレンス | `parte-9/9.2-referencia-completa-de-configuracion-de-la-consola.md` |
| 9.3 | サーバーの全設定リファレンス | `parte-9/9.3-referencia-completa-de-configuracion-del-servidor.md` |
| 9.4 | Tentacle の全リファレンス（サーバーとクライアント） | `parte-9/9.4-referencia-completa-de-tentacle.md` |
| 9.5 | データベースの暗号化 | `parte-9/9.5-cifrado-de-la-base-de-datos.md` |
| 9.6 | クラスターのモニタリング | `parte-9/9.6-monitorizacion-de-clusters.md` |
| 9.7 | Discovery プラグインの作成 | `parte-9/9.7-creacion-de-plugins-de-discovery.md` |
| 9.9 | リモートプラグインの作成 | `parte-9/9.9-creacion-de-plugins-remotos.md` |
| 9.10 | コンソール拡張の作成 | `parte-9/9.10-creacion-de-extensiones-de-consola.md` |
| 9.11 | 管理 CLI（pandora_manage）の全リファレンス | `parte-9/9.11-referencia-completa-del-cli-de-administracion.md` |
| 9.12 | 高度な自動検出: IPMI とカスタム探索タスク | `parte-9/9.12-descubrimiento-automatico-avanzado-ipmi-y-reconocimiento.md` |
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

### パート 10. データベース

| 番号 | 章 | パス |
| --- | --- | --- |
| 10.1 | データベーススキーマ | `parte-10/10.1-esquema-de-la-base-de-datos.md` |
| 10.2 | テーブルリファレンス | `parte-10/10.2-referencia-de-tablas.md` |

### パート 11. テクニカル付録

<div class="table-fit" markdown>

| 番号 | 章 | パス |
| --- | --- | --- |
| A1 | PHP バージョンのアップグレード | `anexos/a1-actualizacion-de-versiones-de-php.md` |
| A2 | 用語集 | `anexos/a2-glosario-de-terminos.md` |
| A3 | 新しいサーバーアーキテクチャとの互換性と移行 | `anexos/a3-compatibilidad-y-migracion-a-la-nueva-arquitectura-de-servidores.md` |
| A4 | カスタムコンポーネントによる SNMP および WMI ウィザードの拡張 | `anexos/a4-ampliar-los-asistentes-snmp-y-wmi-con-componentes-propios.md` |
| A5 | Netflow 用の fprobe の設定 | `anexos/a5-configuracion-de-fprobe-para-netflow.md` |
| A6 | LTS 777 から 800 へのアップグレード | `anexos/a6-actualizacion-de-la-lts-777-a-la-800.md` |
| A7 | AI エージェントのためのドキュメントガイド | `anexos/a7-guia-de-la-documentacion-para-agentes-de-ia.md` |
| A9 | EL10 上の Pandora FMS で SELinux を有効にする | `anexos/a9-selinux-en-rocky-linux-10.md` |
| A10 | OpenSearch クラスター: セキュリティ、HAProxy による負荷分散、データ移行 | `anexos/a10-cluster-opensearch-seguridad-balanceo-y-migracion.md` |
| A11 | XML データファイル形式 | `anexos/a11-formato-xml-de-datos.md` |

</div>

### パート 12. よくある質問（FAQ）

| 番号 | 章 | パス |
| --- | --- | --- |
| 12.1 | この FAQ について | `parte-12/12.1-que-es-este-faq.md` |
| 12.2 | サーバーとデータベース | `parte-12/12.2-servidor-y-base-de-datos.md` |
| 12.3 | エージェントとシステム | `parte-12/12.3-agentes-y-sistemas.md` |
| 12.4 | Web コンソールとライセンス | `parte-12/12.4-consola-web-y-licencias.md` |
| 12.5 | モジュールとネットワーク | `parte-12/12.5-modulos-y-red.md` |
| 12.6 | アラートとイベント | `parte-12/12.6-alertas-y-eventos.md` |
| 12.7 | レポート、ログ、メール | `parte-12/12.7-informes-logs-y-correo.md` |
| 12.8 | 大規模環境 | `parte-12/12.8-entornos-grandes.md` |
| 12.9 | 自動化とプラグイン | `parte-12/12.9-automatizacion-y-plugins.md` |
| 12.10 | 一括操作 | `parte-12/12.10-operaciones-masivas.md` |

### パート 13. API v2

<div class="table-fit" markdown>

| 番号 | 章 | パス |
| --- | --- | --- |
| 13.1 | はじめにと認証 | `parte-13/13.1-primeros-pasos-y-autenticacion.md` |
| 13.2 | API の規約 | `parte-13/13.2-convenciones-de-la-api.md` |
| 13.3 | 使用例 | `parte-13/13.3-ejemplos-de-uso.md` |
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
| 13.5 | API v2 の CLI（pandora-cli） | `parte-13/13.5-cli-de-la-api-v2-pandora-cli.md` |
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

### パート 14. 拡張機能

| 番号 | 章 | パス |
| --- | --- | --- |
| 14.1 | 拡張機能の概要とインストール | `parte-14/14.1-introduccion-e-instalacion-de-extensiones.md` |
| 14.2 | AI Summary | `parte-14/14.2-ai-summary.md` |
| 14.3 | SNMP MIB Browser | `parte-14/14.3-snmp-mib-browser.md` |

## X を探している場合は Y へ

| X を探している場合は | 移動先 |
| --- | --- |
| Pandora FMS をインストールする | [1.1 インストール](../parte-1/1.1-instalacion.md) |
| 新しいバージョンにアップグレードする | [1.4 アップデート](../parte-1/1.4-actualizaciones.md) |
| LTS バージョン、安定性、サポート | [1.3 バージョンとサポートのポリシー](../parte-1/1.3-versiones-y-estabilidad.md) |
| ライセンスとライセンスの制限 | [1.5 ライセンス](../parte-1/1.5-licenciamiento.md) |
| EndPoint でサーバーを監視する | [2.1 EndPoints によるモニタリング](../parte-2/2.1-monitorizacion-con-endpoints.md) |
| ネットワーク上の機器を自動的に検出する | [2.4 Host & Devices によるネットワーク検出](../parte-2/2.4-descubrimiento-de-redes-con-host-y-dispositivos.md) |
| SNMP でネットワーク機器を監視する | [2.6 ネットワークのモニタリング](../parte-2/2.6-monitorizacion-de-redes.md) |
| SNMP トラップを受信する | [2.7 SNMP トラップのモニタリング](../parte-2/2.7-monitorizacion-de-traps-snmp.md) |
| ログを収集して監視する | [2.19 ログの収集とモニタリング](../parte-2/2.19-recoleccion-y-monitorizacion-de-logs.md) |
| モジュールを設定する（間隔、しきい値） | [2.20 モジュールの共通設定](../parte-2/2.20-configuracion-comun-de-los-modulos.md) |
| 同じ設定を多数のエージェントに適用する | [2.10 モニタリングポリシー](../parte-2/2.10-politicas-de-monitorizacion.md) |
| アラートと通知を作成する | [5.5 アラートと通知](../parte-5/5.5-alertas-y-notificaciones.md) |
| イベントを確認して管理する | [5.4 集中イベントコンソール](../parte-5/5.4-consola-de-eventos-centralizada.md) |
| ユーザー、グループ、権限 | [4.1 グループ、ユーザー、プロファイル、タグ](../parte-4/4.1-grupos-perfiles-y-tags.md) |
| LDAP、Active Directory、SAML でサインインする | [4.2 外部認証とアクセスの集中化](../parte-4/4.2-autenticacion-externa-y-centralizacion-de-accesos.md) |
| Pandora FMS を複数のサーバーに分散する | [6.1 分散アーキテクチャ](../parte-6/6.1-arquitecturas-distribuidas.md) |
| 複数のインストールを 1 つのコンソールで管理する | [6.3 Command Center](../parte-6/6.3-command-center.md) |
| データベースを最適化または整理する | [6.7 データベースの最適化](../parte-6/6.7-optimizacion-de-la-base-de-datos.md) |
| バックアップと復元 | [6.8 バックアップと復元](../parte-6/6.8-backup-y-restore.md) |
| セキュリティイベントを収集して相関する（SIEM） | [7.2 SIEM](../parte-7/7.2-siem.md) |
| Pandora AI のチャットを使う | [8.2 チャットの使い方](../parte-8/8.2-uso-del-chat.md) |
| EndPoint 設定ファイルのパラメーター | [9.1 EndPoint の全設定リファレンス](../parte-9/9.1-referencia-completa-de-configuracion-del-endpoint.md) |
| コンソールの設定パラメーター | [9.2 コンソールの全設定リファレンス](../parte-9/9.2-referencia-completa-de-configuracion-de-la-consola.md) |
| サーバーの設定パラメーター | [9.3 サーバーの全設定リファレンス](../parte-9/9.3-referencia-completa-de-configuracion-del-servidor.md) |
| データベースの構造 | [10.1 データベーススキーマ](../parte-10/10.1-esquema-de-la-base-de-datos.md) |
| よくある質問と一般的な問題 | [12.1 この FAQ について](../parte-12/12.1-que-es-este-faq.md) |
| 用語の意味（旧名称を含む） | [A2 用語集](../anexos/a2-glosario-de-terminos.md) |
| LTS 777 から 800 へ移行する | [A6 LTS 777 から 800 へのアップグレード](../anexos/a6-actualizacion-de-la-lts-777-a-la-800.md) |
| スクリプトまたはエージェントから API v2 を呼び出す | [13.1 はじめにと認証](../parte-13/13.1-primeros-pasos-y-autenticacion.md) |
| API v2 のページネーション、フィルター、エラーの理解 | [13.2 API の規約](../parte-13/13.2-convenciones-de-la-api.md) |
| API v2 の呼び出し例 | [13.3 使用例](../parte-13/13.3-ejemplos-de-uso.md) |
| API v2 のエンドポイントを調べる（パラメーター、フィールド、エラー） | [13.4 API v2 endpoint reference](../parte-13/13.4-referencia-de-endpoints/index.md) |

## エージェントが守るべき規約

| ルール | 詳細 |
| --- | --- |
| 用語 | 常に下の表の正規の用語を使う。旧名称と類義語は用語集（[A2](a2-glosario-de-terminos.md)）を参照 |
| コードの識別子 | 翻訳も改名もしない：テーブル、トークン、ファイル、キーはそのまま引用する |
| 統合（プラグイン） | `https://pandorafms.com/docs/integrations/latest/<言語>/` にリンクする。リポジトリは引用しない |
| スクリーンショット | 五つの版すべてでインターフェースは英語 |
| コンソールの API v2 | そのバージョンの正確な仕様は `<consola>/api/v2/swagger.json`、Swagger UI は `<consola>/api/documentation/` にあります。マニュアルのリファレンスは公開版のものです |
| 回答の言語 | ユーザーの言語。その言語の版を開く |

| 正規の用語 |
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

## 検索方法

| 手順 | 操作 |
| --- | --- |
| 1 | 「X を探している場合は Y へ」で質問を探す |
| 2 | なければ版のインデックス（`llms.txt`）をタイトルで検索する |
| 3 | それでも足りなければ版の `search/search_index.<言語>.json` を検索する |
| 4 | 章を開き、そのタイトルで節を特定する |
| 5 | 答えが見つからなければ、その旨を伝える。推測で作らない |

## ドキュメントが扱っていないもの

### 執筆予定の章（内容がないため読まないでください）

| 番号 | 章 |
| --- | --- |
| 3.3 | ソフトウェアの自動配布 |
| 3.5 | システムのパッチ適用 |
| 3.9 | ITSM とのアセット連携 |
| 5.1 | ダッシュボード |
| 5.6 | ビジュアルコンソール |
| 6.6 | セルフプロビジョニングの仕組み |
| 6.9 | 高可用性（HA） |
| 7.1 | Pandora のセキュリティアーキテクチャ |
| 9.8 | ローカルプラグインの作成 |
| 9.13 | Pandora でのトラブルシューティング |
| 9.14 | ボリューム分析と大容量環境向けの設計 |
