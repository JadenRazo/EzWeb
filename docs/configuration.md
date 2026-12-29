# Configuration

EzWeb reads these environment variables at startup, or from a `.env` file in the working directory. The list follows `internal/config/config.go`. Start from `.env.example`.

Only `JWT_SECRET` and `ADMIN_PASS` have no default. EzWeb does not start without them.

## Core

| Variable | Default | Description |
|---|---|---|
| `APP_PORT` | `3000` | HTTP listen port |
| `JWT_SECRET` | (required) | Secret key for JWT signing. Use 32 characters or more, a shorter one only logs a warning |
| `JWT_EXPIRY_HOURS` | `24` | Session lifetime in hours |

## Admin Credentials

| Variable | Default | Description |
|---|---|---|
| `ADMIN_USER` | `admin` | Admin username |
| `ADMIN_PASS` | (required) | Password of the first admin account. Use 8 characters or more, a shorter one only logs a warning |

## Database

| Variable | Default | Description |
|---|---|---|
| `DB_PATH` | `./ezweb.db` | SQLite database file path |
| `DB_MAX_OPEN_CONNS` | `25` | Max open database connections |
| `DB_MAX_IDLE_CONNS` | `5` | Max idle database connections |

## Caddy / Reverse Proxy

| Variable | Default | Description |
|---|---|---|
| `CADDYFILE_PATH` | `/etc/caddy/Caddyfile` | Path to the Caddyfile that EzWeb writes. Its folder must be writable |
| `ACME_EMAIL` | | Email for Let's Encrypt certificate registration |

## Security

| Variable | Default | Description |
|---|---|---|
| `SECURE_COOKIES` | `true` | Send the session cookies over HTTPS only. Set `false` only for a local test without HTTPS |
| `LOCKOUT_MAX_ATTEMPTS` | `5` | Failed login attempts before lockout |
| `LOCKOUT_DURATION_MIN` | `15` | Lockout duration in minutes |
| `BCRYPT_COST` | `12` | Work factor for password hashes, 10 to 14 is sensible |
| `TOTP_ISSUER` | `EzWeb` | Name shown in the authenticator app for two-factor sign-in |

## SSH

| Variable | Default | Description |
|---|---|---|
| `SSH_KEY_DIR` | | Directory where SSH private keys are stored |

## Backups

| Variable | Default | Description |
|---|---|---|
| `BACKUP_DIR` | `./backups` | Directory for database and site backup archives |

## Webhooks & Alerting

| Variable | Default | Description |
|---|---|---|
| `WEBHOOK_URL` | | Webhook endpoint for notifications |
| `WEBHOOK_FORMAT` | `discord` | Webhook format, `discord` or `slack` |
| `ALERT_THRESHOLD` | `3` | Consecutive failures before an alert fires |
| `ALERT_EMAIL` | | Email address to receive alerts |

## SMTP

| Variable | Default | Description |
|---|---|---|
| `SMTP_HOST` | | SMTP server hostname |
| `SMTP_PORT` | `587` | SMTP server port |
| `SMTP_FROM` | | Sender address for outgoing email |
| `SMTP_USERNAME` | | SMTP authentication username |
| `SMTP_PASSWORD` | | SMTP authentication password |

## Metrics & Health Checks

| Variable | Default | Description |
|---|---|---|
| `METRICS_ENABLED` | `false` | Enable Prometheus-style metrics endpoint |
| `HEALTH_CHECK_INTERVAL` | `5` | How often to poll sites, in minutes |
| `HEALTH_RETENTION_DAYS` | `30` | Days to retain health check history |
| `ACTIVITY_RETENTION_DAYS` | `90` | Days to retain activity log entries |

## Domain Filtering

| Variable | Default | Description |
|---|---|---|
| `PUBLIC_DOMAIN_FILTER` | | Optional suffix to filter public-facing domains |

## Quote Requests From Other Websites

| Variable | Default | Description |
|---|---|---|
| `CORS_ORIGINS` | | Comma-separated origins that may send `POST /quote-requests` from a browser |
| `API_KEY` | | If set, `/quote-requests` needs this value in the `X-API-Key` header |
