# Lab 4 — User role can be modified in user profile

**Level:** Apprentice | **Status:** Solved

## The concept

The admin panel at `/admin` genuinely checks something this time — a `roleid` of `2` on the account. The flaw isn't in that check; it's that an unrelated, lower-privilege feature (changing your own email address) hands the client a way to set that same field, because the endpoint accepts a full JSON object rather than validating which fields a normal user is actually allowed to touch. This is the classic **mass assignment** bug: the server trusts whatever fields show up in the request body and applies them to the underlying record wholesale.

## Finding the hidden field

Captured a normal "change email" request:

```
POST /my-account/change-email
{"email":"test@test.com"}
```

The *response* to that request echoed back the full account object — `username`, `email`, `apikey`, and critically, `"roleid":1`. The endpoint never mentioned `roleid` as something you're meant to send, but the response disclosed the exact field name used internally.

## Exploitation

Added that field straight into the request body of the same endpoint:

```json
{
    "email":"test@test.com",
    "roleid":2
}
```

The response echoed back `"roleid":2` — accepted with no validation against what a normal user should be able to set. From there, `POST /admin/delete?username=carlos` (now carrying the upgraded session) returned `302 Found`, solving the lab.

## General lesson

Any endpoint that accepts a structured body (JSON, form data) and writes it to a persistent record is a mass-assignment risk if it doesn't explicitly allow-list which fields the caller is permitted to set. It's not enough to validate the fields the UI intends to send — the server has to reject or ignore any field it didn't ask for, especially sensitive ones like role, permissions, or ownership. A response that echoes back the full underlying object (rather than just what was changed) is also worth noticing on its own: it can disclose exactly which internal field names exist, handing an attacker the names to try.

---

[All access control labs](./README.md) · [← Lab 3](./lab-03.md) · [Lab 5 →](./lab-05.md)
