# Decision record

A lightweight record of one decision: what was chosen, who chose it, what it rests on, and when to look at it again.

**Use it when** a call affects someone besides you, or when someone is likely to ask "why did we do it this way?" later.
**Skip it when** the decision is easy to reverse and only touches your own work.

Keep it to one screen. If it grows past that, it is probably two decisions.

---

## Blank template

Copy everything between the lines.

---

```markdown
# Decision: <short name of the decision>

- **Owner:** <one person who makes the call>
- **Date decided:** <YYYY-MM-DD>
- **Status:** Proposed | Decided | Revisited | Replaced by <link>

## The decision

<One or two sentences. Write it so someone outside the thread understands it.>

## Options considered

| Option | For | Against |
|---|---|---|
| A. <option> | <why it could work> | <cost, risk or trade-off> |
| B. <option> | | |
| C. Do nothing / wait | | |

## Evidence

<Link the source, not a summary of it. One line each on what it shows.>

- <link>: <what it shows>
- <link>: <what it shows>

## The reason

<Why this option over the others. This is the part people will need in six months.>

## Who it affects

| Person or team | How it affects them | Told? |
|---|---|---|
| <name> | <effect> | Yes / Not yet |

## Revisit trigger

<A condition, not just a date. "If X happens, look at this again.">

## Follow-through

- [ ] <next step> — owner: <name>
- [ ] <next step> — owner: <name>
```

---

## Filled-in example

*Northstar is a fictional team. Names, links and records below are made up.*

```markdown
# Decision: Move the database migration from Dec 9 to Jan 13

- **Owner:** Rina (CTO)
- **Date decided:** 2026-11-30
- **Status:** Decided

## The decision

We move the Postgres migration from December 9 to January 13, after the
three customer trials that run through early January end.

## Options considered

| Option | For | Against |
|---|---|---|
| A. Keep Dec 9 | Unblocks the reporting work two weeks sooner | Lands in the middle of three active trials; any downtime is seen by buyers deciding whether to buy |
| B. Move to Jan 13 | No trials running; full team back from holidays | Reporting work waits five more weeks |
| C. Migrate trial accounts last | Keeps Dec 9 for everyone else | Two code paths for a month; more for Alex to test |

## Evidence

- CRM view "Active trials": three trials end between Jan 5 and Jan 9.
- Slack thread with Sam: Dana's team is running their evaluation on the
  reporting dashboard that the migration touches.
- Migration plan doc: estimated 20 minutes of read-only mode.
- Linear issue NS-412: the reporting work that depends on the migration.

## The reason

A short read-only window is acceptable for a customer, but not during a
trial where the buyer is judging reliability. Option C would avoid that,
but it doubles the testing for one developer. Five weeks of delay on
reporting costs less than the risk to three open deals.

## Who it affects

| Person or team | How it affects them | Told? |
|---|---|---|
| Alex | Reporting work (NS-412) moves to January | Yes |
| Sam | Can tell trial buyers there is no planned downtime | Yes |
| Maya | January onboarding emails mention the new reporting date | Not yet |

## Revisit trigger

If a trial is extended past January 9, or a new trial starts before
January 13, Rina looks at the date again.

## Follow-through

- [x] Update NS-412 target date — owner: Alex
- [ ] Note "no planned downtime" in the three trial threads — owner: Sam
- [ ] Update January onboarding schedule — owner: Maya
```

---

## Tips

- **One owner.** "Engineering" is not an owner. A name is.
- **"Do nothing" is an option.** Writing it down shows you considered waiting.
- **Link, don't paste.** A link keeps the evidence current and lets the reader check it.
- **Replace, don't edit.** When a decision changes, write a new record and set the old one's status to "Replaced by <link>". The history is the useful part.
