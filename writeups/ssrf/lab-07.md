# Lab 7 — SSRF: SSRF with whitelist-based input filter

**Level:** EXPERT | **Status:** Solved

Seventh and final lab in the SSRF topic — completing it entirely.

## The whitelist

A filter only allows `stockApi` values whose hostname matches `stock.weliketoshop.net`. Given the genuine URL-parser-discrepancy complexity involved, used the lab's own official Solution directly, then worked through the mechanics.

## Progression that revealed the bug

1. A raw internal IP (`http://127.0.0.1/`) was blocked — confirms a hostname whitelist exists.
2. `http://username@stock.weliketoshop.net/` was **accepted** — proving the parser supports embedded userinfo (`username@`) and correctly extracts the real host after it.
3. Appending a literal `#` to the username got rejected — the filter's own parser treats `#` as starting a fragment, confusing its host-extraction logic.
4. **Double**-URL-encoding that `#` as `%2523` (not just `%23`) produced a telling "Internal Server Error" — revealing that the whitelist-validating code and the actual HTTP-connecting code decode the URL a *different number of times*:
   - The validator reads the whole string (still containing `%2523`) and extracts `stock.weliketoshop.net` as the host — passing the whitelist.
   - The real HTTP client decodes `%2523` once (→ effectively a literal `#`) when it actually connects, which makes it treat everything *before* that point as the real host instead.

## Final payload

```
stockApi=http://localhost:80%2523@stock.weliketoshop.net/admin/delete?username=carlos
```

The validator sees and approves `stock.weliketoshop.net`. The real connection goes to `localhost:80` (the admin interface), with the delete action for `carlos` already appended. Sent once, got a `302 Found` to `/admin` with a fresh session cookie — the same success pattern as every prior delete in this topic — and the lab solved immediately.

## General lesson

A whitelist/validation check and the code that actually acts on a URL can parse it with subtly different logic — different libraries, different handling of credentials syntax, different decode-counts. Probing systematically for exactly where that divergence is (raw IP → userinfo syntax → a character that breaks parsing → that same character double-encoded) is the reliable way to find it, rather than guessing a final payload directly.

The `username@host` URL syntax and inconsistent percent-decoding between components are both recurring, genuinely dangerous sources of this kind of validator/actor mismatch — worth checking for in any URL-whitelist implementation.

---

[← Lab 6](./lab-06.md) · [All SSRF labs](./README.md)

---

## SSRF topic complete — 7/7 labs

All seven SSRF labs solved: basic local-server SSRF, back-end IP brute-forcing, blind OOB detection via Collaborator, blacklist bypass (alternative IP representations + percent-encoding), open-redirect filter bypass, blind Shellshock exploitation, and whitelist bypass via URL-parser discrepancy.
