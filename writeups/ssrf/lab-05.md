# Lab 5 — SSRF: SSRF with filter bypass via open redirection vulnerability

**Level:** Practitioner | **Status:** Solved

## A domain-restricted filter

Same `stockApi` injection point as earlier labs, but this time the filter restricts the value to the app's **own domain** — a direct internal IP or hostname is flatly rejected. The lab description itself hints at the fix: find an open redirect in the app first, then feed *that* through `stockApi`, since the filter only checks the URL you give it, not where it ends up redirecting to.

## Finding the open redirect

Viewing an individual product page's source revealed a "Next product" link:

```
/product/nextProduct?currentProductId=1&path=/product?productId=2
```

Confirmed as a genuine open redirect in Burp Repeater: changing `path` to `https://example.com` returned a `302 Found` with `Location: https://example.com` echoed straight back — no validation at all.

## Debugging detour

First attempt built a full absolute URL through the redirect:

```
stockApi=http://LAB-DOMAIN/product/nextProduct?currentProductId=1&path=http://192.168.0.12:8080/admin
```

This needed the literal `&` percent-encoded (`%26`) to stop Burp's form parser from splitting it into two separate body parameters — confirmed via the Inspector showing "Request body parameters: 2" before the fix, 1 after. Even with that fixed, the app responded `"Invalid external stock check url 'Invalid URL'"` for reasons that weren't fully pinned down.

## The actual fix: go relative

Dropped the absolute-URL prefix entirely and used a bare **relative path** — no scheme, no host at all:

```
stockApi=/product/nextProduct?path=http://192.168.0.12:8080/admin
```

This passed cleanly (no domain to validate against at all, so the own-domain filter has nothing to object to), returned `200 OK`, and reached the real admin interface via the followed redirect. The `currentProductId` parameter turned out to be unnecessary too — this simpler payload omitted it and still worked.

Chained the delete action the same way:

```
stockApi=/product/nextProduct?path=http://192.168.0.12:8080/admin/delete?username=carlos
```

Solved the lab.

## General lesson

When an SSRF filter only allows the app's own domain, check whether the filter can be satisfied with **no domain at all** (a relative path) rather than only trying to spoof/match the expected domain explicitly — a relative URL sidesteps the whole validation question entirely.

Also worth remembering:

- When a crafted value needs to survive as a single `application/x-www-form-urlencoded` body parameter, any literal `&`/`=` inside it must be percent-encoded, or the server's own form parser will silently split it into multiple fields. Check the parsed body-parameter count in Burp's Inspector if a payload seems to be getting truncated for no obvious reason.
- When a lab's "Solution" panel doesn't match what the lab description says it needs (e.g. no mention of a technique the description explicitly calls for), check for a stale/cached page before assuming the official solution is simply different — a hard refresh resolved exactly that here.

---

[← Lab 4](./lab-04.md) · [All SSRF labs](./README.md) · [Lab 6 →](./lab-06.md)
