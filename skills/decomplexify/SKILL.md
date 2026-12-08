---
name: decomplexify
description: "Reduce the cognitive complexity of code in any language and make it easier to maintain. Audit functions against numeric limits (nesting depth, length, parameters, boolean operators, duplication), then refactor in a fixed order: delete, flatten, name, extract, split. Decide for each code comment whether to add, keep, or delete it: a comment states a why the code cannot state; narration and commented-out code are deleted. Use when the user wants code simplified, refactored for readability, audited for complexity or comments, or untangled, and while writing or editing code. Triggers on: decomplexify, cognitive complexity, complexity, simplify code, refactor, readability, maintainability, deeply nested, nesting, spaghetti code, long function, god function, clean up code, code smell, hard to read, hard to maintain, comments, code comments, comment this, too many comments, over-commented, commented-out code, TODO, FIXME, eslint-disable, biome-ignore, noqa, type: ignore."
---

# Decomplexify

Cognitive complexity is the quantity of state that a reader must hold in mind to follow the code. This skill lowers that load with numeric limits and a fixed fix order. It applies to code in all languages.

## Activation

### Use For

- an audit of code for complexity or maintainability
- adding, auditing or cleaning up code comments, and every comment you write while coding
- a refactor of nested, long, or duplicated logic
- a split of a large function or file into focused units

### Do Not Use For

- extraction of UI into components — use `componentize`
- bug fixes or behavior changes
- performance work
- format or style changes only

## Modes

| Mode | Trigger | Output |
|---|---|---|
| **Audit** | The user asks for a review, a report, or an opinion. | A list of violations. No code changes. |
| **Fix** | The user asks you to refactor, simplify, or clean the code. | The audit, then the corrected code. |

If the request is not clear, use audit mode and offer to apply the fixes. Why: an audit is easy to extend into fixes, and an unwanted rewrite is not easy to reverse.

## Limits

Measure each function against these limits. Each value above its limit is one violation.

| Property | Limit |
|---|---|
| Nesting depth | 2 levels |
| Function length | 40 lines |
| Parameters | 4 |
| Boolean operators in one condition | 2 |
| Boolean parameters that select behavior | 0 |
| Copies of one structure that differ only in data | 1 |
| File length | 400 lines |

Why these limits:

- **Nesting depth**: each level adds a condition that the reader must hold for every line below it. Two levels keep that stack small.
- **Function length**: a function above 40 lines almost always does more than one task.
- **Parameters**: five or more parameters usually travel together. A named object shows that they belong together.
- **Boolean operators**: a named predicate states the intent of a condition. A chain of operators does not.
- **Boolean flag parameters**: at the call site, a bare `true` gives the reader no information. The flag also joins two functions into one body.
- **Copies**: at the second copy, extract one parameterized function. Then one fix corrects all call sites.
- **File length**: a reader finds code by file name. A file above 400 lines covers more than one topic.

## Fix Order

Apply the transformations in this order. Why this order: each step makes the later steps smaller, and deletion is the cheapest fix.

1. Delete dead code, unused branches, and comments the [comment tree](#comments) deletes.
2. Invert nested conditions into guard clauses that return early.
3. Extract each condition with three or more boolean operators into a named predicate.
4. Extract each duplicated structure into one function with parameters for the differences.
5. Split each function that does more than one task. Name each part for its effect, not its position.
6. Split each function with a boolean flag parameter into two named functions.
7. Examine the new functions for duplicated structure. If you find a copy, go back to step 4.
8. If a file is above 400 lines after these steps, split it into files with one topic each.

## Guard Rails

These rules stop a refactor that adds complexity:

- Extract a function with one caller only when the extraction removes a nesting level or replaces a comment. Why: each extraction adds a jump for the reader, and a jump is also load.
- Do not add a wrapper, an interface, or a design pattern for a requirement that does not exist. Why: indirection is complexity with a different name.
- Do not rename or reformat code outside the violations. Why: noise in the diff hides the real changes from the reviewer.
- If a fix changes a public API, do not apply the fix. Report the fix and ask the user. Why: callers outside the project break without a warning.
- If the conventions of the project disagree with this skill, obey the project. Why: one consistent codebase reads better than a mixed one.

## Comments

Every comment costs the reader one read and the author one update per edit. Code states the *what*; a comment exists only for a *why* the code cannot state. Doc comments on public API (JSDoc, docstrings, rustdoc) are out of scope.

While you write or edit code, run this tree on every comment you add, keep, or touch, with no separate report. On request, it runs in the modes above: audit lists violations, fix applies them.

```
Is it commented-out code?
├── Yes → DELETE. Git has it.
└── No
    Is it a tool directive (lint ignore, type ignore, coverage ignore, pragma)?
    ├── Yes → KEEP, with a reason on the same line or the line above.
    │         No reason → ADD one. None exists → DELETE it and fix the code.
    └── No
        Is it a marker (TODO, FIXME, HACK, XXX)?
        ├── Yes → KEEP only with an owner, a ticket, a link, or a date.
        │         Bare marker → DELETE, or turn it into a ticket and link it.
        └── No
            Is it a deliberate-limit note (`ponytail:`, "known ceiling")?
            ├── Yes → KEEP. It names the limit and the upgrade path.
            └── No
                Does it restate what the next lines do?
                ├── Yes → DELETE. If the code needed it, rename or extract instead.
                └── No
                    Does it state a why: a reason, a constraint, a trade-off,
                    a non-obvious consequence, a link to a spec or a bug?
                    ├── Yes → KEEP, in one to three lines. Drop history, names,
                    │         and dates. Git has them.
                    └── No → DELETE.
```

Why each rule:

- **Why, never what.** `// increment the counter` above `count++` goes; `// off by one on purpose: the API is 1-indexed` stays. A comment that repeats the code goes stale on the first edit and then lies.
- **A comment is the last resort.** Try a better name, then a small extract. The compiler and every caller enforce a name; nothing enforces a comment.
- **No narration.** No step comments (`// loop over users`), section banners, or change logs. They split a function into parts to scan and carry no fact the code lacks.
- **Directives carry a reason**: `// biome-ignore lint/performance/noBarrelFile: public package entry point`. Without one, the next reader cannot tell if it is still needed.
- **Markers have an owner**: `// TODO(arsen): remove after #412 ships`. A bare TODO has no trigger and lives forever.
- **A wrong comment is worse than none.** When you edit code under a comment, re-read it and fix or delete it in the same change. Readers trust the comment over the code.

Good, each a fact the code cannot state:

```ts
// Intl.Segmenter is missing in Node 14, which the CLI still supports. Delete when support ends.
// 250ms matches the server-side debounce. Keep both in sync.
// Not a bug: the vendor API returns 200 with an error body on rate limit.
```

Bad, each deleted: `// Get the user`, `// ===== Utilities =====`, `// TODO: fix this`, a bare `// eslint-disable-next-line`, `// Updated 2024-03-01 by J.`, and any commented-out code.

Before you deliver, ask of each comment you added or kept: does the code already say this, and could a name or an extract say it instead? Either yes → delete it.

## Workflow

Give the user a one-line status before each step.

1. Inspect the project for its conventions, helpers, and test commands.
2. Measure the target code against the limits. Record each violation as: location, property, value, limit.
3. If the mode is audit, report each violation with one proposed fix. Stop.
4. Run the tests. If the tests fail before any change, report the failures and stop.
5. Apply the fixes in the fix order. After each transformation, make sure that the code compiles.
6. Run the tests again. If a test fails, reverse the last transformation and report it.

## Report Format

Report each violation on one line: location, property, value against limit, proposed fix.

```
src/billing.ts:120 — nesting depth 4 (limit 2) — invert the null checks into guard clauses
src/billing.ts:184 — 6 parameters (limit 4) — group the address fields into one object
src/api.ts:12 — directive, no reason — add the reason, or fix the code
```

## Verify

- Run format, lint, typecheck, and tests when the project has them.
- Make sure that the code keeps the same behavior and the same public API.
- Make sure that each new function name states what the function does.
- Measure the changed functions against the limits one more time.
