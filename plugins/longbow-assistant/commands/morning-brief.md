---
description: Today's hearings and events, statutes due inside 90 days or already passed, your overdue tasks, and clients gone quiet, from Longbow
---

Longbow tools: who_am_i, calendar_range, sol_watchlist, client_contact_recency

Give the person their morning brief from Longbow, in this order. This command changes nothing in the case file.

1. **Who.** Call `who_am_i`. If `aiTermsAccepted` is false, say the AI terms have not been accepted, give the `acceptAiTermsAt` address, and stop.
2. **Today.** Call `calendar_range` with no dates. The answer's `from` is the firm's today. List the events dated that day, soonest first, with the time, the case and the location. If `repeatingSeriesNotListed` is above zero, say that many repeating series are not listed, so today's list may be incomplete. An event or task whose `aiStatus` is "held_for_review" had its title (and an event its location) kept back by Longbow's check for specially protected medical records: list it by its time, its kind when Longbow gives one, and its case as "(held back for review; read it in Longbow)", and never guess the text or look for it another way.
3. **Statutes.** Call `sol_watchlist` with `withinDays` 90. List every row in the order Longbow gives, with `column`, the date, the days remaining and the urgency exactly as the tool gives them. The list has no lower limit, so it includes dates long past. Follow the `sol-contract` skill. Leave nothing out.
4. **Overdue work.** Use the `tasks` in the `calendar_range` answer from step 2. List the ones whose `overdue` is true, then the rest as due this week, in the order Longbow gives, with the description, the due date and the case; a task whose `aiStatus` is "held_for_review" is listed by its due date and case as "(held back for review; read it in Longbow)", never with a guessed description. The tasks are the person's own, and `calendar_range` carries them whatever dates were asked for.
5. **Clients gone quiet.** Call `client_contact_recency` and list the cases in the order Longbow gives, with the client, the last contact date and the days since. A client with no last contact date has no logged contact at all, so say that rather than a number. `daysSinceActivity` is not contact with the client, so never present it as client contact.

Rules for the whole brief:

- Use the person's own scope. Ask for `scope` "firm" only when they ask for the whole firm, and pass on the refusal if they do not have firm-wide access. `calendar_range` has no firm scope, so in a whole-firm brief say the calendar and task sections are still only this person's.
- Show the answer's `disclaimer` sentence at the top, as the `drafting-style` skill says.
- When an answer carries a `notice` such as "showing N of M", repeat it under that section, so a capped list never reads as complete.
- A refusal is a fixed sentence. Pass it on as written, under the section it stops, and carry on with the other sections.
