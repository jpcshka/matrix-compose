# Matrix Server based on Synapse

A ready-to-use configuration for deploying a Matrix homeserver via Docker Compose.

> Also available in: [Русский](README.ru.md)

## Table of Contents

1. [Stack](#stack)
2. [Repository Structure](#repository-structure)
3. [Requirements](#requirements)
4. [DNS Setup](#dns-setup)
5. [Quick Start](#quick-start)
6. [Components](#components)
    - [Synapse](#synapse)
    - [Caddy](#caddy)
    - [LiveKit](#livekit)
    - [lk-jwt-service](#lk-jwt-service)
    - [Prometheus & Grafana](#prometheus--grafana)
    - [Vector & VictoriaLogs](#vector--victorialogs)
7. [Operations](#operations)
    - [Automated Deployment](#automated-deployment)
    - [Media Cleanup](#media-cleanup)
    - [Alerts](#alerts)


---

## Stack

- **[Matrix Synapse](https://github.com/element-hq/synapse)**: The main homeserver, developed by Element Creations Ltd in Python.
- **[Caddy](https://github.com/caddyserver/caddy)**: Reverse proxy server, issues and manages Let's Encrypt certificates. Developed by Matt Holt in Go.
- **[LiveKit](https://github.com/livekit/livekit)**: Media server for MatrixRTC, written in Go by LiveKit Inc.
- **[lk-jwt-service](https://github.com/element-hq/lk-jwt-service)**: Authorization service for MatrixRTC, developed by Element Creations Ltd in Go.
- **[Prometheus](https://github.com/prometheus/prometheus)**: Metrics collection service, developed by Cloud Native Computing Foundation in Go.
- **[Grafana OSS](https://github.com/grafana/grafana)**: Observability and data visualization platform, developed by Grafana Labs in Go.
- **[Node Exporter](https://github.com/prometheus/node_exporter)**: System metrics exporter, developed by Cloud Native Computing Foundation in Go.
- **[Postgres Exporter](https://github.com/prometheus-community/postgres_exporter)**: PostgreSQL metrics exporter, developed by the Prometheus Community in Go.
- **[Vector](https://github.com/vectordotdev/vector)**: Log collector, developed by Datadog in Rust.
- **[VictoriaLogs](https://github.com/VictoriaMetrics/VictoriaLogs)**: Log storage, developed by VictoriaMetrics in Go.
- **[ntfy](https://github.com/binwiederhier/ntfy)**: Push notification service, developed by Philipp Heckel in Go.


---


## Repository Structure

```text
.
├── caddy/              # Caddyfile and local Grafana certificate directory
│   └── grafana-mtls/   # CA certificate and allowed fingerprints (created separately)
├── livekit/            # LiveKit configuration example (livekit.example.yaml)
├── prometheus/         # Prometheus configuration (prometheus.yml)
├── static/             # Static files
├── synapse/            # Dockerfile, dependencies, and configuration examples
│   ├── Dockerfile
│   ├── homeserver.example.yaml
│   ├── lkjwt-service.example.yaml
│   ├── log.example.yaml
│   └── requirements.txt
├── vector/             # Log collection configuration (vector.yaml)
├── .env.example        # Environment variables example
└── compose.yaml        # Main compose file
```

The `caddy/grafana-mtls/` directory is excluded from Git and created by the user.

---


## Requirements

- Linux server (Debian 13 recommended)
- A domain name
- Open ports:
  - `80/tcp`
  - `443/tcp`
  - `443/udp`
  - `7881/tcp` (optional)
  - `50100-50101/udp` (optional)

> The list of required ports depends on your MatrixRTC (LiveKit) configuration.

### Recommended Server Configuration

| Resource | Recommendation |
|---|---|
| CPU | 2-4 vCPU |
| RAM | 2-8 GB |
| Disk | 20+ GB |
| Network | Public IPv4 |

> At least 4 GB RAM is recommended for MatrixRTC.


---

## DNS Setup

Create A records for the Matrix homeserver, MatrixRTC, Grafana, and ntfy domains.

```text
example.com          A    203.0.113.1
matrix.example.com   A    203.0.113.1
livekit.example.com  A    203.0.113.1
grafana.example.com  A    203.0.113.1
ntfy.example.com     A    203.0.113.1
```

> All services run on the same server, so all DNS records should point to the same IP address.

---


## Quick Start

1. Copy and fill in the environment variables:

```bash
cp .env.example .env
```

2. Prepare the database and configure Synapse, LiveKit, and lk-jwt-service as described in the [Components](#components) section. Prepare the mTLS files for Grafana access as described in the [Caddy](#caddy) section. Make sure domains and keys match across the configuration files and `.env`.

3. Start:

```bash
docker compose up -d
```

Check the service status:

```bash
docker compose ps
```

> Make sure your DNS records are configured and ports are open before starting — Caddy won't issue certificates without external access.

---


## Components

### Synapse

Matrix homeserver based on the official [matrixdotorg/synapse](https://hub.docker.com/r/matrixdotorg/synapse) image with the [synapse-s3-storage-provider](https://github.com/matrix-org/synapse-s3-storage-provider) module added for storing media in S3-compatible storage.

Configuration files, keys, and media are stored in `/var/lib/matrix-compose/data`.

Create the directory:

```bash
sudo mkdir -p /var/lib/matrix-compose/data
```

Generate configuration files:

```bash
docker run -it --rm \
    --mount type=bind,src=/var/lib/matrix-compose/data,dst=/data \
    -e SYNAPSE_SERVER_NAME=example.com \
    -e SYNAPSE_REPORT_STATS=no \
    matrixdotorg/synapse:latest generate
```

You can also use the configuration example from the repository as a starting point: `synapse/homeserver.example.yaml`.

An example JSON logging configuration is available in `synapse/log.example.yaml`. Copy it to `/var/lib/matrix-compose/data/log.yaml` if you use the example path `log_config: "/data/log.yaml"`. The data directory is mounted into the container as `/data`.

Add the following line to `homeserver.yaml`:

```yaml
public_baseurl: "https://matrix.example.com/"
```

The PostgreSQL database is prepared separately before starting Synapse, so its credentials are not passed through `compose.yaml`. The `postgresdb` service uses an existing `postgres_data` volume. Its initial setup is not configured in Compose. Create the database and user as described in the [Synapse documentation](https://element-hq.github.io/synapse/latest/postgres.html).

Configure the Postgres connection in `homeserver.yaml`:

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

To enable MatrixRTC calls, you need to enable federation or openid:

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

You also need to enable MSCs (Matrix spec proposals), add the lk-jwt-service registration file, and specify the LiveKit addresses:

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

The `/data/lkjwt-service.yaml` file registers lk-jwt-service as an application service in Synapse. Docker Compose mounts `/var/lib/matrix-compose/data` into Synapse as `/data`, so the file must be created on the server at `/var/lib/matrix-compose/data/lkjwt-service.yaml`. See the [lk-jwt-service](#lk-jwt-service) section for configuration details.

`m.livekit` is the new MatrixRTC transport type, while `livekit` is kept for compatibility with older clients. Both transports point to the same LiveKit server. The `url` must exactly match `LIVEKIT_WSS_URL` in `.env`, including the path and trailing slash.

To enable S3 storage, configure the storage provider:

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

**See also:**
- [Synapse Documentation](https://element-hq.github.io/synapse/latest/)
- [Synapse image on Dockerhub](https://hub.docker.com/r/matrixdotorg/synapse)
- [synapse-s3-storage-provider](https://github.com/matrix-org/synapse-s3-storage-provider)
- [Self-Hosting MatrixRTC](https://github.com/element-hq/element-call/blob/livekit/docs/self_hosting.md)


---


### Caddy

Reverse proxy based on the official [caddy](https://hub.docker.com/_/caddy) image. Issues and manages TLS certificates for each subdomain, serves `.well-known` endpoints for Matrix, redirects all other requests to example.com, and serves static files.

By default, Caddy does not set a limit on request body size. An explicit limit of 300MB is configured:

```caddy
request_body {
  max_size 300MB
}
```

The limit must match the limit in `homeserver.yaml`:

```yaml
max_upload_size: 300M
```

For QUIC (HTTP/3) and LiveKit WebRTC traffic to work correctly, you need to increase the UDP buffers at the kernel level.

Apply immediately (until reboot):

```bash
sudo sysctl -w net.core.rmem_max=7500000
sudo sysctl -w net.core.wmem_max=7500000
```

To persist after reboot, add to `/etc/sysctl.conf`:

```ini
net.core.rmem_max=7500000
net.core.wmem_max=7500000
```

The value 7500000 is recommended by the [quic-go](https://github.com/quic-go/quic-go/wiki/UDP-Buffer-Sizes) library used internally by Caddy.

Caddy uses mutual TLS authentication (mTLS) and an allowlist of certificates to protect access to Grafana. Before starting, create your own certificate authority (CA), issue a client certificate signed by it for each trusted device, and install the certificates and their private keys on the devices.

Create the `caddy/grafana-mtls/` directory and place the following files in it:

- `ca.crt` — the public CA certificate that Caddy trusts when verifying clients.
- `allowed.sha256` — a list of SHA-256 fingerprints of complete client certificates, one lowercase fingerprint without colons per line, followed by a space and `1`.

Example `allowed.sha256`:

```text
# Laptop
0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef 1
# Phone
abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789 1
```

Reload the Caddy configuration after changing `allowed.sha256`.

In the current configuration, Caddy requires a valid client certificate. Without one, the TLS connection will not be established. A client with a certificate that is not on the allowlist receives an empty HTTP 404 response. Clients must support `X25519MLKEM768`. Grafana's own username and password authentication remains enabled.

You can also change the Caddyfile to use [Basic Auth, as in previous versions](https://github.com/jpcshka/matrix-compose/blob/v3.0.0/caddy/Caddyfile), another protection method, or no additional protection at the Caddy level. Public access to Grafana without additional protection is not recommended.

**See also:**
- [Caddy Documentation](https://caddyserver.com/docs/)
- [Hardened image](https://hub.docker.com/hardened-images/catalog/dhi/caddy)


---


### LiveKit

Media server for MatrixRTC. LiveKit does not support environment variables for most configuration parameters, so all settings are defined directly in `livekit/livekit.yaml`. Copy the example and fill it in:

```bash
cp livekit/livekit.example.yaml livekit/livekit.yaml
```

Set `rtc.node_ip` to the server's public IP address when using `use_external_ip: false`. Instead of opening dozens of ports, UDP mux is used. For performance, the developers recommend a port range at least as large as the number of vCPUs:

```yaml
rtc:
  udp_port: 50100-50101
```

This range must match the ports in `compose.yaml` and be open in the server firewall and, if necessary, the provider's firewall:

```yaml
livekit:
  ports:
    - "50100-50101:50100-50101/udp"
```

The key and secret in `keys` must match `LIVEKIT_DEVKEY` and `LIVEKIT_SECRET` in `.env`. Set `webhook.api_key` to the same key. The webhook sends LiveKit events to lk-jwt-service and is used to handle participants leaving a call.

In `compose.yaml`, LiveKit is connected only to the `livekit` network: in the current environment, connecting it to a second network caused WebRTC issues. As a result, Prometheus does not collect LiveKit metrics by default.

If you use multiple LiveKit servers, Redis is required.

**See also:**
- [LiveKit Documentation](https://docs.livekit.io/transport/self-hosting/deployment/)
- [Configuration example](https://github.com/livekit/livekit/blob/master/config-sample.yaml)


---

### lk-jwt-service

Authorization service for MatrixRTC based on the [official image](https://github.com/element-hq/lk-jwt-service/pkgs/container/lk-jwt-service). Acts as middleware between the client and LiveKit: issues JWT tokens that authorize participation in a call. Starting with version 0.11, lk-jwt-service runs as an application service and requires a registration file in Synapse.

Copy the example to the Synapse data directory:

```bash
sudo cp -n synapse/lkjwt-service.example.yaml /var/lib/matrix-compose/data/lkjwt-service.yaml
```

Generate two independent random tokens, for example by running this command twice:

```bash
openssl rand -hex 32
```

Set the generated values as `as_token` and `hs_token` in `/var/lib/matrix-compose/data/lkjwt-service.yaml`. Check that `io.element.msc4512.proxy_url` points to `http://lkjwt:6080`.

Docker Compose mounts this file into Synapse as `/data/lkjwt-service.yaml` and into lk-jwt-service as `/etc/lkjwt-service.yaml`, read-only. Restrict access to the file: it contains secret tokens. The file must still be readable by both services.

**See also:**
- [lk-jwt-service deployment](https://github.com/element-hq/lk-jwt-service/blob/main/docs/deployment.md)
- [Application service registration file](https://github.com/element-hq/lk-jwt-service/blob/main/docs/configuration.md#the-app-service-registration-file)


---

### Prometheus & Grafana

Monitoring stack based on official images: [Prometheus](https://hub.docker.com/r/prom/prometheus) collects configured metrics, [node-exporter](https://hub.docker.com/r/prom/node-exporter) — host metrics, [postgres-exporter](https://hub.docker.com/r/prometheuscommunity/postgres-exporter) — PostgreSQL metrics, [Grafana](https://hub.docker.com/r/grafana/grafana) — visualization.

To enable Synapse metrics, add to `homeserver.yaml`:

```yaml
enable_metrics: true
listeners:
  # beginning of the new metrics listener
  - port: 9000
    type: metrics
    bind_addresses: ['0.0.0.0']
```

To collect PostgreSQL metrics, create a separate user and grant it the necessary permissions:

```sql
CREATE USER postgres_exporter;
\password postgres_exporter
GRANT pg_monitor TO postgres_exporter;
GRANT CONNECT ON DATABASE synapse TO postgres_exporter;
```

Set the username and password in `.env`. Prometheus collects metrics from `pg_exporter:9187`.

In the `livekit/livekit.example.yaml` example, LiveKit metrics are enabled with:

```yaml
prometheus:
  port: 6789
```

However, Prometheus does not collect LiveKit metrics by default: the services do not share a network, and the LiveKit target is absent from `prometheus/prometheus.yml`.

Caddy exposes metrics on a separate port, `2018` — this is configured in `Caddyfile` and `prometheus/prometheus.yml`. The Caddy Admin API listens on `localhost:2019` inside the container and is used to reload the configuration.

Access to Grafana through Caddy is protected by mTLS. Certificate preparation is described in the [Caddy](#caddy) section.

**See also:**
- [Prometheus Documentation](https://prometheus.io/docs/introduction/overview/)
- [Postgres Exporter Documentation](https://github.com/prometheus-community/postgres_exporter)
- [Grafana Documentation](https://grafana.com/docs/grafana/latest/)
- [Synapse Metrics](https://element-hq.github.io/synapse/latest/metrics-howto.html)


---

### Vector & VictoriaLogs

A logging stack based on [Vector](https://hub.docker.com/r/timberio/vector) for log collection and [VictoriaLogs](https://hub.docker.com/r/victoriametrics/victoria-logs) for storage. Grafana is used to view logs.

Docker sends container logs to Vector through the Splunk HEC logging driver. Vector normalizes the records and forwards them to VictoriaLogs for storage. JSON logging is enabled for services that support it.

Set a random `LOGS_TOKEN` in `.env` to authenticate Docker to Vector. Vector accepts logs on the server's `127.0.0.1:8088` address, and VictoriaLogs is not exposed externally. Vector and VictoriaLogs use Docker's default logging and do not send their own logs to Vector.

VictoriaLogs stores logs for up to 7 days with a soft limit of 2 GiB. Vector uses a disk buffer of up to 512 MiB. Docker logging is configured in non-blocking mode. Records may be lost during prolonged outages or when buffers fill up, but applications should not block on log delivery.

To view logs, install the [VictoriaLogs datasource](https://grafana.com/grafana/plugins/victoriametrics-logs-datasource/) Grafana plugin and add a data source at `http://victorialogs:9428`.

**See also:**
- [Vector Documentation](https://vector.dev/docs/)
- [Docker Splunk logging driver](https://docs.docker.com/engine/logging/drivers/splunk/)
- [VictoriaLogs Documentation](https://docs.victoriametrics.com/victorialogs/)
- [VictoriaLogs plugin for Grafana](https://github.com/VictoriaMetrics/victorialogs-datasource)

---


## Operations

### Automated Deployment

Use GitHub Actions for automated deployment. Copy [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) into your repository — deployment will trigger automatically on a `v*.*.*` tag push or manually.

1. Create a user on the server

```bash
sudo useradd -m -s /bin/bash gh-deploy
sudo mkdir -p /home/gh-deploy/.ssh
sudo chmod 700 /home/gh-deploy/.ssh
```

2. Create the deploy script

Create the script and make it executable:

```bash
sudo touch /path/to/deploy.sh
sudo chmod +x /path/to/deploy.sh
```

Example script:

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

3. Grant sudo privileges

```bash
echo "gh-deploy ALL=(root) NOPASSWD: /path/to/deploy.sh" | sudo tee /etc/sudoers.d/gh-deploy
```

4. Configure SSH access

Generate an SSH key for GitHub Actions and add the public key to `/home/gh-deploy/.ssh/authorized_keys` with a forced script execution on connection:

```text
command="sudo /path/to/deploy.sh",no-pty,no-port-forwarding,no-X11-forwarding,no-agent-forwarding ssh-ed25519 AAAA...
```

```bash
sudo chmod 600 /home/gh-deploy/.ssh/authorized_keys
sudo chown -R gh-deploy:gh-deploy /home/gh-deploy/.ssh
```

5. Add secrets to the repository

**Settings → Secrets and variables → Actions → New repository secret**

Get the server's public key for `SSH_KNOWN_HOSTS`:

```bash
ssh-keyscan -t ed25519 example.com
```

| Secret | Description |
|---|---|
| `SSH_PRIVATE_KEY` | Private SSH key for connecting to the server |
| `SSH_KNOWN_HOSTS` | Server public key (output of `ssh-keyscan`) |
| `SSH_USER` | User on the server (`gh-deploy`) |
| `SSH_HOST` | Server IP address or domain |

---


### Media Cleanup

With the S3 module enabled, Synapse still saves media files locally. To transfer already accumulated files to S3 and free up local storage, the plugin developers provide the `s3_media_upload` script.

> The command with `--delete` removes local copies of files. Before running it, make sure the correct database and bucket are configured, and that backups and media recovery from S3 have been verified.

1. Download the script:

```bash
wget https://raw.githubusercontent.com/matrix-org/synapse-s3-storage-provider/main/scripts/s3_media_upload
chmod +x s3_media_upload
```

2. Create a `database.yaml` file with Postgres connection details:

```yaml
user: synapse_user
password: your-strong-password
dbname: synapse
host: 203.0.113.1
port: 5432
```

3. Media files are owned by the user with uid `991` (synapse inside the container), so the script must be run as `root`:

```bash
sudo su
```

4. Create a virtual environment and install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install boto3 botocore humanize psycopg2-binary tqdm pyyaml
```

5. Set AWS environment variables:

```bash
export AWS_ACCESS_KEY_ID="your-access-key"
export AWS_SECRET_ACCESS_KEY="your-secret-key"
export AWS_DEFAULT_REGION="your-region"
```

6. Mark files older than 30 days as ready for upload:

```bash
./s3_media_upload update /var/lib/matrix-compose/data/media_store/ 30d
```

7. Upload files to S3 and delete local copies:

```bash
./s3_media_upload upload /var/lib/matrix-compose/data/media_store/ your-bucket --endpoint-url https://s3.example.com --delete
```

> A `cache.db` file will be created during the process — do not delete it: it will be updated on subsequent runs.

---

### Alerts

Grafana alerts use a self-hosted [ntfy](https://ntfy.sh/) server. Access to topics is denied by default, and the web interface is disabled. `ntfy.sh` is used as an upstream for push delivery, while the main topic is hosted on the server.

1. Create two ntfy users. The commands will prompt for passwords:

```bash
docker compose exec ntfy ntfy user add grafana
docker compose exec ntfy ntfy user add alerts-reader
```

2. Give `grafana` publish-only access and `alerts-reader` subscribe-only access to the `alerts` topic:

```bash
docker compose exec ntfy ntfy access grafana alerts write-only
docker compose exec ntfy ntfy access alerts-reader alerts read-only
```

You can check permissions with `docker compose exec ntfy ntfy access`.

3. Create a token for the `grafana` user:

```bash
docker compose exec ntfy ntfy token add --label=grafana grafana
```

Save the token. Without `--expires`, it does not expire.

4. In Grafana, create a **Webhook** contact point. Set the URL to `http://ntfy/` and the method to `POST`. Set the authorization scheme to `Bearer` and enter the token.

In **Custom Payload**, enter for example:

```json
{
  "topic": "alerts",
  "title": "Grafana",
  "message": {{ printf "%s: %s" .Status .CommonLabels.alertname | data.ToJSON }}
}
```

The template creates a JSON request for the ntfy API. The default Grafana webhook body is not suitable for this.

5. Install the ntfy app on your devices, add your server `https://ntfy.example.com` and the `alerts-reader` account, then subscribe to the `alerts` topic.

Grafana sends notifications directly over the internal Docker network. Externally, Caddy only allows GET requests to `/alerts/auth`, `/alerts/json`, and `/alerts/ws`. If you change the topic name, also change the allowed paths in the Caddyfile.

**See also:**
- [ntfy Documentation](https://docs.ntfy.sh/)
- [ntfy access control](https://docs.ntfy.sh/config/#access-control)
- [Publishing via the ntfy JSON API](https://docs.ntfy.sh/publish/#publish-as-json)
- [Grafana Alerting webhook](https://grafana.com/docs/grafana/latest/alerting/configure-notifications/manage-contact-points/integrations/webhook-notifier/)
- [Subscribing to ntfy notifications](https://docs.ntfy.sh/subscribe/phone/)
