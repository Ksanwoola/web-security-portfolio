# Lab: Username enumeration via response timing

**Difficulty:** Practitioner
**Category:** Authentication vulnerabilities

## Concept

Even when every login response looks byte-for-byte identical (same status code, same length, same error text), the *time* the server takes to respond can still leak whether a username exists. If the app checks "does this username exist?" first and only runs the (comparatively slow) password-hash comparison when it does, a valid username will consistently take longer to respond than an invalid one — regardless of what password was submitted. This lab also layers in IP-based brute-force lockout, which has to be bypassed to run a large enough attack to get a reliable signal.

## Finding

Manually confirmed the mechanism first: a known-valid username (`wiener`) with a wrong password returned in ~57ms, versus ~24-28ms for usernames that don't exist at all — roughly double, consistent with "password hash comparison attempted" vs "short-circuited immediately."

Scaling this to the full ~100-candidate username wordlist via Intruder was badly undermined by noise at first — individual request timings swing by tens of milliseconds between identical requests just from network/server jitter, so a single Intruder run's "slowest response" was unreliable and changed on every re-run.

The real fix (per PortSwigger's own solution, found after getting stuck): use a Pitchfork attack with an *artificially long password* (~100 characters) fixed for every request, rather than a real candidate password. Since the hash-comparison time scales with password length, a long password massively amplifies the timing gap between the slow path (valid username) and the fast path (invalid username) — turning a noisy ~30ms difference into a difference of several hundred milliseconds, easily visible even with ordinary network jitter.

## Bypassing the IP lockout

The lab enforces an IP-based brute-force lockout. It trusts the `X-Forwarded-For` header, so adding `X-Forwarded-For: 192.168.0.§1§` as a second Pitchfork payload position (Numbers, 1-100) gives every request a different apparent source IP, resetting the lockout counter on each one. Confirmed via manual testing: reusing the same spoofed IP value triggers the lockout exactly like a real repeated IP would; switching to a fresh value immediately un-blocks it.

## Exploitation

1. Pitchfork attack on `POST /login`: position 1 = `X-Forwarded-For: 192.168.0.§1§` (Numbers, 1-100), position 2 = `username=§candidate§` (candidate usernames wordlist), password fixed to a 100-character dummy string.
2. Sorted results by response time: baseline request (using the real `wiener` account) came back at ~500ms; one other candidate, `announce`, also came back at ~490ms — both dramatically above every other candidate's 20-80ms range.
3. Switched to a password brute-force: `username=announce` fixed, password = candidate passwords wordlist (still rotating the spoofed IP to avoid re-triggering the lockout). Sorted by status code — one `302 Found` (payload `soccer`, length 190) against a wall of `200`s.
4. Logged in as `announce:soccer` — solved.

## General lesson

A timing side-channel is real signal, but it's also the noisiest kind of signal Burp can measure — treat a single Intruder run's timing column with suspicion, especially when the "winner" changes between re-runs. Two things make it trustworthy: (1) widening the gap at the source, by artificially inflating whatever is causing the delay (here, password length) rather than trying to detect a small gap more precisely, and (2) cross-checking a suspicious result against a known-good baseline (the account you already have valid credentials for) run through the exact same test, so you have a reference point for what "the slow path" actually looks like on this specific target. Also: IP-based brute-force protections that trust `X-Forwarded-For` are trivially bypassed by rotating the header value per request — a reminder that client-supplied headers should never be trusted as a security boundary.

---

[All authentication labs](./README.md) · [← Lab 4](./lab-04.md) · [Lab 6 →](./lab-06.md)
