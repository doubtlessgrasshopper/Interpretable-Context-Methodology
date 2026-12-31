# 04 Build

Build one ticket and report what happened.

**Role:** Gemini.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 03 | `../../docs/tickets/NNN-[slug].md` | Full file | The whole job |
| Stage 05, on a rebuild | `../../docs/tickets/NNN-[slug].review.md` | Newest round | What to fix |
| Reference | `../../docs/reference/conventions.md` | Full file | Code and test rules |
| Code | The files listed in the ticket | Full files | What to change |
| Commands | `../../AGENTS.md` | "Commands" | How to test and lint |
| Template | `../../docs/tickets/TEMPLATE.report.md` | Full file | Shape of the output |

## Process

1. Check that every ticket under `Depends on` is merged into `main`.
2. Switch to the branch `NNN-[slug]`. For a first build, make it from the latest `main`. For a rebuild, pull it. If the working tree holds another ticket's work, use a new git worktree.
3. Write a test for each acceptance criterion that a test can check, and see it fail.
4. Write the code that makes the tests pass, inside the files in scope.
5. Run the test and lint commands on the whole project.
6. Write the report with the real command output. Leave all changes uncommitted on the branch.

**When you are blocked:** if a dependency is not done, the ticket is unclear, two parts conflict, or the work needs a file outside the scope, stop. Write the report with `Result: blocked` and the exact question. A blocked report is a good result, and a guess is not.

## Audit

| Check | Pass Condition |
|-------|---------------|
| In scope | `git status` shows only files the ticket lists, plus this ticket's own files |
| Criteria answered | The report has one line for each acceptance criterion |
| Output is real | Test and lint output is pasted from a run made after the last edit |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Code and tests | The files in scope | Uncommitted changes on `NNN-[slug]` |
| Report | `../../docs/tickets/NNN-[slug].report.md` | `TEMPLATE.report.md`, one new round per build |
