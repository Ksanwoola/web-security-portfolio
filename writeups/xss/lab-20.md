# Lab 20 — XSS: Stored XSS into onclick event with angle brackets and double quotes HTML-encoded and single quotes and backslash escaped

**Level:** Practitioner | **Status:** Solved

## Payload

```
http://foo?&apos;-alert(1)-&apos;
```

## Why it worked

A genuinely new sink: a JS event-handler *attribute* (`onclick="...track('INPUT')..."`) rather than a `<script>` block. This filter closes off every previous bypass at once — angle brackets/double quotes HTML-encoded, single quote AND backslash both escaped. Submitted as the **Website** field (not Name, despite the lab description implying otherwise): the HTML entity `&apos;` passes through completely untouched since the filter only ever escapes literal `'` bytes — the browser only decodes it back into a real quote when parsing the HTML attribute, by which point server-side escaping has already finished.

## Extra context

Decodes to `'http://foo?' - alert(1) - ''` inside `track(...)` — read as a subtraction expression, so evaluating it calls `alert(1)` as a side effect with no semicolon or comment needed. **Mistake corrected:** assumed the "Name" field was the sink (matching the lab's wording) and spent time searching for an `onclick` near it before finding the real injection point in the official solution.

---

[← Lab 19](./lab-19.md) · [All XSS labs](./README.md) · [Lab 21 →](./lab-21.md)
