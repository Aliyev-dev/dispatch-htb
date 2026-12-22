# Architecture & Engineering Notes

A high-level look at how **Dispatch** is built. This is intentionally a *design*
document — it does not contain exploit steps, payloads, credentials or flags.

## System overview

```
                      ┌─────────────────────────────────────────┐
   client ──80──▶ nginx ──▶ Node/Express API (127.0.0.1:3000)    │
                      │          │                                │
                      │          └──▶ MongoDB (internal only)     │
                      │                                           │
   client ──22──▶ OpenSSH (public-key only, root login disabled)  │
                      └───────────────────────────────────────────┘
```

- **nginx** terminates HTTP on port 80 and reverse-proxies a single Node.js
  application. Application source files are never served directly.
- **Node/Express API** runs as a dedicated, unprivileged, `nologin` service
  account. It binds only to loopback; nginx is the only way in.
- **MongoDB** is reachable only from the application network — it has no host
  port and cannot be contacted from outside the box.
- **OpenSSH** accepts public-key authentication only. Password authentication
  and root login are disabled, so there is no password brute-force surface.

## Users & privilege boundaries

| Principal | Shell | Purpose |
|-----------|-------|---------|
| `svc-dispatch` | `nologin` | runs the web app; owns nothing sensitive |
| `tural` | `/bin/bash` | staff member; limited group membership |
| `aylin` | `/bin/bash` | fleet lead; owns the user flag |
| `root` | — | owns the root flag |

Each boundary is crossed by a *distinct* technique, so no single trick jumps
more than one level, and no account can skip a step it is not meant to reach.

## Build & deployment

- **Lab (development):** a two-service `docker-compose` (app image + MongoDB)
  gives a byte-for-byte reproducible target for testing the chain. *(kept in the
  private repo)*
- **Submission (production):** the same logic is reprovisioned on a minimal
  Debian 12 VM using `systemd` units (`mongod`, the app service, nginx, sshd),
  exported as an `x86_64` OVA for Hack The Box.

## Quality gates applied

- Flags are random 32-character hex strings, static and independent of time.
- The machine runs fully offline (no external network dependencies).
- Every intended path was verified end-to-end; negative tests confirm there are
  no unintended shortcuts between privilege levels.
- Each flaw has a written remediation, turning the box into a teaching aid.

## Why "Hard"

The difficulty comes from **composition**, not obscurity: three chained web
weaknesses (one requiring a custom script), two independent lateral moves, and a
bespoke privilege-escalation primitive. No stage is solvable by pointing a
single automated tool at it.
