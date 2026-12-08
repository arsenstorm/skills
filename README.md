# Skills

A collection of skills I use to work effectively with agents.

## How I work with agents

Agents rarely write bad code. They confidently build the wrong thing, make undocumented decisions along the way, and hand you a summary that hides what actually changed. These skills close those three gaps, in order:

1. **Understand before building** — `/prd`. Before an agent writes anything, it interviews me until the problem is concrete, then writes down goals, non-goals, and how we will know it worked. This is where wrong-thing bugs get caught, while they still cost nothing.
2. **Delegate the build, keep the judgment** — `/delegate`. One agent plans, solves the hard logic, and reviews every diff, then hands the mechanical work to cheaper subagents against a full spec. The decisions I care about stay with the model I trust; the typing goes to whoever is cheapest.
3. **Check the claims, not the summary** — `/verify-pr`. Before anyone reviews the PR, a fresh agent hides the author's results and re-runs every check from the plan: the diff against the plan, the tests, the browser rows measured, not looked at. I review a verdict table instead of a flattering summary.

Each skill turns a guess into a written decision I can check: the requirement, the spec, the diff.

## Installation

Install every skill in this repo with [skills.sh](https://www.skills.sh/):

```
npx skills add arsenstorm/skills
```

## What's in the collection

| Skill | Description | Link |
|-------|-------------|------|
| arsenstorm | Works the way Arsen works: orients from evidence, turns a problem with no named fix into a written PRD, fixes the root cause in the smallest diff, commits one change at a time, ships through a PR with watched CI, and keeps state in Solo or a repo file. Routes to the other skills. | [skills/arsenstorm/SKILL.md](skills/arsenstorm/SKILL.md) |
| commit | Writes commit messages and PRs in one strict convention: single-line conventional subjects (type(scope): message, no body or footers) and PR bodies a reviewer reads once: typed template, Checked table, status line, collapsed risks. | [skills/commit/SKILL.md](skills/commit/SKILL.md) |
| decomplexify | Audits code in any language against numeric complexity limits (nesting depth, function length, parameters, duplication), then refactors in a fixed order: delete, flatten, name, extract, split; and decides for each code comment whether to add, keep, or delete it. | [skills/decomplexify/SKILL.md](skills/decomplexify/SKILL.md) |
| delegate | Plans, solves the hard logic, and reviews every diff, then delegates production code to Opus/Sonnet subagents against a full spec. | [skills/delegate/SKILL.md](skills/delegate/SKILL.md) |
| linear-issue | Writes Linear issues and the hand-off that proves a fix is live: the team's template, a title that is the whole bug, symptom/cause/count in three sentences, checkbox fixes, and a review link a reviewer approves from. | [skills/linear-issue/SKILL.md](skills/linear-issue/SKILL.md) |
| prd | Interviews the user, then writes a Product Requirements Document: problem, goals, non-goals, testable requirements, and success criteria (with a proxy + owner for metrics the agent can't verify). | [skills/prd/SKILL.md](skills/prd/SKILL.md) |
| review-pr | Reviews a pull request as the reviewer of record: drafts a verdict (approve, comment, request changes) with comments reserved for blocking faults and real questions, and posts only on approval. | [skills/review-pr/SKILL.md](skills/review-pr/SKILL.md) |
| triage | Works through a repo's inbox breadth-first — open PRs, Dependabot, code-scanning, and secret-scanning alerts — giving every item one verdict (merge, fix, dismiss, ask) before acting on any. | [skills/triage/SKILL.md](skills/triage/SKILL.md) |
| verify-pr | Re-verifies a PR independently of its author before review: blanks the author's results, re-runs the checks in narrow passes (diff vs plan, tests, measured browser rows, UI), and returns one verdict table. | [skills/verify-pr/SKILL.md](skills/verify-pr/SKILL.md) |
| where-are-we | Rebuilds project state from evidence (working tree, branches, PRs, CI, tasks, deploys) in a fixed read-only sweep, then reports done, in flight, and one next action. | [skills/where-are-we/SKILL.md](skills/where-are-we/SKILL.md) |

## Specification

The Agent Skills specification can be found at [agentskills.io/specification](https://agentskills.io/specification).

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

<sub>Copyright © 2026 Arsen Shkrumelyak. All rights reserved.</sub>
