# VERSE-TRADE

Self-hosted trading command center for Star Citizen. VERSE-TRADE recommends
cargo routes from UEX market data, tracks missions and sessions, capital and
seasons, warehouses, fleet, Market Watch opportunities and community
Datarunner reports. It also includes Salvage, Mining and Refueling modules.

The user interface is currently in Czech. This is an unofficial fan project
and is not affiliated with Cloud Imperium Games. Market data comes from
[UEX](https://uexcorp.space/) and is community-reported, so prices and demand
can be stale. Always verify in game before committing cargo.

## Quick start (Docker Compose)

```sh
git clone <repository-url>
cd verse-trade
docker compose up -d --build
```

Then open <http://localhost:8090>. On first start the app creates a one-time
setup token in `data/setup-token.txt`. Paste it into the setup form and create
the single owner account (password at least 12 characters). Registration locks
after the owner account is created.

Data (SQLite database, keys, setup token) lives in `./data`, mounted to
`/data` in the container. Back up that folder regularly; it contains your
account, UEX keys and VAPID push keys.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `8090` | HTTP port inside the container |
| `DATA_DIR` | `/data` | Data directory (database, keys) |
| `VAPID_SUBJECT` | `https://example.org` | Contact URL or `mailto:` for Web Push; set your own |
| `COOKIE_SECURE` | unset | Set to `1` to always mark the session cookie `Secure` |

UEX integration is optional. To import your own Datarunner reports, add your
UEX username, application token and secret key in Settings. Keys are stored
in the local SQLite database and are never returned to the browser. Only enter
them over HTTPS.

## Running behind HTTPS

Put the app behind a reverse proxy with TLS (for example Nginx Proxy Manager,
Caddy or Traefik) and forward to port 8090. Web Push and PWA install require a
secure context. Do not expose port 8090 directly to the internet.

## Without Docker

Requires Python 3.12+.

```sh
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
DATA_DIR=./data PORT=8090 .venv/bin/python app.py
```

## Tests

Backend tests are plain Python scripts:

```sh
for t in test_*.py; do python3 "$t" || break; done
```

Browser tests (`browser_*_test.py`) need Playwright and a running instance.

## Security notes

- Single-owner app: Argon2id password hashing, session tokens stored hashed,
  HttpOnly SameSite=Strict cookie, login rate limiting.
- The database contains secrets (UEX keys, VAPID private key). Keep `./data`
  private and out of git; `.gitignore` already excludes it.
- This project has not had an independent security audit.

## License

MIT, see [LICENSE](LICENSE).
