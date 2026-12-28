# Lab 2: 2FA simple bypass

**Difficulty:** Apprentice
**Category:** Authentication vulnerabilities (multi-factor)

## Concept

A correct two-factor flow should leave a user in a "partially authenticated" state after the password step — not grant real access until the second factor is verified too. A common implementation bug is treating the 2FA code page as a purely client-side gate: the server already creates a fully-privileged session as soon as the password check passes, and the 2FA page is just the next step the *browser* happens to be redirected to — not something the *server* actually requires before serving protected resources on that session.

## Finding the leak

Logged in with `wiener:peter` (my own account) and observed the flow: `POST /login` with valid credentials returns `302 Found → /login2`, setting a new session cookie. `/login2` is the "enter your verification code" page. Submitting a wrong code (e.g. `mfa-code=1111`) returned `Incorrect security code` and reset the flow back to the full login form — so blindly guessing 4-digit codes wasn't a clean path (and wasn't the point of this lab anyway).

## Exploitation

The lab's premise is that you already have the victim's username/password (`carlos:montoya`) but not his 2FA code. Logged in as `carlos:montoya`:
```
POST /login HTTP/2

username=carlos&password=montoya
```
→ `302 Found → /login2`, with a fresh session cookie.

Instead of ever touching `/login2`, sent the session cookie straight to a protected endpoint:
```
GET /my-account HTTP/2
Cookie: session=<the cookie from the login response above>
```

This returned `200 OK` with Carlos's account page — the server had already treated the session as fully authenticated right after the password step, with no server-side check that the 2FA stage had actually been completed. The 2FA page was enforced only by the client being redirected there, not by the server refusing requests until a code was verified.

## General lesson

Multi-factor authentication only adds real security if the server tracks and enforces an intermediate "password verified, 2FA pending" state and refuses to serve authenticated content until that pending state is cleared. If the session is upgraded to fully-authenticated the moment step one succeeds, the second factor is cosmetic — anyone who learns the password (phishing, breach reuse, etc.) can skip the stated purpose of 2FA entirely just by not following the redirect to the code-entry page.

---

[All authentication labs](./README.md) · [← Lab 1](./lab-01.md)
