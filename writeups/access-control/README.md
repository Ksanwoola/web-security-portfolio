# Access Control Vulnerabilities

**Status: ✅ Complete — 13/13 labs solved**

Access control decides, given who a user is, what they're allowed to do or see. It's distinct from authentication (proving who you are) — access control is the check that runs *after* that, on every request, deciding whether this specific user is permitted to do this specific thing. Broken access control has topped the OWASP Top 10 as the single most common web vulnerability category for consecutive years.

Three broad categories:

- **Vertical** — a user performs an action that should require a *higher privilege level* than they have (e.g. a regular user reaching admin-only functionality).
- **Horizontal** — a user accesses *someone else's* data or account at the *same* privilege level (the classic IDOR family — `?id=123` → `?id=124`).
- **Context-dependent / business-logic** — access is nominally restricted correctly, but the app fails to enforce the right *order of steps* or *state* (e.g. skipping ahead in a multi-step process, or acting on a permission after it should've been revoked).

The common thread: almost every one of these bugs comes from trusting something the client controls — a hidden link, an editable parameter, a "disabled" button in the UI — instead of enforcing the real check server-side on every request.

## Labs

1. [Unprotected admin functionality](./lab-01.md) — Apprentice
2. [Unprotected admin functionality with unpredictable URL](./lab-02.md) — Apprentice
3. [User role controlled by request parameter](./lab-03.md) — Apprentice
4. [User role can be modified in user profile](./lab-04.md) — Apprentice
5. [User ID controlled by request parameter](./lab-05.md) — Apprentice
6. [User ID controlled by request parameter, with unpredictable user IDs](./lab-06.md) — Apprentice
7. [User ID controlled by request parameter with data leakage in redirect](./lab-07.md) — Apprentice
8. [User ID controlled by request parameter with password disclosure](./lab-08.md) — Apprentice
9. [Insecure direct object references](./lab-09.md) — Apprentice
10. [URL-based access control can be circumvented](./lab-10.md) — Practitioner
11. [Method-based access control can be circumvented](./lab-11.md) — Practitioner
12. [Multi-step process with no access control on one step](./lab-12.md) — Practitioner
13. [Referer-based access control](./lab-13.md) — Practitioner

## Cross-cutting lessons

- "Security by obscurity" (an unlinked admin page at a non-obvious URL) isn't access control — if nothing server-side actually verifies the user's role, the only thing protecting the page is whether an attacker can find the URL. `robots.txt` is a classic way these paths leak: a site explicitly tells search engines not to index a path, which just hands an attacker the exact path to go look at.
- Even a genuinely unguessable URL can leak through client-side code. Conditional JavaScript (`if (isAdmin) { ...hardcoded admin URL... }`) still ships the dead branch's full source to every visitor's browser — the condition only controls whether a link gets *displayed*, not whether the browser ever receives the code or the URL inside it. View-source (or a proxy) reveals it regardless of whether the condition was true.
- Role state has to be looked up server-side from the authenticated session, never trusted from something the client sends back (a cookie, hidden field, or parameter). A plain `Admin=false` cookie with no corresponding server-side check is a one-character edit away from full privilege escalation.
- Mass assignment: any endpoint that writes a structured request body straight onto a persistent record (rather than explicitly allow-listing which fields it accepts) can let an attacker set fields the UI never intended to expose — like a role ID — just by adding them to the JSON. A response that echoes back the whole underlying object is a free hint at the exact internal field names to try.
- IDOR, the baseline form: a plain identifier (username, numeric ID) exposed directly in a request parameter, with the server checking only "does a record with this id exist" instead of "does this id belong to the current session." Swapping the value for another valid identifier is often the entire attack.
- Switching to unguessable identifiers (GUIDs) only helps if the app never discloses them elsewhere — author bylines, comments, API responses. The underlying bug (no ownership check) is identical; unpredictable-but-leaked is not meaningfully safer than predictable.
- A redirect response (`3xx`) can still carry a sensitive response body underneath it — the check deciding "redirect instead of show" doesn't automatically mean the data was never rendered into the response. Always inspect the raw body in a proxy rather than assuming a redirect means nothing leaked; a browser following `Location` automatically would never reveal this.
- A "masked" password input (`type="password"`, shown as dots) is a UI/CSS behavior only — the real value still ships to the client in the HTML `value` attribute, in plaintext, readable the moment you look at the raw response instead of the rendered page. The actual fix is to never pre-fill a current credential back into any form at all, masked or not.
- IDOR via sequential file/record naming: when user-generated content is persisted under predictable, incrementing identifiers (`1.txt`, `2.txt`, ...) with no ownership check at retrieval time, simply trying nearby values can surface other users' data — the same underlying bug as a predictable `id` parameter, just through a file-serving endpoint.
- Access control split across layers (a front-end proxy blocking by literal path, a back-end framework routing by a trusted header like `X-Original-URL`) is only as strong as the layer that's easiest to fool. If the two layers don't agree on what determines a request's real destination, whatever mechanism the back-end trusts but the front-end never inspects is a bypass. Enforce the check in the application itself, not in infrastructure filtering by path alone.
- Access control gated on the HTTP method rather than the authenticated user's role means every method capable of reaching the same endpoint needs the same check applied — checking "is this a POST?" instead of "is this user an admin?" leaves a gap on any other verb (`GET`, a mangled method name) that reaches the identical logic. Separately: always confirm a session cookie is genuinely live (a `200` on a known-authenticated page, not a redirect to `/login`) before trusting test results built on it — a stale cookie rejected on every method can look exactly like working access control.
- In a multi-step process, the access check has to be re-verified on every step that performs the sensitive action, not just the first one. The UI's "confirm" step is just another independent HTTP request — if it trusts that reaching it means an earlier step already authorized the caller, sending that final request directly, skipping the earlier steps, bypasses the control entirely.
- The `Referer` header only describes where a request claims to have come from — it's entirely client-controlled and trivial to forge outside a real browser flow (Repeater, curl, a script). Checking it instead of the authenticated session's actual role conflates "arrived via a particular navigation path" with "is authorized," and the former proves nothing on its own.
