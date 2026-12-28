# Lab 9 — Insecure direct object references

**Level:** Apprentice | **Status:** Solved

## The concept

The live chat feature stores each conversation's transcript directly on the server's filesystem and serves it back from a static, sequentially-numbered URL (`/download-transcript/<n>.txt`). Nothing ties a given transcript number to the session that created it — the file simply exists on disk under that name, and the endpoint serves whatever file matches the number, to whoever asks.

## Exploitation

Started a live chat as `wiener`, which generated a transcript at:

```
/download-transcript/2.txt
```

Since the numbering is just sequential, tried the previous one:

```
/download-transcript/1.txt
```

That returned an earlier transcript — a conversation revealing carlos's account password — which was used to log in as `carlos`, solving the lab.

## General lesson

This is the IDOR pattern distilled to its simplest form: when storage and retrieval are built around predictable, sequential filenames (or IDs) with no ownership check, enumerating nearby values is often enough to pull someone else's data. Any feature that persists user-generated content to a file or record needs an authorization check at the point of *retrieval*, independent of how unguessable or guessable the identifier itself is — identical to the password-disclosure and prior IDOR labs in this topic, just manifesting through a file-serving endpoint instead of an account page.

---

[All access control labs](./README.md) · [← Lab 8](./lab-08.md) · [Lab 10 →](./lab-10.md)
