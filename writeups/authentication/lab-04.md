# Lab 4: Username enumeration via subtly different responses

**Difficulty:** Practitioner
**Category:** Authentication vulnerabilities (password-based)

## Concept

A harder variant of Lab 1. The app shows the *same* generic error message text for both "username doesn't exist" and "username exists, wrong password" cases — so a naive comparison of the rendered error text finds nothing. The real signal is a single-character typo the developer introduced in one of the two code paths: a trailing space where the other path has a full stop.

## The decoys that defeated simple length comparison

Every response also embeds a `<script>fetch('/analytics?id=RANDOM_NUMBER')</script>` tracking call, where `RANDOM_NUMBER` has a **random digit count** per request. Sorting Intruder's Length column showed a smooth, continuously-varying gradient of lengths rather than one clean outlier — this random ID was inflating/deflating total response length independently of anything username-related, making raw Length comparison useless on its own.

Tried normalizing (`Length − digit-count of the id`, via Burp's **Grep - Extract**, pointed at the id value) to cancel that noise out. This revealed the dataset actually split into two clean, internally-consistent buckets (e.g. 3452 vs 3435 bytes after normalizing) — but the *same* username (`administrator`, `admin` — both happened to appear twice in the candidate wordlist) landed in **both** buckets on different requests, proving the bucket split had nothing to do with username validity. Comparing two same-username responses in **Comparer** (Words, then Bytes) confirmed a second, independent decoy: an empty `<!-- -->` HTML comment that's randomly present or absent in the response, adding further noise unrelated to the real signal.

## Finding the real signal

Checked PortSwigger's own documented method rather than continuing to fight the noise with more normalization: extract the **literal error message text** itself via Grep - Extract (highlight `Invalid username or password.` in a sample response, let Burp auto-configure the start/end boundaries), then sort the new text column directly instead of using Length at all.

Out of 101 candidates, 100 rows read:
```
Invalid username or password.</p>
```
One row — payload `vagrant` — read:
```
Invalid username or password </p>
```
A trailing **space** instead of a period. That's the enumerated valid username.

## Exploitation

With `username=vagrant` fixed, marked `password` as the payload position and ran the candidate-passwords wordlist (same `tr ' ' '\n'` + **Load** pattern as Lab 1). Sorting by Status code surfaced one `302 Found` (payload `12345`, length 189) against a wall of `200`s. Logged in as `vagrant:12345` — solved.

## General lesson

When a response-length-based enumeration signal seems too noisy to isolate (a smooth gradient instead of one outlier), don't assume the technique is wrong before checking **whether the page itself contains deliberately randomized elements** (a tracking pixel/analytics call with a variable-length ID, a randomly-toggled HTML comment, etc.) designed specifically to defeat length comparison. Two independent noise sources can combine to look like a structural pattern (a clean two-bucket split) that has nothing to do with the thing being tested — the giveaway is the *same* input landing in different buckets on different requests. When length-based detection stalls like this, extracting and comparing the actual **error message text** directly (via Grep - Extract) sidesteps the noise entirely, since a single-character wording bug is far easier to spot in literal text than to reverse-engineer out of byte-count arithmetic.

---

[All authentication labs](./README.md) · [← Lab 3](./lab-03.md) · [Lab 5 →](./lab-05.md)
