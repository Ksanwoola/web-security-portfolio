# Lab 9: Brute-forcing a stay-logged-in cookie

**Difficulty:** Practitioner
**Status:** Solved
**Credentials found:** `carlos:159753` (via forged stay-logged-in cookie; actual password also confirmed)

## Concept

"Remember me" / "stay logged in" cookies often aren't random tokens — they're a deterministic encoding of identity, usually `username` plus some derivation of the password. If that derivation is just a fast, unsalted hash (MD5 here), and the format can be reverse-engineered from your own known-good cookie, you can forge one for any other username as long as you can guess their password — which, for a short/common password, is exactly what a wordlist brute-force is for.

## Finding

Logged in as `wiener:peter` with "Stay logged in" checked and inspected the resulting `stay-logged-in` cookie. Base64-decoding it gave `wiener:51dc30ddc473d43a6011e9ebba6ca770`, and `md5("peter")` matched that hash exactly — confirming the cookie format is `base64("username:md5(password)")`.

## Exploitation

1. Captured a `GET /my-account` request that authenticates purely via the `stay-logged-in` cookie (removed the `session` cookie from the request entirely so only `stay-logged-in` determined identity).
2. Sent it to Intruder, Sniper attack, payload position on the `stay-logged-in` cookie value.
3. Payload type: Simple list, loaded the candidate-passwords wordlist (plain text passwords, not pre-hashed).
4. Added three Payload Processing rules, applied in order:
   - **Hash → MD5** (converts each candidate password to its hex digest)
   - **Add prefix → `carlos:`** (prepends the victim's username)
   - **Encode → Base64** (produces the final cookie format)
5. Ran the attack. Every response came back `302` (redirect to login — invalid) except one: a `200` with a much longer response body, for the cookie value `Y2FybG9zOjU1ODM0MTM0NDMxNjRiNTY1MDBkZWY5YTUzM2M3Yzcw`.
6. Decoded that value to confirm: `carlos:5583413443164b56500def9a533c7c70`, and `md5("159753")` matched — so Carlos's password is `159753`.
7. Set that cookie value as `stay-logged-in` in the browser (with no `session` cookie present) and loaded `/my-account` — landed on Carlos's account, solving the lab.

## General lesson

A persistent-login cookie needs the same protection as a password itself: it must not be forgeable from information an attacker can feasibly guess or brute-force. Two separate failures stack here — first, the cookie's format could be fully reverse-engineered just by inspecting your own valid cookie (no obfuscation, no server-side secret mixed in); second, even once the format was known, a plain unsalted MD5 of the password is fast enough to brute-force at scale and exactly matches the portable "expose a reversible credential" concern password hashing is supposed to prevent. The fix is to make the cookie's value unforgeable without the original login: e.g., an HMAC keyed with a server-side secret the client never sees, rather than a client-inspectable transform of the password alone. Practically: Burp Intruder's **Payload Processing** rules (Hash → Add prefix/suffix → Encode, applied in that exact order) can reproduce an entire cookie-derivation pipeline automatically — no need to precompute a custom wordlist by hand.

---

[All authentication labs](./README.md) · [← Lab 8](./lab-08.md) · [Lab 10 →](./lab-10.md)
