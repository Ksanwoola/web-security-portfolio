# Lab 3: Password reset broken logic

**Difficulty:** Apprentice
**Category:** Authentication vulnerabilities (other mechanisms)

## Concept

A password reset flow usually works as: request a reset → receive a token tied to your account → submit `{username, token, new password}` → server checks the token is valid **and belongs to that specific username** before allowing the change. "Broken logic" here means the server checks that the token is valid at all, but never verifies it was actually issued *for* the username also present in the same request — letting a token legitimately obtained for one account be replayed against a completely different one.

## Finding the leak

Went through the "forgot password" flow for my own account (`wiener`), which produced a reset link containing a token. Captured the final submission request in Burp:
```
POST /forgot-password?temp-forgot-password-token=<token> HTTP/2

temp-forgot-password-token=<token>&username=wiener&new-password-1=test&new-password-2=test
```
→ `302 Found → /` — successful reset for my own account, confirming the request shape.

## Exploitation

Took that exact same request — crucially, the **same token**, legitimately issued to `wiener` — and simply changed `username=wiener` to `username=carlos`:
```
POST /forgot-password?temp-forgot-password-token=<token> HTTP/2

temp-forgot-password-token=<token>&username=carlos&new-password-1=test1&new-password-2=test1
```
This also returned `302 Found → /`. The server validated that the token existed and hadn't expired, but never checked that it was the token actually associated with `carlos`'s account rather than `wiener`'s. Logging in as `carlos:test1` succeeded and solved the lab.

## General lesson

A reset token is only a meaningful security control if the server enforces a strict one-to-one binding between the token and the account it was issued for, checked on every reset submission — not just "does this token exist and is it unexpired." Any endpoint that accepts both a token and a username/user-identifier as separate parameters needs to verify they actually match server-side; otherwise the token-issuing step becomes security theater, since an attacker's own legitimately-obtained token can be redirected at anyone's account just by changing an accompanying field.

---

[All authentication labs](./README.md) · [← Lab 2](./lab-02.md) · [Lab 4 →](./lab-04.md)
