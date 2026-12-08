---
name: commit
description: "Write git commit messages and pull requests in one strict convention: a one-line message (type(scope): message, no body, no footers), and a PR body a reviewer reads once: a typed template, a Checked table, a status line, and collapsed risks and limits. Use whenever committing, amending, rewording, writing a commit message, opening a pull request, or writing a PR title or description. Triggers on: commit, commit message, git commit, amend, PR, pull request, PR description, PR title, open a PR."
---

# Commit

## Commit messages

Every commit message is exactly one line: `type(scope): message` or `type: message`.

Never add a body, a blank line, a footer, or a trailer. No `Co-Authored-By`, no "Generated with Claude Code" line. Why: the diff is the body. An explanation that needs more space belongs in the PR description, where reviewers read it. In the log it is only noise between messages.

### Pick the type

Walk this list top to bottom. Take the first match:

1. Fixes a vulnerability or hardens security → `security`
2. Reverts an earlier commit → `revert`
3. Repairs broken behavior → `fix`
4. Adds or changes behavior or capability → `feat`
5. Restructures code with identical behavior → `refactor`
6. Improves only speed or resource use → `perf`
7. Touches only documentation → `docs`
8. Touches only tests → `test`
9. Everything else (deps, config, tooling, releases) → `chore`

Why first-match: one change often qualifies for two types (a security patch is also a fix). First-match means the same change always gets the same label.

If a change needs two types, it is two commits. Split it.

### Pick the scope

1. Run `git log --oneline -20` and collect the scopes already in use.
2. If the change is confined to one app, package, or subsystem → use that name as the scope. Reuse an existing scope spelled exactly as before, never a synonym (`web`, not `frontend`, if the log says `web`).
3. If the change spans the repo or has no single home → omit the scope.

Why exact reuse: `git log --grep 'fix(web)'` finds every web fix only if the scope has one spelling.

### Write the message

- Imperative present: `add`, `remove`, `stop`. Never `added`, `adds`, or `adding`. Test: the message must complete "this commit will …".
- Lowercase after the colon. No period at the end.
- The full message stays under 72 characters. A longer message means the commit does two things or explains itself. Split the commit, or move the explanation to the PR.
- Say what changed, not that something changed: `fix(web): stop double submit on login form`. Banned: `fix bug`, `update files`, `improve code`, `address feedback`.

## Pull requests

Write the title with the commit-message rules above. A one-commit PR takes that commit's message as its title.

The body answers four questions for a reviewer who never read the ticket: why we need this, what it fixes, whether it works, and what happens after the merge. Why: reviewers read the body once, before the diff, and do not read a long one. So the visible part is short: the template for the PR type (under 10 lines), the Checked table, and one status line. Everything else is collapsed. Each sentence under 20 words. No emoji, no boilerplate checklists, no "This PR…" opener. The reader knows it is a PR.

Sources: the diff (it wins), the issue and its comments, the plan, and `gh`. No answer in the sources → ask the user; never invent a symptom.

In the Broken or Why line, say who hits it and how many (a production count with its date) when you know.

**Bug fix**

```
**Broken:** what the user saw.
**Cause:** the defect, one sentence.
**Fix:** what changed.
```

**Feature**

```
**What:** the new capability, from the user's side.
**Why:** the problem it solves.
**How:** only when the approach is non-obvious. Otherwise omit the line.
```

**Enhancement / refactor / chore**

```
**Change:** what is different.
**Why:** what it improves, with the number when one exists (before → after).
```

**After the template**

1. **Screenshots**, when a page changes: a `| Before | After |` table; add dark rows only when colours change.
2. **Checked table**, at most 5 rows, saying what was proved in user terms:

   ```
   | Checked | Result |
   |---|---|
   | CI on this head | ✅ Passes |
   | <what a person did, in plain words> | ✅ <what they saw> |
   | <what nobody ran yet> | ⏳ Not run: <why> |
   ```

   ✅ only for a run you saw finish on the posted head; CI still running is ⏳. Every ⏳ row says why. Skip the table for a docs or config change with nothing to run.
3. **One status line**: what makes it live and what a person still has to do. `Live on merge. After the merge: nothing to run.` or `Not live until the follow-up adds the secret.`
4. **Collapsed sections**, each a `<details>` block, only with content, at most 6 bullets each:
   - `Risks (N)`: what can go wrong, its worst case with its size, the undo (a revert, a script, or "no undo"). Always present for data, billing, migration or auth changes.
   - `Known limits (N)`: gaps left on purpose.
   - `Also fixed (N)`: other bugs fixed on the way, one symptom each, and its tie to the main change (same code, needed by it, found testing it). No tie → say so.
   - `Production steps`: for a migration, backfill or manual deploy: the size (row count, whether it locks the table), then numbered steps, one action and its expected result each.

   Keep the blank lines, or GitHub does not render it:

   ```
   <details>
   <summary>Risks (2)</summary>

   - …

   </details>
   ```

   Never cut a migration, removed code, risk, limit, unrun check or production step to fit. Merge items, then collapse.
5. `Closes #…` for every issue the PR fixes. An issue that still needs a review step after the deploy gets `Refs #…`, because `Closes` marks it done on merge.

Rules for the whole body:

- Every other PR, issue, script or job the body names gets its state once: "live since <date>", "merged, not deployed", "open", or "not checked". Never a bare "merged". Look it up with `gh pr list --state all --search <term>`; never infer it.
- Say what users or data see ("a member can link twice"), never the code step ("the final write skips the re-check"). File paths and code names appear only inside code.
- After every push, rewrite the whole body against the base branch, never against earlier heads.
- Over 200 visible words (outside `<details>`) → cut each item to its symptom and size. For a large PR, have a fresh subagent read only the body as a reviewer who never saw the ticket, and fix every question it would still ask.

**Security**

Before you write a security PR, walk this check. A public PR that fixes a vulnerability also discloses it. Attackers diff PRs, and the fix reaches users only later.

1. Check the repo visibility: `gh repo view --json visibility`.
2. Private repo → use the template below.
3. Public repo → stop. Ask the user for express permission to disclose, and name the risk when you ask. Silence is not permission. An old "open PRs for me" instruction is not permission. Until permission arrives in this conversation, do not open the PR. Do not push the branch.
4. If the user refuses, offer the private paths: a GitHub private security advisory with its private fork, or the process in the project's `SECURITY.md`.

With permission, or in a private repo, fill the template:

```
**Issue:** the vulnerability class. Never include exploit steps, a PoC, or affected-version details beyond what the fix reveals.
**Fix:** what changed.
```

Apply the same restraint to the commit message: `security: validate session tokens on refresh` names the fix and reveals nothing about the attack.

Every claim must be concrete: a file, a number, an error message. "Improves performance" is banned. "Cuts cold start from 2.1 s to 0.3 s" is the bar. Why: a vague body forces the reviewer to reverse-engineer the diff, and that is the work the body exists to save.

Do not list the commits in the body. The PR page already shows them.
