# Authentication Vulnerabilities

**Status: In progress — 9/14 labs solved**

Access control (covered in the previous topic) is about what an already-identified user is allowed to do. Authentication is the layer underneath it — proving who you are in the first place. This topic covers flaws in that proving process: enumerating valid usernames, brute-forcing or cracking passwords, broken brute-force protections, 2FA logic flaws, and other ways login mechanisms can fail.

## Labs

1. [Username enumeration via different responses](./lab-01.md) — Apprentice
2. [2FA simple bypass](./lab-02.md) — Apprentice
3. [Password reset broken logic](./lab-03.md) — Apprentice
4. [Username enumeration via subtly different responses](./lab-04.md) — Practitioner
5. [Username enumeration via response timing](./lab-05.md) — Practitioner
6. [Broken brute-force protection, IP block](./lab-06.md) — Practitioner
7. [Username enumeration via account lock](./lab-07.md) — Practitioner
8. [2FA broken logic](./lab-08.md) — Practitioner
9. [Brute-forcing a stay-logged-in cookie](./lab-09.md) — Practitioner

## Cross-cutting lessons

- Any observable difference between "invalid username" and "valid username, wrong password" responses — error text, response length, status code, or timing — splits one hard combined guessing problem (username + password together) into two much easier sequential ones. The fix is a single, truly generic failure response regardless of which field was actually wrong.
- When loading a wordlist into Burp Intruder, paste-as-one-string is a common trap: a space-separated list pasted directly becomes a single payload entry instead of many. Convert it to one-entry-per-line (e.g. `tr ' ' '\n'`) and use **Load** rather than pasting raw text.
- A successful login often returns a different HTTP status code (a `302` redirect) in addition to a different response length than a failed one — sorting Intruder results by status code is often a faster signal than length alone.
- Multi-factor authentication is only real if the server enforces an intermediate "password verified, 2FA pending" session state and refuses protected resources until it's cleared. If the full session is granted right after the password step, the 2FA code page is just a client-side formality — skip the redirect to it entirely and request a protected page directly with the same session.
- A password-reset token is only meaningful if the server binds it one-to-one with the account it was issued for and checks that binding on every reset submission. An endpoint accepting both a token and a username as separate fields needs to verify they actually match — otherwise a token legitimately obtained for your own account can simply be replayed with someone else's username swapped in.
- Timing side-channels are real but extremely noisy — a single Intruder run's "slowest response" can change between re-runs just from network jitter. Widen the gap at the source instead of trying to detect a small one precisely (e.g. an artificially long password inflates a hash-comparison timing gap from ~30ms to several hundred ms), and cross-check any suspicious result against a known-good baseline account run through the identical test.
- IP-based brute-force lockouts that trust the `X-Forwarded-For` header are trivially bypassed by rotating its value per request (e.g. a Pitchfork payload position incrementing it alongside the real attack payload) — client-supplied headers are never a real security boundary.
- A lockout's reset condition matters as much as its trigger condition. "Block after N failed attempts, reset on any success" is not the same as "reset on success *for the account being attacked*" — if an attacker has any valid account on the system, they can interleave that login to keep resetting the counter indefinitely. When an Intruder attack depends on requests landing in a specific order (not just independent guesses), set Resource pool concurrency to 1 — it's the difference between the attack working and silently failing.
- Account locking itself can be an enumeration oracle: if only valid usernames are capable of reaching a "locked" state, the mere appearance of a distinct lockout message (separate from "invalid username or password") reveals which usernames exist, before a single password has been guessed. When you already know the exact wording of two or three possible response messages, add a Grep - Match rule in Intruder for each one rather than eyeballing lengths — it turns a big result set into clean match/no-match columns, and "matches neither known message" is often the fastest way to spot a successful login.
- A second authentication factor is only as strong as whatever decides *whose* factor is being checked. If that's a client-controllable value (a `verify=<username>` cookie, a hidden field, a query parameter) rather than something bound server-side to the already-authenticated session, an attacker with any valid account at all can redirect the 2FA check onto a different username and brute-force a short numeric code directly — no knowledge of the victim's password needed. Separately: editing session cookies by hand in browser DevTools is fragile against pages that reset the session on every load of `/login` (anti-fixation behavior) — replaying the actual winning request (or using Burp's built-in "request in browser" against it) is more reliable than manual cookie surgery.
- A persistent-login cookie is only as strong as the hardest part of reproducing it. If the format (`username:hash(password)`, base64-wrapped) can be reverse-engineered just by inspecting your own valid cookie, and the hash itself is a fast, unsalted, unkeyed digest (plain MD5 with no server-side secret mixed in), the whole scheme is just an obfuscated password brute-force away from being forgeable for any account. Burp Intruder's **Payload Processing** rules (chained in order: Hash → Add prefix/suffix → Encode) can reproduce an entire multi-step cookie-derivation pipeline automatically from a plain wordlist, without precomputing anything by hand.
