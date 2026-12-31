# 03 Ticket

Cut a design, bug, or small change into tickets that Gemini can build without guessing.

**Role:** Claude.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 02 | `../../docs/specs/[slug]-design.md` | Full file | What to cut up |
| Or the human | The bug's cause or the small change | All of it | Work that skipped 01 and 02 |
| Reference | `../../docs/reference/conventions.md` | Full file | Rules to name in the ticket |
| Code | Every file you will put in scope | Full files | Real paths, names, and signatures |
| Rules | `../../docs/tickets/CONTEXT.md` | "Files" and "Numbering" | Where files go and how they are named |
| Template | `../../docs/tickets/TEMPLATE.md` | Full file | Shape of the output |

## Process

1. Split the work into units that can each be built and tested alone.
2. Write one ticket per unit. Copy in the facts the builder needs, since Gemini reads the ticket and not the design.
3. For a bug, state the cause and the steps to reproduce it, and make the first criterion a test that fails today.
4. Set `Depends on` wherever two tickets touch the same file or one needs the other's result.
5. After the checkpoint, commit the tickets to `main` and push, since every build branch starts there. Say which to delegate first and which can run at the same time, each in its own git worktree so their changes stay apart. Give the prompt to paste: `Follow stages/04-build/CONTEXT.md for ticket NNN.`

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 4 | The ticket list, one line each, in build order | Approve, reorder, or cut |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Stands alone | Every type, path, and value the builder needs is in the ticket or in a file it lists |
| Paths are real | Each file in scope exists today or is marked `new` |
| Criteria are checkable | Each one names a command to run or a behavior to see |
| One unit | The goal is one sentence with no "and also" |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Tickets | `../../docs/tickets/NNN-[slug].md` | `../../docs/tickets/TEMPLATE.md` |
