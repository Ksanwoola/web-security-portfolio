# Lab 27 — XSS: Reflected XSS with event handlers and href attributes blocked

**Level:** Expert | **Status:** Solved

## Payload

```
<svg><a><animate attributeName="href" values="javascript:alert(1)" /><text x="20" y="20">Click me</text></a></svg>
```

## Why it worked

Some tags were whitelisted, but ALL event-handler attributes AND an anchor's `href` were blocked — closing off both the usual event-trigger route and the `javascript:` URI route at once. SVG's `<animate>` element can set a target attribute dynamically *at runtime* via animation rather than as a static attribute in the submitted markup — since the filter only inspects what's literally in the HTML sent, an `href` that only comes into existence once the animation starts slips straight through. Solved on the first proposed payload.

---

[← Lab 26](./lab-26.md) · [All XSS labs](./README.md) · [Lab 28 →](./lab-28.md)
