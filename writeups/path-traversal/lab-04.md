# Lab 4 — File path traversal, traversal sequences stripped with superfluous URL-decode

**Level:** Practitioner | **Status:** Solved

## The twist

The app blocks input that *literally* contains a `../` sequence — but it does this check before performing a URL-decode of the input, then uses the decoded result to build the file path. On paper that looks exploitable with a single layer of encoding (`%2f` for the slash), since the raw value never contains a literal `../` at the point the filter runs.

In practice, there was an extra wrinkle: the web framework itself auto-decodes the query string once while parsing the request, before the application's own filter code ever sees it. So a single-encoded payload (`..%2f..%2f..%2f..%2fetc/passwd`) was already a real `../../../../etc/passwd` by the time the filter checked it — and got blocked, indistinguishable (same generic `"No such file"` 400 response) from a genuinely missing file.

## Exploitation

```
GET /image?filename=..%252f..%252f..%252f..%252fetc/passwd
```

`%25` is the URL-encoding of the `%` character itself, so `%252f` is a *double*-encoded slash. The framework's automatic decode pass turns `%252f` into `%2f` — still not a literal `/`, so the traversal filter sees no `../` and lets it through. Only then does the application's own "superfluous" decode step run a second time, turning the surviving `%2f` into a real `/` and reassembling `../../../../etc/passwd`. Solved on this attempt.

## Debugging note

Before landing on double-encoding, both a literal `../../../../etc/passwd` payload and a single-encoded `..%2f..%2f..%2f..%2fetc/passwd` payload returned the exact same response: `400 Bad Request`, body `"No such file"` (14 bytes). That identical response for a known-blocked literal payload and a plain nonexistent filename was the tell: this app reuses one generic error for "blocked" and "genuinely not found" alike, so response content alone couldn't confirm whether single-encoding was bypassing the filter — only testing a payload that actually succeeded (200 OK with file contents) confirmed it.

## General lesson

When a filter runs before a decode step, count how many decode passes actually happen between the filter and the final use of the input — not just the one the lab description names. A framework's own automatic query-string decoding is an invisible extra pass that can defeat a single layer of encoding before your payload even reaches the app's explicit logic. Encoding one layer deeper (double-encoding) survives an extra implicit decode the same way nesting a sequence survives a single-pass strip (Lab 3) — different mechanism, same underlying idea: know exactly how many times your input gets processed before it's used.

---

[All path traversal labs](./README.md) · [← Lab 3](./lab-03.md) · [Lab 5 →](./lab-05.md)
