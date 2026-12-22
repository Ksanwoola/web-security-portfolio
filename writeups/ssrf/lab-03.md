# Lab 3 — SSRF: Blind SSRF with out-of-band detection

**Level:** Practitioner | **Status:** Solved

## A different injection point: the Referer header

The site's analytics software fetches whatever URL is in the **`Referer` header** server-side when a product page loads — a different injection point from the `stockApi` parameter used in [Lab 1](./lab-01.md) and [Lab 2](./lab-02.md).

No response is reflected back (blind), so detection requires Burp Collaborator — same pattern as the blind XXE labs.

## Technique

1. Load any product page, send the request to Repeater.
2. Generate a fresh Collaborator payload domain (Collaborator tab → "Copy to clipboard").
3. Replace the `Referer` header's value with `http://<collaborator-domain>/`.
4. Send it, then poll Collaborator for an interaction.

Got a hit confirming the server fetched the URL server-side.

## General lesson

SSRF injection points aren't limited to explicit URL parameters — any server-side feature that "fetches" something based on request data (headers included) is a candidate. The `Referer` header specifically is a classic target for analytics/tracking features that log or fetch based on where traffic "came from."

When no response is reflected, default to Collaborator-based OOB detection rather than assuming the feature isn't vulnerable just because nothing visible comes back.

---

[← Lab 2](./lab-02.md) · [All SSRF labs](./README.md) · [Lab 4 →](./lab-04.md)
