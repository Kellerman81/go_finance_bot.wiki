# Installation

There are three ways to run go_finance_bot. All of them give you the same
program: the live bot (`bot`), and optionally the offline tools `backtest` and
`optimize`.

| Route | Good for | Needs |
|---|---|---|
| [Docker image from Docker Hub](#option-1-docker-image-from-docker-hub) | Servers, NAS, always-on hosts | Docker |
| [Build the Docker image yourself](#option-2-build-the-docker-image-yourself) | Running your own changes in Docker | Docker, the source |
| [Build from source](#option-3-build-from-source) | Development, the `backtest`/`optimize` tools, any OS | Go 1.26+ |
| [Prebuilt release archive](#option-4-prebuilt-release-archive) | Running on a desktop without Go or Docker | Nothing |

Whichever you pick, the first start is **safe by design**: a mock price feed,
the built-in paper broker and `trading_enabled: false`. Nothing touches a real
account until you configure one. Continue with
[Initial Setup and Security](Initial-Setup-and-Security) afterwards.

> **System requirements.** A single core and ~100 MB of RAM run a modest
> watchlist comfortably. The binary is static (pure Go, SQLite included), so
> there is nothing else to install. Images are published for `linux/amd64`
> and `linux/arm64` (Raspberry Pi 4/5, Apple Silicon hosts, ARM NAS).

---

## Option 1: Docker image from Docker Hub

Every release is published as a multi-arch image:
[`kellerman81/go_finance_bot`](https://hub.docker.com/r/kellerman81/go_finance_bot).

### With `docker run`

```bash
mkdir -p data
sudo chown 10001:10001 data          # the container runs as uid 10001
docker run -d --name go_finance_bot \
  --restart unless-stopped \
  -p 127.0.0.1:8080:8080 \
  -v "$PWD/data:/app/data" \
  kellerman81/go_finance_bot:latest
```

Then check it is alive:

```bash
curl http://127.0.0.1:8080/health
# {"auth_required":false,"status":"ok"}
```

and open <http://127.0.0.1:8080/v2/> in a browser.

### With Docker Compose

Create `docker-compose.yml`:

```yaml
services:
  go_finance_bot:
    image: kellerman81/go_finance_bot:latest   # pin a version, e.g. :1.2, for reproducible deploys
    container_name: go_finance_bot
    restart: unless-stopped
    ports:
      - "127.0.0.1:8080:8080"     # localhost only; see Initial Setup and Security
    volumes:
      - ./data:/app/data          # config.yaml AND finance_bot.db live here
    environment:
      - TZ=Europe/Berlin          # optional: log timestamps in your timezone
      # Secrets are better kept out of the file (see Initial Setup):
      # - BOT_AUTH_TOKEN=change-me
      # - FINNHUB_API_KEY=...
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:8080/health"]
      interval: 30s
      timeout: 3s
      retries: 3
      start_period: 10s
```

```bash
mkdir -p data && sudo chown 10001:10001 data
docker compose up -d
docker compose logs -f
```

### What happens on first start

- The container runs `bot -config /app/data/config.yaml`.
- If `data/config.yaml` does not exist, the bot **writes a starter config**
  there (a copy of the annotated
  [`config.example.yaml`](https://github.com/Kellerman81/go_finance_bot/blob/main/data/config.example.yaml),
  file mode `0600`). Edit that file to configure the bot.
- The SQLite database is created at `data/finance_bot.db` (the starter config
  sets `storage.path: data/finance_bot.db`, which resolves to
  `/app/data/finance_bot.db` inside the container).
- Trades, the watchlist and **open positions** are stored there, so they
  survive restarts and image upgrades. Nothing is baked into the image.

> **Permission errors?** The image runs as the unprivileged user `app`
> (uid/gid `10001`). If the log says it cannot create `config.yaml` or the
> database, the mounted directory is not writable by that user:
> `sudo chown -R 10001:10001 data`.

### Updating

```bash
docker compose pull && docker compose up -d
```

The bot persists open positions immediately on every fill, so a restart does
not lose track of what it holds. Still, update while no limit order is resting
and, ideally, outside market hours.

### Tags

| Tag | Meaning |
|---|---|
| `latest` | the newest release |
| `1.2` | newest patch of a minor version |
| `1.2.3` | one exact release |

Pin a version in production. `latest` changes under you.

---

## Option 2: Build the Docker image yourself

The repository contains a multi-stage
[`Dockerfile`](https://github.com/Kellerman81/go_finance_bot/blob/main/Dockerfile):
it compiles a static, CGO-free binary in `golang:1.26-alpine` and copies it
into a small Alpine runtime image with CA certificates and timezone data.

```bash
git clone https://github.com/Kellerman81/go_finance_bot.git
cd go_finance_bot
docker build -t go_finance_bot .
```

Run it exactly like the published image, replacing the image name with
`go_finance_bot`. Or use Compose with a `build:` block:

```yaml
services:
  go_finance_bot:
    build:
      context: .                 # the repository root (has go.mod and the Dockerfile)
      dockerfile: Dockerfile
    image: go_finance_bot
    restart: unless-stopped
    ports:
      - "127.0.0.1:8080:8080"
    volumes:
      - ./data:/app/data
```

```bash
docker compose up --build -d
```

Cross-building for another architecture works through buildx, because the
compiler cross-compiles natively:

```bash
docker buildx build --platform linux/arm64 -t go_finance_bot:arm64 --load .
```

---

## Option 3: Build from source

### Prerequisites

- **Go 1.26 or newer** (<https://go.dev/dl/>). Check with `go version`.
- `git`.
- No C compiler. The project is pure Go (`CGO_ENABLED=0` works everywhere),
  including its SQLite driver.

### Build

```bash
git clone https://github.com/Kellerman81/go_finance_bot.git
cd go_finance_bot

# the live bot
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o finance_bot ./cmd/bot
# the offline tools (optional)
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o finance_backtest ./cmd/backtest
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o finance_optimize ./cmd/optimize
```

On Windows the outputs get an `.exe` suffix.

### Run

```bash
./finance_bot                          # uses ./data/config.yaml (created if missing)
./finance_bot -config /etc/finance_bot/config.yaml
```

Or without building first:

```bash
go run ./cmd/bot
```

The default config path is `data/config.yaml`, relative to the **current
working directory**. Run the bot from the directory that should hold `data/`.

### Cross-compiling

Because there is no cgo, any target builds from any host:

```bash
GOOS=linux   GOARCH=arm64 CGO_ENABLED=0 go build -o finance_bot_arm64 ./cmd/bot
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -o finance_bot.exe  ./cmd/bot
GOOS=darwin  GOARCH=arm64 CGO_ENABLED=0 go build -o finance_bot_mac  ./cmd/bot
```

### Running as a systemd service (Linux)

```ini
# /etc/systemd/system/finance_bot.service
[Unit]
Description=go_finance_bot
After=network-online.target
Wants=network-online.target

[Service]
User=financebot
Group=financebot
WorkingDirectory=/opt/finance_bot
ExecStart=/opt/finance_bot/finance_bot -config /opt/finance_bot/data/config.yaml
EnvironmentFile=-/etc/finance_bot/env      # secrets: BOT_AUTH_TOKEN=..., FINNHUB_API_KEY=...
Restart=on-failure
RestartSec=10
# hardening
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/opt/finance_bot/data
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

```bash
sudo useradd --system --home /opt/finance_bot financebot
sudo chown -R financebot:financebot /opt/finance_bot
sudo chmod 600 /etc/finance_bot/env
sudo systemctl daemon-reload
sudo systemctl enable --now finance_bot
journalctl -u finance_bot -f
```

The bot shuts down cleanly on `SIGTERM`/`SIGINT`: it stops evaluating, waits
up to 30 seconds for its workers and saves its state before exiting.

### Developer checks

```bash
gofmt -l internal/ cmd/                     # must print nothing
go vet ./...
go test ./... -count=1                      # ~75 s
go test -race -timeout 15m ./...            # what CI gates on
```

---

## Option 4: Prebuilt release archive

Each [GitHub release](https://github.com/Kellerman81/go_finance_bot/releases)
carries archives for Linux (amd64, arm64), Windows (amd64) and macOS (amd64,
arm64), plus `checksums.txt`. Each archive contains:

```
finance_bot[.exe]         the live bot
finance_backtest[.exe]    the backtester
finance_optimize[.exe]    the optimizer
README.md
data/config.yaml          a starter configuration
```

```bash
sha256sum -c checksums.txt --ignore-missing   # verify the download
tar -xzf go_finance_bot_v1.2.3_linux_amd64.tar.gz -C finance_bot
cd finance_bot
./finance_bot
```

No database is shipped; the bot creates one on first run. On macOS you may
need to clear the quarantine flag (`xattr -d com.apple.quarantine finance_bot`).

---

## Command-line flags

The live bot has one flag:

| Flag | Default | Meaning |
|---|---|---|
| `-config` | `data/config.yaml` | Config file to read **and to write back to** when you save settings in the UI |

Everything else is configured in the file or through
[environment variables](Configuration-Reference#environment-variables). The
`backtest` and `optimize` tools have their own flags, described in
[Backtesting and Optimization](Backtesting-and-Optimization).

## Ports

| Port | What |
|---|---|
| `8080/tcp` | HTTP: the web UI (`/v2/`), the JSON API (`/api/*`) and `/health` |

Change it with `server.addr` (or `BOT_SERVER_ADDR`). There is no built-in
TLS; put a reverse proxy in front for anything beyond localhost (see
[Initial Setup and Security](Initial-Setup-and-Security#3-secure-access-to-the-web-ui-and-api)).

## Next step

➡️ **[Initial Setup and Security](Initial-Setup-and-Security)**
