# Lab 7 — CSRF: SameSite Lax bypass via method override

**Level:** Practitioner | **Status:** Solved

First lab in **Bypassing SameSite cookie restrictions**. No CSRF token at all — the only defense is the `session` cookie's default `SameSite=Lax` (set implicitly, no explicit attribute on login), which normally blocks the session cookie from riding along on a cross-site **POST**.

## The gap

The app supports a method-override convention: a plain **GET** request carrying `_method=POST` in its query string is treated as the real POST action. `SameSite=Lax` does **not** block cross-site top-level GET *navigations* (only POST and subresource requests) — so the session cookie attaches fine on a cross-site GET.

Confirmed directly via Burp Repeater: a same-origin `GET /my-account/change-email?email=...&_method=POST` with the valid session cookie returned a clean `302` success.

## Exploit

```html
<script>
  document.location = "https://TARGET/my-account/change-email?email=hacker@attacker-website.com&_method=POST";
</script>
```

## The debugging detour (genuinely instructive)

The exploit self-tested successfully repeatedly, and the exploit server's Access Log confirmed the victim fetched the exploit page with a `200` every time — yet the lab stayed "Not solved." Traced to: every delivery attempt reused the **same target email** an earlier self-test had already set on the shared `wiener` victim account. The request succeeded (`302`) but the account's email value never actually *changed* — and the lab's grading logic checks for an observed change, not just a successful-looking request. Switching to a genuinely never-before-used email solved it immediately.

## Lesson

SameSite is evaluated per-request based on method and navigation type, not just origin — a method-override convention can silently undermine `Lax`'s POST restriction. Separately: when a request clearly succeeds but the expected effect doesn't register, check whether the "new" value actually differs from the current one — some grading/logging only fires on a genuine change.

---

[← Lab 6](./lab-06.md) · [All CSRF labs](./README.md) · [Lab 8 →](./lab-08.md)
