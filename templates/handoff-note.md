# Handoff note

A short note that hands a decision or a task to the person who owns it, with the evidence attached, so they can act instead of asking follow-up questions.

**Use it when** you found something that changes someone else's work, or a call that is not yours to make.
**The goal:** the owner can decide from the note alone. If they have to come back and ask "where did this come from?", the note was missing something.

---

## Blank template

Copy everything between the lines. It works as a Slack message, a Linear issue or an email.

---

```markdown
**For:** <owner's name> — <their call: what they decide or own>
**From:** <your name>
**Needed by:** <date, and what happens if it slips>

**What I found**
<One or two sentences. The fact, not your opinion of it yet.>

**Why it's your call**
<Which part of their area it touches: scope, pricing, schedule, a customer promise.>

**Evidence**
- <link>: <what it shows>
- <link>: <what it shows>

**Options as I see them**
1. <option> — <trade-off>
2. <option> — <trade-off>

**My suggestion (optional)**
<What you would do, and why. Leave blank if you don't have a view.>

**What I'll do in the meantime**
<Keep going on X / pause Y / nothing changes on my side.>

**What I need back**
<A yes/no, a choice between options, or a short answer to one question.>
```

---

## Filled-in example

*Northstar is a fictional team. Names, links and records below are made up.*

Alex, a developer, is building CSV export. While reading the buyer's call notes, he finds a request that would change the scope. Scope is Priya's call, so he hands it to her instead of guessing or waiting.

```markdown
**For:** Priya — scope for CSV export (NS-388)
**From:** Alex
**Needed by:** Thursday. I'm writing the export format then; changing it
after that means redoing the tests.

**What I found**
Dana's team needs the export to include deleted records, marked as deleted,
for their audit process. NS-388 says "active records only."

**Why it's your call**
It changes what the feature includes, and it may be something other
customers would want too.

**Evidence**
- Call notes, Nov 26 (Sam): "Audit needs a full history, including
  removed rows."
- NS-388 spec: "Export active records only."
- Support ticket #2291: a different customer asked how to recover a
  deleted record's history.

**Options as I see them**
1. Keep active-only — ships Friday as planned; Dana's audit need stays open.
2. Add a "include deleted" checkbox — about one extra day; covers Dana and
   possibly ticket #2291.
3. Export deleted records by default — same effort as 2, but changes the
   file for everyone.

**My suggestion (optional)**
Option 2. It's opt-in, so it doesn't surprise existing users.

**What I'll do in the meantime**
Keep building the active-records path, which all three options need.

**What I need back**
Pick 1, 2 or 3.
```

---

## Checklist before you send

- [ ] The note names one owner, not a channel or a team.
- [ ] Every claim has a link the owner can open.
- [ ] The deadline says what happens if it slips.
- [ ] The question at the end can be answered in one line.
- [ ] You said what you will keep doing, so the owner knows nothing is blocked on them unless it is.

## Tips

- **Hand off early.** A note sent while the choice is still open costs the owner minutes. The same note after the work shipped costs a rework.
- **Facts first, opinion second.** Keep "What I found" free of your suggestion so the owner can judge it on its own.
- **One decision per note.** Two questions in one note usually get one answer.
- **Close the loop.** When the owner decides, add the decision to a [decision record](decision-record.md) and link the note.
