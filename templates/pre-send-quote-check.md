# Pre-send quote check

A checklist to run before you send a buyer a price, a discount, a contract term or a technical claim. Each check asks: does this match the source, and is it mine to promise?

**Use it when** the message contains a number, a date, a limit, a compliance or security statement, or the words "yes, we support that."
**Why:** a buyer treats what you send as a commitment. Correcting a quote after it was sent costs more trust than checking it before.

---

## Blank template

Copy everything between the lines and fill it in next to your draft.

---

```markdown
# Quote check: <buyer / deal name>

- **Draft:** <link to the email or doc>
- **Sender:** <name>
- **Date:** <YYYY-MM-DD>

## Prices and terms

| Claim in the draft | Source (link) | Matches? | Mine to promise? |
|---|---|---|---|
| <e.g. per-seat price> | <pricing page / billing tool> | Yes / No | Yes / Needs <owner> |
| <e.g. minimum seats> | | | |
| <e.g. discount> | | | |
| <e.g. contract length, payment terms> | | | |

- [ ] Prices match the current pricing source, not an old deck or a past email.
- [ ] Minimums, billing period and currency are stated.
- [ ] Any discount or exception has the approval of whoever owns exceptions, linked.
- [ ] The quote says how long it is valid.

## Technical claims

| Claim in the draft | Source (link) | Shipped, or planned? | Mine to promise? |
|---|---|---|---|
| <e.g. "supports SSO with Okta"> | <docs / merged PR / release notes> | Shipped / Planned / Unknown | Yes / Needs <owner> |
| | | | |

- [ ] Every "we support X" points to shipped behavior: docs, a merged PR or a release note.
- [ ] Anything planned is written as planned, with no date unless the owner gave one.
- [ ] Limits are stated (row counts, rate limits, regions, plan restrictions).
- [ ] Security and compliance statements match what the company has published. No certification is implied that the company does not hold.

## Before you press send

- [ ] Re-read the draft as the buyer: is anything ambiguous?
- [ ] Anything marked "Needs <owner>" has been approved, or removed from the draft.
- [ ] The CRM will show what was sent and the next step.
```

---

## Filled-in example

*Northstar is a fictional team. Names, prices, links and records below are made up.*

Sam is writing to Dana, a buyer, with a price for 12 seats and an answer to her question about exports.

```markdown
# Quote check: Dana — annual plan

- **Draft:** Gmail draft "Northstar pricing and export details"
- **Sender:** Sam
- **Date:** 2026-12-06

## Prices and terms

| Claim in the draft | Source (link) | Matches? | Mine to promise? |
|---|---|---|---|
| $40 per seat per month, billed annually | Pricing page | Yes | Yes |
| 12 seats | Dana's email, Dec 3 | Yes | Yes |
| Minimum 10 seats on annual | Billing tool plan settings | Yes | Yes |
| 15% discount | — | No source | Needs Rina |
| Quote valid 30 days | Sales playbook | Yes | Yes |

- [x] Prices match the current pricing source, not an old deck or a past email.
- [x] Minimums, billing period and currency are stated.
- [ ] Any discount or exception has the approval of whoever owns exceptions, linked.
      → Sent a handoff note to Rina. Removed the 15% line until she answers.
- [x] The quote says how long it is valid.

## Technical claims

| Claim in the draft | Source (link) | Shipped, or planned? | Mine to promise? |
|---|---|---|---|
| CSV export includes deleted records (optional) | PR #1047, help article | Shipped | Yes |
| Export up to 100,000 rows | Help article "Exporting reports" | Shipped | Yes |
| Scheduled exports "early next year" | Roadmap doc | Planned, no date | Needs Priya |

- [x] Every "we support X" points to shipped behavior: docs, a merged PR or a release note.
- [ ] Anything planned is written as planned, with no date unless the owner gave one.
      → Changed "early next year" to "on our roadmap; I'll confirm timing
        with our product lead." Asked Priya.
- [x] Limits are stated (row counts, rate limits, regions, plan restrictions).
- [x] Security and compliance statements match what the company has published.

## Before you press send

- [x] Re-read the draft as the buyer: is anything ambiguous?
- [x] Anything marked "Needs <owner>" has been approved, or removed from the draft.
- [x] The CRM will show what was sent and the next step.
```

---

## Tips

- **Check against the source, not your memory.** Prices, limits and plan rules change. The pricing page or billing tool is the source; last month's deck is not.
- **"Planned" is not "supported."** If it isn't in a merged PR or release note, say it is planned.
- **Remove, then ask.** If a line needs someone else's approval, take it out and send the rest. Don't hold the whole email for one line.
- **Ask engineering for judgment, not lookups.** "Does the export include deleted records?" is in the help article. "Could we support a 500,000-row export for this buyer?" is a question for engineering.
