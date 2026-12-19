# SQL Injection

**Status: Complete — 18/18 PortSwigger labs, plus the full DVWA Low/Medium/High progression**

SQL injection labs generally fall into three families, worked roughly in this order of difficulty:

1. **UNION-based** — the response visibly reflects query output, so you can `UNION SELECT` your own data into the page directly.
2. **Blind** — no visible output, so you infer data bit-by-bit via conditional responses, conditional errors, or time delays.
3. **Out-of-band (OAST)** — even blind techniques give no signal, so you exfiltrate data via a side channel (DNS/HTTP) to Burp Collaborator.

## Labs

Click into each lab for the payload and why it worked — then use **Next →** at the bottom to keep going.

### Basic / UNION family
1. [SQL injection vulnerability in WHERE clause allowing retrieval of hidden data](./lab-01.md)
2. [SQL injection vulnerability allowing login bypass](./lab-02.md)
3. [SQL injection UNION attack, determining the number of columns returned by the query](./lab-03.md)
4. [SQL injection UNION attack, finding a column containing text](./lab-04.md)
5. [SQL injection UNION attack, retrieving data from other tables](./lab-05.md)
6. [SQL injection UNION attack, retrieving multiple values in a single column](./lab-06.md)
7. [SQL injection attack, querying the database type and version on Oracle](./lab-07.md)
8. [SQL injection attack, querying the database type and version on MySQL and Microsoft](./lab-08.md)
9. [SQL injection attack, listing the database contents on non-Oracle databases](./lab-09.md)
10. [SQL injection attack, listing the database contents on Oracle](./lab-10.md)

### Blind SQL injection
11. [Blind SQL injection with conditional responses](./lab-11.md)
12. [Blind SQL injection with conditional errors](./lab-12.md)
13. [Visible error-based SQL injection](./lab-13.md)
14. [Blind SQL injection with time delays](./lab-14.md)
15. [Blind SQL injection with time delays and information retrieval](./lab-15.md)
16. [Blind SQL injection with out-of-band interaction](./lab-16.md)
17. [Blind SQL injection with out-of-band data exfiltration](./lab-17.md)

### Filter bypass
18. [SQL injection with filter bypass via XML encoding](./lab-18.md)

## Note on labs 1–10

The standard, publicly-documented solution is given for each of these — accurate and matches how the labs are actually solved, but not pulled from a session transcript the way labs 11–18 are (those retain the original debugging detail, including the real extracted passwords).

## Cheat sheet

See [`notes/sql-injection-cheatsheet.md`](../../notes/sql-injection-cheatsheet.md) for the cross-database syntax reference (comments, string concatenation, schema metadata tables, time-delay functions, forced-error tricks) covering MySQL, Oracle, PostgreSQL, and MSSQL.

## Cross-cutting lessons

- A UNION attack can fail for reasons **other than wrong column count** — a data-type mismatch produces the same "didn't work" signal.
- Don't assume a quote-break is always needed — some fields are concatenated into SQL as a bare number/expression.
- **Sanity-check your oracle before trusting it** — test any blind signal with an obviously-true condition first.
