## 👋 Welcome to Snippet Box 🚀

Simple web application for sharing code snippets

## 📋 Description

Snippet Box is a small self-hosted app for storing and sharing code snippets
with a short URL each. It is a single Go service serving a JSON API and a
minimal web UI on port 5000, with a BoltDB file under `/data`.

No database or cache container is needed. Everything lives in the bind
mounted data directory, so upgrading the image is just a `pull` and
`up -d`.

## 🚀 Services

- **app**: pawelmalak/snippet-box:latest

No database or cache container is required; Snippet Box stores its state in
BoltDB under the data directory.

## 📦 Installation

### Option 1: Quick Install
```bash
curl -q -LSsf "https://raw.githubusercontent.com/composemgr/snippetbox/main/docker-compose.yaml" -o compose.yml
```

### Option 2: Git Clone
```bash
git clone "https://github.com/composemgr/snippetbox" ~/.local/srv/docker/snippetbox
cd ~/.local/srv/docker/snippetbox
cp default.env .env
docker compose --env-file .env up -d
```

### Option 3: Using composemgr
```bash
composemgr install snippetbox
```

## 🔧 Configuration

### Environment Variables

```shell
TZ=America/New_York
APP_ORG_NAME=Snippet Box
```

The stack sets the app's own settings directly in the compose file rather than
exposing them as variables: `PORT` is `5000` and the BoltDB file lives in the
data directory. Change those lines if you need a different listen port or a
different database path.

See `docker-compose.yaml` for complete list of configurable options.

### Environment Files

`default.env.sample` holds the full set of variables and is copied to `.env`
before starting the stack:

```bash
cp default.env .env
docker compose --env-file .env up -d
```

`app.env.sample` holds the app-specific overrides and is copied to `app.env`:

```bash
cp app.env.sample app.env
```

`composemgr up` applies `app.env` and `default.env` automatically. Raw
`docker compose` commands need `--env-file .env` to pick up the same values.

### Reverse Proxy

Three standalone compose files ship in this repo:

| File | Use |
|------|-----|
| `docker-compose.yaml` | Default, published on `172.17.0.1:64349` |
| `docker-compose.traefik.yaml` | Behind an existing external `traefik` network |
| `docker-compose.tunnel.yaml` | Behind an existing external `cloudflare` tunnel network |

```bash
docker compose -f docker-compose.traefik.yaml --env-file .env up -d
```

The single `app` service carries the proxy labels and joins the external
network. Neither proxy variant publishes a port.

Snippet Box builds share links from the request it sees, so run it on a
hostname that resolves correctly when publishing snippets for other people.

## 🌐 Access

- **Web Interface**: http://172.17.0.1:64349

## 📂 Volumes

- `./volumes/data/snippetbox` - BoltDB database and stored snippets

## 🔐 Security

- Change all default passwords before deploying to production
- Snippet Box has no authentication: anyone who can reach the URL can read
  and create snippets. Do not expose it publicly without putting an
  authenticating proxy in front of it
- Use HTTPS via one of the reverse proxy variants in production
- Snippets routinely contain credentials and internal code, treat the data
  directory as sensitive
- Regularly update Docker images for security patches
- Back up the data directory regularly

## 🔍 Logging

```shell
docker compose --env-file .env logs -f app
```

## 🛠️ Management

```bash
# Start services
docker compose --env-file .env up -d

# Stop services
docker compose --env-file .env down

# Update to latest images
docker compose --env-file .env pull && docker compose --env-file .env up -d

# View logs
docker compose --env-file .env logs -f

# Restart services
docker compose --env-file .env restart

# Back up the data directory
tar czf snippetbox-backup.tar.gz volumes/data/snippetbox
```

## 📋 Requirements

- Docker Engine 20.10+
- Docker Compose V2+
- At least 256 MB of memory

## 🤝 Author

🤖 casjay: [Github](https://github.com/casjay) 🤖  
🦄 composemgr: [Github](https://github.com/composemgr) 🦄
