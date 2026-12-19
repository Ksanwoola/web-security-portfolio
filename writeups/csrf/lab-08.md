# Lab 8 — CSRF: SameSite Strict bypass via client-side redirect

**Level:** Practitioner | **Status:** Solved

Stronger defense than [Lab 7](./lab-07.md): the session cookie here is `SameSite=Strict`, which withholds the cookie on cross-site top-level navigations too, not just cross-site POST/subresource requests. The "just send a cross-site GET" trick doesn't apply.

## The mechanism

SameSite is evaluated **per-request based on where each individual navigation is initiated from**, not the user's whole journey. A navigation straight from an attacker's page to the target is cross-site (cookie withheld) — but if the browser is already sitting on a page *on the target site itself*, and that page's own JavaScript then performs a *further* same-site redirect, that second navigation is same-site-initiated and the Strict cookie rides along.

## Finding the stepping stone

After submitting a blog comment, the app briefly shows `/post/comment/confirmation?postId=N`, whose page loads `/resources/js/commentConfirmationRedirect.js`:

```js
redirectOnConfirmation = (blogPath) => {
  setTimeout(() => {
    const postId = url.searchParams.get("postId");
    window.location = blogPath + '/' + postId;
  }, 3000);
};
```

After a 3-second delay it builds a new URL as `/post/` + the raw, completely unvalidated `postId` and navigates there client-side.

## Exploiting via path traversal

Setting `postId` to `../my-account/change-email?email=<target>%26submit=1` makes the constructed path `/post/../my-account/change-email?email=...&submit=1`, which the browser normalizes down to `/my-account/change-email?...` — a same-site-initiated navigation carrying the Strict cookie.

## A costly `&` encoding bug

The first crafted URL used a literal `&` inside the `postId` value. The browser (and the confirmation page's own `URLSearchParams`) splits the **entire** query string on `&` first, before anything else — so `&submit=1` was parsed as a separate, unrelated top-level parameter on the confirmation page and silently dropped. Fix: percent-encode that inner `&` as `%26` so it stays part of the `postId` value and survives into the final redirect target.

## Exploit

```html
<script>
  document.location = "https://TARGET/post/comment/confirmation?postId=../my-account/change-email?email=hacker@attacker-website.com%26submit=1";
</script>
```

## Lesson

When a value injected into one query-string parameter needs to contain characters that are themselves query-string syntax (`&`, `=`, `#`), percent-encode them — otherwise the *outer* page's own query parser splits your injected value apart before your payload's logic ever sees it as one piece. Client-side (JS-driven) redirects are evaluated as a fresh same-site-or-not navigation from wherever the browser currently is — a fundamentally different trust model from server-side 3xx redirects, and exactly why this bypass works against `SameSite=Strict`.

---

[← Lab 7](./lab-07.md) · [All CSRF labs](./README.md) · [Lab 9 →](./lab-09.md)
