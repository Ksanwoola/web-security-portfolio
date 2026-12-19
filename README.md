# Web Security Portfolio

A hands-on learning journal from someone going from complete beginner to (eventually) bug bounty hunter — documenting every lab solved, the actual debugging process behind each solve, and the reusable scripts/templates built along the way.

This isn't a polished "I knew the answer all along" writeup collection. It keeps the real investigative process — wrong hypotheses, dead ends, environment quirks, and the actual moment something clicked — because that's usually more useful to another learner than a clean final payload with no story behind it.

## Goal

Become a bug bounty hunter, following a staged roadmap:

1. **Core web vulnerability classes** (current phase) — [PortSwigger Web Security Academy](https://portswigger.net/web-security), worked topic by topic, depth before breadth.
2. **HackTheBox** — broader offensive security practice.
3. **PentesterLab** — additional focused exercises.
4. **BugBountyHunter.com** — bug bounty methodology specifically.
5. **TryHackMe** — supplementary, lower priority.

Tooling: Kali Linux in a VM, Burp Suite Professional (proxy, Repeater, Intruder, Collaborator), Firefox (primary, Burp-proxied) and Chrome (for Chrome-only PoC triggers).

## Progress

| Topic | Status | Labs |
|---|---|---|
| SQL Injection | ✅ Complete | 18/18 |
| Cross-Site Scripting (XSS) | ✅ Complete | 30/30 |
| Cross-Site Request Forgery (CSRF) | ✅ Complete | 11/11 |
| Clickjacking | ✅ Complete | 5/5 |
| DOM-based vulnerabilities | ⏳ In progress | — |
| Everything else in the Academy | 🔜 Not started | — |

See [`writeups/`](./writeups) for the full topic-by-topic breakdown.

## Repository structure

```
writeups/
  sql-injection/   — UNION attacks, blind SQLi, filter bypasses
  xss/             — reflected/stored/DOM-based XSS, context-specific bypasses, exploitation chains, CSP bypasses
  csrf/            — one file per lab: token-validation bypasses, SameSite bypasses, Referer bypasses
  clickjacking/     — one file per lab: overlay attacks, frame-buster bypass, multistep attacks
tools/             — reusable PoC scripts and HTML templates built while solving the labs above
notes/             — consolidated cheat sheets: general pentesting tricks, recurring mistakes, debugging patterns
```

## How to use this repo

- Each file in `writeups/` explains the **mechanism** first (why the vulnerability exists), then the **exploit** (the actual payload/technique), then **lessons** (what made it tricky, what generalizes to other targets).
- `tools/` templates are meant to be copied and adapted — most need a target domain, a few coordinates, or a payload swapped in, not written from scratch.
- `notes/` are the cross-cutting lessons that kept coming up across many different labs — worth reading even if you're not working through PortSwigger specifically.

## Why this exists

A lot of learning-in-public writeups skip the struggle and only show the clean final answer. This repo keeps the real path — including every wrong turn — because recognizing *why* an attempt failed is usually the actual skill being built, not just knowing the final payload.
