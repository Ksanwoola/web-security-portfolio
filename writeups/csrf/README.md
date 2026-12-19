# Cross-Site Request Forgery (CSRF)

**Status: Complete — 11/11 labs**

CSRF tricks a logged-in victim's browser into submitting a request they never intended, relying on the browser automatically attaching cookies to same-origin-looking requests. Defenses generally fall into three families, which this topic walks through in order of sophistication:

1. **CSRF tokens** — a secret value the server must see echoed back.
2. **SameSite cookie attributes** — browser-level restrictions on when a cookie attaches to a cross-site request at all.
3. **Referer/Origin header validation** — checking where the request claims to have come from.

Every lab is really about finding the *gap* in an otherwise-reasonable-looking implementation of one of these three families.

## Labs

Click into each lab for the payload, why it worked, and the debugging story — then use **Next →** at the bottom to keep going.

1. [CSRF vulnerability with no defenses](./lab-01.md)
2. [CSRF where token validation depends on request method](./lab-02.md)
3. [CSRF where token validation depends on token being present](./lab-03.md)
4. [CSRF where token is not tied to user session](./lab-04.md)
5. [CSRF where token is tied to non-session cookie](./lab-05.md)
6. [CSRF where token is duplicated in cookie](./lab-06.md)
7. [SameSite Lax bypass via method override](./lab-07.md)
8. [SameSite Strict bypass via client-side redirect](./lab-08.md)
9. [SameSite Strict bypass via sibling domain (CSWSH)](./lab-09.md)
10. [CSRF where Referer validation depends on header being present](./lab-10.md)
11. [CSRF with broken Referer validation](./lab-11.md)

## Reusable tooling

See [`tools/csrf-auto-submit-form.html`](../../tools/csrf-auto-submit-form.html) for the universal auto-submitting exploit template, [`tools/csrf-header-injection-cookie-plant.html`](../../tools/csrf-header-injection-cookie-plant.html) for the CRLF cookie-injection bypass, and [`tools/cswsh-poc.js`](../../tools/cswsh-poc.js) for the WebSocket-hijacking variant (Lab 9).

## Cross-cutting lessons

- **"A token/header exists" is not proof it's being checked.** Always test removing it entirely, not just sending a wrong value.
- **Test every HTTP method an endpoint accepts**, not just the one the UI normally uses.
- **`/my-account` in your own browser only ever shows your own account** — judge a real delivery's success only by the lab's own "Solved" badge.
- **SameSite is evaluated per-navigation, not per user-journey** — a same-site page's own client-side redirect to another same-site URL still counts as same-site-initiated.
- **"Site" (SameSite) is broader than "origin"** — a bug on a different subdomain of the same registrable domain is still same-site, and can be chained into bypassing `SameSite=Strict`.
