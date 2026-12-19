# SQL Injection

**Status: Complete — 18/18 PortSwigger labs, plus the full DVWA Low/Medium/High progression**

## Methodology

SQL injection labs generally fall into three families, worked roughly in this order of difficulty:

1. **UNION-based** — the response visibly reflects query output, so you can `UNION SELECT` your own data into the page directly.
2. **Blind** — no visible output, so you infer data bit-by-bit via conditional responses, conditional errors, or time delays.
3. **Out-of-band (OAST)** — even blind techniques give no signal, so you exfiltrate data via a side channel (DNS/HTTP) to Burp Collaborator.

## UNION attacks (10/10 labs)

The standard workflow for any UNION injection:

1. **Determine the number of columns** the original query returns — `ORDER BY 1,2,3...` until an error, or `UNION SELECT NULL,NULL,...` incrementing until it stops erroring.
2. **Find which columns reflect into the response** — swap each `NULL` for a marker string one at a time.
3. **Determine the database type** — version/banner queries differ per engine (see the cross-DB cheat sheet in [`notes/sql-injection-cheatsheet.md`](../../notes/sql-injection-cheatsheet.md)).
4. **Extract real data** — swap the reflecting column(s) for the real query, e.g. `UNION SELECT username, password FROM users`.

Key lessons that generalized across labs:
- A UNION attack can fail for reasons **other than wrong column count** — a data type mismatch (injecting a number into a text column, or vice versa) produces the same "didn't work" signal. If column-count guessing isn't resolving it, try a string literal instead of a number/NULL.
- Don't assume a quote-break is always needed — some fields are concatenated into SQL as a bare number/expression. Try `value AND 1=1` / `value AND 1=2` without any quote first.

## Blind SQL injection (7/7 labs)

| Technique | Signal used |
|---|---|
| Conditional responses | A visible difference in the page (e.g. "Welcome back" vs nothing) between a true and false condition |
| Conditional errors | A forced DB error (e.g. divide-by-zero inside a `CASE WHEN`) only on the true branch |
| Visible error-based | The error message itself leaks data (e.g. via `CAST` failing on extracted data) |
| Time delays | `pg_sleep()`/`WAITFOR DELAY`/`SLEEP()` only on the true branch, measured via response time |
| Time delays + info retrieval | Same, but bit-by-bit extracting a real value |
| Out-of-band interaction | A forced DNS lookup (e.g. via an XXE-like subquery) to Burp Collaborator, fired regardless of any visible response |
| Out-of-band exfiltration | The extracted data itself becomes **part of the DNS hostname** that gets looked up, e.g. via Oracle's `||` string concatenation building `<data>.<collaborator-id>.oastify.com` |

Core lesson: **sanity-check your oracle before trusting it.** Before relying on any blind signal, test it once with an obviously-true condition first to confirm the technique actually works — a silently-failing payload can look exactly like a legitimate "false" result.

## Filter bypass (1/1 lab)

**"SQL injection with filter bypass via XML encoding"** — a WAF blocked SQL keywords directly, bypassed using Burp's Hackvertor extension to XML-entity-encode the payload (`dec_entities` tag). Combined with: bare numeric injection (no quote-break needed), recognizing a UNION failure as a data-type mismatch (not column count) rather than a wrong-column-count, and the final working payload:

```sql
1 UNION SELECT username || '~' || password FROM users
```

**Lesson for manual WAF-bypass encoding:** use a dedicated tool (Hackvertor) instead of hand-typing XML/HTML entities — hand-encoding is slow and error-prone.

## Cheat sheet

See [`notes/sql-injection-cheatsheet.md`](../../notes/sql-injection-cheatsheet.md) for the cross-database syntax reference (comments, string concatenation, schema metadata tables, time-delay functions, forced-error tricks) covering MySQL, Oracle, PostgreSQL, and MSSQL.
