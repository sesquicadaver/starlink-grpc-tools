# Як користуватися інструментами starlink-grpc-tools

Цей документ описує роботу з кожним інструментом репозиторію. Загальний огляд українською — у [README.uk.md](README.uk.md). Значення полів даних описані на початку `starlink_grpc.py`.

Команди нижче виконуються з кореня репозиторію в активованому віртуальному середовищі. Якщо `192.168.100.1:9200` недоступна, більшість скриптів повідомляють про помилку зв’язку. Виняток — `dish_grpc_text.py` у режимі `status`: він пише стан `DISH_UNREACHABLE`.

## Підготовка

Потрібен Python 3.7 або новіший і доступ до тарілки за адресою `192.168.100.1`, порт `9200`. Якщо застосунок Starlink у цій мережі не бачить тарілку, скрипти теж її не побачать.

```shell
python3 -m venv venv
source venv/bin/activate
pip install --upgrade -r requirements.txt
```

Перевірка, що скрипт запускається і показує довідку:

```shell
python3 dish_grpc_text.py -h
```

Генерувати модулі `spacex_api` не потрібно. Скрипти отримують опис протоколу з тарілки через gRPC reflection. Виняток — `dump_dish_status.py`.

Іншу адресу тарілки більшість скриптів приймає параметром `-g` або `--target`. У `dish_control.py` і `dish_obstruction_map.py` цей параметр називається `-e`.

## Спільні правила gRPC-скриптів збору

Скрипти `dish_grpc_text.py`, `dish_grpc_influx.py`, `dish_grpc_influx2.py`, `dish_grpc_sqlite.py` і `dish_grpc_mqtt.py` беруть спільні параметри з `dish_common.py`.

Режими стану:

- `status` — поточний стан, версії, ping, швидкість, GPS, напрямок антени, бітова маска алертів.
- `obstruction_detail` — деталі перешкод. Поля клинів наразі застарілі і приходять як порожні значення; лишається `valid_s`.
- `alert_detail` — окремі алерти. Набір алертів змінюється з прошивкою.
- `location` — широта, довгота, висота. Станом на травень 2026 року для більшості тарифів gRPC ці дані вже не віддає.
- `software_update_detail` — прогрес оновлення і готовність до перезавантаження.

Режими статистики історії:

- `ping_drop` — втрати ping.
- `ping_run_length` — тривалість суцільних обривів.
- `ping_latency` — затримка ping.
- `ping_loaded_latency` — затримка залежно від навантаження. Позначено як експериментальне.
- `usage` — завантажені та відправлені байти за вікно.
- `power` — потужність і енергія. На обладнанні без цього датчика значення будуть нульові.

Режим `bulk_history` пише посекундні зразки, а не зведення. Його підтримують текстовий скрипт, обидва клієнти InfluxDB і sqlite. MQTT і Prometheus його не приймають.

Спільні параметри:

- `-t СЕКУНДИ` — повторювати збір. Без цього параметра, або з `-t 0`, скрипт виконує один цикл і завершується. Інтервал можна задати дробовим числом.
- `-v` — докладний вивід.
- `-N` — писати булеві значення як `1` і `0`.
- `-s КІЛЬКІСТЬ` — скільки зразків історії брати. Якщо не задано і є `-t` не менше 1, береться ціла частина інтервалу; інакше беруться всі доступні зразки. Явне `-s` також вимикає пошук попереднього лічильника там, де скрипт його шукає.
- `-a` — брати всі коректні зразки.
- `-j` — не запам’ятовувати лічильник історії між циклами.
- `-o N` — опитувати історію N циклів і лише потім рахувати статистику. N має бути не менше 2 і діє лише разом із `-t` більшим за 0.
- `@файл` — читати додаткові аргументи з файлу, по одному в рядку.

Буфер історії тарілки покриває приблизно останні 15 хвилин. Для безперервного запису історії або статистики інтервал `-t` має бути меншим за 900 секунд.

Приклад вікна, довшого за буфер: історія читається щохвилини, статистика `ping_drop` друкується раз на годину.

```shell
python3 dish_grpc_text.py -t 60 -o 60 ping_drop
```

Тарілка не додає мітку часу до стану та історії. Скрипти ставлять час із годинника комп’ютера, тому годинник варто синхронізувати через NTP.

Зупинка: Ctrl+C або `SIGTERM`. `dish_grpc_text.py`, клієнти InfluxDB і `dish_grpc_sqlite.py` перед виходом дописують уже накопичену статистику історії, якщо було задано `-o` не менше 2. MQTT цього не робить.

## dish_grpc_text.py

Друкує вибрані групи в CSV або, з `-v`, у текстовому вигляді. Типово пише в стандартний вивід.

Один знімок стану:

```shell
python3 dish_grpc_text.py -v status alert_detail
```

Заголовок CSV без звернення до тарілки для більшості режимів. Для груп стану, крім `location`, скрипт усе одно читає імена полів із тарілки:

```shell
python3 dish_grpc_text.py -H status ping_drop
```

Запис у файл і подальше продовження історії з останнього `end_counter` у цьому файлі:

```shell
python3 dish_grpc_text.py -O status.csv -t 30 status
python3 dish_grpc_text.py -O ping.csv -t 60 ping_drop
```

Читання попереднього лічильника з файлу відбувається лише для статистики історії, коли файл задано через `-O` і не вказано `-s`. Параметри `-k`, `-j` і `-v` це читання вимикають.

Обмеження CSV, без `-v`:

- `bulk_history` не можна поєднувати з іншими режимами.
- статистику історії з `-o` не можна поєднувати з режимами стану, бо ці дані з’являються з різною частотою.

Для `alert_detail` CSV незручний: кількість і порядок алертів можуть змінитися після оновлення прошивки. Стабільніша величина — поле `alerts` у режимі `status`.

Якщо недоступний режим `status`, скрипт пише стан `DISH_UNREACHABLE` і не вважає це фатальною помилкою.

## dish_grpc_influx.py

Пише ті самі групи в InfluxDB 1.x. База має існувати заздалегідь. Типові значення: хост `localhost`, база `starlinkstats`.

```shell
python3 dish_grpc_influx.py -n 127.0.0.1 -p 8086 -D starlinkstats -t 30 status alert_detail
```

Вимірювання:

- `spacex.starlink.user_terminal.status`
- `spacex.starlink.user_terminal.history`
- `spacex.starlink.user_terminal.ping_stats`
- `spacex.starlink.user_terminal.usage`
- `spacex.starlink.user_terminal.power`

У тегу `id` записується ідентифікатор тарілки.

Параметри сервера: `-n` хост, `-p` порт, `-U` користувач, `-P` пароль, `-D` база, `-R` retention policy, `-S` TLS зі стандартними сертифікатами, `-C` TLS із указаним CA, `-I` TLS без перевірки сертифіката. Пароль без імені користувача скрипт відхиляє.

Ті самі значення можна задати змінними `INFLUXDB_HOST`, `INFLUXDB_PORT`, `INFLUXDB_USER`, `INFLUXDB_PWD`, `INFLUXDB_DB`, `INFLUXDB_RP`. `INFLUXDB_SSL` зі значенням `secure` вмикає TLS зі стандартними сертифікатами, `insecure` вмикає TLS без перевірки сертифіката. Інше непорожнє значення вмикає TLS і передається клієнту як параметр перевірки сертифіката. Порожня змінна ігнорується. `-k` вимикає пошук попереднього лічильника лише в режимі `bulk_history`.

У режимі `bulk_history` скрипт шукає в базі останній лічильник і підлаштовує час, щоб після перезапуску не дублювати секунди. Пошук вимикає `-k`. Точки пишуться пачками; черга обмежена, щоб збій бази не з’їдав пам’ять безмежно.

## dish_grpc_influx2.py

Те саме для InfluxDB 2.x. Типовий URL — `http://localhost:8086`, типовий bucket — `starlinkstats`.

```shell
python3 dish_grpc_influx2.py \
  -u http://127.0.0.1:8086 \
  -T "$INFLUXDB_TOKEN" \
  -B starlinkstats \
  -O "$INFLUXDB_ORG" \
  -t 30 status alert_detail ping_drop
```

Параметри: `-u` URL, `-T` токен, `-B` bucket, `-O` організація, `-k` не шукати попередній лічильник у режимі `bulk_history`, `-C` CA для HTTPS, `-I` не перевіряти сертифікат HTTPS. Параметри TLS скрипт приймає лише для URL, що починається з `https:`. На відміну від клієнта 1.x, тут немає окремого `-S`: HTTPS вмикається самою адресою.

Змінні середовища: `INFLUXDB_URL`, `INFLUXDB_TOKEN`, `INFLUXDB_Bucket`, `INFLUXDB_ORG`. `INFLUXDB_SSL` може бути `secure`, `insecure` або шляхом до CA.

Імена вимірювань такі самі, як у клієнта 1.x.

## dish_grpc_sqlite.py

Пише в локальний файл SQLite. Файл бази вказується перед режимами.

```shell
python3 dish_grpc_sqlite.py -t 30 starlink.sqlite status alert_detail
python3 dish_grpc_sqlite.py -t 10 starlink.sqlite bulk_history
```

Таблиці: `status`, `history`, `ping_stats`, `usage`, `power`. Ключ рядка — час і `id` тарілки. Масиви зберігаються одним текстовим полем зі значеннями через кому.

Під час першого запуску скрипт створює схему версії 5 за полями, які зараз віддає тарілка, тому тарілка має бути доступна. Якщо прошивка додала новий алерт, запис `alert_detail` може впасти з помилкою на кшталт `table status has no column named alert_...`. Тоді повторіть запуск із `-f`: скрипт перебудує таблиці і перенесе колонки, які є і в старій, і в новій схемі. Зниження версії схеми без `-f` скрипт відхиляє. `-f` може відкинути дані колонок, яких немає в новій схемі.

Перед циклом скрипт читає з бази останній `end_counter` або `counter` і продовжує історію з цього місця, якщо не задано `-s`. Це читання також вимикають `-k` або `-j`.

## dish_grpc_mqtt.py

Публікує поля на MQTT-брокер. Типовий хост — `localhost`. Режим `bulk_history` не підтримується.

Окремі теми, по одному полю:

```shell
python3 dish_grpc_mqtt.py -n 127.0.0.1 -p 1883 -t 10 status alert_detail
```

Тема має вигляд `starlink/dish_<група>/<id>/<поле>`. Група — `status`, `ping_stats`, `usage` або `power`. Масив публікується рядком через кому.

Один JSON на тарілку:

```shell
python3 dish_grpc_mqtt.py -n 127.0.0.1 -J -t 10 status ping_drop
```

Тоді повідомлення йде в тему `starlink/<id>`, а всередині поля згруповані як `dish_status`, `dish_ping_stats`, `dish_usage`, `dish_power`. Значення `NaN` у JSON не потрапляють.

Інші параметри: `-U` і `-P` для автентифікації, `-S` TLS, `-C` TLS із файлом CA, `-I` TLS без перевірки сертифіката. Змінні середовища: `MQTT_HOST`, `MQTT_PORT`, `MQTT_USERNAME`, `MQTT_PASSWORD`, `MQTT_SSL`. Для `MQTT_SSL` значення `false` вимикає TLS, `secure` і `insecure` вмикають відповідний режим, інше непорожнє значення вважається шляхом до CA.

На відміну від решти скриптів запису, MQTT не має окремого дописування статистики під час зупинки: публікується лише те, що зібрано в поточному циклі.

## dish_grpc_prometheus.py

Піднімає HTTP-сервер і на кожен GET опитує тарілку та віддає метрики у форматі Prometheus. Нічого не зберігає.

```shell
python3 dish_grpc_prometheus.py --address 0.0.0.0 --port 8080 status ping_drop usage power
```

Далі Prometheus або `curl` читає будь-який шлях, крім `/favicon.ico`:

```shell
curl -s http://127.0.0.1:8080/metrics
```

У цій версії дозволені режими: `status`, `software_update_detail`, `alert_detail`, `usage`, `location`, `power`, `ping_drop`. Параметри `-t` і `-o` на інтервал не впливають: дані знімаються в момент запиту.

Корисні імена:

- `starlink_status_uptime_seconds`
- `starlink_status_state` з міткою `state`
- `starlink_status_software_update_state` з міткою `state`
- `starlink_info` з мітками `id`, `hardware_version`, `software_version`
- `starlink_ping_stats_total_ping_drop` і `starlink_ping_stats_samples`
- `starlink_usage_download_usage_bytes` і `starlink_usage_upload_usage_bytes`

Частка втрат за вікно: `starlink_ping_stats_total_ping_drop / starlink_ping_stats_samples`.

Службові метрики `starlink_exporter_missing_metrics` і `starlink_exporter_unprocessed_metrics` показують поля, яких не було у відповіді вибраного режиму, і поля, які експортер не вміє розкласти. Метрики невибраних режимів у список відсутніх не потрапляють.

Якщо тарілка недоступна, відповідь усе одно повертається: відсутні метрики перелічуються, а мітка часу береться з поточного годинника.

## dish_obstruction_map.py

Знімає карту якості сигналу за напрямками і зберігає PNG.

```shell
python3 dish_obstruction_map.py obstructions.png
python3 dish_obstruction_map.py -t 3600 obstructions_%s.png
python3 dish_obstruction_map.py - > obstructions.png
```

Ім’я `-` пише PNG у стандартний вивід. Без імені файлу скрипт працює лише разом із `--reset`. `--reset` можна поєднати з ім’ям файлу: спочатку карта очищається, потім знімається зображення.

У шаблоні імені `%s` — порядковий номер, `%d` — дата й час UTC, `%u` — секунди Unix. Початковий номер задає `-s`.

Кольори задаються шістнадцятковим RGB, ARGB, а для сірого — L або AL:

```shell
python3 dish_obstruction_map.py -o FFFF0000 -u FFFFFFFF -n 00000000 map.png
python3 dish_obstruction_map.py -g map-gray.png
python3 dish_obstruction_map.py -z map-no-alpha.png
```

`-g` вмикає сіре зображення, `-z` прибирає альфа-канал. Значення пікселя від 0 до 1 змішує колір перешкоди і колір чистого сигналу. Від’ємне значення означає, що даних для цього напрямку немає.

Центр зображення — зеніт, верх — північ, правий край — схід, край кола — найнижчий кут місця. Пікселі поза колом мають колір «немає даних».

Скинути накопичену карту на тарілці:

```shell
python3 dish_obstruction_map.py --reset
```

Порожня карта або недоступний каталог для файлу завершують скрипт із кодом 1 і не лишають порожнього PNG. Скидання без імені файлу завершується з кодом 0.

Адреса тарілки задається через `-e`.

## dish_control.py

Керує станом тарілки. Команду треба вказати явно.

```shell
python3 dish_control.py reboot
python3 dish_control.py stow
python3 dish_control.py unstow
```

`reboot` перезавантажує термінал. `stow` складає антену. `unstow` повертає її з складеного положення. Під час цих дій зв’язок пропадає.

Розклад сну. Без аргументів скрипт лише показує поточні значення:

```shell
python3 dish_control.py set_sleep
python3 dish_control.py set_sleep 60 480
python3 dish_control.py set_sleep 0 0
```

Щоб змінити розклад, потрібні обидва числа. Перше — хвилини після півночі UTC, від 0 до 1439. Друге — тривалість у хвилинах, від 0 до 1440. Тривалість `0` вимикає сон. Якщо задано лише час старту, скрипт відхиляє команду.

GPS:

```shell
python3 dish_control.py set_gps
python3 dish_control.py set_gps --enable
python3 dish_control.py set_gps --no-enable
```

Без прапорця скрипт показує, чи тарілка використовує GPS. Це не відкриває і не закриває видачу координат назовні. Після перезавантаження тарілка знову вмикає GPS.

Адреса задається через `-e`. Повтор команд — через `-t` або cron-розклад `-c` і пояс `-m`, як у `dish_check_update.py`.

## dish_check_update.py

Перевіряє, чи оновлення вже завантажене і чекає перезавантаження.

```shell
python3 dish_check_update.py -v
python3 dish_check_update.py --install
```

Без `--install` скрипт лише повідомляє стан. З `--install` і наявним оновленням він надсилає команду перезавантаження, після чого тарілка встановлює оновлення. Якщо оновлення немає, перезавантаження не виконується.

Ознака очікування береться з кількох полів одразу: `alerts.install_pending`, стан `REBOOT_REQUIRED` у `software_update_state` і в `software_update_stats`. Поле `swupdate_reboot_ready` використовується лише тоді, коли жодного з цих полів немає. Якщо прошивка повідомляє стан `DISABLED`, скрипт пише попередження, що оновлення вимкнені.

Щоденна перевірка зі встановленням о 2:30:

```shell
python3 dish_check_update.py -c "30 2 * * *" --install
python3 dish_check_update.py -c "30 2 * * *" -m "Europe/Kyiv" --install
```

`-c` і `-t` разом використовувати не можна. `-m` має сенс лише разом із `-c`. Для cron потрібні пакети `croniter` і `python-dateutil` з `requirements.txt`. `-v` можна вказати кілька разів: другий рівень друкує окремі прапорці очікування.

## dish_json_text.py

Не звертається до тарілки. Читає JSON відповіді `get_history`, типово зі стандартного вводу або з файлу через `-f`.

```shell
grpcurl -plaintext -d '{"get_history":{}}' 192.168.100.1:9200 SpaceX.API.Device.Device/Handle \
  | python3 dish_json_text.py ping_drop
```

Зберегти відповідь і розібрати пізніше:

```shell
grpcurl -plaintext -d '{"get_history":{}}' 192.168.100.1:9200 SpaceX.API.Device.Device/Handle \
  > history.json
python3 dish_json_text.py -f history.json -t 2026-12-24_12:00:00 -v ping_latency usage
python3 dish_json_text.py -f history.json bulk_history
```

Режими: `ping_drop`, `ping_run_length`, `ping_latency`, `ping_loaded_latency`, `usage`, `bulk_history`. Режимів стану і `power` немає.

Параметр `-t` тут означає час зняття історії, а не інтервал циклу. Формат — `РРРР-ММ-ДД_ГГ:ХХ:СС` або секунди Unix. Без `-t` береться поточний час. Як скрипт трактує цей рядок, описано нижче.

Без `-s` і без `-a` статистика типово рахується за останні 3600 зразків, а в режимі `bulk_history` — за всі доступні. `bulk_history` не можна поєднувати з іншими режимами, зокрема з `-v`. `-H` друкує лише заголовок. `-v` дає текстовий вивід.

Довідка називає `-t` часом UTC. Рядок `РРРР-ММ-ДД_ГГ:ХХ:СС` скрипт розбирає як локальний час комп’ютера, а число — як секунди Unix. На машині з поясом, відмінним від UTC, рядок і Unix-час дадуть різні мітки.

У JSON-розборі поля `snr`, `scheduled` і `obstructed` заповнюються порожніми значеннями: сервіс їх більше не віддає. Статистика втрат через перешкоди й незаплановані інтервали з тієї ж причини лишається нульовою.

## extract_protoset.py

Зберігає опис gRPC-сервісів у файл `FileDescriptorSet`. Типова ціль — `192.168.100.1:9200`, але скрипт підходить для будь-якого відкритого gRPC-сервера без TLS, на якому ввімкнено reflection.

```shell
python3 extract_protoset.py ./protosets
python3 extract_protoset.py -n
python3 extract_protoset.py -t 3600 -r 5 ./protosets
```

Каталог обов’язковий, якщо не вказано `-n`. Ім’я файлу складається з CRC32 і довжини даних: `<crc>_<довжина>.protoset`. Якщо файл із таким ім’ям уже є, скрипт його не перезаписує. `-n` лише друкує ім’я. `-t` повторює опитування. `-r` задає паузу перед повтором після мережевої помилки; помилку самого сервісу reflection скрипт не повторює. `-v` повідомляє і про вже відомий protoset.

Краще тримати окремий каталог для кожної цілі, щоб файли різних серверів не змішувалися.

## dump_dish_status.py

Навчальний приклад прямого виклику через згенеровані модулі `spacex_api.device`. Параметрів командного рядка немає, адреса зашита як `192.168.100.1:9200`.

```shell
python3 dump_dish_status.py
```

Скрипт друкує всю відповідь `get_status`, версію програмного забезпечення і рядок `Connected` або `Not connected`. Якщо пакетів `spacex_api` немає, він завершується з повідомленням, що потрібні згенеровані модулі протоколу. Для повсякденного перегляду стану зручніше `dish_grpc_text.py -v status`.

## poll_history.py

Навчальний приклад циклу на модулі `starlink_grpc`. Параметрів немає.

```shell
python3 poll_history.py
```

Раз на 4 секунди скрипт читає стан і нові зразки історії. Перший запит бере 20 зразків, далі — лише нові після останнього лічильника. Якщо в якомусь новому зразку `pop_ping_drop_rate` більший за нуль, скрипт друкує `Triggered` і дані. Наступний цикл після такого спрацювання друкує `Continued`, навіть якщо нових втрат уже немає. Помилки зв’язку він пропускає і продовжує цикл. Зупинка — Ctrl+C.

Кожен виклик історії все одно забирає з тарілки весь 15-хвилинний буфер, навіть коли потрібні лише кілька нових секунд.

## Модулі, які скрипти використовують спільно

Ці файли самі не є командами, але від них залежить робота інструментів.

`starlink_grpc.py` — бібліотека запитів до тарілки: стан, координати, історія, статистика, карта перешкод, перезавантаження, складання, сон і GPS. Її можна імпортувати у власний скрипт. Канал краще тримати в `ChannelContext` і закривати через `close()`.

`starlink_json.py` — той самий розбір історії для JSON. Його використовує `dish_json_text.py`.

`dish_common.py` — спільний розбір аргументів і цикл збору для gRPC-скриптів запису. Стабільного зовнішнього API не має.

`loop_util.py` — цикл за інтервалом або cron для `dish_control.py` і `dish_check_update.py`.

## Docker

Готовий образ оригінального проєкту:

```shell
docker pull ghcr.io/sparky8512/starlink-grpc-tools
docker run --rm ghcr.io/sparky8512/starlink-grpc-tools dish_grpc_text.py -v status
```

Контейнер має бачити `192.168.100.1`. Для фонового збору додайте `-d` і параметр скрипта `-t`, інакше процес завершиться після одного циклу. Образ уже містить залежності з `requirements.txt`. Типова команда образу — `dish_grpc_influx.py status alert_detail`.

`entrypoint.sh` перед запуском Python записує змінні середовища в `/etc/environment` і виставляє часовий пояс із `TZ`.

## systemd

Юніти в `systemd/` розраховані на каталог `/opt/starlink-grpc-tools` і віртуальне середовище `venv` всередині нього.

- `starlink-influx2.service` запускає `dish_grpc_influx2.py -t 10 status alert_detail`. Перед стартом замініть значення `INFLUXDB_URL`, `INFLUXDB_TOKEN`, `INFLUXDB_Bucket` і `INFLUXDB_ORG`.
- `starlink-mqtt.service` запускає `dish_grpc_mqtt.py -t 10 status alert_detail`. Замініть `MQTT_USERNAME` і `MQTT_PASSWORD`.
- `starlink-prometheus.service` запускає `dish_grpc_prometheus.py status alert_detail usage location power`.

```shell
sudo cp systemd/starlink-prometheus.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now starlink-prometheus
```

Після зміни файлу юніта знову виконайте `daemon-reload` і перезапустіть службу.

## Перевірка після встановлення

Модульні тести не потребують тарілки:

```shell
python3 -m unittest discover -s tests -v
```

Вони перевіряють експортер Prometheus, запис карти перешкод, зважену середню затримку і поле `signal_quality`.

Жива перевірка, якщо тарілка доступна:

```shell
python3 dish_grpc_text.py -v status
python3 dish_check_update.py -v
python3 dish_obstruction_map.py /tmp/obstructions.png
```

Якщо перша команда друкує версію програмного забезпечення і стан, зв’язок із gRPC-сервісом працює.
