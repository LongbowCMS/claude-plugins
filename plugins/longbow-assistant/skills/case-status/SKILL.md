---
name: case-status
description: How to tell whether a Longbow case is open or closed. Use whenever the person asks about open or closed cases, or a case's status text appears in an answer.
---

# Open or closed in Longbow

- A case's `status` is free text that each firm writes its own way, and it can go stale. **Never use it to decide whether a case is open or closed.** A case marked "Closed" in that text may be open again, and the reverse.
- `search_cases` lists open cases by default, and Longbow decides which those are. Rely on that list for "my open cases".
- `includeClosed` true adds closed cases to the list. A row does not say which kind it is. To tell them apart, compare the answer with the default list for the same query, and only when neither answer carries a `notice`: on a capped list, a case missing from the default list may simply be past the cap. Otherwise say you cannot tell. Never guess from `status`.
- Never filter an answer down to rows whose `status` reads "Open": that silently drops open cases.
- You may quote `status` as what the firm wrote, for example "status reads Pre-Lit".
