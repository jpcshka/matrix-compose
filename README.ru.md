# Matrix сервер на базе Synapse

Готовая конфигурация для поднятия Matrix homeserver через Docker Compose.

## Оглавление

1. [Стек](#стек)
2. [Структура репозитория](#структура-репозитория)
3. [Требования](#требования)
4. [Подготовка DNS](#подготовка-dns)
5. [Быстрый старт](#быстрый-старт)
6. [Описание компонентов](#описание-компонентов)
    - [Synapse](#synapse)
    - [Caddy](#caddy)
    - [LiveKit](#livekit)
    - [lk-jwt-service](#lk-jwt-service)
    - [Prometheus & Grafana](#prometheus--grafana)
    - [Vector & VictoriaLogs](#vector--victorialogs)
7. [Эксплуатация](#эксплуатация)
    - [Автоматический деплой](#автоматический-деплой)
    - [Очистка медиа](#очистка-медиа)
    - [Алерты](#алерты)

---

## Стек

- **[Matrix Synapse](https://github.com/element-hq/synapse)**: Основной homeserver, разрабатывается Element Creations Ltd на языке Python.
- **[Caddy](https://github.com/caddyserver/caddy)**: Обратный прокси-сервер, выпускает и управляет сертификатами Let's Encrypt. Разрабатывается Мэттом Холтом на Go.
- **[LiveKit](https://github.com/livekit/livekit)**: Медиа сервер для MatrixRTC, написан на Go компанией LiveKit Inc.
- **[lk-jwt-service](https://github.com/element-hq/lk-jwt-service)**: Сервис авторизации для MatrixRTC, разрабатывается Element Creations Ltd на языке Go.
- **[Prometheus](https://github.com/prometheus/prometheus)**: Сервис сбора метрик, разрабатывается Cloud Native Computing Foundation на языке Go.
- **[Grafana OSS](https://github.com/grafana/grafana)**: Платформа наблюдаемости и визуализации данных, разрабатывается Grafana Labs на языке Go.
- **[Node Exporter](https://github.com/prometheus/node_exporter)**: Экспортер системных метрик, разрабатывается Cloud Native Computing Foundation на языке Go.
- **[Postgres Exporter](https://github.com/prometheus-community/postgres_exporter)**: Экспортер метрик PostgreSQL, разрабатывается сообществом Prometheus Community на Go.
- **[Vector](https://github.com/vectordotdev/vector)**: Сборщик логов, разрабатывается компанией Datadog на Rust.
- **[VictoriaLogs](https://github.com/VictoriaMetrics/VictoriaLogs)**: Хранилище логов, разрабатывается компанией VictoriaMetrics на Go.
- **[ntfy](https://github.com/binwiederhier/ntfy)**: Сервис push-уведомлений, разрабатывается Филиппом Хеккелем на Go.
---


## Структура репозитория

```text
.
├── caddy/              # Caddyfile и локальный каталог сертификатов Grafana
│   └── grafana-mtls/   # Сертификат CA и список разрешённых отпечатков (создаётся отдельно)
├── livekit/            # Пример конфигурации livekit (livekit.example.yaml)
├── prometheus/         # Конфигурация Prometheus (prometheus.yml)
├── static/             # Статические файлы
├── synapse/            # Dockerfile, зависимости и примеры конфигураций
│   ├── Dockerfile
│   ├── homeserver.example.yaml
│   ├── lkjwt-service.example.yaml
│   ├── log.example.yaml
│   └── requirements.txt
├── vector/             # Конфигурация сбора логов (vector.yaml)
├── .env.example        # Пример переменных окружения
└── compose.yaml        # Основной файл запуска
```

Каталог `caddy/grafana-mtls/` исключён из Git и создаётся пользователем.

---


## Требования

- Linux сервер (рекомендуется Debian 13)
- Доменное имя
- Открытые порты:
  - `80/tcp`
  - `443/tcp`
  - `443/udp`
  - `7881/tcp` (опционально)
  - `50100-50101/udp` (опционально)

> Список используемых портов зависит от конфигурации MatrixRTC (LiveKit).

### Рекомендуемая конфигурация сервера

| Ресурс | Рекомендация |
|---|---|
| CPU | 2-4 vCPU |
| RAM | 2-8 GB |
| Диск | 20+ GB |
| Сеть | Публичный IPv4 |

> Для MatrixRTC рекомендуется минимум 4 GB RAM.


---

## Подготовка DNS

Сделайте А-записи для доменов Matrix homeserver, MatrixRTC, Grafana и Ntfy.

```dns
example.com          A    203.0.113.1
matrix.example.com   A    203.0.113.1
livekit.example.com  A    203.0.113.1
grafana.example.com  A    203.0.113.1
ntfy.example.com     A    203.0.113.1
```

> Все сервисы размещаются на одном сервере, поэтому DNS-записи должны указывать на один IP-адрес.

---


## Быстрый старт

1. Скопируйте и заполните переменные окружения:

```bash
cp .env.example .env
```

2. Подготовьте базу данных и конфигурации Synapse, LiveKit и lk-jwt-service согласно разделу [Описание компонентов](#описание-компонентов). Для доступа к Grafana подготовьте файлы mTLS, как описано в разделе [Caddy](#caddy). Согласуйте домены и ключи в конфигурациях и `.env`.

3. Запустите:

```bash
docker compose up -d
```

Проверьте состояние сервисов:

```bash
docker compose ps
```

> Перед запуском убедитесь, что DNS-записи настроены и порты открыты — Caddy не выпустит сертификаты без доступа извне.

---


## Описание компонентов

### Synapse

Matrix homeserver на базе официального образа [matrixdotorg/synapse](https://hub.docker.com/r/matrixdotorg/synapse) с добавленным модулем [synapse-s3-storage-provider](https://github.com/matrix-org/synapse-s3-storage-provider) для хранения медиа в S3-совместимых хранилищах.

Конфиги, ключи и медиа хранятся в `/var/lib/matrix-compose/data`.

Создайте директорию:

```bash
sudo mkdir -p /var/lib/matrix-compose/data
```

Сгенерируйте файлы конфигураций:

```bash
docker run -it --rm \
    --mount type=bind,src=/var/lib/matrix-compose/data,dst=/data \
    -e SYNAPSE_SERVER_NAME=example.com \
    -e SYNAPSE_REPORT_STATS=no \
    matrixdotorg/synapse:latest generate
```

За основу можно взять пример конфигурации из репозитория `synapse/homeserver.example.yaml`.

Пример настройки JSON-логов находится в `synapse/log.example.yaml`. Скопируйте его в `/var/lib/matrix-compose/data/log.yaml`, если используете указанный в примере путь `log_config: "/data/log.yaml"`. Каталог данных монтируется в контейнер как `/data`.

Добавьте в `homeserver.yaml` строку:

```yaml
public_baseurl: "https://matrix.example.com/"
```

База PostgreSQL подготавливается отдельно перед запуском Synapse, поэтому её учётные данные не передаются через `compose.yaml`. Сервис `postgresdb` использует существующий том `postgres_data`. Его первичная инициализация в Compose не настроена. Создайте базу и пользователя согласно [документации Synapse](https://element-hq.github.io/synapse/latest/postgres.html).

Пропишите данные для подключения к Postgres в `homeserver.yaml`:

```yaml
database:
  name: psycopg2
  args:
    user: synapse_user
    password: your_strong_password
    dbname: synapse
    host: postgresdb
    port: 5432
    cp_min: 5
    cp_max: 10
    keepalives_idle: 10
    keepalives_interval: 10
    keepalives_count: 3
```

Для работы MatrixRTC звонков необходимо включить federation или openid:

```yaml
listeners:
  - port: 8008
    resources:
    - compress: false
      names:
      - client
#      - federation
      - openid # <--- 
    tls: false
    type: http
    x_forwarded: true
```

Также необходимо включить MSCs (Matrix spec proposals), подключить файл регистрации lk-jwt-service и указать адреса LiveKit:

```yaml
experimental_features:
  msc4354_enabled: true
  msc4143_enabled: true
  msc4502_enabled: true
  msc4512_enabled: true

max_event_delay_duration: 24h
rc_message:
  per_second: 0.5
  burst_count: 30
rc_delayed_event_mgmt:
  per_second: 1
  burst_count: 20

app_service_config_files:
  - /data/lkjwt-service.yaml

matrix_rtc:
  advertise_msc4195_stable: true
  transports:
    - type: livekit
      url: wss://livekit.example.com/livekit/sfu
      livekit_service_url: https://livekit.example.com/livekit/jwt
    - type: m.livekit
      url: wss://livekit.example.com/livekit/sfu
      livekit_service_url: https://livekit.example.com/livekit/jwt
```

Файл `/data/lkjwt-service.yaml` — конфигурация регистрации lk-jwt-service как application service в Synapse. Docker Compose монтирует каталог `/var/lib/matrix-compose/data` в Synapse как `/data`, поэтому файл необходимо создать на сервере по пути `/var/lib/matrix-compose/data/lkjwt-service.yaml`. Настройка файла описана в разделе [lk-jwt-service](#lk-jwt-service).

`m.livekit` — новый тип транспорта MatrixRTC, а `livekit` пока оставлен для совместимости со старыми клиентами. Оба транспорта указывают на один LiveKit сервер. Адрес `url` должен точно совпадать с `LIVEKIT_WSS_URL` в `.env`, включая путь и завершающий слеш.

Для работы S3 необходимо прописать настройки хранилища:

```yaml
media_storage_providers:
- module: s3_storage_provider.S3StorageProviderBackend
  store_local: True
  store_remote: True
  store_synchronous: True
  config:
    bucket: <S3_BUCKET_NAME>
    region_name: <S3_REGION_NAME>
    endpoint_url: <S3_LIKE_SERVICE_ENDPOINT_URL>
    access_key_id: <S3_ACCESS_KEY_ID>
    secret_access_key: <S3_SECRET_ACCESS_KEY>
    session_token: <S3_SESSION_TOKEN>
```

**Подробнее:**
- [Документация Synapse](https://element-hq.github.io/synapse/latest/)
- [Образ Synapse на Dockerhub](https://hub.docker.com/r/matrixdotorg/synapse)
- [synapse-s3-storage-provider](https://github.com/matrix-org/synapse-s3-storage-provider)
- [Self-Hosting MatrixRTC](https://github.com/element-hq/element-call/blob/livekit/docs/self_hosting.md)


---


### Caddy

Обратный прокси на базе официального образа [caddy](https://hub.docker.com/_/caddy). Выпускает и обслуживает TLS-сертификаты для каждого поддомена, раздает .well-known для Matrix, а также переадресует на example.com остальные запросы и отдает статику.

По умолчанию Caddy не устанавливает лимит на тело запроса. Для корректной работы установлен лимит в 300MB.

```caddy
request_body {
  max_size 300MB
}
```

Лимит должен совпадать с лимитом в `homeserver.yaml`.

```yaml
max_upload_size: 300M
```

Для корректной работы QUIC (HTTP/3) и WebRTC-трафика LiveKit необходимо увеличить буферы UDP на уровне ядра.

Применить немедленно (до перезагрузки):

```bash
sudo sysctl -w net.core.rmem_max=7500000
sudo sysctl -w net.core.wmem_max=7500000
```

Для сохранения после перезагрузки добавьте в `/etc/sysctl.conf`:

```ini
net.core.rmem_max=7500000
net.core.wmem_max=7500000
```

Значение 7500000 рекомендовано библиотекой [quic-go](https://github.com/quic-go/quic-go/wiki/UDP-Buffer-Sizes), которую использует Caddy.

Для доступа к Grafana Caddy использует взаимную TLS-аутентификацию (mTLS) и список разрешённых сертификатов. Перед запуском создайте собственный центр сертификации (CA), выпустите подписанный им клиентский сертификат для каждого доверенного устройства и установите сертификаты с их закрытыми ключами на устройства.

Создайте каталог `caddy/grafana-mtls/` и разместите в нём:

- `ca.crt` — публичный сертификат CA, которому Caddy доверяет при проверке клиентов.
- `allowed.sha256` — список SHA-256 отпечатков полных клиентских сертификатов: по одному отпечатку в нижнем регистре без двоеточий и с `1` через пробел в каждой строке.

Пример `allowed.sha256`:

```text
# Ноутбук
0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef 1
# Телефон
abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789 1
```

После изменения `allowed.sha256` перезагрузите конфигурацию Caddy.

В текущей конфигурации Caddy требует действительный клиентский сертификат. Без него TLS-соединение не установится, а клиент с сертификатом, отсутствующим в списке, получит пустой ответ HTTP 404. Клиенты должны поддерживать `X25519MLKEM768`. Внутренняя авторизация Grafana по логину и паролю сохраняется.

Также можно изменить Caddyfile и использовать [Basic Auth, как в прошлых версиях](https://github.com/jpcshka/matrix-compose/blob/v3.0.0/caddy/Caddyfile), другой способ защиты или не добавлять защиту на уровне Caddy. Публичный доступ к Grafana без дополнительной защиты не рекомендуется.

**Подробнее:**
- [Документация Caddy](https://caddyserver.com/docs/)
- [Hardened image](https://hub.docker.com/hardened-images/catalog/dhi/caddy)


---


### LiveKit

Медиасервер для MatrixRTC. LiveKit не поддерживает переменные окружения для большинства параметров конфигурации, поэтому все настройки прописываются напрямую в `livekit/livekit.yaml`. Скопируйте пример и заполните:

```bash
cp livekit/livekit.example.yaml livekit/livekit.yaml
```

Укажите публичный IP сервера в `rtc.node_ip`, если используете `use_external_ip: false`. Вместо открытия десятков портов используется UDP mux. Для производительности разработчики рекомендуют использовать диапазон портов не меньше числа vCPU:

```yaml
rtc:
  udp_port: 50100-50101
```

Этот диапазон должен совпадать с портами в `compose.yaml` и быть открыт в firewall сервера и, при необходимости, в firewall провайдера:

```yaml
livekit:
  ports:
    - "50100-50101:50100-50101/udp"
```

Ключ и секрет в `keys` должны совпадать с `LIVEKIT_DEVKEY` и `LIVEKIT_SECRET` в `.env`. В `webhook.api_key` укажите тот же ключ. Webhook отправляет события LiveKit в lk-jwt-service и используется для обработки выхода участников из звонка.

В `compose.yaml` LiveKit подключён только к сети `livekit`: в текущем окружении подключение ко второй сети приводило к проблемам с WebRTC. Поэтому метрики LiveKit по умолчанию не собираются Prometheus.

Если вы используете несколько LiveKit серверов, то необходимо использовать Redis.

**Подробнее:**
- [Документация LiveKit](https://docs.livekit.io/transport/self-hosting/deployment/)
- [Пример конфигурации](https://github.com/livekit/livekit/blob/master/config-sample.yaml)


---

### lk-jwt-service

Сервис авторизации для MatrixRTC на базе [официального образа](https://github.com/element-hq/lk-jwt-service/pkgs/container/lk-jwt-service). Выступает посредником между клиентом и LiveKit: выдаёт JWT-токены, подтверждающие право на участие в звонке. Начиная с версии 0.11, lk-jwt-service работает как application service и требует файл регистрации в Synapse.

Скопируйте пример в каталог данных Synapse:

```bash
sudo cp -n synapse/lkjwt-service.example.yaml /var/lib/matrix-compose/data/lkjwt-service.yaml
```

Создайте два независимых случайных токена, например вызвав команду два раза:

```bash
openssl rand -hex 32
```

Укажите полученные значения в `as_token` и `hs_token` файла `/var/lib/matrix-compose/data/lkjwt-service.yaml`. Проверьте, что `io.element.msc4512.proxy_url` указывает на `http://lkjwt:6080`.

Docker Compose монтирует этот файл в Synapse как `/data/lkjwt-service.yaml`, а в lk-jwt-service — как `/etc/lkjwt-service.yaml` только для чтения. Ограничьте доступ к файлу: он содержит секретные токены. При этом файл должен быть доступен для чтения процессам обоих сервисов.

**Подробнее:**
- [Настройка lk-jwt-service](https://github.com/element-hq/lk-jwt-service/blob/main/docs/deployment.md)
- [Файл регистрации application service](https://github.com/element-hq/lk-jwt-service/blob/main/docs/configuration.md#the-app-service-registration-file)


---

### Prometheus & Grafana

Стек мониторинга на базе официальных образов: [Prometheus](https://hub.docker.com/r/prom/prometheus) собирает настроенные метрики, [node-exporter](https://hub.docker.com/r/prom/node-exporter) — метрики хоста, [postgres-exporter](https://hub.docker.com/r/prometheuscommunity/postgres-exporter) — метрики PostgreSQL, [Grafana](https://hub.docker.com/r/grafana/grafana) — визуализация.

Для сбора метрик Synapse необходимо добавить в `homeserver.yaml`:

```yaml
enable_metrics: true
listeners:
  # beginning of the new metrics listener
  - port: 9000
    type: metrics
    bind_addresses: ['0.0.0.0']
```

Для сбора метрик PostgreSQL создайте отдельного пользователя и выдайте ему необходимые права:

```sql
CREATE USER postgres_exporter;
\password postgres_exporter
GRANT pg_monitor TO postgres_exporter;
GRANT CONNECT ON DATABASE synapse TO postgres_exporter;
```

Укажите пользователя и пароль в `.env`. Prometheus собирает метрики с `pg_exporter:9187`. 

В примере `livekit/livekit.example.yaml` метрики LiveKit включаются настройкой:

```yaml
prometheus:
  port: 6789
```

Однако по умолчанию Prometheus не собирает метрики LiveKit: сервисы не находятся в общей сети, а target LiveKit отсутствует в `prometheus/prometheus.yml`.

Caddy отдаёт метрики на отдельном порту `2018` — это настроено в `Caddyfile` и `prometheus/prometheus.yml`. Admin API Caddy слушает на `localhost:2019` внутри контейнера и используется для перезагрузки конфигурации.

Доступ к Grafana через Caddy защищён mTLS — подготовка сертификатов описана в разделе [Caddy](#caddy).

**Подробнее:**
- [Документация Prometheus](https://prometheus.io/docs/introduction/overview/)
- [Документация Postgres Exporter](https://github.com/prometheus-community/postgres_exporter)
- [Документация Grafana](https://grafana.com/docs/grafana/latest/)
- [Документация Synapse](https://element-hq.github.io/synapse/latest/metrics-howto.html)

---

### Vector & VictoriaLogs

Стек логирования на базе [Vector](https://hub.docker.com/r/timberio/vector) для сбора логов и [VictoriaLogs](https://hub.docker.com/r/victoriametrics/victoria-logs) для их хранения. Для просмотра логов используется Grafana.

Docker отправляет логи контейнеров через драйвер Splunk HEC в Vector. Vector нормализует записи и передаёт их в VictoriaLogs для хранения. Для сервисов, поддерживающих соответствующую настройку, включён JSON-формат логов.

Для авторизации Docker в Vector задайте случайный `LOGS_TOKEN` в `.env`. Vector принимает логи на `127.0.0.1:8088` сервера, VictoriaLogs наружу не публикуется. Vector и VictoriaLogs используют стандартное логирование Docker, и не отправляют собственные логи в Vector.

VictoriaLogs хранит логи до 7 дней с мягким ограничением размера в 2 GiB. Vector использует дисковый буфер до 512 MiB. Отправка логов Docker настроена в неблокирующем режиме: при длительном отказе или заполнении буферов записи могут теряться, но приложения не должны блокироваться из-за доставки логов.

Для просмотра логов необходимо установить Grafana плагин [VictoriaLogs datasource](https://grafana.com/grafana/plugins/victoriametrics-logs-datasource/) и добавить источник данных `http://victorialogs:9428`.

**Подробнее:**
- [Документация Vector](https://vector.dev/docs/)
- [Docker Splunk logging driver](https://docs.docker.com/engine/logging/drivers/splunk/)
- [Документация VictoriaLogs](https://docs.victoriametrics.com/victorialogs/)
- [Плагин VictoriaLogs для Grafana](https://github.com/VictoriaMetrics/victorialogs-datasource)

---

## Эксплуатация

### Автоматический деплой

Используйте GitHub Actions для автоматического деплоя. Скопируйте [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) в свой репозиторий — деплой будет запускаться автоматически при пуше тега `v*.*.*` или вручную.

1. Создайте пользователя на сервере

```bash
sudo useradd -m -s /bin/bash gh-deploy
sudo mkdir -p /home/gh-deploy/.ssh
sudo chmod 700 /home/gh-deploy/.ssh
```

2. Создайте скрипт деплоя

Создайте скрипт и сделайте его исполняемым:

```bash
sudo touch /path/to/deploy.sh
sudo chmod +x /path/to/deploy.sh
```

Пример скрипта:

```bash
#!/bin/bash
set -e

cd /path/to/matrix-compose

echo "Pulling changes"
git fetch origin main

CADDYFILE_CHANGED=$(git diff HEAD origin/main -- caddy/Caddyfile)

git merge --ff-only origin/main

echo "Pulling images"
docker compose pull

echo "Starting services"
docker compose up -d

if [ -n "$CADDYFILE_CHANGED" ]; then
  echo "Caddyfile changed, reloading Caddy"
  docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
fi

docker image prune -af

echo "Done!"
```

3. Выдайте права sudo

```bash
echo "gh-deploy ALL=(root) NOPASSWD: /path/to/deploy.sh" | sudo tee /etc/sudoers.d/gh-deploy
```

4. Настройте SSH-доступ

Сгенерируйте SSH-ключ для GitHub Actions и добавьте публичный ключ в `/home/gh-deploy/.ssh/authorized_keys` с принудительным запуском скрипта при подключении:

```text
command="sudo /path/to/deploy.sh",no-pty,no-port-forwarding,no-X11-forwarding,no-agent-forwarding ssh-ed25519 AAAA...
```

```bash
sudo chmod 600 /home/gh-deploy/.ssh/authorized_keys
sudo chown -R gh-deploy:gh-deploy /home/gh-deploy/.ssh
```

5. Добавьте секреты в репозиторий

**Settings → Secrets and variables → Actions → New repository secret**

Получите публичный ключ сервера для `SSH_KNOWN_HOSTS`:

```bash
ssh-keyscan -t ed25519 example.com
```

| Секрет | Описание |
|---|---|
| `SSH_PRIVATE_KEY` | Приватный SSH-ключ для подключения к серверу |
| `SSH_KNOWN_HOSTS` | Публичный ключ сервера |
| `SSH_USER` | Пользователь на сервере (`gh-deploy`) |
| `SSH_HOST` | IP-адрес или домен сервера |


---


### Очистка медиа

С подключённым модулем S3 Synapse всё равно сохраняет медиафайлы локально. Для переноса уже накопленных файлов в S3 и очистки локального хранилища разработчики плагина предоставляют скрипт `s3_media_upload`.

> Команда с `--delete` удаляет локальные копии файлов. Перед запуском убедитесь, что указаны правильные база данных и bucket, а резервные копии и восстановление медиа из S3 проверены.

1. Скачайте скрипт:

```bash
wget https://raw.githubusercontent.com/matrix-org/synapse-s3-storage-provider/main/scripts/s3_media_upload
chmod +x s3_media_upload
```

2. Создайте файл `database.yaml` с данными для подключения к Postgres:

```yaml
user: synapse_user
password: your-strong-password
dbname: synapse
host: 203.0.113.1
port: 5432
```

3. Медиафайлы принадлежат пользователю с uid `991` (synapse внутри контейнера), поэтому скрипт необходимо запускать от `root`:

```bash
sudo su
```

4. Создайте виртуальное окружение и установите зависимости:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install boto3 botocore humanize psycopg2-binary tqdm pyyaml
```

5. Задайте переменные окружения AWS:

```bash
export AWS_ACCESS_KEY_ID="your-access-key"
export AWS_SECRET_ACCESS_KEY="your-secret-key"
export AWS_DEFAULT_REGION="your-region"
```

6. Пометьте файлы старше 30 дней как готовые к загрузке:

```bash
./s3_media_upload update /var/lib/matrix-compose/data/media_store/ 30d
```

7. Загрузите файлы в S3 и удалите локальные копии:

```bash
./s3_media_upload upload /var/lib/matrix-compose/data/media_store/ your-bucket --endpoint-url https://s3.example.com --delete
```

> В процессе будет создан файл `cache.db` — его не стоит удалять: при последующих запусках он будет обновляться.

---

### Алерты

Для алертов Grafana используется собственный сервер [ntfy](https://ntfy.sh/). Доступ к топикам по умолчанию запрещён, веб-интерфейс отключён. Используется `ntfy.sh` как upstream для push-доставки, основной топик хранится на сервере.

1. Создайте двух пользователей ntfy. Команды запросят пароли:

```bash
docker compose exec ntfy ntfy user add grafana
docker compose exec ntfy ntfy user add alerts-reader
```

2. Дайте доступ `grafana` только на публикацию, а `alerts-reader` — только подписку на топик `alerts`:

```bash
docker compose exec ntfy ntfy access grafana alerts write-only
docker compose exec ntfy ntfy access alerts-reader alerts read-only
```

Проверить права можно командой `docker compose exec ntfy ntfy access`.

3. Создайте токен для пользователя `grafana`:

```bash
docker compose exec ntfy ntfy token add --label=grafana grafana
```

Сохраните выданный токен. Без `--expires` он не истекает.

4. В Grafana создайте Contact Point типа **Webhook**. Укажите URL `http://ntfy/` и метод `POST`. В настройках авторизации укажите схему `Bearer` и созданный токен.

В поле **Custom Payload** задайте, например:

```json
{
  "topic": "alerts",
  "title": "Grafana",
  "message": {{ printf "%s: %s" .Status .CommonLabels.alertname | data.ToJSON }}
}
```

Шаблон формирует JSON-запрос к API ntfy. Стандартное тело webhook Grafana для этого не подходит.

5. Установите приложение ntfy на устройства, добавьте собственный сервер `https://ntfy.example.com` и учётную запись `alerts-reader`, затем подпишитесь на топик `alerts`.

Grafana отправляет уведомления напрямую по внутренней сети Docker. Снаружи Caddy пропускает только GET-запросы к `/alerts/auth`, `/alerts/json` и `/alerts/ws`. При изменении имени топика необходимо изменить и разрешённые пути в Caddyfile.

**Подробнее:**
- [Документация ntfy](https://docs.ntfy.sh/)
- [Настройка доступа ntfy](https://docs.ntfy.sh/config/#access-control)
- [Публикация через JSON API ntfy](https://docs.ntfy.sh/publish/#publish-as-json)
- [Webhook в Grafana Alerting](https://grafana.com/docs/grafana/latest/alerting/configure-notifications/manage-contact-points/integrations/webhook-notifier/)
- [Подписка на уведомления ntfy](https://docs.ntfy.sh/subscribe/phone/)
