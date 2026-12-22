# Lab 7 — XXE: Exploiting XInclude to retrieve files

**Level:** Practitioner | **Status:** Solved

## A different shape of problem

Every lab so far ([1](./lab-01.md)–[6](./lab-06.md)) depended on the attacker controlling the *entire* XML document, which made defining a `<!DOCTYPE>` with malicious entities possible. This lab is structurally different: the "Check stock" request is a normal `application/x-www-form-urlencoded` POST — `productId=1&storeId=1` — not raw XML at all. The app takes the `productId` value server-side and embeds it inside its *own* XML document behind the scenes.

Since the attacker doesn't control the whole document, there's no way to add a `<!DOCTYPE>` anywhere — every entity-based technique used so far requires owning the full document.

## Technique: XInclude

XInclude is a separate XML feature that can pull in external content from inside a single element, declared inline via its own namespace — no DOCTYPE required at all:

```xml
<foo xmlns:xi="http://www.w3.org/2001/XInclude"><xi:include parse="text" href="file:///etc/passwd"/></foo>
```

Submitted this as the `productId` form value (URL-encoded), leaving the rest of the normal request — headers, `storeId`, content-type — completely untouched.

## General lesson

XXE isn't only "attacker controls the whole XML document and adds a malicious DTD." When only a single value gets embedded into a server-side XML document, with no DOCTYPE control, XInclude is the fallback technique — a self-contained, inline way to pull in file content without needing to define any entities at all.

Recognize this situation by the request shape itself: if the vulnerable request is normal form parameters (not an XML body you crafted), the input is being embedded into XML server-side rather than being parsed directly as a document you own.

---

[← Lab 6](./lab-06.md) · [All XXE labs](./README.md) · [Lab 8 →](./lab-08.md)

