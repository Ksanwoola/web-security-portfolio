# Lab 3 — XXE: Blind XXE with out-of-band interaction

**Level:** Practitioner | **Status:** Solved

## Why "blind" changes everything

This "Check stock" feature doesn't reflect anything back at all — no file contents, no error message leaking data. The "look at the response" approach from [Lab 1](./lab-01.md) and [Lab 2](./lab-02.md) is useless here: the HTTP response gives you nothing to go on, whether the XXE fires or not.

## Technique: out-of-band detection via Collaborator

Same pattern used for blind SQL injection and blind CSRF-adjacent work earlier in this project — when there's no visible signal, switch to **out-of-band (OOB)** detection. Instead of pointing the external entity at a file or an internal URL, point it at a freshly-generated Burp Collaborator domain:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE foo [ <!ENTITY xxe SYSTEM "http://COLLABORATOR-ID.oastify.com/"> ]>
<stockCheck>
    <productId>&xxe;</productId>
    <storeId>1</storeId>
</stockCheck>
```

Sent it, then polled Collaborator — got both a **DNS lookup** and a full **HTTP request** logged against the payload domain. That confirms the XML parser genuinely processed the external entity and tried to fetch it, with zero visible difference in the actual HTTP response to prove it any other way.

## General lesson

When an XXE sink gives no visible feedback — no reflection, no distinguishing error — that doesn't mean it isn't vulnerable. Switch straight to out-of-band detection via Collaborator, exactly like blind SQL injection. A DNS lookup alone proves the entity reference was resolved; the follow-up HTTP request confirms the parser went as far as actually fetching it.

---

[← Lab 2](./lab-02.md) · [All XXE labs](./README.md) · [Lab 4 →](./lab-04.md)

