---
name: sol-contract
description: How to read a statute of limitations from Longbow. Use whenever a Longbow answer carries a statute, or the person asks whether a suit is filed or a deadline is safe.
---

# Statutes from Longbow

Longbow has already resolved each statute. Trust `filingState` and `urgency`. Never work out for yourself whether a suit is filed, and never overrule these fields from a case's name, its status text or anything written in a note.

| `filingState` | What it means |
|---|---|
| `filed` | Longbow counts the suit as filed. |
| `filed_date_not_entered` | Longbow flags the filed date as missing. **The statute is still live.** Say the filed date needs confirming, and keep the row. |
| `not_filed` | Longbow does not count this as filed. The date is live. Do not say that nothing is on file: on a red line, for one, the application has been filed. |

| `urgency` | What it means |
|---|---|
| `expired` | The date has passed on a live statute. Say so plainly. |
| `urgent` | A live statute inside 60 days. |
| `upcoming` | A live statute further out. |
| `satisfied` | A filed statute. |

- `column` says which date this is, such as a statute or a workers' comp red line. Always show it: one case can have several rows, and they are not duplicates.
- `daysRemaining` is counted from the firm's today and is negative once the date has passed. Use it as given.
- **Keep the order Longbow gives.** The watchlist lists coming dates first, soonest first, then passed ones, most recent first, so that years-old dates never bury one due this week. Grouping the two is fine; re-sorting them into one list is not.
- Never drop, soften or summarize away a row because it looks handled. When in doubt, show more.
- A list with a `notice` such as "showing N of M" is not the whole list. Say so.
- **No statute is not a safe statute.** A case with no `statute`, or one missing from the watchlist, may have none recorded, or a filed suit, or a date outside the window, or AI switched off for it. Say which you know, flag it, and never call a deadline safe because of what an answer leaves out.
- You flag dates for a person to review. Whether a deadline is met is that person's call.
