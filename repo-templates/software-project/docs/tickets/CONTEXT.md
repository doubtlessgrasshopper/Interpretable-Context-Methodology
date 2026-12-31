# Tickets

How this folder works. Each ticket is up to three files that sort together. The files are the only record of a ticket's state.

## Files

| File | Written by | Holds |
|------|-----------|-------|
| `NNN-[slug].md` | Claude | The job |
| `NNN-[slug].report.md` | Gemini | What was built, one round per build |
| `NNN-[slug].review.md` | Claude | The verdict, one round per review |

## State

Compare the newest report round with the newest review round. If the report's number is higher, the report is newest. Otherwise the review is.

| Newest is | It says | State | Next |
|-----------|---------|-------|------|
| Anything | The ticket has a `Dropped` line | Dropped | Nothing |
| The ticket, with no report | A `Depends on` ticket is not done | Waiting | That ticket |
| The ticket, with no report | No open dependency | Ready | Stage 04 |
| Report | `built` | Awaiting review | Stage 05 |
| Report | `blocked` | Blocked | Stage 05 answers it |
| Review | `changes requested` or `ticket updated` | Back to build | Stage 04 |
| Review | `approved` | Done | Stage 06, or nothing |

## Numbering

Three digits, one higher than the last, never reused. To drop a ticket, keep the file and add a `**Dropped:** [reason]` line under its title.
