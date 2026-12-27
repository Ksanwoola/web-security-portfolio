# Lab 7 — Server-side template injection with a custom exploit

**Level:** EXPERT | **Status:** Solved

## The twist

No engine named at all, and a genuine warning from PortSwigger: careless method invocation in this lab can damage your own instance. Unlike Labs 3/4/6, there's no single documented drop-in RCE gadget for this engine — you have to chain together file-read and file-delete primitives discovered by probing the app's own objects and error messages, i.e. build a genuinely custom exploit rather than reuse a known one.

## The injection point

Same "preferred name" / `blog-post-author-display` feature as Lab 2, logged in as `wiener:peter`. Submitting `7*7` as the value and reloading a blog post's comments rendered it as `49` — confirming (same as Lab 2's Tornado) that the app wraps whatever you submit in its own `{{ ... }}` before handing it to the template engine, rather than you owning the whole template source.

## Fingerprinting

Submitting `{{7*7}}` as a comment body (not the author-display field) produced a full Internal Server Error naming `php-twig-2.4.6`, `Twig_Error_Syntax`, with the specific complaint: `A hash key must be a quoted string, a number, a name, or an expression enclosed in parentheses (unexpected token "punctuation" of value "{")`. This confirmed the engine as **Twig** (PHP) — and the specific error (trying to parse a hash/array literal) is consistent with the app's own implicit `{{ }}` wrapping doubling up with an already-braced value you submit, producing something like `{{{{...}}}}` that Twig's parser chokes on.

## Finding the exploit (used the lab's official Solution — genuinely custom, version-specific research)

A first attempt at the well-known public Twig SSTI RCE technique (`_self.env.registerUndefinedFilterCallback("exec")` + `_self.env.getFilter(...)`) did **not** work cleanly against this lab's specific setup — it saved without error but produced no command output on render, suggesting this particular sandbox/version combination doesn't support that textbook gadget as-is. Given the lab's own warning about risking damage from careless invocation, and that "custom exploit" in the title signals this isn't a drop-in documented payload, switched to the lab's official Solution rather than keep guessing blind.

The real chain, built from information disclosure rather than a generic RCE primitive:

1. The "preferred name" field gives access to a `user` object in the template context (same shared-context idea as Lab 5, just a different, PHP-specific object this time).
2. A separate, unrelated feature — the custom avatar upload — discloses (via an error message triggered by an invalid upload) a method called `user.setAvatar()`, plus a file path: `/home/carlos/User.php`. Error messages from legitimate app features are a side-channel for finding methods to call.
3. Used the SSTI to call `user.setAvatar('/etc/passwd', 'image/jpg')` (the error from calling it with one argument reveals the required second argument: an image MIME type), then fetched `GET /avatar?avatar=wiener` — this returned the full contents of `/etc/passwd`, confirming arbitrary file read via a completely repurposed "avatar" feature.
4. Repeated the same technique against `/home/carlos/User.php` itself, reading the app's own PHP source code via the same avatar-read trick — and found a `gdprDelete()` method in that source, which deletes whatever file the user's avatar currently points to.
5. Chained it: first set the avatar path to the real target (`user.setAvatar('/home/carlos/.ssh/id_rsa','image/jpg')`) as **one confirmed, separate step** (reload and verify it renders cleanly before continuing — an earlier attempt that combined this with the delete call in one shot produced a `readlink()`/`unlink()` "No such file or directory" fatal error, since the delete ran before the avatar path had actually been set to the real target in a confirmed prior step). Then, in a second, separate submission, called `user.gdprDelete()` and reloaded — which deleted `/home/carlos/.ssh/id_rsa` and solved the lab.

## General lesson

Not every SSTI exploit is a known, documented gadget (FreeMarker's `?new`, Handlebars' prototype-chain trick) — sometimes the engine itself has no public RCE primitive at all, and the real exploit has to be assembled from the *application's own objects and features*: an object already in the template context (`user`), a method disclosed by an unrelated feature's own error message (`setAvatar()`), a completely repurposed read primitive (abusing an avatar-display feature to read arbitrary files, including the app's own source code), and a destructive method found *by reading that source code*. When stateful, multi-step exploitation is required (set state, then trigger an action that depends on that state), confirm each step renders cleanly before chaining the next — combining them in one shot can execute the later step against stale/unset state and produce a hard-to-diagnose error instead of a clean failure.

---

[All SSTI labs](./README.md) · [← Lab 6](./lab-06.md)
