# Lab 1 — XXE: Exploiting XXE using external entities to retrieve files

**Level:** Apprentice | **Status:** Solved

## The concept

XML supports a DTD (Document Type Definition) that can declare custom entities — reusable `&name;` shortcuts, similar to how `&amp;` always means `&`. An entity can be **internal** (plain replacement text defined right in the document) or **external**:

```xml
<!DOCTYPE foo [ <!ENTITY xxe SYSTEM "file:///etc/passwd"> ]>
```

An external entity points at a file path or URL instead of literal text. When the parser encounters `&xxe;` anywhere in the document, it fetches that resource and substitutes its entire contents in — that's the whole mechanism behind XXE (XML External Entity) injection.

Most XML parsers support external entities by default. The vulnerability isn't really a flaw in XML itself — it's an application accepting XML from a user and handing it to a parser that still has this feature turned on, without realizing what that lets an attacker do.

## Finding the injection point

This lab's "Check stock" feature parses an XML body:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<stockCheck>
    <productId>1</productId>
    <storeId>1</storeId>
</stockCheck>
```

...and reflects back any unexpected value found in `productId` — the response shows the stock level normally, but if `productId` doesn't look like a plain number, whatever it actually contains gets echoed into the response instead.

## Payload

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE foo [ <!ENTITY xxe SYSTEM "file:///etc/passwd"> ]>
<stockCheck>
    <productId>&xxe;</productId>
    <storeId>1</storeId>
</stockCheck>
```

Swapping the `productId` value out for `&xxe;` got the full contents of `/etc/passwd` reflected directly back in the response body.

## Mistakes corrected along the way

1. First attempt tried to write the `DOCTYPE` declaration directly into the `version=` attribute position of the XML prolog (`<?xml version=<!DOCTYPE foo [...`), which broke the required quoted-string `version` value entirely. The XML declaration (`<?xml version="1.0" encoding="UTF-8"?>`) has to stay complete and untouched; the `DOCTYPE` goes on its own line right after it.
2. Also replaced the real `<stockCheck>/<productId>/<storeId>` structure with a made-up generic `<message>` wrapper. The server expects its actual schema — only the one vulnerable value (`productId`) should change, not the surrounding tags.

**Side note on `/etc/passwd`**: despite the name, this file doesn't contain passwords — just the list of user accounts (usernames, UIDs, home directories, shells). Real password hashes live in `/etc/shadow`, readable only by root. `/etc/passwd` is the standard "proof of arbitrary file read" target in XXE labs/tutorials specifically because it's always present and always world-readable, not because it holds a secret.

## General lesson

For a direct (non-blind) XXE file-read vulnerability, the lab's solve condition is detected automatically the instant the targeted file's contents round-trip back in a response — there's no separate "submit the answer" step the way the CORS labs had. Get the content to reflect, then just refresh the lab page.

---

[All XXE labs](./README.md) · [Lab 2 →](./lab-02.md)

