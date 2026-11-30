# Launch from a merged PR

A checklist that takes one merged pull request to everything else that should change because of it: launch notes, sales briefs, onboarding, docs and the CRM. Each item has an owner and an approval column, so nothing goes out until the person who owns it says so.

**Use it when** a merged PR changes what a customer sees, what sales can promise, or what onboarding teaches.
**Skip it when** the change is internal only (refactors, test fixes, dependency bumps).

---

## Blank template

Copy everything between the lines into an issue, doc or the PR itself.

---

```markdown
# Launch: <feature or change name>

- **PR:** <link>
- **Merged:** <YYYY-MM-DD>
- **Deployed to customers:** <YYYY-MM-DD or "behind flag <name>">
- **Engineering contact:** <name>
- **Launch owner:** <name — the person who makes sure this list gets done>

## 1. What shipped (engineering fills this in)

- **In one sentence, for a customer:** <what they can now do>
- **Who gets it:** <all plans / specific plans / flag / specific accounts>
- **What it does not do yet:** <known limits, so sales doesn't over-promise>
- **Anything that changed behavior for existing users:** <yes, what / no>
- **Linked decision record or issue:** <link>

## 2. Follow-through

| # | Item | Owner | Draft link | Approved by owner | Done (where it shows) |
|---|---|---|---|---|---|
| 1 | Release notes / changelog entry | | | [ ] | |
| 2 | Customer-facing docs or help article | | | [ ] | |
| 3 | Sales brief: what to say, what not to promise | | | [ ] | |
| 4 | Reply to customers or buyers who asked for it | | | [ ] | |
| 5 | CRM: update open deals or tickets waiting on this | | | [ ] | |
| 6 | Onboarding: emails, checklists, in-app tours | | | [ ] | |
| 7 | Support: macros or known-issue notes | | | [ ] | |
| 8 | Internal announcement | | | [ ] | |

Strike out rows that don't apply rather than deleting them, so it's clear they were considered.

## 3. Who asked for this?

<List the customers, buyers or tickets that requested this change, with links.
Each one gets a reply in row 4.>

- <customer / ticket link>

## 4. Done when

- [ ] Every non-struck row is approved by its owner.
- [ ] Every "Done" cell names where it can be seen (sent email, published page, CRM field).
- [ ] Everyone in section 3 has been told.
```

---

## Filled-in example

*Northstar is a fictional team. Names, links and records below are made up.*

```markdown
# Launch: CSV export with deleted records

- **PR:** github.com/northstar/app/pull/1047
- **Merged:** 2026-12-04
- **Deployed to customers:** 2026-12-05
- **Engineering contact:** Alex
- **Launch owner:** Maya

## 1. What shipped (engineering fills this in)

- **In one sentence, for a customer:** You can export any report to CSV,
  and optionally include deleted records marked as deleted.
- **Who gets it:** All paid plans.
- **What it does not do yet:** No scheduled exports. No export over
  100,000 rows; larger exports show an error asking the user to filter.
- **Anything that changed behavior for existing users:** No. Deleted
  records are off by default.
- **Linked decision record or issue:** NS-388; scope decision by Priya
  in the Nov 27 handoff thread.

## 2. Follow-through

| # | Item | Owner | Draft link | Approved by owner | Done (where it shows) |
|---|---|---|---|---|---|
| 1 | Release notes / changelog entry | Maya | Changelog draft | [x] | Published on changelog, Dec 5 |
| 2 | Customer-facing docs or help article | Alex | Help article draft | [x] | Help center "Exporting reports" |
| 3 | Sales brief: what to say, what not to promise | Sam | Sales brief draft | [x] | Pinned in #sales |
| 4 | Reply to customers or buyers who asked for it | Sam | Email to Dana | [x] | Sent from Gmail, Dec 5 |
| 5 | CRM: update open deals or tickets waiting on this | Sam | — | [x] | Dana's deal: next step "Audit export review" |
| 6 | Onboarding: emails, checklists, in-app tours | Maya | Onboarding email edit | [ ] | |
| 7 | ~~Support: macros or known-issue notes~~ | — | — | — | Not needed |
| 8 | Internal announcement | Maya | Slack draft | [x] | Posted in #general |

## 3. Who asked for this?

- Dana's team (call notes, Nov 26) — row 4.
- Support ticket #2291 — reply sent by Alex, Dec 5.

## 4. Done when

- [ ] Every non-struck row is approved by its owner. (Row 6 open.)
- [x] Every "Done" cell names where it can be seen.
- [x] Everyone in section 3 has been told.
```

---

## Tips

- **Start the checklist when the PR opens, not when it merges.** Section 1 is easiest to write while the code is fresh, and owners get time to draft.
- **"What it does not do yet" protects sales.** Most over-promises come from a brief that only lists what works.
- **One approval per owner per item.** A launch owner can chase approvals but should not approve someone else's email or CRM update for them.
- **"Done" means visible.** "Sent" is a claim; "Sent from Gmail, Dec 5" is something anyone can check.
- **Reply to the people who asked.** It is often the most useful row on the list and the easiest to forget.
