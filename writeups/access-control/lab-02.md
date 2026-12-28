# Lab 2 — Unprotected admin functionality with unpredictable URL

**Level:** Apprentice | **Status:** Solved

## The concept

This time the admin panel's URL isn't guessable, and `robots.txt` has nothing in it — there's no point disallowing a crawler from indexing a path that's already unguessable. But "unguessable" isn't the same thing as "never disclosed," and this lab's leak comes from the client-side code itself.

## Finding the hidden path

Viewing the page source of a normal page, there's a block of client-side JavaScript that only runs `if (isAdmin)`:

```js
var isAdmin = false;
if (isAdmin) {
  var topLinksTag = document.getElementsByClassName("top-links")[0];
  var adminPanelTag = document.createElement('a');
  adminPanelTag.setAttribute('href', '/admin-9bbhvj');
  adminPanelTag.innerText = 'Admin panel';
  topLinksTag.append(adminPanelTag);
  ...
}
```

Since the logged-in user isn't an admin, `isAdmin` is `false` and this code never actually runs — no link ever gets added to the visible nav bar. But the *source code* for that dead branch is still shipped to every visitor's browser as plain text, hardcoded URL and all. The check only decides whether the link gets *displayed*; it does nothing to protect the page itself.

## Exploitation

Navigated directly to `/admin-9bbhvj` (copied straight out of the `setAttribute` call in the page source) — loaded immediately with full admin functionality. Used it to delete the user `carlos`, solving the lab.

## General lesson

Client-side logic that conditionally shows or hides a link is not access control — it's a UI decision, and the browser has to download and can be made to reveal the full code either way (view-source, a proxy, or just reading network responses). Any URL, credential, or piece of logic an attacker "shouldn't" see but that gets sent to the browser as part of a conditional branch should be treated as fully public. The actual permission check has to happen server-side, independent of whether a link was ever rendered.

---

[All access control labs](./README.md) · [← Lab 1](./lab-01.md) · [Lab 3 →](./lab-03.md)
