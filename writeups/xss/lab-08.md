# Lab 8 — XSS: Stored XSS into anchor href attribute with double quotes HTML-encoded

**Level:** Practitioner | **Status:** Solved

## Payload

```
javascript:alert(document.cookie)
```

## Why it worked

The entire `href` comes from the blog comment form's "Website" field with no surrounding fixed text — no escaping or quote-breaking needed at all. Submitted as the *full* field value, then triggered by clicking the comment author's name link.

## Extra context

**Mistake corrected:** first instinct was to type the whole `<a href="...">author name</a>` tag into the field — only the attribute *value* goes in; the page already builds the wrapping tag itself.

---

[← Lab 7](./lab-07.md) · [All XSS labs](./README.md) · [Lab 9 →](./lab-09.md)
