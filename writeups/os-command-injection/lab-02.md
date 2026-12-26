# Lab 2 — OS command injection: Blind with time delays

**Level:** Practitioner | **Status:** Solved

## The injection point

The site's feedback form (`POST /feedback/submit`) takes `csrf`, `name`, `email`, `subject`, `message`. The `email` value feeds a shell command (plausibly something that sends/forwards the feedback by email), but **no output is returned at all** — the response is just a generic success/failure body regardless of what happens server-side. This is the blind case: detection has to rely on timing, not on reading anything back.

## Attempt 1 — wrong command, no signal either way

```
email=kjbdjfb@kfngk.com;whoami
```
Returned instantly (38ms) with a generic `500 "Could not save"`. `whoami` produces output, but there's no channel to see it on this lab — this attempt couldn't have proven anything even if the injection worked.

## Attempt 2 — right idea, typo

```
email=kjbdjfb@kfngk.com;sleep10
```
Also instant. Missing the space between `sleep` and `10` — the shell tried (and failed) to run a program literally named `sleep10`. Caught by reading the raw request text closely.

## Attempt 3 — correct syntax, still no delay

```
email=kjbdjfb@kfngk.com;sleep+10
```
(space URL-encoded as `+`, since this is an `x-www-form-urlencoded` body) — still came back instantly with the same generic error. This was the real diagnostic result: a `;` separator only works if the value lands in the shell command **unquoted**. The fast, identical failure strongly suggested the app wraps the value in double quotes (e.g. `mail -s "..." "$email"`) before building the command — inside quotes, a literal `;` is just a character, not a separator, so nothing extra ever ran.

## Working payload — command substitution survives quoting

```
email=kjbdjfb@kfngk.com$(sleep+10)
```
No separator at all this time — `$(...)` command substitution, which the shell evaluates even inside double quotes (only single quotes block it). Response came back `200 OK` with body `{}` after **10,089 milliseconds** — the full 10-second delay, proving `sleep 10` executed inside the substitution before the string was finished being built and the request processed.

## General lesson

When a plain separator (`;`, `&&`, `|`) gives an instant failure with no delay, that doesn't mean the app isn't vulnerable — it may be quoting the input before building the shell command. `$(...)`/backticks survive double-quoting and are the next technique to try. And for any blind, time-based test: judge success purely by the clock, never by the response body or status code, since the app can fail downstream for unrelated reasons after your command has already run.

---

[All OS command injection labs](./README.md) · [← Lab 1](./lab-01.md)
