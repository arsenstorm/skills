---
name: verify-pr
description: "Re-verify a pull request independently of the agent that wrote it, before anyone reviews it: treat the author's checks as claims, then redo them from the plan with fresh eyes in narrow passes (a reviewer that rereads the diff against the plan and greps its 'not touched' claims, a runner that re-runs the test rows from scratch, a browser checker that performs and measures the UI rows, and a UI reviewer when the page changes). Findings are file:line plus a failure scenario; the result is one verdict table. Use when the user says verify this PR, verify-pr, re-check the PR, prove it works, or an agent-written PR needs a second pass before review. Triggers on: verify, verify PR, re-verify, double-check the PR, independent check, prove it works, before review."
---

# Verify a PR

The agent that wrote a PR also reported that it works. Those results are the claim under test, not the proof. `verify-pr` redoes the work from the plan with fresh eyes and judges from the disagreements.

Why narrow passes and not more reviewers: piling three to five general reviewers on a PR slows merging and still misses what reaches production (a misread spec, a second copy of the code left unfixed). What catches those is concrete: a checks table written before the code, a grep of every "not touched" claim, the feature run against real data. Each pass here does one of those and nothing else.

This is not `review-pr`. `review-pr` gives a reviewer's verdict on a PR and posts it. `verify-pr` proves or disproves the author's claims before review, and writes nothing to the PR.

## Inputs

- The PR and its **head SHA**: `gh pr view <n> --json headRefOid,headRefName`. Every result is tied to this SHA.
- The plan, if one exists: what "done" means, the second sites (other copies of the changed thing), and the **Checks** table (`# | case | How | After | Result`).
- No Checks table → write one first, from the ticket and the diff, before running anything. Rows come from three sources: what "done" means, each changed site, and one neighbour that must not change. Each `After` is a number, a string, or an element present or absent. Why: without rows there is nothing to verify, only opinions.

Copy the rows into a working file with the `Result` column **blanked**. Every pass gets only its own rows. Why: a verifier who sees the author's ✅ confirms it instead of checking it.

## The passes

Run each as a subagent with a narrow brief. Every brief says, verbatim: "You verify; you never fix. Never commit, push, edit the PR, or comment anywhere. A finding is a file:line plus the concrete input and the wrong output; anything without both is not written down. Report once, when you are done or truly blocked."

### Reviewer (read-only, starts at once)

1. Run a code review of the PR (the built-in `/code-review`, high effort, or your own). Keep a finding only if it names a file:line and a failure scenario; drop style, naming and "consider" notes.
2. Diff against plan: a hunk no plan item asks for → finding. A planned change missing from the diff → finding.
3. Second sites: for each "not touched" claim, grep the thing it names (the caller, the cache key, the template, the twin page) on the head. Write `holds`, or a finding with what the grep found.
4. Coverage: a changed site with no Checks row, no must-not-change row, or an `After` that is not measurable → **Rows to add**, written as full rows. Add the rows a QA tester would try: the other role, the other breakpoint, the e-mail, the API response.

### Runner (tests and scripts)

1. Check out the head detached in a clean tree (a separate worktree is best): `git switch --detach <head sha>`. Never on the author's branch. Why: nothing you do may land on a branch someone else owns.
2. Run each test row's `How` command exactly, on this head only. Record counts and pass/fail.
3. Read-only scripts only, unless the row names the data it creates; remove that data at the end.

### Browser (UI rows)

1. Perform each row's steps, then **measure** the `After` (a DOM read or a JS measurement, never a look). Screenshot the full page at its real viewport, light and dark; phone rows at 390×844.
2. Walk one neighbour: the page next to the changed one, and record that it is unchanged.
3. No browser tool works → write "browser rows not run: <reason>". Never pass a browser row from reading code.

Runner and browser never run at the same time against one database. Why: two writers on one test database corrupt each other's data.

### UI reviewer (only when views, CSS or front-end code change)

Reads the browser pass's screenshots; opens no browser of its own.

1. Compare the changed page with the nearest existing surface (the table, card or section it should match): spacing, alignment, colours in light and dark, copy. Keep a finding only if it names the element and what the nearest surface does instead.
2. An approved design exists → any difference in placement, structure or components is a finding. A PR that adds or moves visible UI with no approved design is a finding on its own.

Why this pass: a PR can pass every functional check and still ship something that does not belong on the page or does not match its neighbours.

## Verdict

One table: `#` | case | author's result | verifier's result | agree.

```
Every row passed on the current head, results agree, no findings, no Rows to add?
├── Yes → "ready for review: <head sha>"
└── No
    ├── Findings → list them (file:line, input, wrong output) and hand them to whoever owns the branch. Product calls and trade-offs go to the user, not the author.
    ├── Rows to add → add them, run only the pass that owns them, then judge again.
    └── Author and verifier disagree → the verifier's result stands until the author shows otherwise; it is a finding.
```

Never "mostly passes". A row without a verifier result failed to verify. A design finding blocks like a bug.

A new push needs a new verify on the new head. A push that touches only tests and docs re-runs the runner rows and the diff check, not the browser. Why: "ready" means the latest full pass ran on the current product code.

## Rules

- Verifiers never commit, push, touch the PR, write to the issue tracker or comment.
- Findings are file:line plus a failure scenario. Nothing else is written down.
- Close every subagent and free every worktree or bench before reporting.

## Report

One report, to whoever started it: the verdict table, the findings (if any), the screenshot paths, and one line: `ready for review: <sha>`, or `findings sent to <owner>, re-verify pending`.
