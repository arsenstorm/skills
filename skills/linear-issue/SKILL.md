---
name: linear-issue
description: "Write Linear issues and the hand-off comment that proves a fix is live, the same way every time: the team's own template, a title that is the whole bug, three sentences (symptom, cause at file:line, who it hits with a count), checkbox fixes, a link that opens the broken page, and after the deploy a short comment a reviewer can approve from. Use when a finding (a code read, an error tracker, a customer report, a QA pass) needs to become an issue, or a fixed issue needs its hand-off for review. Triggers on: linear, file this, write the ticket, open an issue, new issue, bug report, hand off, hand-off comment, ready for review, self QA."
---

# Linear issues

Two jobs: **file** an issue, and post the **hand-off** on a fixed issue after you check it in production. Both end in a Linear write through the Linear MCP tools (`save_issue`, `save_comment`). That write is outward-facing: show the user the text and post it only on their go. Why: an issue or comment goes to people who read it as the user's words.

If a plain-English skill is installed (`simple-english`), load it first. Either way: 20 words or fewer per sentence, active voice, one meaning per word, no "should", "might", "seems". Why: a reviewer reads dozens of these in a sitting; a sentence they read twice costs review time.

## Which template

List the team's templates first (`list_issue_templates` or the team settings). Use the team's own; fall back to the shapes below only when it has none.

```
What is it?
├── Something is wrong that used to work, or never worked as designed → Bug
├── It works, but a user has to think, hunt or guess → UX
├── A new ability worth a line in the product update → Feature
└── Internal, security, tooling, a chore → Task
```

Keep every heading the template gives, in its order. A heading with nothing to say gets `None`, never deleted. Why: reviewers scan by heading position; a missing heading reads as a missing answer.

State: the team's intake state (usually Triage), unless the user names another. Priority is a suggestion: Low unless security, data loss, or a blocked customer, then High. Assign nobody, unless the user files their own work. Why: whoever triages owns priority and assignment; an issue filed past intake skips them.

## Title

`Type: [area] Sentence`. Type is `Bug:`, `UX:` or `Feature:`, matching the template. `[area]` is the product noun a reviewer filters by, lower case: `[billing]`, `[settings]`; sub-areas chain: `[settings][members]`. Use the areas the team's recent issues already use, spelled the same way.

The sentence states the wrong behaviour, not the fix, in 12 words or fewer, with the real number when one exists: "First webhook retry waits 256 minutes instead of 30 seconds". Why: a title like that is the whole bug, and the reviewer understands it before opening the issue.

## Body: what's wrong

Three sentences, in this order, then stop:

1. **Symptom** as a user sees it. Name the page, the control, the state.
2. **Cause** at `file:line`, in one sentence.
3. **Who it hits**, with a number from production: events, sessions, accounts, and since when. No number available → `Count: not measured`. Never an adjective. Why: "many users" moves nothing; a count sets priority.

Everything else (the trace, the internals, the commit you read) goes in a collapsed block at the end, one fact per bullet, each with a `file:line` or a link:

```
+++ Details

* …

+++
```

## Body: proposed solution

A checkbox list, one box per change, each naming the file: `- [ ] In app/workers/webhook_worker.rb, index with [count] so the first retry waits 30 s`. When you are not sure of the cause, the first box is `Check whether …`, and the fix boxes come after it. Never a paragraph. Why: the implementer ticks boxes; the reviewer checks ticked boxes against the PR.

## Body: link and screenshot

Anything a browser can show gets the production URL of the exact page and state. When the bug only shows in someone else's account and the app has a "view as" or impersonation link, add it, and say in one sentence why your own test account cannot show it. Prefer an account your team owns. Why: one click to the broken state is the fastest proof there is; impersonating a customer is logged against them, so use it only when nothing else shows the bug. No page (API, worker) → `None (API)` and a `curl` under Details.

One screenshot of the wrong state at its real viewport, the bug boxed in red. Full page, not a cropped strip. Why: a crop hides where the bug sits on the page.

Never put a customer's e-mail address, name or token in the issue, a link, or a screenshot. Link the support conversation instead.

## Hand-off comment

Posted on a fixed issue after the fix is live, so a reviewer can approve it without asking for anything.

```
Where is the issue now?
├── Assigned to someone else → write nothing. The hand-off is the assignee's.
├── Done, or no review step follows → write nothing.
├── Has a hand-off already → write nothing new; show the user its gaps against this format.
└── Fix merged, issue waiting for review → write it, in the order below.
```

Take the first branch that matches. On a "write nothing" branch, tell the user which branch in one line.

1. **Find the live time.** Read the deploy signal for the merge commit (deploy channel, deploy dashboard, release tag). No signal → write "merged <time> UTC", never "live since". Why: a merge is not a deploy, and a reviewer who checks too early sees the old page.
2. **Check it in production yourself.** Run the plan's browser checks against production. An automated post-deploy review does not replace this.
3. **Write the comment:**

```
Review: [<page name>](<production URL>)
<One sentence: what the reviewer sees on that page now.>

+++ Details

| | Before | After |
|---|---|---|
| Light | ![before](…) | ![after](…) |

Not covered: <what the fix leaves alone and why, or Nothing>.
Fixed by [repo#123](<PR URL>), live since <date time> UTC.

+++
```

Never put the link or the sentence inside the collapsed block. Why: the reviewer approves from the top two lines; the details are for when the top is not enough.

- **The link** opens the page that shows the fix. When the issue body links a page, reuse that page: the reviewer opens what they saw broken and sees it fixed. A page that takes a time range gets a relative one (`last 3 days`). Why: a fixed range goes stale before the reviewer opens it. No page (API, worker) → the admin or log page that shows the result.
- **The sentence** is present tense, 20 words or fewer, about what the reviewer sees: a label, a count, an element that is gone or aligned.
- **The table**: no visible change → no table; one line with the measured result instead, and who measured it when ("0 duplicates in 4,820 charges, Nov 6–18"). Visible change → Before is the issue's own screenshot, After a fresh full-page production shot at the same viewport. Add a Dark row only when a colour or border changes.
- **Not covered** is never left out. Before writing it, grep the whole repo for every other copy of the changed thing (the component, the copy string, the query) and read how each renders. Name each copy the fix leaves alone; an empty one says `Nothing`. Why: missed second sites are the most common reason a fix bounces back.
- Several PRs: list them all on the `Fixed by` line; give the live time of the last one to deploy.

Before the issue moves to review: resolve every bot- or AI-written thread on it, and the user reads the comment before it is posted.

## Before every write

1. Every template heading is present, in order, none empty.
2. Every sentence is 20 words or fewer.
3. Every reference is a link: issues as full Linear URLs, PRs as full GitHub URLs, chat messages as permalinks. Never a bare id.
4. No customer e-mail address, name or token anywhere.
5. Read it as the reviewer: can they open the link, see the thing, and decide in under two minutes? If not, cut until they can.

## Not this skill

Moving issues out of intake, setting real priority, and assigning other people belong to whoever triages. PR bodies: the `commit` skill. Checking a PR before review: `verify-pr`.
