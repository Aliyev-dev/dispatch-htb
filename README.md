# Dispatch — a Hard Linux boot2root machine

![difficulty](https://img.shields.io/badge/difficulty-Hard-red)
![platform](https://img.shields.io/badge/platform-Linux-informational)
![status](https://img.shields.io/badge/status-pre--release-yellow)

A fully original, OSCP-style **vulnerable machine** I designed and built from
scratch, themed as an internal fleet / shipment-tracking platform
(`dispatch.htb`). It is being prepared for submission to Hack The Box.

> **Pre-release notice.** To keep the box fair for players, the vulnerable
> source code, the step-by-step writeup, the solver scripts and all flags are
> **withheld** from this public repository until the machine is retired. This
> repo documents the engineering and design; the full package lives in a private
> repo and is released afterwards.

---

## What this project demonstrates

Building a *good* hard box is as much design as exploitation — every step has to
be realistic, discoverable without guessing, and free of rabbit holes. This
machine shows end-to-end security engineering:

- **Web application security** — a custom Node.js/Express + MongoDB API with
  authentication, token handling and input-validation flaws, chained rather than
  single-shot.
- **Scripted exploitation** — at least one step cannot be solved by a tool and
  requires the attacker to write their own extraction script.
- **Linux post-exploitation** — service-account foothold, two distinct lateral
  movements between real users, and a **custom** privilege-escalation primitive
  (not a stock GTFOBins one-liner).
- **Infrastructure** — reproducible build with Docker today; a systemd-based
  VM image for the final HTB submission.
- **Defensive write-up** — each vulnerability ships with a remediation note, so
  the box doubles as a teaching artifact.

## Attack surface (high level)

| Port | Service | Role |
|------|---------|------|
| 80   | nginx → Node/Express API | front door; staff portal + JSON API |
| 22   | OpenSSH (key-only)       | used after the web foothold |
| —    | MongoDB                  | internal only, never exposed |

The intended path is a chain of **six** steps across the web app, two user
accounts and the root account. Specifics are intentionally omitted here.

## Design principles

- **No brute force, no guessing** — every credential or secret is *discovered*
  (read from the app, leaked by a flaw, or extracted by script), never guessed.
- **No rabbit holes** — each leak points to exactly one real next step.
- **Realistic** — the scenario, services and misconfigurations mirror a small
  real deployment.
- **Original content** — all code, theme and assets are my own.

## Skills / keywords

`NoSQL injection` · `blind boolean extraction` · `JWT / API auth` ·
`command injection & filter bypass` · `Linux privilege escalation` ·
`lateral movement` · `Docker` · `nginx` · `Node.js` · `secure design & remediation`

## Roadmap

- [x] Vulnerability design & chain (private)
- [x] Reproducible Docker lab (private)
- [x] Full English writeup + automated solver (private)
- [ ] systemd-based x86_64 VM image (OVA)
- [ ] HTB "Submit a Box" submission
- [ ] Public release of full source + writeup after retirement

## Ethics

This is a deliberately vulnerable **training** target for authorized lab use and
Hack The Box. It must never be deployed on a network reachable by untrusted
users or used against systems you do not own.

---

**Author:** Ali Aliyev — Computer Engineering student, aspiring security
engineer.
GitHub: [@Aliyev-dev](https://github.com/Aliyev-dev) · HTB handle: `<HTB_HANDLE>`
