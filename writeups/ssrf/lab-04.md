# Lab 4 — SSRF: SSRF with blacklist-based input filter

**Level:** Practitioner | **Status:** Solved

## Two stacked blacklists

The `stockApi` injection point from [Lab 1](./lab-01.md)/[Lab 2](./lab-02.md) is back, but this time the developer has deployed **two separate weak blacklist defenses simultaneously**:

1. A filter blocking the hostname — `localhost`, `127.0.0.1`, and (it turned out) every alternative IP representation tried.
2. A filter blocking the literal string `admin` in the path.

Both defenses return the exact same generic error: `"External stock check blocked for security reasons"` — so they can't be told apart by the error text alone.

## Isolating which filter was firing

Every attempt still had `/admin` in the path, so it wasn't clear whether the *hostname* bypass was ever actually working. The fix: test a bypassed host against a **neutral path** (no `/admin`) to see if the block disappeared.

```
stockApi=http://2130706433/
```

This came back with a completely different error — `421 Misdirected Request / Invalid host` — proving the decimal-IP hostname DID get past the blacklist. The new error was unrelated: Burp's HTTP/2 layer was rejecting a bare decimal integer as a malformed `:authority` value before the app's own logic even ran.

## Bypassing both filters at once

**Hostname bypass:** switched to the dotted shorthand `127.1` (still resolves to `127.0.0.1`, but syntactically looks like a normal dotted IP) — this got past both the app's blacklist *and* HTTP/2's stricter authority validation that rejected the bare decimal form.

**Path bypass:** percent-encoded a single letter of `admin` — `%61dmin` (the `a`, URL-encoded). The filter does raw string-matching on the undecoded path, while the backend URL-decodes before routing, so the encoded form sails through and still resolves to `/admin` server-side.

Combined payload to reach the admin interface:

```
stockApi=http://127.1/%61dmin
```

Then chained the delete action through the same parameter, exactly as in Labs 1–2:

```
stockApi=http://127.1/%61dmin/delete?username=carlos
```

This returned a `302 Found` to `/admin` with a fresh session cookie, confirming the deletion succeeded.

## General lesson

A "defense in depth" that stacks multiple naive string-matching blacklists is still just string-matching — each individual filter can be bypassed with its own classic trick (alternative IP representations for the host, percent-encoding a character for a blocked keyword in the path), and they can all be defeated **simultaneously** in one URL.

When several filters return an identical generic error message, isolate which one is actually firing by testing one variable at a time (e.g. a bypassed host against a harmless path) rather than guessing blind.

Also worth remembering: not every "valid" alternative IP representation survives every protocol layer — HTTP/2's stricter `:authority` validation rejected a bare decimal integer outright, something that would likely have worked fine over HTTP/1.1.

---

[← Lab 3](./lab-03.md) · [All SSRF labs](./README.md) · [Lab 5 →](./lab-05.md)
