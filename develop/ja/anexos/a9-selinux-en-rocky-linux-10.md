# EL10 上の Pandora FMS で SELinux を有効にする

## 始める前に

EL10 に Pandora FMS をインストールすると、SELinux は無効になります。この付録では、
途中でコンソールを使えなくすることなく、SELinux を強制モード（`enforcing`）に
移行する方法を説明します。まず許可モードで有効にし、Pandora FMS に必要なものを
宣言し、それから初めてブロックを開始します。この順序を守ってください。逆の順序でも
可能ですが、その場合に問題を知らせてくれるのは電話です。

手順は、Pandora FMS 800.6 の ISO でインストールした Rocky Linux 10.2 で、
コンソール、サーバー、データベースを同じマシンに置いた構成で検証しました。
Enterprise Linux 8 と 9 は対象外です。

| 要件 | 詳細 |
|---|---|
| システム | Pandora FMS をインストール済みの Rocky Linux または RHEL 10。検証は 800.6 の ISO でインストールした Rocky Linux 10.2 で実施。 |
| アクセス | `root` ユーザーと、起動時に対応が必要になった場合に備えたマシンのコンソール（物理またはハイパーバイザー）へのアクセス。 |
| ツール | `semanage`（`policycoreutils-python-utils`）、`checkmodule`（`checkpolicy`）、`semodule_package` と `semodule`（`policycoreutils`）、`ausearch`（`audit`）。 |
| 再起動 | 2 回以上。最初の再起動ではファイルシステム全体の再ラベル付けが行われ、所要時間はファイル数によって変わります。 |
| バックアップ | 開始前に取得したマシンのバックアップまたはスナップショット。 |

次の機能は、SELinux の強制モードでは検証していません。Warp Update、Discovery の
タスクと `.disco` パッケージ、実機に対する WMI ウィザード、プラグインの
アップロード、高可用性、別のマシン上のデータベース、SIEM、リモートエージェント、
外部 SMTP サーバーへのメール送信です。これらのいずれかを使用している場合は、
その機能を動かしたまま数日間は許可モードで運用し、拒否の記録を確認してから
強制モードに移行してください。

開始時の状態とツールを確認します。

```sh
getenforce
cat /proc/cmdline
rpm -q policycoreutils-python-utils checkpolicy policycoreutils audit
```

`rpm` が不足しているパッケージを示した場合は、`dnf install` でインストールします。
`/proc/cmdline` に `selinux=0` が含まれている場合（ISO からインストールすると
この状態になります）、SELinux はカーネルの起動時点で無効になっており、
`/etc/selinux/config` の編集だけでは不十分です。

## 許可モードで SELinux を有効にする

許可モードの SELinux は何もブロックせず、ブロックしたはずの操作を記録するだけです。
起動パラメーターから `selinux=0` を削除し、設定で許可モードを指定し、再ラベル付けを
予約して再起動します。

```bash
grubby --update-kernel ALL --remove-args selinux
sed -i "s/^SELINUX=.*/SELINUX=permissive/" /etc/selinux/config
fixfiles -F onboot
systemctl reboot
```

再ラベル付けが必要なのは、SELinux が無効な間に作成されたファイルに本来のラベルが
付いていないためです。処理中はマシンを停止しないでください。起動したら状態を
確認します。

```sh
sestatus
```

出力に `SELinux status: enabled` と `Current mode: permissive` が表示される必要が
あります。

## ブール値

ブール値はポリシーのスイッチです。ルールを書かずに、あらかじめ用意された許可を
有効にします。Pandora FMS には次の 5 つが必要です。

| ブール値 | Web サーバーに許可する操作 | Pandora FMS での用途 |
|---|---|---|
| `httpd_can_network_connect_db` | ネットワーク経由でデータベースサーバーに接続する。 | コンソールからデータベースへのアクセス。 |
| `httpd_can_network_connect` | 任意のポートへの外向きのネットワーク接続を開く。 | コンソールからの外向き HTTPS 接続、QuickShell への接続（ポート 8080）、`nmap` など Web から起動するツール。 |
| `httpd_can_sendmail` | メールを送信する。 | コンソールからのメール送信。 |
| `httpd_tmp_exec` | 一時ファイルを実行する。 | WMI クライアント（`pandorawmic`）と、`pandora_gotty` 1.0 パッケージを使用するバージョンの QuickShell プロセス。どちらも `/tmp` に展開され、そこから実行されます。 |
| `httpd_execmem` | 書き込みと実行の両方が可能なメモリを使用する。 | PDF を生成するときの Chromium。これがないと生成に失敗します。 |

恒久的に有効にします。

```bash
setsebool -P httpd_can_network_connect_db=on httpd_can_network_connect=on httpd_can_sendmail=on httpd_tmp_exec=on httpd_execmem=on
```

いずれも Web サーバーに許可される操作の範囲を広げます。特に `httpd_execmem` と
`httpd_tmp_exec` は、コード実行に対する保護を緩めます。これは、それらに依存する
機能を使うための代償です。

## ファイルコンテキスト

コンテキストは、各ファイルが何であるか、したがって誰が操作できるかを示すラベルです。
`semanage fcontext` はルールをポリシーに保存し、`restorecon` はそれを適用します。
一方、`chcon` は何も保存せずにファイルのラベルを変更します。その効果は次の再ラベル
付けまでしか続かず、それはたいてい、何を変更したか誰も覚えていない頃にやって
きます。

| パス | タイプ | 理由 |
|---|---|---|
| `/var/www/html/pandora_console` | `httpd_sys_rw_content_t` | コンソールは自身のディレクトリツリー内に書き込みます。 |
| `/var/spool/pandora/data_in` | `httpd_sys_rw_content_t` | コンソールが書き込むコレクションとリモート設定。 |
| `.../extras/pandora_netflow_wrapper.sh` | `bin_t` | コンソールが NetFlow データの照会時に実行します。 |
| `/var/log/pandora` | `httpd_log_t` | Web から読み取れる Pandora FMS のログ。 |
| `/usr/share/httpd/.ssh` | `httpd_sys_rw_content_t` | QuickShell が SSH の既知のホストの鍵を保存します。 |

ルールを宣言して適用します。

```bash
semanage fcontext -a -t httpd_sys_rw_content_t '/var/www/html/pandora_console(/.*)?'
semanage fcontext -a -t httpd_sys_rw_content_t '/var/spool/pandora/data_in(/.*)?'
semanage fcontext -a -t bin_t '/var/www/html/pandora_console/extras/pandora_netflow_wrapper\.sh'
semanage fcontext -a -t httpd_log_t '/var/log/pandora(/.*)?'
restorecon -R /var/www/html/pandora_console /var/spool/pandora/data_in /var/log/pandora

install -d -o apache -g apache -m 700 /usr/share/httpd/.ssh
semanage fcontext -a -t httpd_sys_rw_content_t '/usr/share/httpd/\.ssh(/.*)?'
restorecon -R /usr/share/httpd/.ssh
```

`semanage` がルールは定義済みだと応答した場合は、そのコマンドを `-a` の代わりに
`-m` で再実行します。コンソールまたは `data_in` ディレクトリが別のパスにある場合は、
すべてのコマンドでパスを変更してください。

## Pandora FMS のポリシーモジュール

ブール値とコンテキストで対応できないものは、専用の小さなモジュールにまとめます。
1 分で全体を読める長さです。どのモジュールでも、インストール前にはまさにそうして
読むべきです。

モジュールのソースコードを作成します。

```bash
cat > /root/pandora_fms.te <<'EOF'
module pandora_fms 1.0;

require {
    type httpd_t;
    type ptmx_t;
    type devpts_t;
    type logrotate_t;
    type httpd_sys_rw_content_t;
    class chr_file { getattr ioctl open read write };
    class icmp_socket { create getopt setopt read write };
    class file { create getattr ioctl open read rename setattr unlink write };
    class dir { add_name remove_name write };
}

# QuickShell: the web terminal allocates a pseudo-terminal.
allow httpd_t ptmx_t:chr_file { getattr ioctl open read write };
allow httpd_t devpts_t:chr_file { getattr ioctl open read write };

# ping run from the console.
allow httpd_t self:icmp_socket { create getopt setopt read write };

# logrotate rotates the console logs kept inside the web tree.
allow logrotate_t httpd_sys_rw_content_t:file { create getattr ioctl open read rename setattr unlink write };
allow logrotate_t httpd_sys_rw_content_t:dir { add_name remove_name write };
EOF
```

コンパイルしてインストールします。

```bash
cd /root
checkmodule -M -m -o pandora_fms.mod pandora_fms.te
semodule_package -o pandora_fms.pp -m pandora_fms.mod
semodule -i pandora_fms.pp
```

| ルール | 削除した場合 |
|---|---|
| `ptmx_t` と `devpts_t` | QuickShell の Web ターミナルを開けません。 |
| `icmp_socket` | コンソールから起動した `ping` が動作しなくなります。 |
| `logrotate_t` | コンソールのログがローテーションされません。 |

これらの機能のいずれかを使わない場合は、コンパイル前にそのルールを、不要になった
`require` のタイプとクラスとともに削除できます。モジュールは
`semodule -r pandora_fms` でアンインストールします。

## 強制モードへの移行と確認

すべての設定を適用したら、マシンを許可モードのままにして普段の機能を使用し、
次の節で説明する方法で拒否の記録を確認します。新しい拒否が現れなくなったら、
強制モードを設定して再起動します。

```bash
sed -i "s/^SELINUX=.*/SELINUX=enforcing/" /etc/selinux/config
systemctl reboot
```

起動したら、モードとサービスを確認します。

```sh
getenforce
systemctl --failed
```

`getenforce` は `Enforcing` と応答し、新たに失敗したサービスがないことが必要です。
続いて、次のうち使用している機能を確認します。

| 機能 | 確認方法 |
|---|---|
| コンソール | ログインし、普段使うメニューを一通り開く。 |
| コレクションとリモート設定 | 変更を保存し、`data_in` のファイルが更新されることを確認する。 |
| メール | テストメールを送信し、届くことを確認する。 |
| ネットワークツール | コンソールから `ping`、`nmap`、`traceroute` を実行する。 |
| PDF | レポートを PDF で生成する。 |
| NetFlow | 最近のフローデータを含むビューを開く。 |
| SNMP トラップ | テスト用のトラップを送信し、コンソールで確認する。 |
| QuickShell | Web ターミナルを開く。 |
| ログのローテーション | 次回の定期ローテーション後に、`ausearch -m AVC -c logrotate -ts today -i` で拒否が表示されないことを確認する。 |

問題が発生し、すぐにサービスを復旧する必要がある場合は、`setenforce 0` で次の
再起動まで許可モードに戻せます。変更を維持するには、`/etc/selinux/config` に
`SELINUX=permissive` と記述します。SELinux を再び無効にする必要はありません。

## 拒否の診断

問題を再現し、最近の拒否を検索します。

```sh
ausearch -m AVC,USER_AVC -ts recent -i
```

各エントリーには、プロセス（`comm`）、ソースコンテキスト（`scontext`）、ターゲット
コンテキスト（`tcontext`）、オブジェクトのクラス、拒否された権限が示されます。
ルールを書く前に、最も手軽に確認できる原因を除外してください。誤ったラベル
（`restorecon -Rnv <パス>` で変更される内容を確認できます）、またはその権限を
すでに用意しているブール値です。

問題が発生しているのに拒否が表示されない場合は、`dontaudit` ルールによって
隠されている可能性があります。一時的に表示させます。

```sh
semodule -DB
```

問題を再現し、拒否をもう一度検索してから、再び非表示にします。

```sh
semodule -B
```

`audit2allow` は、拒否の記録からモジュールのコードを生成します。

```sh
ausearch -m AVC,USER_AVC -ts recent | audit2allow -m mymodule > mymodule.te
```

これは下書きであり、判決ではありません。内容を読み、実際に動作しない機能に対応する
ルールだけを残してください。監査ログ全体を `audit2allow` に渡して結果を
インストールすると、正当な利用もそれ以外のすべても、同じ勤勉さで許可されます。
「掃除」のために監査ログを削除しないでください。何が起きたかを示す唯一の証拠です。

次の拒否は検証中に発生しましたが、確認した機能への影響は見られず、モジュールでは
許可していません。

| プロセス | 拒否されたアクセス |
|---|---|
| Chromium（`chromium-browse`、`ThreadPool*` スレッド） | `nsfs`（`systemd-detect-virt` からも発生）、ファイルの監視（`watch`）、D-Bus、`sysctl_fs`、`dri`、UDP、`/proc` 内の自身の `fd` ディレクトリへの書き込み。 |
| `top` | `systemd-logind` への問い合わせ。 |
| `pgrep` | `/proc` のエントリーに対する `getattr`。 |
| `ssh` | `selinux_config_t` ファイルの読み取り。 |

Pandora FMS を更新すると、ファイルやパスが追加されることがあります。更新後は
ラベルを再適用し、拒否の記録を確認してください。

```sh
restorecon -R /var/www/html/pandora_console /var/spool/pandora/data_in /var/log/pandora /usr/share/httpd/.ssh
```
