# Path Traversal

**Status: In progress — 3/6 labs solved**

Path traversal (aka directory traversal) happens when an app builds a filesystem path from user input without validating it, letting an attacker reach files outside the intended directory using `../` sequences (or other tricks covered below) — anywhere the app's own process has permission to read.

Real-world weight: **CVE-2021-41773** (Apache HTTP Server 2.4.49, CVSS 9.8) went from disclosure to mass exploitation in under 72 hours and escalated to RCE via `mod_cgi` — this isn't just an academy toy bug.

## Labs

1. [File path traversal, simple case](./lab-01.md) — Apprentice
2. [File path traversal, traversal sequences blocked with absolute path bypass](./lab-02.md) — Practitioner
3. [File path traversal, traversal sequences stripped non-recursively](./lab-03.md) — Practitioner

## Cross-cutting lessons

- The baseline technique is just `../` repeated enough times to climb above the base directory, then the real absolute path — no filtering to fight at all in the simplest case.
- A filter that blocks relative traversal sequences (`../`) says nothing about absolute paths. If the underlying path-joining function silently discards its base directory when given an absolute path (a common quirk in several languages' standard libraries), the bare absolute path bypasses the filter entirely — no traversal characters needed.
- A single-pass string strip (`input.replace("../", "")`, no re-check afterward) isn't the same as a recursive one — nesting the blocked sequence inside itself (`....//`) leaves a fresh `../` behind once the inner occurrence is removed. Same underlying bug shape as the non-global `.replace()` XSS filter bypass from earlier in this project, just targeting paths instead of HTML.
