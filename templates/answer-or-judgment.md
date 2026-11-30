# Answer or judgment?

A one-page triage for the moment before you message a teammate. Is this a question whose answer already exists somewhere, or one that needs someone's judgment?

**Why it matters:** in a small team, the same few people get asked the same questions. Each interruption is small; together they make those people the queue every decision waits in. Questions that need their judgment should still go to them. Questions with a written answer should not.

---

## The triage

Answer the four questions in order. Stop at the first "yes."

| # | Question | If yes |
|---|---|---|
| 1 | **Has this been decided before?** Is there a decision record, spec, Linear issue, PR description or Slack thread that settles it? | It's an **answer**. Find it, link it, move on. |
| 2 | **Is it a fact that lives in a system?** A price in the billing tool, a limit in the docs, a date in the CRM, behavior in the code? | It's an **answer**. Look it up at the source. |
| 3 | **Does the answer depend on a trade-off nobody has made yet?** Scope, priority, a customer exception, a promise to a buyer? | It's **judgment**. Send a [handoff note](handoff-note.md) to the owner. |
| 4 | **Would two reasonable people on the team answer it differently?** | It's **judgment**. Same as above. |

If none of the four applies, it is probably an answer that hasn't been written down. Ask, then write the answer where the next person will find it.

## Before you ask: the 5-minute search

- [ ] Searched Slack for the key term (the customer name, feature name or error).
- [ ] Checked the spec or Linear issue for the work.
- [ ] Checked the PR or commit that last touched the code.
- [ ] Checked the CRM record or call notes if a buyer is involved.
- [ ] Checked the decision records folder.

If you found it, link it in your work. If you didn't, ask, and say where you looked. "I checked NS-388 and the Nov 26 call notes and didn't find it" saves the other person from searching the same places.

---

## Examples

*Northstar is a fictional team. Names and details below are made up.*

| Question | Answer or judgment? | Why | What to do |
|---|---|---|---|
| Sam: "What's our minimum seat count for the annual plan?" | **Answer** | It's a billing rule; it lives in the pricing page and billing tool. | Check the billing tool. Don't ask Rina. |
| Alex: "Why did we pick Postgres over a hosted document store?" | **Answer** | It was decided; there is a decision record. | Read the record. Ask only if the reason no longer seems to hold. |
| Maya: "Did the new SSO setting ship in this week's release?" | **Answer** | The merged PR and release notes say. | Check the release or the merged PR. |
| Sam: "Can we give Dana's team a 60-day trial instead of 30?" | **Judgment** | It's an exception to a policy. Someone owns that trade-off. | Handoff note to whoever owns pricing exceptions, with the deal context linked. |
| Alex: "Dana's team wants deleted records in the export. Do we include them?" | **Judgment** | It changes scope. Priya owns scope. | Handoff note to Priya with the call notes and the spec linked. |
| Maya: "Should onboarding lead with reporting or with SSO for January sign-ups?" | **Judgment** | Two reasonable people could disagree; it depends on goals. | Bring the evidence to whoever owns onboarding priorities (here, Maya herself) and decide. |
| Rina: "Will a December migration affect any trials?" | **Answer, then judgment** | Which trials are active is a fact in the CRM. Whether to move the date is a call. | Look up the trials first, then make the call with that evidence in hand. |

The last row is common: most decisions start with a few answers and end with one judgment. Get the answers yourself so the judgment conversation is short.

---

## Blank template

Copy this into the top of a message or issue when you are not sure.

```markdown
**My question:** <one sentence>

**Where I looked:**
- <source>: <what I found or didn't>

**Triage:**
- Decided before? <yes, link / no>
- Fact in a system? <yes, which / no>
- Needs a trade-off nobody has made? <yes, which / no>

**So this is:** Answer (I'll look it up) | Judgment (going to <owner>)
```

### Filled-in example

```markdown
**My question:** Can Northstar offer Dana's team a 60-day trial?

**Where I looked:**
- Pricing page: trials are 30 days.
- Decision records: nothing on trial extensions.
- Slack search "trial extension": one thread from August, no decision.

**Triage:**
- Decided before? No.
- Fact in a system? The 30-day default is; an exception isn't.
- Needs a trade-off nobody has made? Yes — trial length vs. deal size.

**So this is:** Judgment — going to Rina, who owns pricing exceptions.
```
