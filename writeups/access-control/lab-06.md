# Lab 6 — User ID controlled by request parameter, with unpredictable user IDs

**Level:** Apprentice | **Status:** Solved

## The concept

Same underlying bug as Lab 5 — `GET /my-account?id=<identifier>` with no server-side ownership check — but this time the identifier is a GUID (a long, randomly-generated value like `d7e61c3c-244c-4150-af22-660a52d07c29`) rather than a predictable username. A GUID can't be guessed, so the attack shifts from "swap the value" to "find carlos's actual GUID disclosed somewhere else in the app."

## Finding the leaked GUID

Checked blog post comments first (a dead end this time — carlos hadn't commented on any of the posts checked). The actual leak was in the **blog post author byline** instead: browsing through the blog's posts, one titled "Grandma's on the net" was authored by `carlos`, and his name was a link:

```html
<a href='/blogs?userId=d7e61c3c-244c-4150-af22-660a52d07c29'>carlos</a>
```

That `userId` is the same identifier used by the account page.

## Exploitation

```
GET /my-account?id=d7e61c3c-244c-4150-af22-660a52d07c29
```

Loaded carlos's account page directly — API key retrieved, lab solved.

## General lesson

Switching to unguessable identifiers (GUIDs/UUIDs) raises the bar against blind enumeration, but it does nothing on its own if the application leaks those same identifiers somewhere else — author bylines, comments, API responses, even error messages. The fix has to be the actual ownership check on the server (does this GUID belong to the current session), not obscurity through unpredictability; unpredictable-but-disclosed is functionally the same bug as predictable.

---

[All access control labs](./README.md) · [← Lab 5](./lab-05.md) · [Lab 7 →](./lab-07.md)
