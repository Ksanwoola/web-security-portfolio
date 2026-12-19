# Lab 10 — XSS: DOM XSS in document.write sink using source location.search inside a select element

**Level:** Practitioner | **Status:** Solved

## Payload

```
</option></select><img src=x onerror=alert(1)>
```

## Why it worked

`document.write` builds a `<select><option>...</option></select>` dropdown, and anything nested inside `<select>` is treated as plain text by the browser — tags/event-handlers placed there don't execute. Closing the select out completely first, then adding a real tag after it, is what actually runs.

## Extra context

**Finding the real parameter:** the payload did nothing on the homepage — had to navigate to an individual product's page where the "stock checker" feature lives, and view raw page source to find the real parameter name (`storeId`, read via `URLSearchParams(window.location.search).get('storeId')`) rather than guessing from the UI.

---

[← Lab 9](./lab-09.md) · [All XSS labs](./README.md) · [Lab 11 →](./lab-11.md)
