# Lab 4 — DOM-based: DOM-based open redirection

**Level:** Practitioner | **Status:** Solved

## The setup

No `postMessage` this time — a different DOM-based bug family entirely. Goal: redirect the victim to the exploit server (no `print()` needed).

Found on a blog post page's "Back to Blog" link:

```html
<a href='#' onclick='returnUrl = /url=(https?:\/\/.+)/.exec(location); location.href = returnUrl ? returnUrl[1] : "/"'>Back to Blog</a>
```

## Why it worked

On click, this regex-matches the **current page's own URL** for a `url=` parameter followed by `http://` or `https://`, captures everything after, and navigates there — with zero domain validation.

## Exploit

Simply visit the post page with a crafted query string, then click "Back to Blog":

```
https://YOUR-LAB-ID.web-security-academy.net/post?postId=<id>&url=https://YOUR-EXPLOIT-SERVER-ID.exploit-server.net
```

No separate exploit-server delivery/iframe/postMessage needed — the redirect is self-contained once you're on the crafted URL. (Confirmed solved by testing directly in-browser.)

## Debugging detour (two unrelated causes stacked)

1. An unrelated **Burp Suite "Stream failed to close correctly"** proxy error on first attempts — fixed by temporarily disabling Firefox's manual proxy, since this lab needed no request inspection/modification.
2. Once Burp was out of the picture: a genuine `Server Error: Gateway Timeout` — caused by testing against a **stale lab domain reused from an already-solved earlier lab**, instead of this lab's own freshly-allocated instance. The exploit-server ID used as the `url=` target was also stale, copied from a previous lab's exploit server.

## General lesson (reinforced strongly)

Every PortSwigger lab instance **and** its exploit server get their own unique, freshly-allocated subdomain ID each time. Never reuse a domain or exploit-server ID copied from a previous lab/session, even if the lab *type* looks similar — always re-copy both IDs fresh from the currently-open tabs before building a test URL.

---

[← Lab 3](./lab-03.md) · [All DOM-based labs](./README.md) · [Lab 5 →](./lab-05.md)
