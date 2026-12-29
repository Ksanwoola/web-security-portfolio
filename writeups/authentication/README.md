# Authentication Vulnerabilities

**Status: In progress — 4/? labs solved**

Access control (covered in the previous topic) is about what an already-identified user is allowed to do. Authentication is the layer underneath it — proving who you are in the first place. This topic covers flaws in that proving process: enumerating valid usernames, brute-forcing or cracking passwords, broken brute-force protections, 2FA logic flaws, and other ways login mechanisms can fail.

## Labs

1. [Username enumeration via different responses](./lab-01.md) — Apprentice
2. [2FA simple bypass](./lab-02.md) — Apprentice
3. [Password reset broken logic](./lab-03.md) — Apprentice
4. [Username enumeration via subtly different responses](./lab-04.md) — Practitioner

## Cross-cutting lessons

- Any observable difference between "invalid username" and "valid username, wrong password" responses — error text, response length, status code, or timing — splits one hard combined guessing problem (username + password together) into two much easier sequential ones. The fix is a single, truly generic failure response regardless of which field was actually wrong.
- When loading a wordlist into Burp Intruder, paste-as-one-string is a common trap: a space-separated list pasted directly becomes a single payload entry instead of many. Convert it to one-entry-per-line (e.g. `tr ' ' '\n'`) and use **Load** rather than pasting raw text.
- A successful login often returns a different HTTP status code (a `302` redirect) in addition to a different response length than a failed one — sorting Intruder results by status code is often a faster signal than length alone.
- Multi-factor authentication is only real if the server enforces an intermediate "password verified, 2FA pending" session state and refuses protected resources until it's cleared. If the full session is granted right after the password step, the 2FA code page is just a client-side formality — skip the redirect to it entirely and request a protected page directly with the same session.
- A password-reset token is only meaningful if the server binds it one-to-one with the account it was issued for and checks that binding on every reset submission. An endpoint accepting both a token and a username as separate fields needs to verify they actually match — otherwise a token legitimately obtained for your own account can simply be replayed with someone else's username swapped in.
