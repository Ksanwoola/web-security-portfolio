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
| DOM-based vulnerabilities | ✅ Complete | 7/7 |
| Cross-origin resource sharing (CORS) | ✅ Complete | 3/3 |
| XML external entity (XXE) injection | ✅ Complete | 9/9 |
| SSRF (Server-side request forgery) | ✅ Complete | 7/7 |
| HTTP request smuggling | ⏸️ Paused | 2 |
| OS command injection | ✅ Complete | 5/5 |
| Server-side template injection | ✅ Complete | 7/7 |
| Path traversal | ✅ Complete | 6/6 |
| Access control vulnerabilities | ✅ Complete | 13/13 |
| Authentication vulnerabilities | ⏳ In progress | 9/14 |
| Everything else in the Academy | 🔜 Not started | — |

See [`writeups/`](./writeups) for the full topic-by-topic breakdown.

## Repository structure

```
writeups/
  sql-injection/   — README index + one file per lab (lab-01.md ... lab-18.md)
  xss/             — README index + one file per lab (lab-01.md ... lab-30.md)
  csrf/            — README index + one file per lab (lab-01.md ... lab-11.md)
  clickjacking/    — README index + one file per lab (lab-01.md ... lab-05.md)
  dom-based/       — README index + one file per lab (lab-01.md ... lab-07.md)
  cors/            — README index + one file per lab (lab-01.md ... lab-03.md)
  xxe/             — README index + one file per lab (lab-01.md through lab-09.md)
  ssrf/            — README index + one file per lab (lab-01.md through lab-07.md, complete)
  http-request-smuggling/ — README index + one file per lab (lab-01.md so far, in progress)
  os-command-injection/ — README index + one file per lab (lab-01.md through lab-05.md, complete)
  server-side-template-injection/ — README index + one file per lab (lab-01.md through lab-07.md, complete)
  path-traversal/  — README index + one file per lab (lab-01.md through lab-06.md — topic complete, 6/6)
  access-control/  — README index + one file per lab (lab-01.md through lab-13.md — topic complete, 13/13)
  authentication/  — README index + one file per lab (lab-01.md through lab-09.md so far, in progress)
tools/             — reusable PoC scripts and HTML templates built while solving the labs above
notes/             — consolidated cheat sheets: general pentesting tricks, recurring mistakes, debugging patterns
```

## How to use this repo

- Each topic's `README.md` is a clickable list of every lab in solve order — open `lab-01.md` and use **Next →** at the bottom of each page to work straight through the topic, or jump to a specific lab from the index.
- Each lab file gives the **payload that worked**, **why it worked**, and (where there's a story) the debugging detour that got there.
- `tools/` templates are meant to be copied and adapted — most need a target domain, a few coordinates, or a payload swapped in, not written from scratch.
- `notes/` are the cross-cutting lessons that kept coming up across many different labs — worth reading even if you're not working through PortSwigger specifically.

## Why this exists

A lot of learning-in-public writeups skip the struggle and only show the clean final answer. This repo keeps the real path — including every wrong turn — because recognizing *why* an attempt failed is usually the actual skill being built, not just knowing the final payload.
