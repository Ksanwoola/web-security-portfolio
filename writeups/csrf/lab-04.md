# Lab 4 — CSRF: CSRF where token is not tied to user session

**Level:** Practitioner | **Status:** Solved

First lab in **Bypassing CSRF token validation**. Two accounts provided (wiener:peter, carlos:montoya) to help design/confirm the attack.

## The gap

The `csrf` token value itself *is* correctly required and validated — no method bypass, no omission bypass. But the server only checks that the submitted token is **some currently-valid, unused token that exists in its records**, without checking it's the one actually issued to the *requesting* session/user.

## Confirming it

Captured a genuinely live, still-unused token from wiener's own account page (via view-source, never submitted), then sent a POST to `/my-account/change-email` using **carlos's** live session cookie but with **wiener's** unused token swapped in as `csrf`. Got a clean `302` success — carlos's real email changed, proving a token from a completely different user's session is accepted.

## A debugging trap worth remembering

A `302 → /login` response with a brand-new session cookie set does **not** mean "invalid CSRF token" — it means the session cookie itself was already dead (e.g. from an earlier `/logout` elsewhere in the same testing flow). That's a totally different failure mode from the clean `400 "Invalid CSRF token"` JSON response seen when a token is genuinely rejected. Keeping the victim's session alive the whole time (two separate browsers rather than logging in/out of one) avoids this confusion.

## Exploit

A hidden auto-submitting form (same shape as [Lab 1](./lab-01.md)) posting to `/my-account/change-email`, with `email` set to the target address and `csrf` hardcoded to a token grabbed fresh from the attacker's own account page just before delivery. Each token appears to be single-use/regenerated after a successful submission, so it has to be captured right before Store/Deliver, not reused from an earlier test.

## Lesson

"Not tied to session" and "not tied to user" are different claims. This lab specifically breaks the session binding (any valid token from *anyone's* session works) — a stronger, more exploitable flaw than merely requiring the same user across two sessions.

---

[← Lab 3](./lab-03.md) · [All CSRF labs](./README.md) · [Lab 5 →](./lab-05.md)
