# Lab 1: Username enumeration via different responses

**Difficulty:** Apprentice
**Category:** Authentication vulnerabilities

## Concept

Authentication is about proving who you are, as opposed to access control (what you're allowed to do once logged in). This lab demonstrates the first half of a classic two-stage attack: if a login form's error message differs depending on whether the **username** was wrong vs. the **password** was wrong, an attacker can first confirm which usernames actually exist on the system, then focus a password brute-force only on real accounts instead of guessing both fields blind.

## Finding the leak

Manually tested two login attempts in Burp:
- `username=test&password=wrongpass` → `Invalid username`
- `username=administrator&password=wrongpass` → `Invalid username`

Both returned the identical error, meaning neither guess was a real account — but it confirmed the app *does* distinguish between the two failure cases in principle, since the lab description promises this flaw exists. The real valid username had to be found from the provided `candidate-usernames.txt` wordlist rather than a common default.

## Exploitation

**Step 1 — enumerate the username.** Sent the login request to Burp Intruder, marked only the `username` value as the payload position, and loaded the full candidate-usernames wordlist. Sorting the attack results by response length revealed one entry, `atlanta`, returning a different length (`3354` bytes) than every other entry (`3352` bytes). Inspecting that response confirmed the message had changed to `Incorrect password` — the tell that `atlanta` is a real account.

One early misstep here: a wordlist pasted as space-separated text got added to Intruder's payload list as a single giant string instead of being split into individual entries. Fixed by converting it to a proper one-per-line file (`tr ' ' '\n'`) and using Burp's **Load** option instead of pasting directly.

**Step 2 — brute-force the password.** Ran a second Intruder attack with `username=atlanta` fixed and the `password` value as the payload position, loaded against the candidate-passwords wordlist. All but one attempt returned `200 OK` / length `3354` with `Incorrect password`. The payload `klaster` stood out with `302 Found` and a completely different response length (`189` bytes) — the successful login.

Logged in as `atlanta:klaster`, which solved the lab.

## General lesson

Any observable difference between an "invalid username" case and a "valid username, wrong password" case — error text, response length, status code, or timing — turns authentication from one hard combined guessing problem into two much easier sequential ones: find valid accounts, then brute-force just their passwords. The fix is returning a single, truly generic error message and response shape (same text, same length, same status code, same approximate timing) regardless of which field was actually wrong.

---

[All authentication labs](./README.md) · [Lab 2 →](./lab-02.md)
