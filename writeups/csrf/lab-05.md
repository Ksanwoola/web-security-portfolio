# Lab 5 — CSRF: CSRF where token is tied to non-session cookie

**Level:** Practitioner | **Status:** Solved

The app sets **two** separate cookies on login: the normal `session` cookie, and a second `csrfKey` cookie. The submitted `csrf` form token is validated against the `csrfKey` cookie's value — completely independent of the session.

## Confirming the mechanics (via Burp Repeater)

- Tampering with `session` logs you out entirely.
- Tampering with `csrfKey` alone just gets the CSRF token rejected — the two are governed separately.
- Swapping a whole matching `(csrfKey, csrf)` pair from **one account** into a completely **different account's** request was accepted — proving the pairing isn't tied to any particular user/session, only that the two values match each other.

## The missing piece

An attacker's page can't directly set a `csrfKey` cookie on the lab's own origin (cookies are per-origin; cross-origin `document.cookie` writes don't work) — unless there's a same-origin bug that lets you inject one.

**Found it:** the site's **search** feature reflects the `search` query parameter completely unescaped into a `Set-Cookie` response header — an **HTTP header injection via CRLF** (`%0d%0a`):

```
/?search=test%0d%0aSet-Cookie:%20csrfKey=<attacker-chosen-value>%3b%20SameSite=None
```

This makes the real server genuinely set that exact cookie value in whoever's browser visits it — a real `Set-Cookie` header from the real origin, not a forgery.

## Full exploit chain

```html
<img src="https://TARGET/?search=test%0d%0aSet-Cookie:%20csrfKey=ATTACKER_VALUE%3b%20SameSite=None"
     onerror="document.forms[0].submit()">
<form action="https://TARGET/my-account/change-email" method="POST">
  <input type="hidden" name="email" value="hacker@attacker-website.com" />
  <input type="hidden" name="csrf" value="ATTACKER_OWN_VALID_TOKEN" />
</form>
```

The `<img>`'s `src` points at the cookie-injection URL — loading it as an image fails (the response isn't image data), and `onerror` fires, submitting a hidden real change-email form carrying the attacker's own genuinely-issued `csrf` token, matching the `csrfKey` value just injected via the image's side effect.

Net effect: by the moment the real form submits, the victim's browser holds the attacker's own valid `(csrfKey, csrf)` pair, satisfying server-side validation despite never touching the victim's actual session.

## Lesson

When a CSRF defense depends on a secondary cookie (not the main session cookie), check **(1)** whether that cookie is bound to anything user/session-specific at all, and **(2)** whether *any other feature on the same origin* (like search/reflection) can be abused to inject or overwrite cookies via response-header injection. Chaining an unrelated minor bug into a serious CSRF bypass is a common real-world pattern.

---

[← Lab 4](./lab-04.md) · [All CSRF labs](./README.md) · [Lab 6 →](./lab-06.md)
