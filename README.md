# EzWeb

> **Status: archived.** EzWeb is no longer developed or supported. The code stays public for reading. Review it, update its dependencies and read the [known limits](#known-limits) before you run any part of it.

EzWeb is a self-hosted dashboard for a small web agency. It starts client websites as Docker Compose projects on its own server or on other servers over SSH, watches them, and keeps the customers, quotes and payments in the same place.

[![Archived EzWeb architecture: staff and clients use one Go program on a Linux server. It starts Docker Compose projects locally and over SSH on other servers, writes the Caddy configuration for site visitors, stores its data in SQLite, checks every site and sends alerts by webhook or email.](https://cdn.jsdelivr.net/gh/JadenRazo/EzWeb@fd448a33452ce6b18d8f21fa0ad876fcae584520/docs/diagrams/architecture.png)](docs/diagrams/architecture.svg)

## At a glance

- One Go program with server-rendered pages. The database is a single SQLite file, and no C compiler is needed.
- Eight Docker Compose templates are built into the binary.
- Deployments run over SSH with a key and a pinned host key. The Docker API of a remote server is never opened to the network.
- Every site is checked every five minutes. Three failures in a row send an alert to Discord, Slack or email.
- Sign-in uses bcrypt and an HttpOnly cookie, with optional two-factor codes, an admin and a viewer role, and a lockout after five wrong passwords.
- CI ran `go vet` and the Go tests on every push to `main` and every pull request.

## Architecture

| Part | What it does | Where |
|---|---|---|
| Dashboard | Sites, servers, customers, quotes, payments, subscriptions, users, backups | `cmd/ezweb`, `internal/handlers`, `views` |
| Client portal | Prices, contact form, quotes that a client can open and accept | `internal/portal`, `internal/quote` |
| Deployment | Fills in a compose template and starts it locally or over SSH | `internal/docker`, `internal/ssh`, `internal/templates` |
| Health checker | Web answer, container state and certificate date of each site | `internal/health` |
| Caddy | HTTPS and routes for the sites. EzWeb writes the Caddyfile, checks it, then reloads Caddy | `internal/caddy` |
| Backups | Copies of the database and the compose folders on the EzWeb server | `internal/backup`, `contrib/ezweb-backup.timer` |
| `ezweb-mcp` | Optional second program that offers site status, logs, server status and a database backup over the Model Context Protocol | `cmd/ezweb-mcp`, `internal/mcp` |

The pages use templ, HTMX, Alpine.js and Tailwind CSS. The scripts and styles are served from `static/`, not from a CDN.

## How it works

[![Archived EzWeb process in three lanes: prepare a server and a site by hand, deploy by filling a template, connecting over SSH, copying the files and starting the containers, then watch the site and alert after three failed checks.](https://cdn.jsdelivr.net/gh/JadenRazo/EzWeb@fd448a33452ce6b18d8f21fa0ad876fcae584520/docs/diagrams/deploy-flow.png)](docs/diagrams/deploy-flow.svg)

1. **Add a server.** The connection test stores the SSH host key. Later connections stop if the key changes.
2. **Create a site.** Pick a domain, a template and a server. EzWeb picks the next free port from 8080 and saves the site as `pending`.
3. **Deploy.** EzWeb fills in the template with new random database passwords, copies `docker-compose.yml` and an optional `.env` file to `/opt/ezweb/<site>`, and runs `docker compose up -d`. The browser shows the progress live, and the site ends as `running` or `error`.
4. **Watch.** The checker counts a missing web answer, a 4xx or 5xx status, or a stopped container as a failure. It sends one alert after three failures in a row and one message when the site is back.

## Site templates

| Template | What it starts |
|---|---|
| `wordpress` | WordPress and MySQL |
| `woocommerce` | WordPress with WooCommerce and MySQL |
| `ghost` | Ghost and MySQL |
| `nodejs` | A Node.js app container |
| `nextjs-postgres` | A Next.js app and PostgreSQL. The file is in the binary, but the starting database does not list it as a choice |
| `react-spa` | Nginx with a React build |
| `static` | Nginx with static files |
| `landing` | Nginx with a simple landing page |

## Run it locally

You need Go 1.26.3 or newer and the [templ](https://templ.guide/) command:

```bash
go install github.com/a-h/templ/cmd/templ@v0.3.1020   # the version in go.mod; a newer one does not fit

git clone https://github.com/JadenRazo/EzWeb.git && cd EzWeb
cp .env.example .env
# Edit .env: set your own JWT_SECRET and ADMIN_PASS

make run
```

The dashboard opens on `http://localhost:3000`. Sign in as `admin` with the password you set in `ADMIN_PASS`. There is no default password.

```bash
make test         # Go tests
make prod-build   # static Linux binary, compose templates included
```

All settings are in [docs/configuration.md](docs/configuration.md). `contrib/` has a systemd unit, a nightly backup timer, an install script and a compose file. The compose file expects the app on port 8088, so set `APP_PORT=8088` in its `.env`.

## Known limits

These come from reading the code when the project was archived.

- **Caddy runs on the EzWeb server only.** A simple site always gets a route to `localhost`, even when its containers run on another server. Give a remote site its own routing rule or its own web server.
- **A new site gets its route late.** Pending sites are left out of the Caddyfile, and a deployment does not write it again. The route appears after the next change to any site.
- **The systemd unit and the default Caddyfile path do not fit together.** The unit allows writes only under `/opt/ezweb` and `/var/lib/ezweb`, and the default path is `/etc/caddy/Caddyfile`. The Docker image does not include the `caddy` command.
- **Deploying the same site again writes new database passwords**, while MySQL keeps the old ones in its volume.
- **Deleting a remote site also deletes its Docker volumes.**
- **Backups stay on the EzWeb server** and hold the database and compose folders, not the Docker volumes of the sites.
- EzWeb needs access to Docker and to the SSH keys of your servers. Treat an account on it like root access, and do not put the dashboard on the open internet.

## License

[GNU General Public License v3.0](LICENSE)
