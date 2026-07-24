# CLAUDE.md — working notes for future Claude sessions on helios

## What this project is

Telemetry daemon + Monkey-themed Flask dashboard for a Renogy Wanderer
30A solar charge controller. Talks Modbus RTU over TCP (via an
Ethernet-to-serial gateway), persists to Postgres, serves an
authenticated dashboard with 8 Chart.js panels.

Runs as an LXC on proxlab (unprivileged Debian 12). Live at
`http://helios.tailnet-example.ts.net:5000`.

## Where things live

**On the Mac (canonical source):**
- `/Users/jamessmith/Projects/helios/` — the git repo, editable
- `.shared/monkey-theme.css` — canonical Monkey Theme (never diverge)

**On the LXC (`helios.tailnet-example.ts.net`):**
- `/opt/helios/` — Python venv + code (`helios.py`, `probe.py`, `passwd.py`, `web/`)
- `/etc/helios/` — env files: `db.env`, `controller.env` (660 root:helios), `admin.env`
- `/etc/systemd/system/helios*.service` — three units, plus `helios-config.path`

**Sync direction:** always edit on the Mac first, then `scp` up. Never
edit files directly on the LXC and expect them to survive — the repo
is source of truth.

## Non-obvious constraints

1. **Unprivileged LXC → no sudo escalation.** The kernel enforces
   `no_new_privs` at the container boundary. Any pattern that requires
   a service user to `sudo` will fail with "no new privileges flag is
   set". See ADR-0004 (Revised 2026-06-19) for the systemd path-unit
   pattern we use instead.

2. **helios-web writes `controller.env` directly.** Mode 660 root:helios.
   `helios-config.path` watches with inotify, triggers
   `helios-restart.service` on modification. No sudo.

3. **pymodbus 3.13 uses `device_id=`, not `slave=`.** Older code
   examples online will bite you.

4. **Modbus RTU over raw TCP** — not Modbus TCP (port 502 with MBAP
   header). Use `ModbusTcpClient(framer=FramerType.RTU)`. See ADR-0001.

5. **Renogy broadcast slave ID is 255.** Both 1 and 255 usually work;
   255 is safer when the controller's configured address is unknown.

6. **Gateway silent-time is critical.** EarthCam EC-SS501 uses 50 ms
   inter-character gap; StarTech NETRS2321P uses "Silent time = 1"
   (200 ms units). Without a gap, Modbus RTU frames fragment across
   TCP segments and pymodbus rejects them.

7. **The Wanderer 30A is RS-232 physical.** The upcoming Rover 20A
   (v0.4.x territory) is RS-485. EarthCam supports both via a UI
   radio button; StarTech is RS-232 only. Cable pinouts differ.

## Systemd unit topology

- `helios.service`         — the poll daemon (User=helios, hardened)
- `helios-web.service`     — Flask via gunicorn (User=helios, hardened)
- `helios-config.path`     — inotify watch on /etc/helios/controller.env
- `helios-restart.service` — oneshot, restart helios.service (triggered by path)

Only `helios.service` and `helios-web.service` auto-start via
`WantedBy=multi-user.target`. The path unit is enabled explicitly.

## Common commands (on the LXC)

```bash
# Live tail both services
journalctl -u helios -u helios-web -f

# Manual probe
/opt/helios/bin/python /opt/helios/probe.py

# Row counts
sudo -u postgres psql -d helios -c "
SELECT 'telemetry' AS tbl, count(*), max(ts) FROM telemetry
UNION ALL SELECT 'daily',    count(*), max(updated_at)::timestamptz FROM daily
UNION ALL SELECT 'lifetime', count(*), max(ts) FROM lifetime
UNION ALL SELECT 'events',   count(*), max(ts) FROM events;"
```

## Editing conventions

- **Monkey Theme CSS**: never diverge from `.shared/monkey-theme.css`.
  If a change is needed, edit the canonical file first, then copy it
  into `web/static/css/monkey.css`.
- **Env files never in repo.** Only `config/*.env.example` templates.
- **ADRs** for any architectural decision. Numbered sequentially in
  `docs/decisions/`. Never renumber.
- **Version bumps**: SemVer. Docs = patch. Feature = minor. Breaking = major.

## Refresh cadence for the dashboard

- Realtime tiles + timeseries: 30 s
- Daily aggregates: 5 min
- Lifetime counters: 1 h

All env-configurable in `/etc/helios/controller.env`, editable via
the /admin form.

## Open items (as of 2026-07-23)

Live list in `HANDOFF.md`. High-level:

- Static DHCP reservation for helios (LAN IP drifted once already)
- Tailscale tag: helios is untagged; other lab boxes use `tag:tagged-devices`
- Grafana still installed but disabled; cleanup or repurpose to Heimdall
- Threshold-based tile colors (SOC/V hard-coded green)
- Rover 20A RS-485 integration when hardware arrives
