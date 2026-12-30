# OpenSearch クラスター: セキュリティ、HAProxy による負荷分散、データ移行

OpenSearch のノード 1 つは見た目より持ちこたえます。
[インストール](../parte-1/1.1-instalacion.md#opensearchの要件) の要件を
満たしていれば、1 GB のデータを 30 日間保持します。問題は最初の月に来るもので
はなく、そのノードが止まる日、あるいはログが収まらなくなる日にやってきます。
この付録では、1 ノードから 3 ノードのクラスターへ移る方法、独自の証明書で
セキュリティを確保する方法、そして履歴を失わずにサーバー間でデータを移す方法を
説明します。

ノードのインストール、その要件、コンソールとの接続は
[インストール](../parte-1/1.1-instalacion.md) にあります。ここで付け加えるのは、
ログと SIEM のエンジンが本番に耐えなければならなくなったときに変わる部分だけ
です。

## クラスターが必要な場合とノードで足りる場合

ノード 1 つで足りるのは、データが収まり、その停止が痛まない間です。クラスター
が必要になるのは次の 3 つの条件のどれかに当てはまるときです。1 日のログ量が
ノード 1 つに収まらなくなった、ノードの喪失で SIEM がデータを失う、あるいは
サーバーのメンテナンス時間が交渉の余地のないものである、のいずれかです。

3 ノードあれば 1 つ失っても読み書きを続けられます。2 ノードでは無理です。
クラスターは誰をリーダーにするかを決めるために過半数を必要とし、2 ノードでは
同数になります。最小が 3 であるのは、商業的な好みではなく技術的な理由です。

| 要件 | 詳細 |
|---|---|
| ノード | 高可用性には最低 3 つ。2 ノードのクラスターは 1 つの停止に耐えられない |
| ノードあたりのメモリ | 1 インスタンスあたり 8 GB を推奨。データ量に応じて見積もる必要がある |
| ノードあたりの CPU | 4 コア |
| ディスク | 1 ノードあたり システム用に 50 GB、OpenSearch 用に 100 GB |
| スワップ | すべてのノードで無効 |
| ポート | Pandora FMS サーバーとコンソールから `9200/TCP`、クラスターのノード間で `9300/TCP` |
| ノード名 | クラスター内で一意。インストーラーはマシン名を使う |
| 分離 | OpenSearch、HAProxy、Pandora FMS サーバーは別のマシンに置く |

!!! warning "クラスターは試験の場ではありません"
    クラスターの各ノードはデータのコピーを保持し、投票に参加します。サイジング
    を誤ったノードはおとなしくしていません。他のノードを巻き込みます。

## ノードのインストール

[インストール](../parte-1/1.1-instalacion.md#opensearchのインストール) と同じ
インストーラーを、ノードごとに 1 回、3 つすべてで同じ `CLUSTER_NAME` を指定して
使います。インストーラーは OpenSearch 2.19.5 を導入し、証明書を作成し、セキュリティ
プラグインを有効にして、`admin` のパスワードを設定済みの状態にします。

```bash
env CLUSTER_NAME='pandora_opensearch' \
OPENSEARCH_PASS='<パスワード>' \
bash -c "$(curl -SsL https://pfms.me/pandorafms-opensearch-el)"
```

クラスターで重要な変数:

| 変数 | デフォルト値 | 用途 |
|---|---|---|
| `CLUSTER_NAME` | `pandora_opensearch` | `cluster.name` を書き込む。3 つのノードが共有している必要がある |
| `OPENSEARCH_PASS` | `P4nd0r4!FMS` | `admin` ユーザーのパスワード。デフォルト値は公開されているので変更が必要 |
| `DNSNAME` | `$HOSTNAME` | スクリプトが使う名前 |
| `TZ` | `Europe/Madrid` | ノードのタイムゾーン |

インストーラーはシステムを確認し、`openssl` と `curl` をインストールし、パッケージ
をダウンロードし、デモ用の設定を削除し、`network.host: 0.0.0.0`、`cluster.name`、
マシン名による `node.name`、`discovery.type: single-node` を設定し、
`/etc/opensearch/` に証明書を作成し、サービスを起動し、`securityadmin.sh` で
`admin` のパスワードを読み込み、firewalld が動作していれば `9200` を開きます。

### 起動前のシステム設定

OpenSearch はインデックスにメモリマップを使います。これらの設定がないと、起動
してデータ量に押しつぶされるまで動き続け、そのときのエラーは何の役にも立つことを
言いません。

```bash
# メモリマップ: 262144 が推奨値
sysctl -w vm.max_map_count=262144
echo 'vm.max_map_count=262144' > /etc/sysctl.d/99-opensearch.conf

# スワップなし。ノードですでに有効な場合は、判断する間は無効にする
swapoff -a

# 開けるファイル数
cat > /etc/security/limits.d/99-opensearch.conf <<'EOF'
opensearch soft nofile 65535
opensearch hard nofile 65535
EOF
```

OpenSearch のノードで *スワップ* を無効にするのは、エンジンがディスクアクセスは
遅く予測可能であることを前提にしているからです。システムがページングを始めると、
クラスターは CPU のアラートでは検出できない形で劣化します。

!!! note "コンテナでは `sysctl` を外から触る"
    権限のないコンテナの中で `sysctl -w vm.max_map_count` は
    「permission denied」と返します。値はホストの `/etc/sysctl.d/` で設定し、
    コンテナはそれを引き継ぎます。

### ヒープ、そしてコンテナの罠

スクリプトは `/etc/opensearch/jvm.options` の `-Xms1g` と `-Xmx1g` の行を
コメントアウトします。これで JVM が、見えているメモリからヒープのサイズを決め
ます。物理マシンではマシンそのものを見ますが、コンテナやメモリ上限のある仮想
マシンではホストのメモリを見ます。

クラスターの試験では、3 GiB のコンテナ 3 つがそれぞれ 29,1 GB を見ていました。
ヒープを固定していなければ、OpenSearch は存在しないメモリを確保しようとし、
ノードはメモリ不足で落ちていたでしょう。常に 2 つの値を同じに固定し、ノードの
搭載メモリの半分を超えないようにしてください。

```
-Xms1g
-Xmx1g
```

## 3 ノードのクラスターを構成する

各ノードは個別にインストールされ、1 ノードのクラスターとして残ります。次の手順
がそれらを 1 つにまとめます。例の名前は `node1`、`node2`、`node3` です。

### 1. 3 つのノードにインストールする

同じ `CLUSTER_NAME` と同じパスワードで:

```bash
env CLUSTER_NAME='pandora_opensearch' OPENSEARCH_PASS='<パスワード>' \
bash -c "$(curl -SsL https://pfms.me/pandorafms-opensearch-el)"
```

### 2. 一時的にクラスターを開く

!!! danger "セキュリティを無効にすると、クラスターは開いた状態になります"
    この手順はクラスターを認証なしにします。`9200` に届く者なら誰でも読み書き
    できます。続くのは数分であって数日ではありません。インターネットに公開
    されているサーバーでは行わないでください。

**すべての** ノードで `/etc/opensearch/opensearch.yml` を編集します。

1. 単一ノードの行をコメントアウトします。

   ```yaml
   #discovery.type: single-node
   ```

2. 実際の IP と実際のノード名で、次の行を追加します。

   ```yaml
   plugins.security.disabled: true
   discovery.seed_hosts: ["<IP_NODE1>", "<IP_NODE2>", "<IP_NODE3>"]
   cluster.initial_cluster_manager_nodes: ["node1", "node2", "node3"]
   ```

`discovery.seed_hosts` には **アドレス** を、`cluster.initial_cluster_manager_nodes`
には **ノード名** を入れます。ノード名は `node.name` にすでに書かれているものです。

3. 上で説明したとおり、`jvm.options` でヒープを固定します。3 GiB のノードでは
   `-Xms1g` と `-Xmx1g` です。

### 3. 新しいノードのデータを消して起動する

3 つのノードでサービスを停止します。**2 と 3** のノードでデータディレクトリを
消します。ノード 1 では行いません。そこには `admin` のパスワードを含むセキュリティ
インデックスがあります。

```bash
systemctl stop opensearch          # 3 つのノードで
rm -rf /var/lib/opensearch/*       # node2 と node3 のみ
systemctl start opensearch         # まず node1、次に node2 と node3
```

ノード 1 を起動し、応答を待ってから残りの 2 つを起動します。セキュリティが無効
なので、平文の HTTP で問い合わせます。

```bash
curl 'http://127.0.0.1:9200/_cat/nodes?v'
curl 'http://127.0.0.1:9200/_cluster/health?pretty'
```

3 つのノードと、`cluster_manager` 列に 1 つの `*` が現れるはずです。レプリカの
割り当て中は状態が `yellow` のままのことがあります。先に進む前に `green` を
待ってください。

### 4. ポートを開く

```bash
firewall-cmd --zone=public --add-port=9300/tcp --permanent    # ノード間
firewall-cmd --zone=public --add-port=9200/tcp --permanent    # Pandora FMS から
firewall-cmd --reload
```

さらに良いのは、誰にでもポートを開くのではなく、送信元で制限することです。

```bash
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<IP>" port port="9300" protocol="tcp" accept'
```

`9300` は決してクラスターの外に開きません。ノード間のトランスポート用ポートで、
ユーザー認証はありません。守るのは証明書です。

### 5. セキュリティを再び有効にする

各ノードで `opensearch.yml` から `plugins.security.disabled: true` を削除します
（または `false` にします）。そして、まだ何も追加しないでください。次の手順で、
クラスターがどの証明書を使うかを決めます。

## 証明書: 独自の CA とノードごとの証明書

OpenSearch のクラスターは 3 つの層で守られ、ファイルに触る前にこれらを整理して
おくとよいでしょう。

| 層 | 何を守るか | 設定する場所 |
|---|---|---|
| `9200` の HTTPS | コンソールと Pandora FMS サーバーの接続 | `plugins.security.ssl.http.*` |
| `9300` の相互 TLS | ノード間のトラフィック。各ノードが自身を証明する | `plugins.security.ssl.transport.*` |
| ユーザー認証 | 誰が問い合わせ、誰が管理するか | `internal_users.yml` と `securityadmin.sh` |

インストーラーは CA、管理用証明書、ノード用証明書を `/etc/opensearch/` に残します。
いずれも ECDSA P-256 で SHA-256 署名、有効期間は 730 日です。クラスターにとって
は出発点になりますが、ノードの証明書にはマシンの実際の名前が入っておらず、ノード
同士が話し始めるとそれが問題になります。

### ノードごとに証明書を 1 つ、コピーではなく

3 つのノードに証明書を与える方法は 2 つあり、同じ価値ではありません。

| | 共有証明書 | ノードごとに証明書 |
|---|---|---|
| CA と `admin` の鍵 | すべてのノードにコピー | ノード 1 のみ |
| ノードの鍵 | 1 つをすべてにコピー | 各ノードで生成し、外に出ない |
| 名前の検証 | 無効にする必要がある | 有効 |
| `nodes_dn` | 1 つの DN（ノード 1 の DN） | ノードごとに 1 つの DN |
| 侵害されたノード | 証明書を署名でき、`admin` として振る舞い、どのノードにもなりすませる | 自分の ID しか使えない |

ノード 1 の PEM をコピーする方法は動作し、速く終わります。LINCE ガイドが説明して
いる方法で、ラボには向いています。本番では問題です。CA の鍵が 3 台のマシンに
残り、クラスター全体が「どれも侵害されない」ことに依存してしまうからです。

**この付録の標準手順は次のとおりです**。ノード 1 から出ない CA と、それで署名
したノードごとの証明書です。最初の 1 回は手間がかかります（マシンごとに鍵、
リクエスト、署名）が、それ以降はノードを追加するときにこの 3 つの手順を繰り返す
だけです。

### 各ノードで鍵とリクエストを生成する

3 つのノードで、`root` として。秘密鍵はマシンから出ません。

```bash
H=$(hostname)
IP=$(hostname -I | awk '{print $1}')
FQDN=$(getent hosts "$IP" | awk '{print $2}')
cd /etc/opensearch
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out node-key.pem
chown opensearch:opensearch node-key.pem && chmod 600 node-key.pem
openssl req -new -key node-key.pem \
  -subj "/C=ES/ST=MADRID/L=MADRID/O=PANDORA/OU=IT/CN=$H" \
  -addext "subjectAltName=DNS:$H,DNS:$FQDN,IP:$IP" -out /root/$H.csr
```

!!! warning "SAN は `hostname -f` ではありません"
    証明書には、ノードの IP に対して **リゾルバーが返す名前** を列挙する必要が
    あります。`getent hosts <IP>` で得られる名前であって、`hostname -f` が返す
    ものではありません。試験では `hostname -f` が `node3` を返し、リゾルバーは
    `node3.incus` を返しました。短い名前と IP ではクラスターが組めず、ログに
    `No subject alternative DNS name matching <名前> found` が繰り返されました。
    クラスターが起動せず、証明書が正しいように見える場合は、まずここを確認して
    ください。

各リクエストをノード 1 に送ります。

```bash
scp /root/$H.csr root@<IP_NODE1>:/root/
```

### ノード 1 で署名して配る

CA を保持するのはノード 1 だけです。自分の分も含めて 3 つのリクエストに署名
します。

```bash
cat > /root/node-ext.cnf <<'EOF'
basicConstraints=CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth,clientAuth
EOF

cd /etc/opensearch
for H in node1 node2 node3; do
  openssl x509 -req -in /root/$H.csr -CA root-ca.pem -CAkey root-ca-key.pem \
    -CAcreateserial -sha256 -days 730 -copy_extensions copy \
    -extfile /root/node-ext.cnf -out /root/$H.pem
done
```

各ノードは自分の署名済み証明書と CA の公開部分を受け取ります。それだけです。

```bash
scp /root/node2.pem root@<IP_NODE2>:/etc/opensearch/node.pem
scp /etc/opensearch/root-ca.pem root@<IP_NODE2>:/etc/opensearch/
scp /root/node3.pem root@<IP_NODE3>:/etc/opensearch/node.pem
scp /etc/opensearch/root-ca.pem root@<IP_NODE3>:/etc/opensearch/
cp /root/node1.pem /etc/opensearch/node.pem
```

コピーした `root-ca.pem` は、インストーラーがノード 2 と 3 に作ったものを置き
換えます。これ以降、クラスターの CA はノード 1 のものだけになり、そのため次の
手順で他のノードから鍵を消します。

### 余分なものを片づける

ノード 2 と 3 に CA の鍵や管理用証明書を残してはいけません。残すと、これまでの
作業が無意味になります。

```bash
chown opensearch:opensearch /etc/opensearch/node.pem /etc/opensearch/root-ca.pem
chmod 644 /etc/opensearch/node.pem /etc/opensearch/root-ca.pem
rm -f /etc/opensearch/node1.pem /etc/opensearch/node1-key.pem /root/*.csr

# node2 と node3 のみ
rm -f /etc/opensearch/root-ca-key.pem /etc/opensearch/admin.pem \
      /etc/opensearch/admin-key.pem /etc/opensearch/root-ca.srl
```

ノード 1 では `ls /etc/opensearch/*.pem` が 6 つのファイルを表示します。他の
2 つでは 3 つ、`node.pem`、`node-key.pem`、`root-ca.pem` です。

### `opensearch.yml` を新しいファイルに向ける

各ノードで、インストーラーの証明書のパスを置き換え、ノードごとに 1 つの DN を
宣言します。

```bash
sed -i 's|/etc/opensearch/node1.pem|/etc/opensearch/node.pem|; s|/etc/opensearch/node1-key.pem|/etc/opensearch/node-key.pem|' /etc/opensearch/opensearch.yml
```

```yaml
plugins.security.nodes_dn:
  - 'CN=node1,OU=IT,O=PANDORA,L=MADRID,ST=MADRID,C=ES'
  - 'CN=node2,OU=IT,O=PANDORA,L=MADRID,ST=MADRID,C=ES'
  - 'CN=node3,OU=IT,O=PANDORA,L=MADRID,ST=MADRID,C=ES'
```

`plugins.security.authcz.admin_dn` はそのままにします。この DN は管理用証明書の
もので、引き続きノード 1 にだけあります。そして
`enforce_hostname_verification: false` は追加しません。ノードごとの証明書では、
デフォルトの検証がまさに望ましいものです。

順番に再起動して確認します。

```bash
systemctl restart opensearch       # node1、次に node2 と node3
curl -sk -u admin:'<パスワード>' 'https://127.0.0.1:9200/_cat/nodes?v'
curl -sk -u admin:'<パスワード>' 'https://127.0.0.1:9200/_cluster/health?pretty'
```

### 共有証明書を使っているクラスターを移行する

ノード 1 の PEM をコピーして組んだクラスターなら、1 回の停止でデータを失わずに
ノードごとの方式へ移れます。まず各ノードの設定をコピーします。
`cp -a /etc/opensearch /root/opensearch-etc.bak`。

1. 3 つのノードで OpenSearch を停止します。
2. 上とまったく同じように、鍵とリクエストを生成し、署名し、配り、片づけます。
   ここでは片づけが二重に重要です。すべてのノードから `node1.pem` と
   `node1-key.pem` を消し、ノード 2 と 3 から CA と `admin` の証明書を消します。
3. 上のように `opensearch.yml` を編集し、さらに共有証明書のためだけに存在した
   行を削除します。

   ```bash
   sed -i '/^plugins.security.ssl.transport.enforce_hostname_verification: false/d' /etc/opensearch/opensearch.yml
   ```

4. ノード 1 を起動し、その後に残りの 2 つを起動します。データは消しません。
   セキュリティインデックスと `admin` のパスワードはそのまま残ります。
5. 前の手順と同じように検証します。

侵害されたノードが古い CA を使えたと考える必要がある場合は、この道ではあり
ません。ノード 1 で新しい CA を発行し、それでノードの証明書に署名し、
`securityadmin.sh` で `admin` の証明書を作り直す必要があります。この変種は
試験していません。

## アクセスの強化

ここまではノードの身元を守ってきました。残るのは入口を守るものです。パスワード、
プロトコル、公開している範囲です。これらはクラスターを起動するためには必要なく、
だからこそ忘れられます。

### `admin` のパスワード

インストーラーのデフォルトのパスワードはこの付録自体に載っているので、何も守って
いません。変更はノード 1 から行います。管理用証明書があるのはそこだけです。

```bash
export OPENSEARCH_JAVA_HOME=/usr/share/opensearch/jdk
/usr/share/opensearch/plugins/opensearch-security/tools/hash.sh -p '<新しいパスワード>'
```

ハッシュは `securityadmin.sh` で `internal_users.yml` に適用し、その後 Pandora FMS
コンソールの画面でパスワードを更新します。Pandora のデータベースのパスワードを
使い回さないでください。片方が漏れたとき、もう片方も漏れてほしくないはずです。

!!! note "パスワードはセキュリティインデックスにあります"
    **すべての** ノードのデータディレクトリを削除すると、セキュリティインデックス
    が消え、パスワードも消えます。ノード 1 から、インストーラーのパスワード設定の
    手順を再実行してください。

### TLS: 何を交渉し、何を交渉しないか

OpenSearch はデフォルトで TLS 1.2 と 1.3 を幅広い暗号スイートで受け付けます。
絞るのは安くつき、もう誰も受け入れるべきでない暗号をテーブルから外せます。でき
たばかりのインストールでは、このブロックがなければ `9200` は
`ECDHE-ECDSA-AES128-SHA` のような CBC スイートを交渉します。

!!! warning "証明書の後で適用する。前ではない"
    リストのスイートは `ECDHE_ECDSA` で、ECDSA 証明書とでしか交渉されません。
    まだインストーラーの RSA 証明書を使っている古いインストールに適用すると、
    `9200` は再起動後に接続を受け付けなくなります。その場合は同等の
    `ECDHE_RSA` を使ってください。

```yaml
plugins.security.ssl.http.enabled_protocols: ["TLSv1.3", "TLSv1.2"]
plugins.security.ssl.http.enabled_ciphers:
  - TLS_AES_256_GCM_SHA384
  - TLS_AES_128_GCM_SHA256
  - TLS_CHACHA20_POLY1305_SHA256
  - TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
  - TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
plugins.security.ssl.transport.enabled_protocols: ["TLSv1.3", "TLSv1.2"]
plugins.security.ssl.transport.enabled_ciphers:
  - TLS_AES_256_GCM_SHA384
  - TLS_AES_128_GCM_SHA256
  - TLS_CHACHA20_POLY1305_SHA256
  - TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
  - TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
```

ブロックを `http` と `transport` の両方に繰り返しているのは、別の 2 つの接続で
あり、別々に設定するからです。リストのスイートは AEAD で、CBC を使うものは
ありません。`ECDHE_ECDSA` なのは証明書が ECDSA だからで、RSA 証明書なら同等の
`ECDHE_RSA` を使う必要があります。

このセットは Pandora FMS の認証が要求するものと一致しますが、似ているのはそこ
までです。ここでは技術的な判断で提案しているのであって、インストーラーの特別
なモードが必要だからではありません。認証を受ける人は、完全なセットとその根拠を
認証のドキュメントで見つけられます。

### 公開している範囲

- `9300` はノード間のみ。クラスターの外からは決して開けない。
- `9200` は Pandora FMS のサーバーとコンソールから、そしてロードバランサーが
  あるならそこからのみ。
- HAProxy の統計ページ（後述）には独自の認証情報があり、`9200` とは別のポート
  で、見る予定がなければ止めておく。

!!! warning "どれもバックアップの代わりにはなりません"
    きちんと守られたクラスターでも、誰かがインデックスを消せばデータは失われ
    ます。ログのバックアップは
    [データ移行](#サーバー間のデータ移行) の節に、システムの残りのバックアップは
    [バックアップとリストア](../parte-6/6.8-backup-y-restore.md) にあります。

## クラスターを確認し、高可用性を試す

クラスターが構成され、セキュリティが有効になったら、これが最低限のチェックです。

```bash
systemctl is-active opensearch
curl -sk -u admin:'<パスワード>' https://127.0.0.1:9200
curl -sk -u admin:'<パスワード>' 'https://127.0.0.1:9200/_cat/nodes?v'
curl -sk -o /dev/null -w '%{http_code}\n' -u admin:mal https://127.0.0.1:9200   # 401

echo | openssl s_client -connect 127.0.0.1:9200 2>/dev/null \
  | openssl x509 -noout -text | grep 'NIST CURVE'
echo | openssl s_client -connect 127.0.0.1:9200 -tls1_2 -brief 2>&1 \
  | grep -iE 'protocol version|ciphersuite'
echo | openssl s_client -connect 127.0.0.1:9200 -tls1_3 -brief 2>&1 \
  | grep -iE 'protocol version|ciphersuite'
```

誤ったパスワードで `401`、`-GCM-` のスイートで `TLSv1.2`、そして `TLSv1.3` を
期待してください。TLS 1.0 や 1.1 では何も返らないはずです。これらは交渉の段階に
も達しません。証明書とスイートの確認は、ノード間で話す `9300` に対しても繰り
返してください。

!!! note "バージョンを読むのに `grep '^New,'` を使わないでください"
    OpenSSL 3.5 では、実際には TLS 1.2 のセッションでその行が `TLSv1.0` を出力
    します。レコードの旧来のバージョンフィールドを表示するからです。判断すべき
    は `-brief` で出る `Protocol version:` の行です。`New,` で判断すると、実際
    に起きていることの正反対の結論に至ります。

クラスターが `green` であることは、停止に耐える証明にはなりません。こちらが
証明です。

```bash
# 各ノードにコピーを持つテスト用インデックス
curl -sk -u admin:'<パスワード>' -XPUT https://127.0.0.1:9200/clustertest \
  -H 'Content-Type: application/json' \
  -d '{"settings":{"number_of_shards":1,"number_of_replicas":2}}'
curl -sk -u admin:'<パスワード>' -XPOST 'https://127.0.0.1:9200/clustertest/_doc?refresh=true' \
  -H 'Content-Type: application/json' -d '{"msg":"ha-test"}'
curl -sk -u admin:'<パスワード>' 'https://127.0.0.1:9200/_cat/shards/clustertest?v'
```

*cluster manager* になっているノードを停止します。別のノードから見ると、新しい
manager が選ばれ、状態は 2 ノードで `yellow` になり、読み書きは続きます。
プライマリ *シャード* が同じノードにあった場合は、さらにレプリカがプライマリに
なります。別のノードにあった場合は、*シャード* の配分を確認するためにそのノード
を停止することを繰り返してください。この 2 つの役割は一致するとは限りません。
停止したノードを再び起動すると、3 つすべてにドキュメントがある `green` に戻り
ます。終わったらテスト用のインデックスを削除します:
`curl -sk -u admin:'<パスワード>' -XDELETE https://127.0.0.1:9200/clustertest`。

## HAProxy による負荷分散

3 ノードのクラスターはすでに冗長ですが、コンソールが指定できるのは 1 つの
アドレスだけです。HAProxy はそのアドレスを 3 つのノードの前に置き、リクエストを
分散し、応答しなくなったノードを外し、暗号化の単一の入口になります。専用の
マシンに置きます。ロードバランサーが落ちると、クラスターが完璧でもコンソールは
ログエンジンを失います。

```bash
dnf install -y haproxy
cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.default
```

最小限の設定を `/etc/haproxy/haproxy.cfg` に書きます。

```haproxy
global
    log /dev/log local1 notice
    maxconn 4096
    user haproxy
    group haproxy
    daemon
    tune.ssl.default-dh-param 2048

defaults
    log     global
    mode    http
    option  dontlognull
    timeout connect 5s
    timeout client  30s
    timeout server  30s
    retries 3

frontend opensearch_frontend
    bind *:9200 ssl crt /etc/haproxy/certs/haproxy.pem
    default_backend opensearch_backend

backend opensearch_backend
    balance roundrobin
    server node1 <IP_NODE1>:9200 ssl verify none check
    server node2 <IP_NODE2>:9200 ssl verify none check
    server node3 <IP_NODE3>:9200 ssl verify none check

listen stats
    bind *:8404
    stats enable
    stats uri /haproxy?stats
    stats refresh 10s
    stats auth admin:<パスワード>
```

`ssl verify none` は、HAProxy がノードとの通信を暗号化するが、その証明書は検証
しないという意味です。ノードごとの証明書を使っていれば、CA を指定して検証を
有効にできますが、ラボでは割に合わないので、例ではそのままにしています。
`check` が負荷分散を役に立つものにします。これがなければ、HAProxy は停止した
ノードにもリクエストを送り続けます。

HAProxy の証明書は、鍵と証明書をまとめた 1 つの PEM ファイルにします。

```bash
mkdir -p /etc/haproxy/certs && cd /etc/haproxy/certs
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout haproxy.key -out haproxy.crt -subj "/CN=haproxy.local"
cat haproxy.key haproxy.crt > haproxy.pem
systemctl restart haproxy
```

本番では、その証明書は信頼された CA が発行します。Pandora FMS のコンソールが
見るのはその証明書です。配分は HAProxy のマシンから確認します。
`https://127.0.0.1:9200/` への 2 回続けての呼び出しが、同じノードを返すとは
限りません。統計ページは
`http://<HAPROXY の IP>:8404/haproxy?stats` にあり、各ノードの状態を表示します。
見る予定がなければ `listen stats` ブロックをコメントアウトし、ポートを閉じます。

!!! note "HAProxy と Keepalived は別物です"
    HAProxy は負荷を分散します。Keepalived はロードバランサー自身に高可用性を
    与えるもので、プライマリが故障したときにマシン間を移動する仮想 IP を使い
    ます。ロードバランサーが単一障害点なら、両方が必要です。

## Pandora FMS を接続する

接続はコンソールから行い、順序が重要です。

1. **管理 → セットアップ → ライセンス** で **Pandora SIEM** のライセンスを
   インストールします。
2. **セットアップ → ログコレクター**：有効にし、いずれかのノードまたは
   ロードバランサーの IP、ポート `9200`、*HTTPS を使用*、ユーザー `admin` とその
   パスワードを設定して **更新** を押します。
3. **セットアップ → SIEM**：同じデータで有効にし、**更新** を押します。

この 2 つの **更新** は設定を保存するフォームではありません。OpenSearch に
*パイプライン* `add_queue_timestamp` とインデックステンプレート `pandorafms` を
作成します。SIEM サーバーは、その *パイプライン* が追加する `queue_timestamp`
フィールドでログを見つけます。テンプレートが存在しないと何も処理しません。

!!! danger "手動で *トークン* を書いてコレクターを有効にしないでください"
    画面を飛ばしてデータベースに *トークン* を書き込むと、ログは
    `queue_timestamp` なしでインデックスされ、SIEM はそれを決して処理しません。
    OpenSearch は 1 日ごとにインデックスを作り、テンプレートは新しいインデックス
    にしか影響しないので、本番ではそのログが翌日まで復旧しません。最初のログを
    送る前に、2 つの **更新** を行ってください。

表示されるインデックスは、ログが `pandorafms-<識別子>-<日付>`、SIEM が処理する
ものが `siem-pandorafms-decoded-*` と `siem-pandorafms-events-*` です。クラスター
ではどのノードを指定しても構いません。すべてが `9200` で応答します。

*シャード* とレプリカの配分は、テンプレートを手で作るのではなくコンソールで
調整します。3 ノードなら、3 つの *シャード* と 2 つのレプリカが正解です。各
シャードのコピーが各ノードに 1 つずつ置かれます。

## サーバー間のデータ移行

履歴をある OpenSearch から別のものへ移すには、ファイルシステムの *スナップショット*
を使います。サーバーの入れ替え、クラスターの作り直し、ログを新しい環境へ持ち出す
のに使えます。

### 移行元と移行先を準備する

両方のサーバーで、`/etc/opensearch/opensearch.yml` に *バックアップ* のディレクトリ
を宣言して再起動します。

```yaml
path.repo: ["/var/backups/opensearch"]
```

```bash
systemctl restart opensearch
```

### フェーズ 1: 移行元でスナップショットを取る

```bash
mkdir -p /var/backups/opensearch
rm -rf /var/backups/opensearch/*
chown -R opensearch:opensearch /var/backups/opensearch/
chmod -R 775 /var/backups/opensearch/
```

リポジトリを登録し、全体の *スナップショット* を実行します。

```bash
curl -X DELETE "https://localhost:9200/_snapshot/migration" -u 'admin:<パスワード>' -k
curl -X PUT "https://localhost:9200/_snapshot/migration" \
  -u 'admin:<パスワード>' -k -H "Content-Type: application/json" \
  -d '{"type":"fs","settings":{"location":"/var/backups/opensearch","compress":true}}'

curl -X PUT "https://localhost:9200/_snapshot/migration/migration?wait_for_completion=true" \
  -u 'admin:<パスワード>' -k -H "Content-Type: application/json" \
  -d '{"indices":"*","include_global_state":true}'
```

`wait_for_completion=true` を付けると、完了まで端末が待ちます。その後、固めて
送ります。

```bash
du -sh /var/backups/opensearch/
tar -czvf /tmp/opensearch_migration.tar.gz -C /var/backups/opensearch .
scp /tmp/opensearch_migration.tar.gz root@<移行先 IP>:/tmp/
```

### フェーズ 2: 移行先で復元する

ログエンジンに触る前に Pandora FMS サーバーを停止します。そうしないと、コンソール
はインデックスが消えていく OpenSearch へ問い合わせを続けます。

```bash
systemctl stop pandora_server

mkdir -p /var/backups/opensearch
rm -rf /var/backups/opensearch/*
tar -xzvf /tmp/opensearch_migration.tar.gz -C /var/backups/opensearch/
chown -R opensearch:opensearch /var/backups/opensearch/
chmod -R 755 /var/backups/opensearch/
```

同じリポジトリを登録し、デフォルトのインデックスを削除して復元します。

```bash
curl -X PUT "https://localhost:9200/_snapshot/migration" \
  -u 'admin:<パスワード>' -k -H "Content-Type: application/json" \
  -d '{"type":"fs","settings":{"location":"/var/backups/opensearch","compress":true}}'

curl -X DELETE \
  "https://localhost:9200/pandorafms-*,.opensearch-observability,.plugins-ml-config,security-auditlog-*,top_queries-*,.opensearch-sap-*" \
  --cert /etc/opensearch/admin.pem --key /etc/opensearch/admin-key.pem -k

curl -X POST "https://localhost:9200/_snapshot/migration/migration/_restore" \
  --cert /etc/opensearch/admin.pem --key /etc/opensearch/admin-key.pem -k \
  -H "Content-Type: application/json" \
  -d '{"indices":"*,-.opendistro_security","include_global_state":true,"partial":false}'
```

復元は `{"accepted":true}` と応答する必要があります。
`-.opendistro_security` の `-` は些細なことではありません。このインデックスを
復元すると、セキュリティプラグインが自分自身をブロックし、ノードが
`securityadmin.sh` に応答しなくなります。この付録のクラスターはノードごとの
証明書で動いており、管理用証明書はノード 1 にしかないため、コマンドは管理用
証明書を使っています。

### フェーズ 3: 確認する

```bash
curl -X GET "https://localhost:9200/_cat/indices?v" \
  --cert /etc/opensearch/admin.pem --key /etc/opensearch/admin-key.pem -k
systemctl start pandora_server
```

インデックスがドキュメントとともに現れ、コンソールが再びログを表示するはずです。

## よくある問題

<div class="table-fit" markdown>

| 症状 | よくある原因 | 確認するもの |
|---|---|---|
| クラスターが組めない | `9300` が届かない、`cluster.name` が異なる、ノード名の重複、`initial_cluster_manager_nodes` の誤記 | ノード間の疎通、各 `opensearch.yml` の 3 つの値、`/var/log/opensearch/<CLUSTER_NAME>.log` |
| クラスターが `yellow` のまま `green` にならない | ディスク使用率が 85 % 超。OpenSearch はレプリカを割り当てない。コンテナではホストのディスクを読んでいる可能性がある | `_cluster/allocation/explain` が `disk_threshold` と言う。`df -h` と割り当てのウォーターマークを見る |
| `No subject alternative DNS name matching` | SAN に `getent hosts <IP>` が返す名前が入っていない | `DNS:$H,DNS:$FQDN,IP:$IP` で証明書を作り直す |
| ノードが参加せず、前のクラスターのデータを持っている | そのデータディレクトリが別のクラスターのもの | 停止して `/var/lib/opensearch/*` を空にする |
| `admin` のパスワードを失った | すべてのノードのデータディレクトリを削除した | ノード 1 から `securityadmin.sh` でパスワードの手順を再実行する |
| OpenSearch が理由を言わずに落ちる | コンテナ内でヒープが未固定、またはメモリの半分を超えている | `jvm.options` の `-Xms` と `-Xmx` |
| サービスは動くがコンソールにログが出ない | 2 つの **更新** のどちらかを飛ばした、または *トークン* でコレクターを有効にした | **ログコレクター** と **SIEM** を繰り返し、`pandorafms` テンプレートを確認する |
| HAProxy が停止したノードに送り続ける | `server` の行に `check` がない | `backend` ブロックと統計ページ |

</div>
