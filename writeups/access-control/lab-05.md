# Lab 5 — User ID controlled by request parameter

**Level:** Apprentice | **Status:** Solved

## The concept

The classic IDOR (Insecure Direct Object Reference). The account page identifies *whose* data to return using a plain, predictable identifier straight in the URL — `id=wiener` — and nothing on the server checks that the `id` requested actually belongs to the currently logged-in session. The endpoint answers "does an account with this id exist" instead of "does this id belong to you."

## Exploitation

Logged in as `wiener:peter`, captured the account page request:

```
GET /my-account?id=wiener
```

Changed `wiener` to `carlos`:

```
GET /my-account?id=carlos
```

`200 OK` — the full account page for `carlos` rendered, including his API key, with no ownership check at all. Submitted that API key as the solution.

## General lesson

Any time an identifier for "which record to fetch" is directly exposed and editable by the client — a username, a numeric ID, a UUID — the server has to independently verify that the *authenticated session* is actually authorized to see that specific record, every time. Checking "does this id exist" is not the same check as "does this id belong to the current user," and conflating the two is the entire IDOR bug class in one sentence.

---

[All access control labs](./README.md) · [← Lab 4](./lab-04.md) · [Lab 6 →](./lab-06.md)
