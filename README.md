# Script Monitor

A Flask dashboard that tracks daily runs of several scripts (`substack_heart`, `medium_clap`, `gmail_substack_archive`, `blog_backup`, `ticketmaster_import`, `eventfinda_import`, `gig_cleanup`), sends email alerts on failure, and lets you trigger runs manually.

Live at **https://monitor.mikeyclarke.co.nz** (HTTP Basic Auth protected).

## Features

- Per-script status cards with colour-coded indicators (green / amber / red)
- 14-day sparkline history per script
- Paginated run history table (10 runs per page) with per-row warning details and where each run executed ("Ran on": Mac or Prod, sent by the reporter as `host`)
- **Run now** button to trigger a server-side script execution on demand
- Immediate email alerts on crash or >30% failure rate
- Daily cron alert if any script hasn't reported in by 14:00 server time

## Architecture

Scripts POST their results to `POST /api/run` after each run. The server stores runs in SQLite, evaluates status, and sends alerts if needed. `check_missing.py` runs via cron at 14:00 to catch scripts that never reported.

```
substack_heart          ──┐
medium_clap             ──┤
gmail_substack_archive  ──┤  POST /api/run  →  Flask app  →  SQLite
blog_backup             ──┤                              ↘  Gmail alerts
ticketmaster_import     ──┤
eventfinda_import       ──┤
gig_cleanup             ──┘
```

## Stack

- Python 3.12 / Flask 3 / Gunicorn
- SQLite (`monitor.db` — not in git)
- Resend HTTPS API for alerts (DigitalOcean blocks outbound SMTP)
- nginx (Ubuntu package, config under `/etc/nginx/`) with HTTP Basic Auth on the web UI
- `/api/run` is exempt from Basic Auth — authenticated by `X-API-Key` header

## Local dev

```bash
cd ~/Work/monitor
python3 -m venv venv && venv/bin/pip install -r requirements.txt
MONITOR_API_KEY=dev FLASK_DEBUG=1 venv/bin/flask run --port 5001
```

## Deployment

```bash
bash deploy.sh          # subsequent deploys
bash setup_server.sh    # first-time only
```

`deploy.sh` rsyncs the app to the server and restarts the systemd service.

## Server

| Item | Path |
|---|---|
| App | `/home/noob/monitor/` |
| DB | `/home/noob/monitor/monitor.db` |
| Env | `/home/noob/monitor/.env` |
| Logs | `sudo journalctl -u monitor -f` |
| Systemd | `sudo systemctl [start\|stop\|restart\|status] monitor` |
| nginx config | `/etc/nginx/sites-available/monitor` (symlinked into `sites-enabled/`) |
| nginx reload | `sudo nginx -t && sudo systemctl reload nginx` |

## Alert behaviour

| Condition | Alert |
|---|---|
| Script crashes (unhandled exception) | Immediate email with traceback |
| >30% failure rate on a run | Immediate email with percentage |
| Script hasn't reported by 14:00 server time | Daily cron email |

Alerts go through Resend's HTTPS API (DigitalOcean blocks outbound SMTP) — `MONITOR_RESEND_API_KEY` and `MONITOR_ALERT_FROM` (on a Resend-verified domain) in `.env`.

## Monitored scripts

| Script | Verb | Runs on |
|---|---|---|
| `substack_heart` | hearted | mikeyclarke.co.nz server, 10:00 UTC |
| `medium_clap` | clapped | Mac (launchd), 12:00 local — Cloudflare blocks Medium from the server; not triggerable |
| `gmail_substack_archive` | archived | mikeyclarke.co.nz server, hourly at :15 |
| `blog_backup` | backed up | mikeyclarke.co.nz server, 13:00 UTC |
| `ticketmaster_import` | imported | comedy-gigs-app (remote; reports in, not triggerable) |
| `eventfinda_import` | imported | comedy-gigs-app (remote; reports in, not triggerable) |
| `gig_cleanup` | removed | comedy-gigs-app, after the imports: old and cancelled gigs pruned (remote; not triggerable) |

"Run now" starts Heart and the Gmail archive with the same lock and limits as their cron lines in `~/Work/scripts/deploy.sh`. Change both together.

## Tests

```bash
venv/bin/pytest
```

All tests use an isolated in-memory SQLite database and mock `send_alert` / `subprocess.Popen`.
