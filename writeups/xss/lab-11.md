# Lab 11 — XSS: DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded

**Level:** Practitioner | **Status:** Solved

## Payload

```
{{constructor.constructor('alert(1)')()}}
```

## Why it worked

AngularJS scans elements carrying `ng-app` and evaluates `{{ }}` content as a live expression — no tags needed at all, so angle-bracket/quote encoding is irrelevant. AngularJS sandboxes a bare `{{alert(1)}}`, so the working payload walks the JS prototype chain instead.

## Extra context

**Mechanics:** the string passed to `constructor.constructor(...)` is the literal *body* of a newly-constructed function (must be real code, e.g. `'alert(1)'`), and the final call needs empty parens `()` to execute that constructed function — not `(1)`, which would just pass `1` as a meaningless argument.

---

[← Lab 10](./lab-10.md) · [All XSS labs](./README.md) · [Lab 12 →](./lab-12.md)
