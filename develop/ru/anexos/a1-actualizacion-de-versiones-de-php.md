# Обновление версий PHP

PHP — из тех зависимостей, о которых вспоминают, только когда поддержка уже
закончилась. Веб-консоль Pandora FMS опирается на PHP операционной системы, и
версия, оставшаяся без сопровождения, продолжает запускаться с тем же
довольным видом, накапливая при этом уязвимости без исправлений. В этом
приложении собраны процедуры обновления по дистрибутивам: Rocky Linux,
AlmaLinux и RHEL версий 8, 9 и 10 — с одной стороны; Ubuntu Server 22.04 — с
другой.

Команды приводятся как есть, без переписывания и упрощений. Окружающий текст
лишь объясняет, что делает каждый блок и что стоит проверить; команда не
торгуется.

## Предварительные требования

Прежде чем трогать репозитории, стоит понять, откуда вы начинаете, и иметь
путь назад.

| Требование | Описание |
|---|---|
| Терминал с пользователем `root` или равноценным | Команды управляют модулями DNF, репозиториями APT и службой `php-fpm`; нужны права администратора. |
| Исходная версия PHP | Выполнить `php -v` и убедиться, что установлена версия 7.x. |
| Резервная копия | Перед сбросом модулей или удалением пакетов рекомендуется сделать резервную копию сервера. |

## Rocky Linux / AlmaLinux / RHEL 8, 9 и 10

!!! note "Команды действительны для EL8, EL9 и EL10"
    Команды из этого раздела (модули Remi и установка) одинаковы в Rocky Linux,
    AlmaLinux и RHEL 8, 9 и 10. EL8 — поддержка legacy, EL9 и EL10 — актуальные
    версии. В EL10 `dnf module` предупреждает, что модульность устарела, но
    команда продолжает работать: это информационное предупреждение, а не сбой.

У всех трёх дистрибутивов одна и та же процедура, и команды для модулей
одинаковы в версиях 8, 9 и 10: меняется только включаемый модуль PHP. Первый
шаг сбрасывает модуль, чтобы DNF не тянул предыдущую версию; только после
этого включается репозиторий Remi с выбранной версией.

### Обновление до PHP 8.0

Настройте репозитории:

```bash
dnf module reset php -y
dnf -y module enable php:remi-8.0
```

Установите PHP:

```bash
dnf install -y \
php php-mcrypt php-cli php-gd \
php-curl php-session php-mysqlnd \
php-ldap php-zip php-zlib php-fileinfo \
php-gettext php-snmp php-mbstring \
php-pecl-zip php-xmlrpc \
php-xml php-yaml
```

Перезапустите **php-fpm**: `systemctl restart php-fpm`.

Проверьте установленную версию: `php -v`.

### Обновление до PHP 8.2

Процедура для 8.2 объединяет настройку, установку и перезапуск в одном блоке.
Она приводится как есть:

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

Проверьте установленную версию: `php -v`.

### Обновление до PHP 8.4

То же, что и в предыдущем случае, но с модулем `php:remi-8.4`:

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

Проверьте установленную версию: `php -v`.

## Ubuntu Server 22.04

В Ubuntu путь другой. Сначала без церемоний удаляется старый PHP, затем
добавляется репозиторий PPA от Ondrej и, наконец, правится `/etc/php.ini`,
чтобы консоль работала с нужными ей лимитами: время ввода, время выполнения,
размер загрузки, память, размер POST и отключённые функции. Скрипт из wiki
рассчитан на запуск за один раз и здесь приводится целиком. От версии к
версии меняется только переменная `PHPVER`.

### Обновление до PHP 8.2

```bash
dpkg -l | grep php | tee packages.txt
# Удалить старый PHP
# При обновлении с более старой версии PHP:
a2disconf php8.1-fpm 2> /dev/null
a2disconf php8.0-fpm 2> /dev/null
dpkg -l | grep php | awk '{print $2}' | xargs apt -y purge


## Задать новый PHP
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

## Подготовить конфигурацию PHP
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

Проверьте установленную версию: `php -v`.

### Обновление до PHP 8.4

Тот же скрипт с `PHPVER="8.4"`:

```bash
dpkg -l | grep php | tee packages.txt
# Удалить старый PHP
# При обновлении с более старой версии PHP:
a2disconf php8.1-fpm 2> /dev/null
a2disconf php8.0-fpm 2> /dev/null
dpkg -l | grep php | awk '{print $2}' | xargs apt -y purge


## Задать новый PHP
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

## Подготовить конфигурацию PHP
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

Проверьте установленную версию: `php -v`.
