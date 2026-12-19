# Lab 28 — XSS: Reflected XSS in a JavaScript URL with some characters blocked

**Level:** Expert | **Status:** Solved

## Payload

```
test='-alert`1337`-'
```

## Why it worked

Sink: the "Back to Blog" link's `href` is a `javascript:` URI built from the full raw query string. `postId` is strictly server-validated (digits only) — a dead end — but an *extra*, unvalidated query parameter showed up reflected in the same string. Character-by-character Repeater testing found `(` `)` `&` `%` actively stripped, while `'` and `` ` `` were merely percent-encoded. Because the whole href is a `javascript:` URI, clicking it makes the browser percent-*decode the entire string* before executing it as JS — undoing that "encoding" right after the filter already ran. The tagged-template-literal call (`` alert`1337` ``) works around the stripped parentheses, sandwiched as a subtraction expression so no semicolon/comment is needed.

---

[← Lab 27](./lab-27.md) · [All XSS labs](./README.md) · [Lab 29 →](./lab-29.md)
