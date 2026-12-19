# Lab 14 — XSS: Reflected XSS into HTML context with most tags and attributes blocked

**Level:** Practitioner | **Status:** Solved

## Payload

```
<iframe src="https://LAB-ID.web-security-academy.net/?search=%3Cbody%20onresize%3Dprint()%3E" onload="this.style.width='100px'"></iframe>
```

## Why it worked

Systematic tag-by-tag probing found `<script>`, `<img>`, `<svg>` all blocked, but `<body>` passed through clean — and `onresize` as an attribute on it passed too. Since the lab needs zero interaction and `onresize` only fires on an actual resize, delivery needed the exploit server: an iframe pointing at the vulnerable URL, whose own `onload` handler immediately shrinks its width to force the resize automatically.

## Extra context

**Lesson:** when a WAF blocks "most tags and attributes," probe single bare tags/attributes one at a time rather than guessing whole payloads — far faster and far more informative than one "it didn't work" result.

---

[← Lab 13](./lab-13.md) · [All XSS labs](./README.md) · [Lab 15 →](./lab-15.md)
