# 05 Review

Check a build against its ticket. Then accept it, send it back, or fix the ticket.

**Role:** Claude.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 03 | `../../docs/tickets/NNN-[slug].md` | Full file | What was asked for |
| Stage 04 | `../../docs/tickets/NNN-[slug].report.md` | Newest round | What the builder says happened |
| Code | `git status` and `git diff` | All uncommitted changes, or the pushed branch | What really happened |
| Reference | `references/review-checklist.md` | Full file | What to look for |
| Reference | `../../docs/reference/conventions.md` | Full file | Rules the code must follow |
| Reference | `../../docs/reference/architecture.md` | Full file | Boundaries to respect, and facts to correct |
| Reference | `../../docs/reference/glossary.md` | Full file | Names to match |
| Reference | `../../docs/reference/design-system.md` | Full file, if screens changed | Look and required screen states |
| Decisions | `../../docs/adr/CONTEXT.md` | Index, then the ADRs in this area | Choices the code must respect |
| Template | `../../docs/tickets/TEMPLATE.review.md` | Full file | Shape of the output |

## Process

1. If the report says `blocked`, answer the question by editing the ticket, write a review round with the verdict `ticket updated`, and stop there.
2. Compare the changed files with the ticket's scope.
3. Run the test and lint commands yourself. The report's output does not count as proof.
4. Check each acceptance criterion and note the evidence for it.
5. Read the whole diff against the checklist.
6. Write the review round, with one verdict.
7. On `approved`, correct every reference doc this change made wrong.
8. After the checkpoint, if the human decided differently, change the verdict to match and note why.
9. Commit only on `approved`: the code, ticket files, and doc fixes together, with the ticket number first in the message. On any other verdict, leave the code uncommitted and send the ticket back to stage 04.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 7 | The verdict, the evidence, and any doc changes | Accept or overrule |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Nothing skipped | Each criterion has a pass or fail with evidence |
| Findings can be acted on | Each has a file, a line, what goes wrong, and what is needed |
| Verdict matches | `approved` has no failed criterion and no blocking finding |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Review | `../../docs/tickets/NNN-[slug].review.md` | `TEMPLATE.review.md`, one new round per review |
| Doc corrections, if any | `../../docs/reference/` | Edits in place |
