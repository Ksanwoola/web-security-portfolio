# OS Command Injection

**Status: Complete — 5/5 labs solved**

OS command injection happens when a web application builds a string containing user-supplied input and hands that string to the operating system's shell to execute (e.g. via `shell_exec()`, `os.system()`, `child_process.exec()`). The shell doesn't just run one command — it understands separator characters (`;`, `&&`, `|`, backticks/`$()`) that mean "stop, and run something else." If user input reaches that string unsanitized, an attacker can chain an arbitrary command onto whatever the application intended to run.

## Labs

1. [OS command injection, simple case](./lab-01.md) — Apprentice
2. [Blind OS command injection with time delays](./lab-02.md) — Practitioner
3. [Blind OS command injection with output redirection](./lab-03.md) — Practitioner
4. [Blind OS command injection with out-of-band interaction](./lab-04.md) — Practitioner
5. [Blind OS command injection with out-of-band data exfiltration](./lab-05.md) — Practitioner

## Cross-cutting lessons

- Detection has three tiers, used in order depending on how much feedback the app gives back: **output-based** (the response echoes command output directly — easiest, read the response), **time-based** (no output, but a command like `sleep 10` causes a measurable response delay), and **out-of-band** (no output, no reliable timing signal — trigger a DNS/HTTP callback to a Collaborator-style listener instead).
- A separator character (`;`, `&&`, `|`) only works if the input is dropped into the shell command **unquoted**. If the application wraps the value in quotes (e.g. `"$email"`) before building the command, a literal `;` is just inert text, not a separator — the request returns instantly with no injected command having run.
- When a separator gives an instant failure with no visible effect, that's a signal to try **command substitution** (`` `cmd` `` or `$(cmd)`) instead. Command substitution is evaluated by the shell even inside double quotes — only single quotes block it — so it survives exactly the situation where a plain separator fails silently.
- For a time-based blind test, the only reliable signal is the actual response time, not the response body or status code. An app can return a generic error after successfully running the injected command — ignore the error text and check the clock.
- A typo as small as a missing space (`sleep10` instead of `sleep 10`) silently defeats a time-delay payload with no error pointing at the real cause — always read the raw request text character-by-character when a payload "should" work but doesn't.
- Redirecting command output (`>`) into any folder the app serves statically turns a fully blind sink into a readable one — read the result via a completely separate request to that static path instead of the injection response itself.
- When neither timing nor a writable served path is available, Burp Collaborator (DNS/HTTP out-of-band callback) is the fallback — exactly the same technique used for blind SQLi, XXE, and SSRF.
- If clipboard sharing between host and VM is unreliable, Burp's right-click **"Insert Collaborator payload"** inside a request editor generates and inserts a fresh payload domain with no clipboard step at all.
- Nested command substitution (`$(outer $(inner))`) turns an OOB channel from a yes/no execution proof into an actual data-exfiltration channel — the inner substitution's output becomes literal text glued into whatever the outer command targets (a DNS hostname, here), with no separating space, and every nesting level needs its own matching closing parenthesis.
