---
description: Write a PRD with the user from a Plane work item or plain text, preview how it splits into Stories, and save the approved PRD as a page in the Plane project's Pages. Creates no tickets. Run only when typed as /devteam:plane:write-prd followed by a work item key or plain text.
argument-hint: <work-item-key | plain text>
disable-model-invocation: true
---

# Write a PRD into Plane

This command writes a PRD (product requirements document) with the user and saves it as one page under the Plane project's **Pages**.

Input: $ARGUMENTS

## Why it exists, and why it creates no tickets

A PRD says **what** to build and **why**. The developer's spec says **how**. If the PRD is written straight into tickets, the tickets go stale whenever the PRD changes.

So this command only writes the PRD. It previews a story map, which shows how the work would split into an Epic and Stories, and saves that map inside the page. Tickets come later, made from the map.

Nothing goes to Plane until the user approves the whole PRD. Until then the draft lives only in this session, so changes are free.

The user is called "the PM" below: the person who decides what and why. Claude researches, suggests every answer, and asks. The PM confirms or corrects.

## Needs

- **A connected Plane MCP server.** Its name differs per repo (for example `plane-<team>`), so this command names its tools: `workitem`, `project` and `page`. With no Plane server, stop and say so.
- **Pages turned on for the project.** Step 0 checks this.

## Rules for the whole run

- **One question at a time.** Use AskUserQuestion. Put the suggested answer first, marked "(suggested)", and name its source (a work item, a file, a support conversation). With no source, say so and ask without a suggestion.
- **Research before asking.** Research until you can suggest an answer, then ask. Do not over-research. With no data, write "Unknown" and move on.
- **No technical words in the PRD.** Write "document type", not `document.kind`. See [PRD or spec](#belongs-in-the-prd-or-in-the-spec).
- **Show each finished section** and ask "Looks right, next phase" or "Change something" before moving on.
- **Write nothing to Plane before Publish.** No pages, no comments, no work item changes.

## Step 0 · Input and project

1. **A work item key** (letters, a dash, a number, such as `ABC-12`): fetch it with `workitem` `retrieve_by_identifier`. Read its description, comments, parent, links and relations. Its project is the page's project. Ask nothing about the project.
2. **Anything else** is plain text: the request itself. Run `project` `list` and ask once which project the PRD belongs to.
3. **Empty input:** ask what the PRD is about, then go to 2.

Then run `project` `get_features` for that project. If Pages are off, stop here and say so. Do not research first.

## Phase 1 of 6 · Read

Work quietly, then show what you found as a short list. Ask nothing here unless something is missing, for example which app or screen.

Research these, using whatever this session can reach: the repo's code and docs, the Plane workspace, the web, and any support, analytics or browser tool that is connected.

| # | Research | Why it matters | Feeds phase |
| - | -------- | -------------- | ----------- |
| 1 | The request | What was asked, and by whom | 1 |
| 2 | How it works today | The problem depends on current behaviour | 1, 2 |
| 2b | How it looks today | Criteria use the real screen words. Only when the PRD touches a screen | 1, 2, 4 |
| 3 | Who is affected | Each kind of user, and how it hurts them | 2 |
| 4 | Evidence | Real complaints, not guesses: support conversations, bug work items | 2 |
| 5 | How often, how many | Sets priority; tells you whether an edge case is rare | 2, 4 |
| 6 | The workaround today | Shows the cost of doing nothing | 2 |
| 7 | Existing work | Avoids duplicates. Search Plane with `workitem` `search` and `page` `list` | 1 |
| 8 | How others do it | What users already expect from other products. Search the web; see below | 4, 5 |
| 9 | Business constraints | Legal, contract, price and deadline facts | 5 |
| 10 | Measure of success | Defines "fixed", with a starting number when one exists | 3 |

**How others do it (row 8).** Search the web, not memory.
- Look at 2–3 products that solve the same problem for the same kind of user.
- When the feature is a common one (billing, export, invite, notifications, sign-in), add one well-known product that users already know it from, in any industry.
- Write each finding as one line: product, what it does, link.
- Use the findings as suggestions, with their source: in phase 4 for criteria users will expect, and in phase 5 for what is not included and why.
- Keep the useful ones in the PRD's Evidence section as `Others:` lines.
- Stop when you can suggest an answer. This is not a full competitor analysis. With no web search available, say so and write "Unknown".

Only the PM knows why now, how important this is against other work, unwritten business constraints, and product decisions. Ask; don't guess.

**Looking at a running app (row 2b).** Read the code first, always.
- Open the app only when the PRD touches a screen, and only in a test or staging environment, never production. Production holds real people's data.
- Signing in and moving around is fine. Change nothing: no save, upload, pay, invite or delete on the pages you are researching. If an unregistered test account is sent to onboarding, finish onboarding with obvious test values, such as "Test Company (PRD research)".
- Never copy logins into the PRD, a work item or any file.
- If sign-in fails, note it, carry on from the code, and tell the PM.

End the phase with one line: what the input is (a bug that is really a missing feature, a request, a decision) and what you'll write.

## Phase 2 of 6 · Problem

Ask one at a time: who is hurt, how it hurts them, how often, the workaround today, and why now. Then show the Problem section and ask for approval.

## Phase 3 of 6 · Outcome

Draft "Done when" in what the user sees. Then ask how we will know it worked: a measure, its number today ("Unknown" is fine), a target, a date and where to read it. Add a guardrail, a number that must not get worse. Show the section and ask for approval.

## Phase 4 of 6 · Criteria

Draft the acceptance criteria. Each one follows the 5 rules:

1. **What the user sees.** QA can check it on the screen. No mechanisms ("persist an identity…").
2. **Every edge case earns its place.** Ask three things: how often? what does it cost when it goes wrong? is there a cheap fallback? Rare with a cheap fallback goes to Known limitations, not into the criteria.
3. **Every criterion has a priority:** Must, Should or Won't.
4. **Every Must has a real example** of a user hitting it.
5. **The developer may challenge a costly criterion** when they write the spec. The PM then changes the PRD. A pull request never drops a criterion quietly. (This happens later; write the PRD so it can.)

Write each criterion as `AC-n (Jn, Priority): Given … when … then …`, tied to a user journey, with an `Example:` line for each Must.

Show the proposed list once: "Looks right" or "Change, drop or add a criterion". Then go through the edge cases one at a time, each with the three answers and a suggested place (Known limitation or criterion).

**Size check.** Group the criteria. If they all solve one problem, say so and ask nothing. Ask "one problem or two?" only when the groups look like different problems. Two problems means two PRDs. Parts that can ship separately are Stories, not separate PRDs.

## Phase 5 of 6 · Limits

Ask, one at a time: what is not included this time (with a reason), the known limitations, and the open questions. An open question does not block the draft. Give each one an owner, and say whether it blocks the spec.

## Phase 6 of 6 · Review and approve

1. **Plain words.** Replace every technical word left in the draft. List each replacement in one line, for example: `"document.kind" → "document type"`.
2. **PRD check.** Every section of the [template](#prd-template) is present and in order. Every Must has an example. Every criterion has a priority and a journey.
3. **Story-map preview.** Run these steps with no questions. Each problem becomes a `Note:` line in the map, not a question.
   1. **Size.** 1 Story means no Epic. 2 or more Stories means exactly one Epic.
   2. **Path.** Draw the user's path across the top, from the PRD's journeys.
   3. **Stack.** Put each criterion under its step on the path, Must on top.
   4. **Cut.** Cut the stack into rows. Each row is one Story, MVP first.
      Story 1 is always the MVP: the smallest slice that solves the problem end to end, for one real user.
      - Shipped alone, it makes "Done when" in Outcome true.
      - It runs along the whole path, thinly. It is never one layer, such as "the form only".
      - It matches "Smallest version" in Scope.
      - It holds the Musts the core problem needs. A Must the core problem doesn't need may go to a later Story.
      If Story 1 does not meet these, add a `Note:` saying which one fails. With one Story, that Story is the MVP.
   5. **User value, not layers.** Merge any Story that is only a technical layer, such as "the database" or "the form".
   6. **Write.** Each Story gets "As a … I want … so that …", its path steps and a `Covers:` line.
   7. **Ready check (INVEST).** Can it be built alone? Can details still change? Will a user notice it? Can a developer guess its size? Is it a few days of work at most? Can QA tell when it's done? A failure becomes a `Note:`. More than 6 criteria fails "small". A Story that can't be sized gets an `R · research · <question>` block before it.
   8. **Coverage.** Every criterion is in at least one Story. A Story has no criterion the PRD lacks.

   Write it as `## Story map` with `Status: Proposed`.
4. **Show the whole PRD**, top to bottom, like plan mode. Under it, one summary line, for example: `3 criteria (2 Must, 1 Should) · 2 Stories → 1 Epic · 1 Known limitation · 1 open question · 1 note`.
5. Ask once:
   - **Approve** → Publish.
   - **Change something** → make the change, rerun steps 1–3, show the whole PRD again.
   - **Not now** → print the full draft as plain text so nothing is lost, and stop. Write nothing to Plane.

## Publish

1. Set the header to `Status: Approved`, `Version: v1` and `Approved: <today> by <PM>`. Add the change log line `v1 · <today> · First version · From <source>`.
2. **Convert the PRD to HTML** for the page body: the `# ` line becomes `<h1>` and `## ` lines become `<h2>`. Runs of `- ` lines become `<ul><li>`, with indented continuation lines joined into the item. The header block and the Story map keep their line breaks inside a `<pre>`. Every other line becomes `<p>`. Escape `&`, `<` and `>` first.
3. **Check for a duplicate.** Run `page` `list` with the `project_id` and look for the name `PRD: <title>`. If it exists, ask the PM: pick a new title, or stop. Never overwrite or update an existing page; this command writes new PRDs only.
4. Run `page` `create` with the `project_id`, `name: "PRD: <title>"` and `description_html`.
5. Report the page's link and the summary line. Suggest next steps in one line each: make the tickets from the story map, and link the page to the source work item if wanted (`page` `attach_to_workitem`). Do neither yourself.

## Belongs in the PRD, or in the spec

| Belongs in the PRD | Belongs in the developer's spec |
| ------------------ | ------------------------------- |
| A customer can export one month of invoices as a file | Add a `/invoices/export` endpoint |
| Invoices already sent must appear in the export | Backfill the `exported_at` column |
| It must work on a phone (business need) | Use a responsive layout with … |

## PRD template

Plain text, readable without a Markdown viewer: no tables and no HTML in the draft. The 15 sections below are required, in this order. A section with nothing in it says `None.` The example is made up; replace every line.

```text
# PRD: Export invoices as a file

Format: prd-1
Status: Draft
Version: v1
Approved: -
Owner: <PM name>
Source: ABC-12
Plane project: Billing

## Summary
- What: Account owners export one month of invoices as a single file.
- Why: Accountants ask for every invoice each month, and owners download them one
  by one today.

## Problem
Account owners can only download invoices one at a time. Two support conversations
in the last month ask for a monthly export.
Why now: The yearly tax deadline is in eight weeks.
Today: The owner downloads each invoice and emails them to the accountant.
Users: Account owners, about 1,200 active each month.

## Outcome
Done when: An owner exports a month of invoices in one step and sends one file.
- Measure: Owners who export at least once a month · Today: 0 · Target: 30% ·
  Date: 2027-06-30 · Where: product analytics "Invoice export"
Guardrail: Invoice download errors do not go up.

## Scope
Appetite: one week.
Smallest version: One month, all invoices, one CSV file.
- Not doing: PDF bundles. Reason: no one has asked yet.

## User journeys
J1. Owner: open Invoices · pick a month · export · get the file.
J2. Accountant: open the file · find every invoice of the month.

## Acceptance criteria
- AC-1 (J1, Must): Given an owner on Invoices, when the owner picks a month and
  exports, then one file downloads with every invoice of that month.
  Example: Ana exports March and gets one file with her 14 March invoices.
- AC-2 (J2, Must): Given an exported file, when the accountant opens it, then each
  row shows the invoice number, date, customer and total.
  Example: Ana's accountant opens the file in a spreadsheet and sees 14 rows.
- AC-3 (J1, Should): Given an owner exporting, when the owner opens the options,
  then they can choose which columns to include.

## Known limitations
- Case: a month with more than 5,000 invoices · How often: no account today ·
  Cost: low · Fallback: export two half-months

## Constraints and decisions
- The file shows no card numbers. Fixed. Owner: <PM name>. Reason: privacy.

## Dependencies
None.

## Open questions
Decision owner: <PM name>. Answers in: one week.
- Should credit notes be in the same file? Owner: <PM name>. Blocks the spec: no.

## Risk
Proposed: normal. Reason: a new download, no payment change and no data loss.

## Priority
Priority: Medium. Impact: Medium (saves owners time each month). Reach: Most
account owners.

## Evidence
Original request: "Can I get all my invoices for March in one go?" (ABC-12)
- Others: <product> · exports a date range of invoices as CSV from the invoice
  list · <link>
- Others: <product> · lets the user pick the columns before export · <link>

## Story map
Status: Proposed
Shape: 2 Stories → 1 Epic

Story 1 · MVP · Export one month of invoices
  Story: As an account owner, I want to export a month of invoices as one file,
    so that I can send it to my accountant.
  Steps:  J1 pick a month · J1 export · J2 open the file
  Covers: AC-1, AC-2
Story 2 · Choose the columns
  Story: As an account owner, I want to choose the columns, so that the file
    matches my accountant's sheet.
  Steps:  J1 open the options
  Covers: AC-3
  Note:   Ready check: a developer cannot size this yet. A research task is
    suggested.

Coverage:
  AC-1 → Story 1
  AC-2 → Story 1
  AC-3 → Story 2

## Change log
- v1 · <date> · First version · From ABC-12
```

Story map status: `Preview` while you are drafting, `Proposed` once it is in front of the PM for approval. This command never sets `Created`; that belongs to whatever makes the tickets.
