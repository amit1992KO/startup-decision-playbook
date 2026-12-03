# Startup Decision Playbook

Templates for teams of 5–20 that move fast but still wait on decisions.

A small team can now go from a buyer call to a working demo in an afternoon. The slow part is rarely the work itself. It is the decision in the middle: who owns it, what evidence it rests on, and whether the person doing the work already has what they need or has to wait for someone else.

This playbook is five plain Markdown templates for that middle part. Each one is short enough to fill in during the work, not after it.

## Who it's for

- Startup teams of roughly 5–20 people where people own more than their title.
- Developers who also decide what to build.
- Salespeople who answer a buyer's technical questions without a sales engineer.
- Product and go-to-market leads who need engineering changes before the plan is final.
- Founders who notice that work ships in hours but the decision behind it waited a week.

If your company has a dedicated process team, formal RFCs and a change board, you probably have something heavier already. These templates are meant for teams that have nothing written down yet, or something too heavy to use.

## Table of contents

| Template | Use it when | Time to fill in |
|---|---|---|
| [Decision record](templates/decision-record.md) | You made a call others will need to understand later | 5–10 minutes |
| [Handoff note](templates/handoff-note.md) | A decision or task belongs to someone else and you want them to act, not ask | 5 minutes |
| [Answer or judgment?](templates/answer-or-judgment.md) | You are about to ask a teammate something and want to know if you need to | 1–2 minutes |
| [Launch from a merged PR](templates/launch-from-merged-pr.md) | Something shipped and sales, onboarding and launch notes need to catch up | 15–30 minutes |
| [Pre-send quote check](templates/pre-send-quote-check.md) | You are about to send a buyer a price or a technical claim | 5 minutes |

Every template has a blank version to copy and a filled-in example from a fictional team, Northstar.

### The fictional team in the examples

Northstar is made up. The people in it are used only to make the examples concrete.

| Person | Role |
|---|---|
| Rina | CTO |
| Alex | Developer who also decides what to build |
| Priya | Owns product scope |
| Sam | Sales, including technical questions |
| Maya | Go-to-market and onboarding |
| Dana | A buyer evaluating Northstar |

## How to use the templates

The templates are plain Markdown with no plugins or special syntax, so they paste cleanly into most tools.

### Notion

1. Create a database called "Decisions" (or "Handoffs", "Launches").
2. Click the arrow next to the database's "New" button, choose "New template", and paste the blank section of the template.
3. Turn the top fields (Owner, Date, Status, Revisit trigger) into database properties so you can filter by owner or by "revisit due."

### Google Docs

1. Paste the blank section into a new doc. Docs converts Markdown headings and lists when you use Edit → Paste from Markdown (enable it under Tools → Preferences → "Enable Markdown").
2. Save it in a shared folder and use File → Make a copy for each new decision.
3. Name copies with a date prefix (`2026-11-30 Migration date`) so the folder sorts by time.

### GitHub

1. Copy the `templates/` folder into your repo, for example under `docs/decisions/`.
2. Save each filled record as its own file: `docs/decisions/2026-11-30-migration-date.md`.
3. Link the record from the pull request that carries the decision out. Reviewers then see the reason next to the code.
4. Optional: put `launch-from-merged-pr.md` in `.github/ISSUE_TEMPLATE/` so a launch checklist is one click from a merged PR.

### Linear

1. In Settings → Templates, create an issue template and paste the blank section into the description.
2. Use a label such as `decision` or `launch` so these issues are easy to find later.
3. For a handoff, assign the issue to the person who owns the call, not the person who raised it.

### Anywhere else

Slack canvases, Confluence, Coda and plain text files all work. The fields matter more than the tool. If a tool makes the template slower to fill in than to skip, use a simpler tool.

## Principles behind the templates

- **Name the owner.** A decision with no owner waits until someone notices.
- **Link the evidence.** A link to the support ticket, call note or commit beats a summary of it.
- **Write the reason, not just the outcome.** Six months from now, the reason is the part people need.
- **Ask for judgment, not for answers that already exist.** If the answer is written down somewhere, find it first. Save your teammates for the calls that need them.
- **The owner approves what goes out.** Prepared messages, CRM updates and launch notes wait for the person who owns them.
- **Say when to look again.** A revisit trigger ("if a second customer asks for this") is more useful than a calendar date.

## Further reading

Longer articles on the same ideas, from the Asymmetry blog:

- [Why decisions take so long at startups (and how to fix it)](https://www.amtry.app/blog/why-startup-decisions-wait)
- [Product decisions from customer feedback at a small startup](https://www.amtry.app/blog/product-decisions-from-buyer-evidence)
- [Engineers deciding what to build should start with buyer evidence](https://www.amtry.app/blog/engineers-who-decide-what-to-build)
- [How to run technical sales without a sales engineer at a startup](https://www.amtry.app/blog/technical-sales-without-a-sales-engineer)
- [How to keep sales and marketing in sync with engineering releases](https://www.amtry.app/blog/launch-what-shipped)
- [How to use Claude or ChatGPT with company knowledge, safely](https://www.amtry.app/blog/company-knowledge-on-your-own-ai-plan)
- [AI enterprise search vs in-workflow assistant for startups](https://www.amtry.app/blog/enterprise-search-vs-in-flow-help)
- [How to stop being the decision bottleneck at your startup](https://www.amtry.app/blog/founder-decision-bottleneck)
- [ChatGPT Team vs a company memory: what does each know about your company?](https://www.amtry.app/blog/chatgpt-team-vs-company-memory)
- [Glean alternatives for a 15-person startup: what to check first](https://www.amtry.app/blog/glean-alternatives-small-startup)

## Contributing

Improvements, new examples and translations are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[CC BY 4.0](LICENSE). Use, adapt and share the templates, including commercially, with attribution.

---

Maintained by the team behind [Asymmetry](https://www.amtry.app), a Mac app that brings what your company already knows into the apps where you work.
