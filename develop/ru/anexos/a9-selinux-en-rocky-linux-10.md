# Включение SELinux в установке Pandora FMS на EL10

## Прежде чем начать

Установка Pandora FMS на EL10 оставляет SELinux отключённым. В этом приложении
описано, как перевести его в принудительный режим (`enforcing`), не потеряв по
дороге консоль: сначала SELinux включается в разрешающем режиме, затем
объявляется всё, что нужно Pandora FMS, и только после этого начинается
блокировка. Именно в таком порядке. В обратном тоже можно, но тогда о проблемах
сообщит телефон.

Шаги проверены на Rocky Linux 10.2, установленной с ISO-образа Pandora FMS 800.6,
с консолью, сервером и базой данных на одной машине. Они не охватывают
Enterprise Linux 8 и 9.

| Требование | Детали |
|---|---|
| Система | Rocky Linux или RHEL 10 с установленной Pandora FMS. Проверка выполнена на Rocky Linux 10.2 с ISO-образом 800.6. |
| Доступ | Пользователь `root` и доступ к консоли машины (физической или через гипервизор) на случай, если загрузка потребует вмешательства. |
| Инструменты | `semanage` (`policycoreutils-python-utils`), `checkmodule` (`checkpolicy`), `semodule_package` и `semodule` (`policycoreutils`) и `ausearch` (`audit`). |
| Перезагрузки | Не менее двух. Первая включает переразметку всей файловой системы; её длительность зависит от количества файлов. |
| Резервная копия | Копия или снимок машины перед началом работы. |

В принудительном режиме SELinux не проверялись: Warp Update, задачи Discovery и
пакеты `.disco`, мастер WMI с реальным устройством, загрузка плагинов, высокая
доступность, база данных на другой машине, SIEM, удалённые агенты и отправка
почты на внешний SMTP-сервер. Если в установке используется какая-либо из этих
функций, оставьте систему на несколько дней в разрешающем режиме с работающей
функцией и просмотрите отказы, прежде чем переходить в принудительный режим.

Проверьте исходное состояние и инструменты:

```sh
getenforce
cat /proc/cmdline
rpm -q policycoreutils-python-utils checkpolicy policycoreutils audit
```

Если `rpm` сообщает, что какого-то пакета нет, установите его командой
`dnf install`. Если `/proc/cmdline` содержит `selinux=0` (так происходит при
установке с ISO-образа), SELinux отключён ещё при загрузке ядра, и правки
`/etc/selinux/config` недостаточно.

## Включение SELinux в разрешающем режиме

В разрешающем режиме SELinux ничего не блокирует: он только записывает то, что
заблокировал бы. Уберите `selinux=0` из параметров загрузки, задайте разрешающий
режим в конфигурации, запланируйте переразметку и перезагрузите систему:

```bash
grubby --update-kernel ALL --remove-args selinux
sed -i "s/^SELINUX=.*/SELINUX=permissive/" /etc/selinux/config
fixfiles -F onboot
systemctl reboot
```

Переразметка нужна потому, что файлы, созданные при отключённом SELinux, не имеют
положенной им метки. Не прерывайте работу машины, пока она идёт. Когда система
снова загрузится, проверьте состояние:

```sh
sestatus
```

В выводе должны быть `SELinux status: enabled` и `Current mode: permissive`.

## Логические переключатели

Логический переключатель (boolean) — это выключатель в политике: он открывает уже
предусмотренное разрешение без написания правил. Pandora FMS нужны пять:

| Переключатель | Что он разрешает веб-серверу | Для чего он нужен Pandora FMS |
|---|---|---|
| `httpd_can_network_connect_db` | Подключаться к серверам баз данных по сети. | Доступ консоли к её базе данных. |
| `httpd_can_network_connect` | Открывать исходящие сетевые соединения на любой порт. | Исходящие HTTPS-соединения консоли, её соединение с QuickShell (порт 8080) и инструменты, запускаемые из веб-интерфейса, например `nmap`. |
| `httpd_can_sendmail` | Отправлять почту. | Отправка почты из консоли. |
| `httpd_tmp_exec` | Выполнять временные файлы. | Клиент WMI (`pandorawmic`) и, в версиях с пакетом `pandora_gotty` 1.0, процесс QuickShell: они распаковываются в `/tmp` и запускаются оттуда. |
| `httpd_execmem` | Использовать память, доступную одновременно для записи и выполнения. | Chromium при создании PDF. Без него создание PDF завершается ошибкой. |

Включите их постоянно:

```bash
setsebool -P httpd_can_network_connect_db=on httpd_can_network_connect=on httpd_can_sendmail=on httpd_tmp_exec=on httpd_execmem=on
```

Каждый из них расширяет возможности веб-сервера. В частности, `httpd_execmem` и
`httpd_tmp_exec` ослабляют защиту от выполнения кода: такова цена функций,
которые от них зависят.

## Контексты файлов

Контекст — это метка, которая говорит, чем является каждый файл и, следовательно,
кто может с ним работать. `semanage fcontext` сохраняет правило в политике, а
`restorecon` применяет его. `chcon`, напротив, меняет метку файла, ничего не
сохраняя: она держится до следующей переразметки, которая обычно наступает, когда
уже никто не помнит, что именно меняли.

| Путь | Тип | Причина |
|---|---|---|
| `/var/www/html/pandora_console` | `httpd_sys_rw_content_t` | Консоль пишет внутри собственного дерева каталогов. |
| `/var/spool/pandora/data_in` | `httpd_sys_rw_content_t` | Коллекции и удалённая конфигурация, которые записывает консоль. |
| `.../extras/pandora_netflow_wrapper.sh` | `bin_t` | Консоль запускает его для запроса данных NetFlow. |
| `/var/log/pandora` | `httpd_log_t` | Журналы Pandora FMS, доступные для чтения из веб-интерфейса. |
| `/usr/share/httpd/.ssh` | `httpd_sys_rw_content_t` | QuickShell хранит здесь ключи известных узлов SSH. |

Объявите правила и примените их:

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

Если `semanage` отвечает, что правило уже определено, повторите эту команду с
`-m` вместо `-a`. Если консоль или каталог `data_in` находятся по другим путям,
измените их во всех командах.

## Модуль политики Pandora FMS

То, что не покрывают ни переключатели, ни контексты, помещается в отдельный
небольшой модуль. Он целиком читается за минуту, и именно это следует сделать
перед установкой любого модуля.

Создайте исходный код модуля:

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

Скомпилируйте и установите его:

```bash
cd /root
checkmodule -M -m -o pandora_fms.mod pandora_fms.te
semodule_package -o pandora_fms.pp -m pandora_fms.mod
semodule -i pandora_fms.pp
```

| Правило | Если его убрать |
|---|---|
| `ptmx_t` и `devpts_t` | Веб-терминал QuickShell не сможет открыться. |
| `icmp_socket` | `ping` перестаёт работать при запуске из консоли. |
| `logrotate_t` | Журналы консоли не ротируются. |

Если какая-либо из этих функций не используется, её правило можно убрать перед
компиляцией вместе с типами и классами из `require`, которые больше не нужны.
Модуль удаляется командой `semodule -r pandora_fms`.

## Переход в принудительный режим и проверка

Выполнив все настройки, оставьте машину в разрешающем режиме, пользуйтесь
обычными функциями и просматривайте отказы, как описано в следующем разделе.
Когда новые отказы перестанут появляться, задайте принудительный режим и
перезагрузите систему:

```bash
sed -i "s/^SELINUX=.*/SELINUX=enforcing/" /etc/selinux/config
systemctl reboot
```

После загрузки проверьте режим и службы:

```sh
getenforce
systemctl --failed
```

`getenforce` должна ответить `Enforcing`, а новых служб с ошибками быть не
должно. Затем проверьте те из следующих функций, которыми вы пользуетесь:

| Функция | Проверка |
|---|---|
| Консоль | Войти в систему и пройти по обычным меню. |
| Коллекции и удалённая конфигурация | Сохранить изменение и убедиться, что файлы обновились в `data_in`. |
| Почта | Отправить тестовое письмо и убедиться, что оно дошло. |
| Сетевые инструменты | Запустить `ping`, `nmap` и `traceroute` из консоли. |
| PDF | Создать отчёт в PDF. |
| NetFlow | Открыть представление с недавними данными о потоках. |
| SNMP-ловушки | Отправить тестовую ловушку и увидеть её в консоли. |
| QuickShell | Открыть веб-терминал. |
| Ротация журналов | После следующей плановой ротации `ausearch -m AVC -c logrotate -ts today -i` не должна показывать отказов. |

Если что-то не работает и службу нужно восстановить немедленно, `setenforce 0`
возвращает разрешающий режим до следующей перезагрузки. Чтобы изменение
сохранилось, укажите `SELINUX=permissive` в `/etc/selinux/config`. Снова отключать
SELinux не нужно.

## Диагностика отказа

Воспроизведите сбой и найдите недавние отказы:

```sh
ausearch -m AVC,USER_AVC -ts recent -i
```

Каждая запись показывает процесс (`comm`), исходный контекст (`scontext`), целевой
контекст (`tcontext`), класс объекта и отклонённое разрешение. Прежде чем писать
правило, исключите самые простые причины: неверную метку
(`restorecon -Rnv <путь>` покажет, что изменилось бы) или переключатель, который
уже предусматривает это разрешение.

Если что-то не работает, а отказов нет, их может скрывать правило `dontaudit`.
Временно включите их показ:

```sh
semodule -DB
```

Воспроизведите сбой, снова найдите отказы и опять скройте их:

```sh
semodule -B
```

`audit2allow` создаёт код модуля на основе отказов:

```sh
ausearch -m AVC,USER_AVC -ts recent | audit2allow -m mymodule > mymodule.te
```

Это черновик, а не приговор. Прочитайте его и оставьте только те правила, которые
относятся к действительно неработающей функции: если передать в `audit2allow` весь
журнал аудита и установить результат, он с одинаковым усердием разрешит и законное
использование, и всё остальное. Не удаляйте журналы аудита, чтобы «навести
порядок»: это единственное свидетельство того, что произошло.

Следующие отказы появлялись во время проверки без видимого влияния на проверенные
функции, и модуль их не разрешает:

| Процесс | Отклонённый доступ |
|---|---|
| Chromium (`chromium-browse`, потоки `ThreadPool*`) | `nsfs` (также из `systemd-detect-virt`), наблюдение за файлами (`watch`), D-Bus, `sysctl_fs`, `dri`, UDP и запись в собственный каталог `fd` в `/proc`. |
| `top` | Запрос к `systemd-logind`. |
| `pgrep` | `getattr` для записей `/proc`. |
| `ssh` | Чтение файлов `selinux_config_t`. |

Обновление Pandora FMS может добавить файлы или пути. После обновления снова
примените метки и просмотрите отказы:

```sh
restorecon -R /var/www/html/pandora_console /var/spool/pandora/data_in /var/log/pandora /usr/share/httpd/.ssh
```
