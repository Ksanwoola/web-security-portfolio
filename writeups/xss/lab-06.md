# Lab 6 — XSS: DOM XSS in jQuery selector sink using a hashchange event

**Level:** Practitioner | **Status:** Solved

## Payload

```
<img src=1 onerror=print()>
```

## Why it worked

jQuery's `$()` selector function has a dangerous quirk: if the string passed to it *looks like* it starts with an HTML tag, jQuery parses and inserts it as HTML instead of treating it as a CSS selector. The extra wrinkle: this sink only reacts to the hash *changing* after page load — directly visiting a URL with the payload already in the hash does nothing, because the `hashchange` listener wasn't attached yet.

## Extra context

**Delivery:** required the exploit server — an iframe loads the target with a bare hash, then an `onload` handler changes the hash via JS (`this.src += '...'`) — the act of the hash *changing* after load is what fires `hashchange` for a simulated victim. The hardest DOM XSS lab in the topic; also needed VM keyboard-layout workarounds (`location.hash = "..."` in DevTools console) when typing a literal `#` in the address bar was unreliable.

---

[← Lab 5](./lab-05.md) · [All XSS labs](./README.md) · [Lab 7 →](./lab-07.md)
