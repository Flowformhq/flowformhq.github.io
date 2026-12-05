# Deployment Guide

Self-hosting FlowForm in production: Docker Compose, one-click platforms, and an operations checklist covering backups, secrets, TLS, rate limits, the queue and scheduler, logs and upgrades.

## Docker Compose (recommended)

```bash
git clone https://github.com/Flowformhq/flowform.git
cd flowform
cp .env.example .env
docker compose up -d
```

FlowForm is now at `http://localhost:8000/admin` (change the port with `FLOWFORM_PORT`). Create your account and make it an admin:

```bash
docker compose exec flowform php artisan make:filament-user
docker compose exec flowform php artisan flowform:make-admin you@example.com
```

Admins can manage mail settings and field types, and they see every form.

### What the container does

A single container runs nginx, PHP-FPM, a **queue worker** and the **scheduler** (supervisord). Each time it starts, it:

1. creates the storage directories and the sqlite database file
2. generates `APP_KEY` if it is empty and saves it to `storage/app/.app_key` in the storage volume (see [Secrets](#secrets))
3. runs `php artisan migrate --force` (set `FLOWFORM_RUN_MIGRATIONS=false` to skip)
4. seeds the default field types on a fresh install
5. caches config, routes and views (`php artisan optimize`)

Compose reads your `.env` but always sets `APP_ENV=production`, `APP_DEBUG=false` and `LOG_CHANNEL=stderr`, because `.env.example` is written for local development. To change those, use a `docker-compose.override.yml`.

### Data volumes

| Volume | Mounted at | Contains |
|---|---|---|
| `flowform_db` | `/data` | `database.sqlite` |
| `flowform_storage` | `/var/www/html/storage` | uploaded files, the generated `APP_KEY`, framework cache |

SQLite is fine for a single server. To use PostgreSQL or MySQL, set `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME` and `DB_PASSWORD` in `.env` (or a single `DB_URL`).

## One-click platforms

| Platform | Manifest | Storage | Notes |
|---|---|---|---|
| [Render](https://render.com/deploy?repo=https://github.com/Flowformhq/flowform) | `render.yaml` | 1 GB disk at `/var/www/html/storage` (sqlite, uploads) | Needs a paid instance for the disk. You are asked for `APP_KEY` and `APP_URL`. |
| [DigitalOcean App Platform](https://cloud.digitalocean.com/apps/new?repo=https://github.com/Flowformhq/flowform/tree/main) | `.do/deploy.template.yaml` | Managed PostgreSQL | No persistent disk: set `FLOWFORM_UPLOADS_DISK=s3` and the `AWS_*` variables (Spaces) if forms accept files. |
| Railway | `railway.json` | Attach a volume at `/data` | Set `DB_DATABASE=/data/database.sqlite`, `APP_KEY` and `APP_URL`. Only `/data` persists, so put uploads in S3 (`FLOWFORM_UPLOADS_DISK=s3`) if forms accept files. |

On every platform, set `APP_KEY` yourself:

```bash
echo "base64:$(openssl rand -base64 32)"
```

## Operations checklist

### Backups

- **Database:** back up `/data/database.sqlite` (or dump PostgreSQL/MySQL) at least daily and before every upgrade. For a consistent sqlite copy, use `sqlite3 /data/database.sqlite ".backup '/data/backup.sqlite'"` rather than copying the file while it is being written.
- **Uploads:** back up `storage/app` (the `flowform_storage` volume), or use S3-compatible storage with versioning.
- **APP_KEY:** keep a copy somewhere other than the server. Encrypted forms and submissions **cannot be decrypted without it**, so a database backup is useless if the key is lost.
- Test a restore regularly.

### Secrets

- `APP_KEY`, database passwords, OAuth client secrets and SMTP credentials belong in `.env` or your platform's secret store, never in git.
- If you let the container generate `APP_KEY`, copy it from `storage/app/.app_key` into your secret store, then set it explicitly in `.env`.
- Never change `APP_KEY` on a running install: existing encrypted data becomes unreadable.
- API tokens: create them with only the abilities a client needs (`forms:read`, `submissions:write`, …) and an expiry, e.g. `php artisan token:create my-backend you@example.com --abilities=submissions:write --expires=90`. Never put a token in browser code.

### TLS and reverse proxy

- Always run FlowForm behind a reverse proxy or platform load balancer that terminates TLS (Caddy, Traefik, nginx, Cloudflare). Don't expose the container's port to the internet directly.
- `TRUSTED_PROXIES` controls whose `X-Forwarded-*` headers FlowForm believes:
  - `*` (default) trusts only the proxy that connects to the app. The client IP is the address that proxy put at the end of `X-Forwarded-For`, so anything a visitor adds earlier in the header is ignored. This is right for a single reverse proxy in front of the app (Traefik, Caddy or nginx, appending or not).
  - A comma-separated list of IPs/CIDRs trusts only those, and the client IP is the rightmost `X-Forwarded-For` entry outside the list. Prefer this when you know your proxies' addresses.
  - Empty trusts no proxy. Use it if the container is exposed directly: with `*`, a visitor connecting straight to the app counts as the proxy, so it could set its own `X-Forwarded-For` and get around per-IP rate limits.
- Behind Cloudflare → Traefik → app, Traefik drops Cloudflare's `X-Forwarded-For` by default, so the app sees a Cloudflare edge IP whatever `TRUSTED_PROXIES` says, and visitors share that IP's rate limits. To get the visitor's IP, set Traefik's entrypoint `forwardedHeaders.trustedIPs` to [Cloudflare's IP ranges](https://www.cloudflare.com/ips/), and set `TRUSTED_PROXIES` to your Traefik network **and** Cloudflare's ranges. With `*` alone in that setup, the client IP is the entry Traefik appended, which is the Cloudflare edge, so visitors share that edge's rate limits.
- Set `APP_URL` to the public `https://` URL.

### Rate limits

Built in, per minute:

| Limiter | Applies to | Limit |
|---|---|---|
| `endpoint-submissions` | `POST /f/{slug}` and `POST /api/v1/f/{slug}` | 10 per IP |
| `api-public` | public API (forms, guest submissions) | 60 per IP |
| `api-auth` | token-authenticated API | 120 per user |

Add limits at the proxy too if you expect abuse. Forms can also enable a captcha in the admin panel.

### Queue and scheduler

- Webhook deliveries, retries and notifications run on the queue. The Docker image runs a worker (`queue:work`) and the scheduler (`schedule:work`) for you.
- Keep `QUEUE_CONNECTION=database` (or `redis`). With `sync`, a failed webhook delivery is tried only once and slows down the submission request.
- Outside Docker, run `php artisan queue:work` under a process manager, and add a cron entry `* * * * * php /path/to/artisan schedule:run`.

### Logs

- In Docker, logs go to stdout/stderr (`docker compose logs flowform`). Configure log rotation in Docker (`max-size` / `max-file` on the json-file driver) or ship logs to your collector.
- Outside Docker, use `LOG_CHANNEL=daily` with `LOG_DAILY_DAYS=14` to keep disk usage bounded.
- Submission contents are not written to logs.

### Monitoring

- Health check: `GET /up` returns 200 when the app boots (the Docker healthcheck uses it).
- Watch disk space on the data volumes and failed jobs (`php artisan queue:failed`).

### Upgrades

1. Back up the database, uploads and `.env` (see [Backups](#backups)).
2. Pull the new version and rebuild: `git pull && docker compose build`.
3. Restart: `docker compose up -d`. The container runs `migrate --force` and `optimize` on start.
4. Check `docker compose logs flowform` for migration errors and `GET /up` for 200.

Outside Docker, run `composer install --no-dev`, `php artisan migrate --force` and `php artisan optimize` yourself. See the [Upgrade Guide](./upgrade-guide.md) for version-specific notes.

## Environment variables reference

`.env.example` documents every variable. The most important ones:

| Variable | Default | Description |
|---|---|---|
| `APP_KEY` | — | Encryption key. Generated on first start in Docker if empty; back it up |
| `APP_URL` | `http://localhost:8000` | Public URL of the instance |
| `DB_CONNECTION` | `sqlite` | `sqlite`, `mysql` or `pgsql` |
| `DB_DATABASE` | `/data/database.sqlite` (Docker) | sqlite path, or database name |
| `QUEUE_CONNECTION` | `database` | Use `database` or `redis` so webhook retries work |
| `MAIL_MAILER` | `log` | Set SMTP settings to send notification emails |
| `FLOWFORM_AUTH_PROVIDERS` | `github,google` | Social login providers; each also needs its client ID and secret. See [Admin Panel](./admin-panel.md) |
| `FLOWFORM_ALLOWED_REDIRECT_HOSTS` | `localhost,127.0.0.1` | Hosts `_next` / `_redirect` may point to |
| `FLOWFORM_WEBHOOKS_ALLOW_PRIVATE_TARGETS` | `false` | Allow webhooks to private network addresses |
| `FLOWFORM_UPLOADS_DISK` | `local` | `local` or `s3` |
| `FLOWFORM_UPLOADS_MAX_KB` / `FLOWFORM_UPLOADS_MAX_FILES` | `10240` / `5` | Upload limits per file / per submission |
| `FLOWFORM_TELEMETRY_ENABLED` | `false` | Anonymous usage ping; an admin must also opt in |
| `FLOWFORM_METERING_ENABLED` | `false` | Hosted-cloud plan limits; leave off when self-hosting |
| `FLOWFORM_RUN_MIGRATIONS` | `true` | Docker only: migrate on container start |
| `FLOWFORM_PORT` | `8000` | Docker Compose only: published port |
| `TRUSTED_PROXIES` | `*` | Proxies whose `X-Forwarded-*` headers are trusted: `*` (the immediate proxy), a list of IPs/CIDRs, or empty for none. See [TLS and reverse proxy](#tls-and-reverse-proxy) |
| `FLOWFORM_TELEMETRY_CRON` | `0 0 * * *` | When the scheduler sends the telemetry ping (only if telemetry is enabled). An invalid expression falls back to the default |
