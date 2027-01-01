# Lab: Broken brute-force protection, IP block

**Difficulty:** Practitioner
**Category:** Authentication vulnerabilities

## Concept

The app blocks an IP after 3 consecutive failed login attempts — but the failed-attempt counter resets whenever *any* login from that IP succeeds, not specifically a successful login for the account under attack. That means an attacker who also has one valid set of credentials (their own account) can interleave real logins between password guesses against a victim account, resetting the counter just before it would trip the block, and brute-force indefinitely.

## Finding

Unlike Lab 5, this lab does **not** rely on `X-Forwarded-For` spoofing — a plain IP-rotation attempt against `carlos` with no interleaved logins returned clean `200`s for all 100 candidate passwords with no lockout-page anomaly, which doesn't by itself confirm or rule out anything, but the official solution explained the real mechanism is the counter-reset logic, not the header.

## Exploitation

1. Captured a `POST /login` request and sent it to Intruder.
2. Built two aligned wordlists, each starting with the known-good pair and alternating with a guess: `usernames_alt.txt` (`wiener`, `carlos`, `wiener`, `carlos`, ...) and `passwords_alt.txt` (`peter`, `<candidate>`, `peter`, `<candidate>`, ...) — generated with a small bash loop reading the existing candidate-passwords wordlist.
3. Pitchfork attack, payload position 1 = username list, position 2 = password list, Resource pool set to **1 concurrent request** (critical — requests must land on the server in order, or the alternating pattern doesn't reliably reset the counter between attempts).
4. Every `wiener:peter` row came back `302` as expected (confirming the counter reset on each one and the attack was never blocked). Among the `carlos` rows, only one stood out: `carlos:nicole` → `302 Found`, everything else `200`.
5. Logged in as `carlos:nicole` — solved.

## General lesson

A rate-limit or lockout mechanism is only as strong as what it actually counts. "Block the IP after N failed attempts" sounds sound in isolation, but if the reset condition is "any successful login from this IP" rather than "a successful login for the specific account being protected," an attacker who has any valid account at all on the same system can trivially keep the counter below the threshold forever. The fix has to scope the reset to the same account that's being rate-limited, not just the source IP. Separately: when Burp Intruder needs requests to happen in a specific order with side effects depending on prior requests (not just independent parallel guesses), the Resource pool's concurrency setting isn't just an anti-timeout tweak — at 1 request, it's what makes an order-dependent attack like this one actually work.

---

[All authentication labs](./README.md) · [← Lab 5](./lab-05.md) · [Lab 7 →](./lab-07.md)
