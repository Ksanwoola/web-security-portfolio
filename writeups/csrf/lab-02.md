# Lab 2 — CSRF: CSRF where token validation depends on request method

**Level:** Practitioner | **Status:** Solved

## The gap

A real `csrf` token *is* present and required on the normal `POST /my-account/change-email` request — confirmed live in Burp: `email=...&csrf=...` in the body. But the token check only applies to **POST**.

Confirmed in Burp Repeater: stripped the request down to a bare `GET /my-account/change-email?email=...` with the body (and the `csrf` parameter inside it) removed entirely, Content-Length set to 0 — server still returned a `302` success redirect, proving validation is skipped for GET.

## Exploit

A one-line change from [Lab 1](./lab-01.md): same auto-submitting form, just `method="GET"` instead of `method="POST"`. HTML forms natively serialize their fields into the URL's query string when submitted via GET — no extra tooling needed.

```html
<form action="https://TARGET/my-account/change-email" method="GET">
  <input type="hidden" name="email" value="hacker@attacker-website.com" />
</form>
<script>document.forms[0].submit();</script>
```

## Lesson

When a CSRF defense is present, always test with Burp Repeater whether the **same check applies uniformly across different HTTP methods** for the same logical action. Inconsistent method-based enforcement is a common real-world gap — GitLab's GraphQL API had this exact bug recurring across multiple CVEs over several years, and it's a pattern worth specifically probing for on every target.

---

[← Lab 1](./lab-01.md) · [All CSRF labs](./README.md) · [Lab 3 →](./lab-03.md)
