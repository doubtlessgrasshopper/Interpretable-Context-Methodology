# 01 Brief

Turn an idea into a one-page brief: what to build, for whom, and how you will know it worked.

**Role:** Claude, with the human.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Human | The conversation or a GitHub issue | The idea | What was asked for |
| Reference | `../../docs/reference/product.md` | Full file | Goals and non-goals to check against |
| Reference | `../../docs/reference/glossary.md` | Full file | The project's own words |
| Template | `../../docs/specs/TEMPLATE-brief.md` | Full file | Shape of the output |

## Process

1. Compare the idea with the goals and non-goals. If it conflicts with one, say so before going on.
2. Ask every question whose answer would change the scope, in one message.
3. Write the brief from the template.
4. Add any new domain term to the glossary.
5. After the checkpoint, set the brief's status to the decision and commit it.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 4 | The brief | Approve, change the scope, or drop the idea |

## Audit

| Check | Pass Condition |
|-------|---------------|
| User is named | The problem says who has it and when |
| Success is checkable | Each success criterion can be answered yes or no by using the product |
| Scope has an edge | Out of Scope lists at least one thing a reader might expect |
| Problem, not solution | No library, file, or data structure is named, unless it is a real constraint |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Brief | `../../docs/specs/[slug]-brief.md` | `TEMPLATE-brief.md` |
