# Lab 7: Username enumeration via account lock

**Difficulty:** Practitioner
**Status:** Solved
**Credentials found:** `alpha:pass`

## Concept

This lab layers account-locking on top of the same underlying flaw as Labs 4 and 5: a difference in server behavior that only appears for *valid* usernames. Here the difference isn't a message, a length, or timing on the first attempt — it's whether repeated wrong-password attempts against a username eventually trigger an account lock. An invalid username can be hammered indefinitely and always gets the same generic "Invalid username or password" response, because there's no account behind it to lock. A valid username, after a small number of consecutive failures, flips to a distinct "You have made too many incorrect login attempts" response — and, critically, once locked it keeps returning that same locked-out message for *every* further attempt against that username, even a correct password, until the lock expires.

## Finding

Sent each candidate username from a wordlist 4 times in a row (with a fixed wrong password), using a Sniper attack with `username` as the only payload position, loaded from a pre-built wordlist where each candidate repeats 4 times consecutively (built via a small bash script, since direct multi-line paste into the Kali terminal had previously corrupted a file — writing the script to a file with `nano` and running it with `bash` was the reliable method).

Sorting by response length, one username stood apart: `alpha`. Its block showed 3 responses at the normal "invalid" length, then one that jumped to a longer length — the lockout message. A second, duplicate occurrence of `alpha` further down the candidate list (the wordlist had it twice) came back locked on *all four* attempts, since the account was already locked from the first pass. Every other username stayed flat at the "invalid" length across all 4 repeats.

## Exploitation

1. Captured the `POST /login` request and sent it to Intruder.
2. Built `usernames_repeated.txt` — each line from the candidate-usernames file repeated 4 times consecutively — and ran a Sniper attack with only `username` as the payload position, `password` fixed to a wrong guess, Resource pool set to 1 concurrent request.
3. Sorted results by response length. `alpha` was the only username whose block of 4 wasn't flat — confirming it as the valid, now-locked account.
4. Started a second Sniper attack on the same request: `username` hardcoded to `alpha`, payload position on `password`, loaded the full candidate-passwords wordlist.
5. Added a Grep - Match rule for both known response phrases ("Invalid username or password" and "You have made too many incorrect login attempts") to get visibility columns instead of reading full response bodies.
6. Almost every row matched one of the two phrases. One row — password `pass` — matched neither, and its response length (3266) was distinct from both the "invalid" (3344) and "locked" (3396) buckets. That's the successful login.
7. Waited about a minute for the account lock to expire (a correct password only actually logs you in once the lock itself has cleared — the lockout still blocks *all* logins while active, it just distinguishes itself in its error message for valid accounts), then logged in as `alpha:pass` — solved.

## General lesson

Account locking is a reasonable defense against targeted brute-forcing, but only if it's implemented so that locked and unlocked accounts are indistinguishable to an outside observer before the lock actually engages. Here, the mere *existence* of a distinct "too many attempts" response — separate from "invalid username or password" — leaks which usernames are real, even before an attacker has any idea what the password is. The fix is the same principle as every other enumeration lab in this set: whatever internal state the server tracks (account exists, account locked, password wrong), the response it sends back must not vary with that state in any observable way — message text, length, status code, or timing — for inputs that should all look equally "wrong" from the outside. A Grep - Match rule in Intruder is a clean way to classify large result sets into "known message A" / "known message B" / "neither" once you already know what the distinguishing messages look like, rather than eyeballing lengths or status codes.

---

[All authentication labs](./README.md) · [← Lab 6](./lab-06.md) · [Lab 8 →](./lab-08.md)
