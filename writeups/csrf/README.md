# Cross-Site Request Forgery (CSRF)

**Status: Complete — 11/11 labs**

CSRF tricks a logged-in victim's browser into submitting a request they never intended, relying on the browser automatically attaching cookies to same-origin-looking requests. Defenses generally fall into three families, which this topic walks through in order of sophistication:

1. **CSRF tokens** — a secret value the server must see echoed back, proving the request came from a page the server itself served.
2. **SameSite cookie attributes** — browser-level restrictions on when a cookie is attached to a cross-site request at all.
3. **Referer/Origin header validation** — checking where the request claims to have come from.

Every lab in this topic is really about finding the *gap* in an otherwise-reasonable-looking implementation of one of these three families.

## Labs

### No defenses / basic token gaps
1. [CSRF vulnerability with no defenses](./01-no-defenses.md)
2. [CSRF where token validation depends on request method](./02-token-depends-on-method.md)
3. [CSRF where token validation depends on token being present](./03-token-depends-on-presence.md)

### Bypassing CSRF token validation
4. [CSRF where token is not tied to user session](./04-token-not-tied-to-session.md)
5. [CSRF where token is tied to non-session cookie](./05-token-tied-to-non-session-cookie.md)
6. [CSRF where token is duplicated in cookie](./06-token-duplicated-in-cookie.md)

### Bypassing SameSite cookie restrictions
7. [SameSite Lax bypass via method override](./07-samesite-lax-method-override.md)
8. [SameSite Strict bypass via client-side redirect](./08-samesite-strict-client-redirect.md)
9. [SameSite Strict bypass via sibling domain (CSWSH)](./09-samesite-strict-sibling-domain-cswsh.md)

### Bypassing Referer-based CSRF defenses
10. [CSRF where Referer validation depends on header being present](./10-referer-depends-on-presence.md)
11. [CSRF with broken Referer validation](./11-broken-referer-validation.md)

## The universal exploit shape

Most of these labs deliver the same basic payload — only the specific gap exploited changes:

```html
<html>
  <body>
    <form action="https://TARGET/my-account/change-email" method="POST">
      <input type="hidden" name="email" value="hacker@attacker-website.com" />
    </form>
    <script>
      document.forms[0].submit();
    </script>
  </body>
</html>
```

See [`tools/csrf-auto-submit-form.html`](../../tools/csrf-auto-submit-form.html) for the reusable, commented template, and [`tools/cswsh-poc.js`](../../tools/cswsh-poc.js) for the WebSocket-hijacking variant used in Lab 9.

## Cross-cutting lessons

- **"A token/header exists" is not proof it's being checked.** Always test removing it entirely (not just sending a wrong value) — some validation logic only runs a check *if* the field is present, silently skipping it otherwise.
- **Test every HTTP method the same endpoint accepts**, not just the one the UI normally uses. Inconsistent method-based enforcement (e.g. a token check that only applies to POST, not GET) is a common real-world gap.
- **`/my-account` in your own browser only ever shows your own (attacker) account.** It can never confirm whether a delivery to a victim worked — judge success only by the lab's own "Solved" badge.
- **If a request clearly succeeds (right status, right response) but the expected change doesn't seem to register**, check whether the "new" value is actually different from the current one — some grading/logging logic only fires on a genuine change.
- **SameSite is evaluated per-navigation, not per user-journey.** A same-site page's own client-side redirect to another same-site URL still counts as same-site-initiated, even though the user's overall journey started on an attacker's page.
- **"Site" (SameSite) is broader than "origin."** A vulnerability on a completely different *subdomain* of the same registrable domain is still same-site, and can be chained into bypassing `SameSite=Strict`.
