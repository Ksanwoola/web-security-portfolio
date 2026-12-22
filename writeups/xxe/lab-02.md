# Lab 2 — XXE: Exploiting XXE to perform SSRF attacks

**Level:** Apprentice | **Status:** Solved

## The concept

Same injection point and entity mechanism as [Lab 1](./lab-01.md), but the `SYSTEM` value points at a URL instead of a local file path:

```xml
<!ENTITY xxe SYSTEM "http://169.254.169.254/">
```

`169.254.169.254` is the (simulated) AWS EC2 metadata endpoint — reachable only from the instance itself, never from the public internet. This turns XXE into an **SSRF primitive**: the vulnerable server issues the request on the attacker's behalf, reaching an internal-only endpoint the attacker could never hit directly.

## Walking the metadata tree

The metadata endpoint isn't a single page — it's a nested directory tree you walk one level at a time:

1. `http://169.254.169.254/` — root returned a directory-style listing. Confirmed indirectly: the app tried to validate the fetched content as a `productId` and failed with `"Invalid product ID: latest"` — the error message itself leaked the real content (the first entry in the listing, `latest`).
2. `http://169.254.169.254/latest/meta-data/iam/security-credentials/` — the standard IAM credentials path. Returned the attached role's name: `"Invalid product ID: admin"`.
3. `http://169.254.169.254/latest/meta-data/iam/security-credentials/admin` — appending the role name returned the full JSON credentials block:

```json
{
  "Code": "Success",
  "LastUpdated": "...",
  "Type": "AWS-HMAC",
  "AccessKeyId": "...",
  "SecretAccessKey": "...",
  "Token": "...",
  "Expiration": "..."
}
```

The lab's target value (the `SecretAccessKey`) came back in plain text.

## Mistake corrected along the way

One attempt accidentally duplicated the path when copy-pasting the next step onto the existing URL — `.../security-credentials/latest/meta-data/iam/security-credentials/` instead of just `.../security-credentials/` — producing a `FileNotFoundException`. Caught by reading the raw error text carefully (it named the exact malformed URL) rather than assuming the whole technique had failed.

## General lesson

Cloud metadata endpoints are a standard, high-value SSRF target. They're not a normal website — they're a nested tree you walk one directory at a time, going from the root listing → the IAM credentials folder → the specific role name → the actual keys. An error message that complains about "invalid"/unparseable content is often leaking the real fetched data right there in the error text, not just signaling plain failure — always read what the error actually says before assuming the request didn't work.

---

[← Lab 1](./lab-01.md) · [All XXE labs](./README.md) · [Lab 3 →](./lab-03.md)

