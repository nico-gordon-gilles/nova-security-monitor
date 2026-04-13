# Nova Security Monitor

> Real-time intrusion detection for a Linux server — watches SSH logins, open ports, new users and sudo activity, pushes alerts to your phone instantly.

Nova Security Monitor runs as a background watcher every 5 minutes. It compares the current system state against a known-good snapshot and alerts Nova (and Nico) the moment something suspicious happens.

---

## What It Watches

```
Every 5 minutes:
  ├── SSH logins     → new IP? night-time login (02:00–06:00)?
  ├── Open ports     → new port appeared since last snapshot?
  ├── System users   → new entry in /etc/passwd?
  └── sudo activity  → new sudo line in auth.log?
```

If anything changed → push notification to Nico's phone immediately.

---

## Architecture

```
watcher.js (setInterval 5 min)
      ↓
  Read system state:
  ├── parse /var/log/auth.log  → SSH logins + sudo
  ├── scan open ports          → ss / netstat
  └── read /etc/passwd         → user list

      ↓
  Compare against snapshot
  (security-snapshot.json)

      ↓
  Change detected?
  → POST to Core Socket → Push notification
  → Update snapshot
```

---

## Snapshot System

The watcher maintains a persistent snapshot of known-good state:

```json
{
  "knownIps": ["192.168.1.1", "10.0.0.2"],
  "trustedIps": ["10.8.0.1"],
  "knownPorts": [22, 443, 8080],
  "passwdMtime": 1712345678,
  "lastSudoLine": "Apr 13 10:22:31 root : TTY=pts/0"
}
```

On each run: current state vs snapshot → diff → alert on delta.

---

## Alert Types

| Alert | Trigger |
|---|---|
| New SSH IP | Login from IP not in knownIps |
| Night login | Successful SSH login between 02:00–06:00 |
| New open port | Port not in knownPorts appeared |
| New system user | /etc/passwd mtime changed |
| Sudo activity | New line in auth.log with sudo |

---

## Push Delivery

Alerts go through the Nova push system to Nico's phone:

```javascript
// On alert detected
POST core-socket /push
{
  title: "🚨 Security Alert",
  body: "New SSH login from 45.33.32.156",
  type: "security_alert"
}
```

All events also written to the shared `push_logs.db` for the log-watcher dashboard.

---

## Design: Read-Only

The watcher **never modifies** the system it monitors. It only reads:
- Log files
- /etc/passwd
- Open port list

No firewall rules, no blocking, no automated responses. Observe and alert — humans decide what to do.

---

## Tech Stack

- Node.js
- SQLite (push_logs.db for log aggregation)
- Unix Socket (core communication)
- Linux system files (/var/log/auth.log, /etc/passwd)

---

## Part of Nova

Nova Security Monitor is one component of **Nova** — an autonomous AI assistant system.

🌐 [neural-werk.de](https://neural-werk.de) · [Nova Platform](https://github.com/nico-gordon-gilles/nova-platform)

