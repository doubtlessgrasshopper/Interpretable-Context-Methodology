# 02 Design

Turn an approved brief into a design that can be cut into tickets.

**Role:** Claude.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 01 | `../../docs/specs/[slug]-brief.md` | Full file | What to solve |
| Reference | `../../docs/reference/architecture.md` | Full file | What exists and where the boundaries are |
| Reference | `../../docs/reference/conventions.md` | Full file | Rules the design must fit |
| Reference | `../../docs/reference/design-system.md` | Full file, if screens change | Look and required screen states |
| Decisions | `../../docs/adr/CONTEXT.md` | Index, then the ADRs in this area | Choices already settled |
| Code | The modules this touches | Public interfaces first | How it works today |
| Template | `../../docs/specs/TEMPLATE-design.md` | Full file | Shape of the output |

## Process

1. Find the real choices. For each, give two or three options and recommend one.
2. Write the design from the template, including the ticket list.
3. Write an ADR from `../../docs/adr/TEMPLATE.md` for each choice that meets the test in `../../docs/adr/CONTEXT.md`, and add its line to the index.
4. If nothing is built yet, settle what is still `undecided` in the reference docs and in the Commands table of `../../AGENTS.md`. Make the first ticket a skeleton: the empty project with every one of those commands working and one passing test.
5. After the checkpoint, set the design to `approved` and its ADRs to `accepted`, then commit.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 1 | The options and the recommendation | Which approach to take |
| 4 | The design and any ADRs | Approve or send back |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Brief is covered | Every success criterion maps to at least one item in the ticket list |
| Interfaces are exact | Each new or changed interface has names, types, and error results |
| Failure is designed | Each outside call and user input has a stated failure behavior |
| Decisions agree | Nothing contradicts an accepted ADR, unless a new ADR replaces it |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Design | `../../docs/specs/[slug]-design.md` | `TEMPLATE-design.md` |
| Decisions, if any | `../../docs/adr/NNNN-[slug].md` | `../../docs/adr/TEMPLATE.md` |
