# Recurring Mistakes Worth Watching For

Self-corrected every time with a nudge, but recurring enough across many labs to be worth naming explicitly. If you keep making one of these, it's not a sign you're bad at this — it's a sign to add a deliberate check for it to your own workflow.

## Payload construction

- Typos in keywords under pressure (`UNOIN`, etc.)
- Quoting a column name as a string literal instead of referencing it bare, and the reverse
- Swapping which side of `WHERE x = 'y'` is the column vs. the value
- Forgetting the quote-break prefix or trailing comment on an injection payload
- Unbalanced quotes in nested conditional expressions
- Missing commas in function argument lists
- Forgetting the `?param=` connector when hand-building a URL with a query parameter
- Leaving a function call's parenthesis unclosed
- Simple typos in event handler names (`oneerror` instead of `onerror`)
- Unclosed tags when writing a payload quickly
- Leaving a template placeholder (`YOUR-LAB-ID`, `$top_value`, etc.) un-replaced when copy-adapting a template

## Conceptual mix-ups

- **Conflating sink/context types** — trying a `javascript:` URI trick inside a JS-string-literal sink (where no URL is being parsed at all), or treating a string argument to `Function()`/`constructor.constructor()` as if it were a function *name* to call rather than literal code to execute
- **Retyping surrounding code structure instead of supplying only the gap-filling value** — e.g. writing out the whole `<a href="...">...</a>` tag into a form field, or rewriting `var x = '...'` instead of just closing the string and adding a new statement
- Assuming a quote-break is needed when a field is actually a bare numeric/attribute expression
- Assuming a UNION failure means wrong column count when it can also mean a data-type mismatch
- Assuming any event-handler attribute will fire regardless of whether its triggering condition actually occurs
- Trusting a guessed parameter name instead of checking the page's actual raw source
- Testing a payload on the wrong page (e.g. a site's homepage instead of the individual product page where the actual feature lives)
- Assuming a double-quote breakout will work without first checking whether the app's template actually uses single quotes for that attribute
- Not assuming the field named in a lab's/target's description is necessarily the vulnerable one — check other submitted fields too if the expected sink doesn't turn up where expected

## Process / environment

- Carrying assumptions from a previous lab instance into a fresh one without re-verifying (coordinates, filters, parameter names — all per-instance, not universal)
- Checking only the HTTP status code instead of the actual response body
- Missing/mistyped special characters due to keyboard layout quirks in a VM — have a fallback (DevTools console) ready
- Navigating directly to a malformed URL with a payload as a path parameter instead of using the actual form/feature the flow intends
- Grabbing the wrong "copy to clipboard" button on a reference page and not noticing the copied content was the wrong shape until results looked meaningless
- **A long run of consistent negative results can mean you're testing the wrong target instance**, not that the technique is wrong — e.g. working across two browser tabs/accounts without realizing a lab ID quietly differs between them
- A clearly-successful request (right status code, right response) with no observed effect can mean the "new" value you're setting is identical to the current one — some grading/logging only fires on an actual change
