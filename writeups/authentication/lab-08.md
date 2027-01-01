# Lab 8: 2FA broken logic

**Difficulty:** Practitioner
**Status:** Solved
**Credentials found:** `wiener:peter` (own), 2FA code for `carlos` brute-forced — accessed `carlos`'s account page

## Concept

After a correct username/password, the server still needs to track *which account* is waiting on a 2FA code. Here that state lives in a client-supplied `verify` cookie rather than being bound server-side to the authenticated session. If the server trusts whatever username the `verify` cookie names — rather than the username that was actually authenticated in step one — an attacker who has *any* valid account can redirect the 2FA check onto someone else's username, then simply brute-force the other account's code directly, since nothing about the 2FA step is actually tied to who logged in.

## Finding

Logging in normally as `wiener:peter` showed the `POST /login2` request carrying `Cookie: verify=wiener` alongside the real session cookie, and a 4-digit `mfa-code` field. Changing `verify` to `carlos` on a standalone `GET /login2` request didn't error — it silently generated a fresh 2FA code for Carlos, even though I was never authenticated as Carlos. That confirmed the cookie, not the session, decides whose 2FA is being checked.

## Exploitation

1. Logged in as `wiener:peter`, captured the `POST /login2` flow in Burp, and noted the `verify` cookie.
2. Sent `GET /login2` to Repeater with `verify=carlos` and sent it — this generates a valid 2FA code for Carlos's account (without revealing it).
3. Started a fresh login as `wiener:peter`, submitted a deliberately wrong 2FA code to capture a real `POST /login2` request, then sent it to Intruder.
4. In Intruder: set `Cookie: verify=carlos`, marked only `mfa-code` as the payload position, used **Brute forcer** payload type (character set `0123456789`, min/max length 4 — 10,000 combinations), Resource pool set to 1 concurrent request.
5. Sorted results by status code — one request, `mfa-code=1175`, returned `302 Found` with `Location: /my-account?id=carlos` and a freshly authenticated session cookie.
6. Applied that session cookie in the browser and loaded `/my-account` — landed on Carlos's account page, solving the lab.

## General lesson

Any state used to decide "who is this verification step for" has to be bound to the already-authenticated session server-side, not read back from something the client can simply set to a different value. A `verify=<username>` cookie (or any similar "which account does this request concern" parameter) is exactly the same class of bug as the username-enumeration flaws earlier in this set — it just surfaces one step later, in the second factor instead of the first. A secondary, useful observation: editing cookies by hand in browser DevTools is fragile for this kind of attack, because many login pages intentionally reset the session cookie on every `GET /login` to prevent session fixation — reloading the login page after setting a cookie manually silently wipes it. Replaying the winning request itself (or using Burp's "Request in browser" against the exact successful response) avoids that trap entirely.

---

[All authentication labs](./README.md) · [← Lab 7](./lab-07.md) · [Lab 9 →](./lab-09.md)
