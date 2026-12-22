# PHP バージョンのアップグレード

PHP は、サポートが終わってからようやく思い出される類の依存関係です。
Pandora FMS の Web コンソールはオペレーティングシステムの PHP に依存して
おり、メンテナンスが終了したバージョンも、修正されない脆弱性を蓄えながら
相変わらず元気に起動し続けます。この付録では、ディストリビューションごとの
アップグレード手順をまとめます。一方は Rocky Linux、AlmaLinux、RHEL の
バージョン 8、9、10、もう一方は Ubuntu Server 22.04 です。

コマンドは書き換えも省略もせず、そのまま記載します。周囲の文章は、それぞれの
ブロックが何を行い、何を確認すべきかを説明するだけです。コマンドに交渉の
余地はありません。

## 前提条件

リポジトリを操作する前に、どの状態から始めるのかを把握し、戻れる手段を用意
しておくことをおすすめします。

| 要件 | 詳細 |
|---|---|
| `root` または同等の権限を持つユーザーのターミナル | コマンドは DNF のモジュール、APT のリポジトリ、`php-fpm` サービスを操作します。管理者権限が必要です。 |
| 開始時の PHP バージョン | `php -v` を実行し、バージョン 7.x がインストールされていることを確認します。 |
| バックアップ | モジュールをリセットしたりパッケージを削除したりする前に、サーバーのバックアップを取ることをおすすめします。 |

## Rocky Linux / AlmaLinux / RHEL 8、9、10

!!! note "EL8、EL9、EL10 で共通のコマンド"
    このセクションのコマンド（Remi のモジュールとインストール）は、Rocky Linux、
    AlmaLinux、RHEL の 8、9、10 で同一です。EL8 はレガシーサポート、EL9 と
    EL10 が現行バージョンです。EL10 では `dnf module` がモジュール性の非推奨を
    通知しますが、コマンドは引き続き動作します。これは情報通知であり、障害
    ではありません。

3 つのディストリビューションは手順を共有しており、モジュールのコマンドは
バージョン 8、9、10 で同一です。変わるのは有効にする PHP モジュールだけです。
最初の手順でモジュールをリセットし、DNF が前のバージョンを引きずらないように
します。その後で初めて、選択したバージョンの Remi リポジトリを有効にします。

### PHP 8.0 へのアップグレード

リポジトリを設定します。

```bash
dnf module reset php -y
dnf -y module enable php:remi-8.0
```

PHP をインストールします。

```bash
dnf install -y \
php php-mcrypt php-cli php-gd \
php-curl php-session php-mysqlnd \
php-ldap php-zip php-zlib php-fileinfo \
php-gettext php-snmp php-mbstring \
php-pecl-zip php-xmlrpc \
php-xml php-yaml
```

**php-fpm** を再起動します。`systemctl restart php-fpm`。

インストールされたバージョンを確認します。`php -v`。

### PHP 8.2 へのアップグレード

8.2 の手順は、設定、インストール、再起動を 1 つのブロックにまとめています。
そのまま記載します。

```bash
dnf module reset php -y
dnf -y module enable php:remi-8.2

dnf install -y \
php php-mcrypt php-cli php-gd \
php-curl php-session php-mysqlnd \
php-ldap php-zip php-zlib php-fileinfo \
php-gettext php-snmp php-mbstring \
php-pecl-zip php-xmlrpc \
php-xml php-yaml

systemctl restart php-fpm
```

インストールされたバージョンを確認します。`php -v`。

### PHP 8.4 へのアップグレード

前のものと同じですが、モジュールは `php:remi-8.4` です。

```bash
dnf module reset php -y
dnf -y module enable php:remi-8.4

dnf install -y \
php php-mcrypt php-cli php-gd \
php-curl php-session php-mysqlnd \
php-ldap php-zip php-zlib php-fileinfo \
php-gettext php-snmp php-mbstring \
php-pecl-zip php-xmlrpc \
php-xml php-yaml

systemctl restart php-fpm
```

インストールされたバージョンを確認します。`php -v`。

## Ubuntu Server 22.04

Ubuntu では手順が異なります。まず古い PHP をためらわずに削除し、次に Ondrej の
PPA リポジトリを追加し、最後に `/etc/php.ini` を調整して、コンソールが必要と
する制限（入力時間、実行時間、アップロードサイズ、メモリ、POST サイズ、無効
化された関数）で動作するようにします。wiki のスクリプトは一度に実行する前提で
作られており、ここでは全体をそのまま記載します。バージョンによって変わるのは
変数 `PHPVER` だけです。

### PHP 8.2 へのアップグレード

```bash
dpkg -l | grep php | tee packages.txt
# 古い PHP を削除
# より古い PHP バージョンからアップグレードする場合:
a2disconf php8.1-fpm 2> /dev/null
a2disconf php8.0-fpm 2> /dev/null
dpkg -l | grep php | awk '{print $2}' | xargs apt -y purge


## 新しい PHP を定義
export DEBIAN_FRONTEND=noninteractive
export NEEDRESTART_SUSPEND=1
export PHPVER="8.2"
add-apt-repository ppa:ondrej/php
apt update
apt install -y php$PHPVER php$PHPVER-fpm php$PHPVER-common \
                    php$PHPVER-cli libapache2-mod-fcgid apache2 \
                    php$PHPVER-bz2 php$PHPVER-mbstring php$PHPVER-intl  php$PHPVER-mcrypt \
                    php$PHPVER-gd  php$PHPVER-curl  php$PHPVER-mysql php$PHPVER-ldap \
                    php$PHPVER-fileinfo php$PHPVER-gettext php$PHPVER-snmp php$PHPVER-mbstring \
                    php$PHPVER-zip php$PHPVER-xmlrpc php$PHPVER-xml php$PHPVER-yaml

a2enmod proxy_fcgi setenvif
a2enconf php$PHPVER-fpm

## PHP の設定を準備
rm -f /etc/php.ini
ln -s /etc/php/$PHPVER/fpm/php.ini /etc/
sed --follow-symlinks -i -e "s/^max_input_time.*/max_input_time = -1/g" /etc/php.ini
sed --follow-symlinks -i -e "s/^max_execution_time.*/max_execution_time = 0/g" /etc/php.ini
sed --follow-symlinks -i -e "s/^upload_max_filesize.*/upload_max_filesize = 800M/g" /etc/php.ini
sed --follow-symlinks -i -e "s/^memory_limit.*/memory_limit = 800M/g" /etc/php.ini
sed --follow-symlinks -i -e "s/.*post_max_size =.*/post_max_size = 800M/" /etc/php.ini
sed --follow-symlinks -i -e "s/^disable_functions/;disable_functions/" /etc/php.ini

systemctl enable php$PHPVER-fpm --now
systemctl restart php$PHPVER-fpm
systemctl restart apache2
```

インストールされたバージョンを確認します。`php -v`。

### PHP 8.4 へのアップグレード

`PHPVER="8.4"` を使った同じスクリプトです。

```bash
dpkg -l | grep php | tee packages.txt
# 古い PHP を削除
# より古い PHP バージョンからアップグレードする場合:
a2disconf php8.1-fpm 2> /dev/null
a2disconf php8.0-fpm 2> /dev/null
dpkg -l | grep php | awk '{print $2}' | xargs apt -y purge


## 新しい PHP を定義
export DEBIAN_FRONTEND=noninteractive
export NEEDRESTART_SUSPEND=1
export PHPVER="8.4"
add-apt-repository ppa:ondrej/php
apt update
apt install -y php$PHPVER php$PHPVER-fpm php$PHPVER-common \
                    php$PHPVER-cli libapache2-mod-fcgid apache2 \
                    php$PHPVER-bz2 php$PHPVER-mbstring php$PHPVER-intl  php$PHPVER-mcrypt \
                    php$PHPVER-gd  php$PHPVER-curl  php$PHPVER-mysql php$PHPVER-ldap \
                    php$PHPVER-fileinfo php$PHPVER-gettext php$PHPVER-snmp php$PHPVER-mbstring \
                    php$PHPVER-zip php$PHPVER-xmlrpc php$PHPVER-xml php$PHPVER-yaml

a2enmod proxy_fcgi setenvif
a2enconf php$PHPVER-fpm

## PHP の設定を準備
rm -f /etc/php.ini
ln -s /etc/php/$PHPVER/fpm/php.ini /etc/
sed --follow-symlinks -i -e "s/^max_input_time.*/max_input_time = -1/g" /etc/php.ini
sed --follow-symlinks -i -e "s/^max_execution_time.*/max_execution_time = 0/g" /etc/php.ini
sed --follow-symlinks -i -e "s/^upload_max_filesize.*/upload_max_filesize = 800M/g" /etc/php.ini
sed --follow-symlinks -i -e "s/^memory_limit.*/memory_limit = 800M/g" /etc/php.ini
sed --follow-symlinks -i -e "s/.*post_max_size =.*/post_max_size = 800M/" /etc/php.ini
sed --follow-symlinks -i -e "s/^disable_functions/;disable_functions/" /etc/php.ini

systemctl enable php$PHPVER-fpm --now
systemctl restart php$PHPVER-fpm
systemctl restart apache2
```

インストールされたバージョンを確認します。`php -v`。
