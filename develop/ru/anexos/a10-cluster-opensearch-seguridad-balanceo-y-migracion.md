# Кластер OpenSearch: безопасность, балансировка нагрузки с HAProxy и миграция данных

Один узел OpenSearch выдерживает больше, чем кажется: при требованиях из раздела
[Установка](../parte-1/1.1-instalacion.md#требования-к-opensearch) он хранит
1 GB данных в сутки в течение 30 дней. Проблема приходит не в первый месяц, а в
тот день, когда этот узел останавливается, или когда журналы перестают
помещаться. В этом приложении рассказано, как перейти от одного узла к кластеру
из трёх, как защитить его собственными сертификатами и как перенести данные с
одного сервера на другой, не потеряв историю.

Установка узла, его требования и подключение к консоли описаны в разделе
[Установка](../parte-1/1.1-instalacion.md). Здесь добавляется только то, что
меняется, когда движку журналов и SIEM приходится выдерживать рабочую нагрузку.

## Когда нужен кластер, а когда хватает узла

Одного узла достаточно, пока он вмещает данные и пока его падение не больно.
Кластер нужен, когда выполняется одно из трёх условий: суточный объём журналов
больше не помещается в один узел, потеря узла оставляет SIEM без данных, или окно
обслуживания сервера не обсуждается.

С тремя узлами можно потерять один и продолжать читать и писать. С двумя — нет:
кластеру нужно большинство, чтобы выбрать, кто главный, а два узла делят голоса
поровну. Это техническая причина того, что минимум — три, а не коммерческое
предпочтение.

| Требование | Детали |
|---|---|
| Узлы | Минимум три для высокой доступности. Кластер из двух узлов не переживает падение одного |
| Оперативная память на узел | Рекомендуется 8 GB на экземпляр. Нужно оценивать по объёму данных |
| Процессор на узел | 4 ядра |
| Диск | 50 GB под систему и 100 GB под OpenSearch на узел |
| Swap | Отключён на всех узлах |
| Порты | `9200/TCP` от сервера и консоли Pandora FMS; `9300/TCP` между узлами кластера |
| Имя узла | Уникальное в кластере. Установщик использует имя машины |
| Разделение | OpenSearch, HAProxy и сервер Pandora FMS работают на разных машинах |

!!! warning "Кластер — не место для экспериментов"
    Каждый узел кластера хранит копию данных и участвует в голосованиях. Плохо
    рассчитанный по размеру узел не остаётся в стороне: он тянет за собой
    остальные.

## Установка узла

Используется тот же установщик, что и в разделе
[Установка](../parte-1/1.1-instalacion.md#установка-opensearch), один раз на
узел и с одинаковым `CLUSTER_NAME` на всех трёх. Установщик разворачивает
OpenSearch 2.19.5, создаёт сертификаты, включает плагин безопасности и оставляет
настроенным пароль `admin`.

```bash
env CLUSTER_NAME='pandora_opensearch' \
OPENSEARCH_PASS='<пароль>' \
bash -c "$(curl -SsL https://pfms.me/pandorafms-opensearch-el)"
```

Переменные, которые имеют значение в кластере:

| Переменная | Значение по умолчанию | Для чего |
|---|---|---|
| `CLUSTER_NAME` | `pandora_opensearch` | Записывает `cluster.name`. Все три узла должны его разделять |
| `OPENSEARCH_PASS` | `P4nd0r4!FMS` | Пароль пользователя `admin`. Значение по умолчанию общедоступно, и его нужно сменить |
| `DNSNAME` | `$HOSTNAME` | Имя, которое использует скрипт |
| `TZ` | `Europe/Madrid` | Часовой пояс узла |

Установщик проверяет систему, устанавливает `openssl` и `curl`, скачивает пакет,
удаляет демонстрационную конфигурацию, задаёт `network.host: 0.0.0.0`,
`cluster.name`, `node.name` с именем машины и `discovery.type: single-node`,
создаёт сертификаты в `/etc/opensearch/`, запускает службу, загружает пароль
`admin` через `securityadmin.sh` и открывает `9200` в `firewalld`, если тот
работает.

### Настройки системы перед запуском

OpenSearch использует отображённую в память память для индексов. Без этих
настроек он запускается и работает, пока объём его не свалит, и тогда ошибка не
говорит ничего полезного.

```bash
# Отображения памяти: 262144 — рекомендуемое значение
sysctl -w vm.max_map_count=262144
echo 'vm.max_map_count=262144' > /etc/sysctl.d/99-opensearch.conf

# Без swap. Если на узле он уже активен, отключите его, пока решаете
swapoff -a

# Открытые файлы
cat > /etc/security/limits.d/99-opensearch.conf <<'EOF'
opensearch soft nofile 65535
opensearch hard nofile 65535
EOF
```

*Swap* на узле OpenSearch отключается потому, что движок ожидает медленный и
предсказуемый доступ к диску. Если система начинает уходить в подкачку, кластер
деградирует так, что этого не заметит ни одно оповещение о процессоре.

!!! note "В контейнере `sysctl` меняется снаружи"
    Внутри непривилегированного контейнера `sysctl -w vm.max_map_count`
    отвечает «permission denied». Значение задаётся на хосте, в его
    `/etc/sysctl.d/`, и контейнер его наследует.

### Куча (heap) и ловушка контейнера

Скрипт комментирует строки `-Xms1g` и `-Xmx1g` в
`/etc/opensearch/jvm.options`. Это позволяет JVM самой выбрать размер кучи по
доступной памяти. На физической машине она видит машину; в контейнере или на
виртуальной машине с ограничением памяти она видит память хоста.

В испытаниях кластера три контейнера по 3 GiB видели по 29,1 GB каждый. С
незафиксированной кучей OpenSearch зарезервировал бы память, которой нет, и узел
погиб бы от её нехватки. Всегда фиксируйте оба значения, равные между собой, и
никогда выше половины оперативной памяти узла:

```
-Xms1g
-Xmx1g
```

## Формирование кластера из трёх узлов

Каждый узел устанавливается отдельно и остаётся кластером из одного. Следующий
процесс их объединяет. Имена в примерах — `node1`, `node2` и `node3`.

### 1. Установка на три узла

С одинаковыми `CLUSTER_NAME` и паролем:

```bash
env CLUSTER_NAME='pandora_opensearch' OPENSEARCH_PASS='<пароль>' \
bash -c "$(curl -SsL https://pfms.me/pandorafms-opensearch-el)"
```

### 2. Ненадолго открываем кластер

!!! danger "Отключённая безопасность — это открытый кластер"
    Этот шаг оставляет кластер без аутентификации: любой, кто дотянется до
    `9200`, может читать и писать. Это длится минуты, а не дни. Не делайте этого
    на сервере, доступном из интернета.

На **каждом** узле отредактируйте `/etc/opensearch/opensearch.yml`:

1. Закомментируйте строку одиночного узла:

   ```yaml
   #discovery.type: single-node
   ```

2. Добавьте эти строки с реальными IP и реальными именами узлов:

   ```yaml
   plugins.security.disabled: true
   discovery.seed_hosts: ["<IP_NODE1>", "<IP_NODE2>", "<IP_NODE3>"]
   cluster.initial_cluster_manager_nodes: ["node1", "node2", "node3"]
   ```

`discovery.seed_hosts` несёт **адреса**; `cluster.initial_cluster_manager_nodes` —
**имена** узлов, те, что уже указаны в `node.name`.

3. Зафиксируйте кучу в `jvm.options`, как объяснено выше. На узле с 3 GiB —
   `-Xms1g` и `-Xmx1g`.

### 3. Удаление данных новых узлов и запуск

Остановите службу на трёх узлах. На узлах **2 и 3** удалите каталог данных. Не
делайте этого на узле 1: там живёт индекс безопасности с паролем `admin`.

```bash
systemctl stop opensearch          # на трёх узлах
rm -rf /var/lib/opensearch/*       # только на node2 и node3
systemctl start opensearch         # сначала node1, затем node2 и node3
```

Запустите узел 1 и дождитесь, пока он ответит, прежде чем запускать два других.
Поскольку безопасность отключена, обращение идёт по простому HTTP:

```bash
curl 'http://127.0.0.1:9200/_cat/nodes?v'
curl 'http://127.0.0.1:9200/_cluster/health?pretty'
```

Должны появиться три узла и одна `*` в столбце `cluster_manager`. Состояние может
задержаться на `yellow`, пока распределяются реплики; дождитесь `green`, прежде
чем продолжать.

### 4. Открытие портов

```bash
firewall-cmd --zone=public --add-port=9300/tcp --permanent    # между узлами
firewall-cmd --zone=public --add-port=9200/tcp --permanent    # от Pandora FMS
firewall-cmd --reload
```

Ещё лучше — ограничить по источнику, а не открывать порт всем:

```bash
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<IP>" port port="9300" protocol="tcp" accept'
```

`9300` никогда не открывается за пределы кластера. Это транспортный порт между
узлами, и в нём нет аутентификации пользователей: его защищает сертификат.

### 5. Снова включаем безопасность

На каждом узле удалите `plugins.security.disabled: true` из `opensearch.yml` (или
задайте `false`). И пока больше ничего не добавляйте: следующий шаг решает, какие
сертификаты использует кластер.

## Сертификаты: собственный CA и отдельный сертификат для каждого узла

Кластер OpenSearch защищается в три слоя, и их стоит чётко понимать, прежде чем
трогать файлы:

| Слой | Что защищает | Где настраивается |
|---|---|---|
| HTTPS на `9200` | Соединение консоли и сервера Pandora FMS | `plugins.security.ssl.http.*` |
| Взаимный TLS на `9300` | Трафик между узлами: каждый узел доказывает, кто он | `plugins.security.ssl.transport.*` |
| Аутентификация пользователей | Кто спрашивает и кто администрирует | `internal_users.yml` и `securityadmin.sh` |

Установщик оставляет CA, сертификат администрирования и сертификат узла в
`/etc/opensearch/`. Все они — ECDSA P-256 с подписью SHA-256 и сроком действия
730 дней. Для кластера они служат отправной точкой, но сертификат узла не несёт
настоящего имени машины, а это важно, как только узлы начинают говорить друг с
другом.

### Сертификат на узел, а не копия

Есть два способа дать сертификаты трём узлам, и они не равноценны.

| | Общий сертификат | По сертификату на узел |
|---|---|---|
| Ключ CA и `admin` | Копируется на все узлы | Только на узле 1 |
| Ключ узла | Один, скопированный на все | Создаётся на каждом узле и не выходит из него |
| Проверка имени | Её нужно отключать | Включена |
| `nodes_dn` | Один DN, DN узла 1 | По одному DN на узел |
| Скомпрометированный узел | Может подписывать сертификаты, действовать как `admin` и выдавать себя за любой узел | Может пользоваться только своей собственной личностью |

Копирование PEM узла 1 работает и делается быстро: это метод, который описывает
руководство LINCE, и для лаборатории он годится. В рабочей среде это проблема,
потому что ключ CA оказывается на трёх машинах и весь кластер зависит от того,
что ни одна из них не будет скомпрометирована.

**Стандартная процедура в этом приложении — следующая**: CA, которая не покидает
узел 1, и по сертификату на узел, подписанному ею. В первый раз это стоит дороже
— ключ, запрос и подпись на каждую машину —; дальше добавление узла
превращается в повторение этих трёх шагов.

### Генерация ключа и запроса на каждом узле

На трёх узлах, с `root`. Закрытый ключ не покидает машину:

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

!!! warning "SAN — это не `hostname -f`"
    Сертификат должен перечислять имя, которое **возвращает резолвер** для IP
    узла, получаемое через `getent hosts <IP>`, а не то, что возвращает
    `hostname -f`. В испытаниях `hostname -f` выдавал `node3`, а резолвер
    возвращал `node3.incus`; с коротким именем и IP кластер не собирался, и в
    журнале повторялось
    `No subject alternative DNS name matching <имя> found`. Если кластер не
    запускается, а сертификат выглядит корректным, смотрите в первую очередь
    сюда.

Отправьте каждый запрос на узел 1:

```bash
scp /root/$H.csr root@<IP_NODE1>:/root/
```

### Подпись на узле 1 и раздача

Узел 1 — единственный, где хранится CA. Он подписывает три запроса, включая свой:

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

Каждый узел получает свой подписанный сертификат и открытую часть CA. Больше
ничего:

```bash
scp /root/node2.pem root@<IP_NODE2>:/etc/opensearch/node.pem
scp /etc/opensearch/root-ca.pem root@<IP_NODE2>:/etc/opensearch/
scp /root/node3.pem root@<IP_NODE3>:/etc/opensearch/node.pem
scp /etc/opensearch/root-ca.pem root@<IP_NODE3>:/etc/opensearch/
cp /root/node1.pem /etc/opensearch/node.pem
```

Копируемый `root-ca.pem` заменяет тот, что установщик создал на узлах 2 и 3: с
этого момента единственный CA кластера — CA узла 1, и поэтому следующий шаг
удаляет ключи с остальных.

### Убираем лишнее

Узлы 2 и 3 не должны сохранять ключ CA или сертификат администрирования. Если они
их сохранят, вся предыдущая работа не имела смысла:

```bash
chown opensearch:opensearch /etc/opensearch/node.pem /etc/opensearch/root-ca.pem
chmod 644 /etc/opensearch/node.pem /etc/opensearch/root-ca.pem
rm -f /etc/opensearch/node1.pem /etc/opensearch/node1-key.pem /root/*.csr

# только на node2 и node3
rm -f /etc/opensearch/root-ca-key.pem /etc/opensearch/admin.pem \
      /etc/opensearch/admin-key.pem /etc/opensearch/root-ca.srl
```

На узле 1 `ls /etc/opensearch/*.pem` показывает шесть файлов. На двух других —
три: `node.pem`, `node-key.pem` и `root-ca.pem`.

### Направляем `opensearch.yml` на новые файлы

На каждом узле замените пути к сертификату установщика и объявите по одному DN на
узел:

```bash
sed -i 's|/etc/opensearch/node1.pem|/etc/opensearch/node.pem|; s|/etc/opensearch/node1-key.pem|/etc/opensearch/node-key.pem|' /etc/opensearch/opensearch.yml
```

```yaml
plugins.security.nodes_dn:
  - 'CN=node1,OU=IT,O=PANDORA,L=MADRID,ST=MADRID,C=ES'
  - 'CN=node2,OU=IT,O=PANDORA,L=MADRID,ST=MADRID,C=ES'
  - 'CN=node3,OU=IT,O=PANDORA,L=MADRID,ST=MADRID,C=ES'
```

Оставьте `plugins.security.authcz.admin_dn` как есть: это DN сертификата
администрирования, который по-прежнему живёт только на узле 1. И не добавляйте
`enforce_hostname_verification: false`: с отдельным сертификатом на каждый узел
проверка по умолчанию — как раз то, что нужно.

Перезапустите по порядку и проверьте:

```bash
systemctl restart opensearch       # node1, затем node2 и node3
curl -sk -u admin:'<пароль>' 'https://127.0.0.1:9200/_cat/nodes?v'
curl -sk -u admin:'<пароль>' 'https://127.0.0.1:9200/_cluster/health?pretty'
```

### Переход с общего сертификата на сертификаты по узлам

Если кластер собирали копированием PEM узла 1, можно перейти на метод с
сертификатом на узел, не потеряв данные, с одной остановкой. Прежде всего
скопируйте конфигурацию каждого узла:
`cp -a /etc/opensearch /root/opensearch-etc.bak`.

1. Остановите OpenSearch на трёх узлах.
2. Создайте ключи и запросы, подпишите, раздайте и уберите лишнее — точно так же,
   как выше. Здесь уборка важна вдвойне: нужно удалить `node1.pem` и
   `node1-key.pem` у всех, а CA и сертификат `admin` — на узлах 2 и 3.
3. Отредактируйте `opensearch.yml`, как выше, и вдобавок удалите строку, которая
   существовала только из-за общего сертификата:

   ```bash
   sed -i '/^plugins.security.ssl.transport.enforce_hostname_verification: false/d' /etc/opensearch/opensearch.yml
   ```

4. Запустите узел 1, а потом два остальных. Не удаляйте данные: индекс
   безопасности и пароль `admin` остаются на месте.
5. Проверьте так же, как в предыдущем шаге.

Если приходится исходить из того, что скомпрометированный узел мог пользоваться
старым CA, этот путь не подходит: нужно выпустить новый CA на узле 1, подписать
им сертификаты узлов и переделать сертификат `admin` через `securityadmin.sh`.
Этот вариант не проверялся.

## Усиление защиты доступа

Предыдущее защищает личность узлов. Остаётся то, что защищает вход: пароли,
протоколы и открытая поверхность. Ничего из этого не нужно, чтобы кластер
запустился, и именно поэтому об этом забывают.

### Пароль `admin`

Пароль установщика по умолчанию опубликован в этом же приложении, так что он
ничего не защищает. Он меняется с узла 1, единственного, где есть сертификат
администрирования:

```bash
export OPENSEARCH_JAVA_HOME=/usr/share/opensearch/jdk
/usr/share/opensearch/plugins/opensearch-security/tools/hash.sh -p '<новый_пароль>'
```

Хеш применяется через `securityadmin.sh` к `internal_users.yml`, а затем пароль
обновляется на экранах консоли Pandora FMS. Не используйте повторно пароль базы
данных Pandora: если утечёт один, вы не хотите, чтобы утёк и второй.

!!! note "Пароль живёт в индексе безопасности"
    Если вы удалите каталог данных **всех** узлов, индекс безопасности исчезнет
    вместе с паролем. Снова выполните шаг настройки пароля из установщика с узла 1.

### TLS: что согласовывать, а что нет

OpenSearch по умолчанию принимает TLS 1.2 и 1.3 с широким набором шифров.
Ограничить его дёшево и убирает со стола шифры, которые уже никто не должен
принимать. В только что выполненной установке, без этого блока, `9200`
согласовывает CBC-шифры вроде `ECDHE-ECDSA-AES128-SHA`.

!!! warning "Применяйте это после сертификатов, а не до"
    Шифры из списка — `ECDHE_ECDSA`, и они согласовываются только с
    сертификатами ECDSA. Если применить их в старой установке, которая всё ещё
    использует сертификаты RSA от установщика, `9200` перестанет принимать
    соединения после перезапуска; в этом случае используйте эквивалентные
    `ECDHE_RSA`.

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

Блок повторяется для `http` и для `transport`, потому что это два разных
соединения и настраиваются они отдельно. Шифры из списка — AEAD: ни один не
использует CBC. И они `ECDHE_ECDSA`, потому что сертификаты — ECDSA; с
сертификатом RSA понадобились бы эквивалентные `ECDHE_RSA`.

Этот набор совпадает с тем, который требует сертификация Pandora FMS, и на этом
сходство кончается: здесь он предложен по техническим соображениям, а не потому,
что нужен особый режим установщика. Кому предстоит сертификация, найдёт полный
набор с обоснованием в документации сертификации.

### Открытая поверхность

- `9300` только между узлами, никогда извне кластера.
- `9200` только от сервера и консоли Pandora FMS, а также от балансировщика, если
  он есть.
- Страница статистики HAProxy (ниже) несёт собственные учётные данные, на порту,
  отличном от `9200`, и отключается, если в неё не собираются смотреть.

!!! warning "Ничто из этого не заменяет резервную копию"
    Хорошо защищённый кластер всё равно теряет данные, если кто-то удалит индекс.
    Резервная копия журналов описана в разделе
    [миграция данных](#миграция-данных-между-серверами), а остальной системы — в
    [Backup и restore](../parte-6/6.8-backup-y-restore.md).

## Проверка кластера и тест высокой доступности

Когда кластер сформирован и безопасность включена, это минимальный набор проверок:

```bash
systemctl is-active opensearch
curl -sk -u admin:'<пароль>' https://127.0.0.1:9200
curl -sk -u admin:'<пароль>' 'https://127.0.0.1:9200/_cat/nodes?v'
curl -sk -o /dev/null -w '%{http_code}\n' -u admin:mal https://127.0.0.1:9200   # 401

echo | openssl s_client -connect 127.0.0.1:9200 2>/dev/null \
  | openssl x509 -noout -text | grep 'NIST CURVE'
echo | openssl s_client -connect 127.0.0.1:9200 -tls1_2 -brief 2>&1 \
  | grep -iE 'protocol version|ciphersuite'
echo | openssl s_client -connect 127.0.0.1:9200 -tls1_3 -brief 2>&1 \
  | grep -iE 'protocol version|ciphersuite'
```

Ожидайте `401` при неверном пароле, `TLSv1.2` с шифром `-GCM-` и `TLSv1.3`, и
ничего с TLS 1.0 или 1.1: эти два даже не доходят до согласования. Повторите
проверку сертификата и шифров для `9300` — того, что говорит между узлами.

!!! note "Не используйте `grep '^New,'` для чтения версии"
    С OpenSSL 3.5 эта строка печатает `TLSv1.0` в сессии, которая на самом деле
    TLS 1.2, потому что показывает унаследованное поле версии из записи. Решает
    строка `Protocol version:`, которая выводится с `-brief`. С `New,`
    приходишь ровно к противоположному выводу.

То, что кластер в `green`, не доказывает, что он выдержит падение. А вот это
доказывает:

```bash
# Тестовый индекс с копией на каждом узле
curl -sk -u admin:'<пароль>' -XPUT https://127.0.0.1:9200/clustertest \
  -H 'Content-Type: application/json' \
  -d '{"settings":{"number_of_shards":1,"number_of_replicas":2}}'
curl -sk -u admin:'<пароль>' -XPOST 'https://127.0.0.1:9200/clustertest/_doc?refresh=true' \
  -H 'Content-Type: application/json' -d '{"msg":"ha-test"}'
curl -sk -u admin:'<пароль>' 'https://127.0.0.1:9200/_cat/shards/clustertest?v'
```

Остановите узел, который является *cluster manager*. С другого узла: выбирается
новый manager, состояние переходит в `yellow` с двумя узлами, и чтение с записью
продолжаются. Если первичный *шард* был на том же узле, ещё и реплика становится
первичной; если он был на другом, повторите остановку с тем узлом, чтобы проверить
распределение *шардов*, потому что эти две роли не обязаны совпадать. После
повторного запуска остановленного узла возвращается `green` с документами на всех
трёх. Удалите тестовый индекс в конце:
`curl -sk -u admin:'<пароль>' -XDELETE https://127.0.0.1:9200/clustertest`.

## Балансировка с HAProxy

Кластер из трёх узлов уже избыточен, но консоль умеет указывать только один
адрес. HAProxy ставит этот адрес перед тремя узлами, распределяет запросы,
отстраняет узел, если тот перестал отвечать, и служит единой точкой для
шифрования. Он идёт на отдельной машине: если балансировщик падает, консоль
остаётся без движка журналов, даже если кластер в полном порядке.

```bash
dnf install -y haproxy
cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.default
```

Минимальная конфигурация в `/etc/haproxy/haproxy.cfg`:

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
    stats auth admin:<пароль>
```

`ssl verify none` означает, что HAProxy шифрует соединение с узлами, но не
проверяет их сертификат. С сертификатами на каждый узел проверку можно включить,
указав на CA; в лаборатории это себя не оправдывает, поэтому в примере оставлено
как есть. `check` — то, что делает балансировку полезной: без него HAProxy
продолжает отправлять запросы на остановленный узел.

Сертификат HAProxy идёт в один файл PEM, где ключ и сертификат вместе:

```bash
mkdir -p /etc/haproxy/certs && cd /etc/haproxy/certs
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout haproxy.key -out haproxy.crt -subj "/CN=haproxy.local"
cat haproxy.key haproxy.crt > haproxy.pem
systemctl restart haproxy
```

В рабочей среде этот сертификат выдаёт доверенный CA: именно его видит консоль
Pandora FMS. Проверьте распределение с машины HAProxy: два вызова подряд к
`https://127.0.0.1:9200/` не обязаны вернуть один и тот же узел. Страница
статистики остаётся на
`http://<IP_HAPROXY>:8404/haproxy?stats` и показывает состояние каждого узла; если
в неё не собираются заглядывать, блок `listen stats` комментируется, а порт
закрывается.

!!! note "HAProxy и Keepalived — не одно и то же"
    HAProxy распределяет нагрузку. Keepalived даёт высокую доступность самому
    балансировщику, с виртуальным IP, который перескакивает с машины на машину,
    когда основная отказывает. Если балансировщик — единая точка, нужны оба.

## Подключение Pandora FMS

Подключение делается из консоли, и порядок важен:

1. Установите лицензию **Pandora SIEM** в разделе **Управление → Настройки →
   Лицензия**.
2. **Настройки → Сборщик журналов**: включите его, укажите IP одного узла или
   балансировщика, порт `9200`, *Использовать HTTPS*, пользователя `admin` и его
   пароль, и нажмите **Обновить**.
3. **Настройки → SIEM**: включите его с теми же данными и нажмите **Обновить**.

Эти два **Обновить** — не форма, которая сохраняет настройки. Они создают в
OpenSearch *конвейер* `add_queue_timestamp` и шаблон индекса `pandorafms`. Сервер
SIEM находит журналы по полю `queue_timestamp`, которое добавляет этот *конвейер*,
и ничего не обрабатывает, если шаблона нет.

!!! danger "Не включайте сборщик, вписывая *токены* вручную"
    Если пропустить экраны и заполнить *токены* в базе данных, журналы
    индексируются без `queue_timestamp`, и SIEM их никогда не обработает.
    OpenSearch создаёт индекс на каждый день, а шаблон действует только на новые
    индексы, так что в рабочей среде эти журналы не восстановятся до следующего
    дня. Сделайте оба **Обновить** до отправки первого журнала.

Индексы, которые вы увидите, называются `pandorafms-<идентификатор>-<дата>` для
журналов и `siem-pandorafms-decoded-*` и `siem-pandorafms-events-*` для того, что
обрабатывает SIEM. В кластере указывают на любой узел: все отвечают на `9200`.

Распределение *шардов* и реплик настраивается в консоли, а не созданием шаблона
вручную. С тремя узлами правильно — три *шарда* и две реплики: по одной копии
каждого *шарда* на каждом узле.

## Миграция данных между серверами

Перенести историю из одного OpenSearch в другой можно *снимком* файловой системы.
Он годится и для смены сервера, и для пересборки кластера, и для того, чтобы
забрать журналы в новую среду.

### Подготовка источника и назначения

На обоих серверах объявите каталог *резервных копий* в
`/etc/opensearch/opensearch.yml` и перезапустите:

```yaml
path.repo: ["/var/backups/opensearch"]
```

```bash
systemctl restart opensearch
```

### Этап 1: снимок на источнике

```bash
mkdir -p /var/backups/opensearch
rm -rf /var/backups/opensearch/*
chown -R opensearch:opensearch /var/backups/opensearch/
chmod -R 775 /var/backups/opensearch/
```

Зарегистрируйте репозиторий и запустите *снимок* всего:

```bash
curl -X DELETE "https://localhost:9200/_snapshot/migration" -u 'admin:<пароль>' -k
curl -X PUT "https://localhost:9200/_snapshot/migration" \
  -u 'admin:<пароль>' -k -H "Content-Type: application/json" \
  -d '{"type":"fs","settings":{"location":"/var/backups/opensearch","compress":true}}'

curl -X PUT "https://localhost:9200/_snapshot/migration/migration?wait_for_completion=true" \
  -u 'admin:<пароль>' -k -H "Content-Type: application/json" \
  -d '{"indices":"*","include_global_state":true}'
```

С `wait_for_completion=true` терминал ждёт до завершения. После этого упакуйте и
отправьте:

```bash
du -sh /var/backups/opensearch/
tar -czvf /tmp/opensearch_migration.tar.gz -C /var/backups/opensearch .
scp /tmp/opensearch_migration.tar.gz root@<IP_НАЗНАЧЕНИЯ>:/tmp/
```

### Этап 2: восстановление на назначении

Остановите сервер Pandora FMS, прежде чем трогать движок журналов, иначе консоль
продолжит обращаться к OpenSearch, который остаётся без индексов:

```bash
systemctl stop pandora_server

mkdir -p /var/backups/opensearch
rm -rf /var/backups/opensearch/*
tar -xzvf /tmp/opensearch_migration.tar.gz -C /var/backups/opensearch/
chown -R opensearch:opensearch /var/backups/opensearch/
chmod -R 755 /var/backups/opensearch/
```

Зарегистрируйте тот же репозиторий, удалите индексы по умолчанию и восстановите:

```bash
curl -X PUT "https://localhost:9200/_snapshot/migration" \
  -u 'admin:<пароль>' -k -H "Content-Type: application/json" \
  -d '{"type":"fs","settings":{"location":"/var/backups/opensearch","compress":true}}'

curl -X DELETE \
  "https://localhost:9200/pandorafms-*,.opensearch-observability,.plugins-ml-config,security-auditlog-*,top_queries-*,.opensearch-sap-*" \
  --cert /etc/opensearch/admin.pem --key /etc/opensearch/admin-key.pem -k

curl -X POST "https://localhost:9200/_snapshot/migration/migration/_restore" \
  --cert /etc/opensearch/admin.pem --key /etc/opensearch/admin-key.pem -k \
  -H "Content-Type: application/json" \
  -d '{"indices":"*,-.opendistro_security","include_global_state":true,"partial":false}'
```

Восстановление должно ответить `{"accepted":true}`. `-` в `-.opendistro_security` —
не мелочь: если этот индекс восстановить, плагин безопасности заблокирует сам
себя и узел перестанет отвечать на `securityadmin.sh`. Команды используют
сертификат администрирования, потому что в этом приложении кластер работает с
сертификатами на узел, а такой сертификат существует только на узле 1.

### Этап 3: проверка

```bash
curl -X GET "https://localhost:9200/_cat/indices?v" \
  --cert /etc/opensearch/admin.pem --key /etc/opensearch/admin-key.pem -k
systemctl start pandora_server
```

Индексы должны появиться со своими документами, а консоль — снова показывать
журналы.

## Типичные проблемы

<div class="table-fit" markdown>

| Симптом | Обычная причина | На что смотреть |
|---|---|---|
| Кластер не формируется | `9300` не доходит, разный `cluster.name`, повторяющееся имя узла или опечатка в `initial_cluster_manager_nodes` | Связность между узлами, три значения в каждом `opensearch.yml` и `/var/log/opensearch/<CLUSTER_NAME>.log` |
| Кластер в `yellow` и не переходит в `green` | Диск заполнен больше чем на 85 %: OpenSearch не назначает реплики. В контейнере он может читать диск хоста | `_cluster/allocation/explain` говорит `disk_threshold`; смотрите `df -h` и watermark распределения |
| `No subject alternative DNS name matching` | SAN не содержит имени, которое возвращает `getent hosts <IP>` | Пересоздайте сертификат с `DNS:$H,DNS:$FQDN,IP:$IP` |
| Узел не присоединяется и хранит данные предыдущего кластера | Его каталог данных принадлежит другому кластеру | Остановите его и очистите `/var/lib/opensearch/*` |
| Пароль `admin` утерян | Каталог данных удалили на всех узлах | Снова выполните шаг с паролем через `securityadmin.sh` с узла 1 |
| OpenSearch умирает, ничего не объясняя | Незафиксированная куча в контейнере или выше половины оперативной памяти | `-Xms` и `-Xmx` в `jvm.options` |
| Служба работает, но консоль не показывает журналы | Пропущено одно из двух **Обновить** или сборщик включён через *токены* | Повторите **Log Collector** и **SIEM** и проверьте шаблон `pandorafms` |
| HAProxy продолжает отправлять запросы на остановленный узел | В строке `server` нет `check` | Блок `backend` и страница статистики |

</div>
