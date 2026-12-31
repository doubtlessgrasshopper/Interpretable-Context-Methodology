# {{PROJECT_NAME}}

{{PROJECT_SUMMARY}}

Work moves through numbered stages. Each stage has a contract that says what to read, what to do, and what to write. Find your stage in `CONTEXT.md`, then follow its contract.

## Map

| Path | Holds |
|------|-------|
| `CONTEXT.md` | Task routing: which stage to start at |
| `stages/` | One contract per stage |
| `docs/reference/` | Rules that stay true across tasks |
| `docs/adr/` | Decisions and why they were made |
| `docs/specs/` | Briefs and designs, one pair per feature |
| `docs/tickets/` | Tickets, build reports, and reviews |

## Roles

| Who | Role | Stages |
|-----|------|--------|
| Claude | Architect, UI designer, reviewer | 01, 02, 03, 05, 06 |
| Gemini (Antigravity CLI, `agy`) | Implementer | 04 |
| Human | Decides at every checkpoint | All |

- **Claude** writes specs, ADRs, tickets, and reviews. It writes feature code or tests only when the human asks. Tiny changes, prototypes, and docs are fine.
- **Gemini** builds one ticket at a time, changes only the files in its scope, leaves the work uncommitted, and writes the report beside the ticket.

## Commands

| To | Run |
|----|-----|
| Install | `{{INSTALL_COMMAND}}` |
| Run | `{{RUN_COMMAND}}` |
| Test | `{{TEST_COMMAND}}` |
| Lint | `{{LINT_COMMAND}}` |

## Triggers

| Keyword | Action |
|---------|--------|
| `setup` | Follow `setup/questionnaire.md` |
| `status` | List every ticket's state using `docs/tickets/CONTEXT.md`, then any approved brief or design that has no tickets yet |

## Rules

- Load what your stage's Inputs table lists. Go wider only when the task forces it, and say so.
- Every fact has one home. Before you create a document, find its home in `docs/document-guide.md`.
- `CONTEXT.md` files hold routing only. Domain terms go in `docs/reference/glossary.md`, even when a skill says to put them in `CONTEXT.md`.
- Learn patterns from `docs/reference/` and the current code. Old specs and tickets are history.

## Definition of Done

A ticket is done when every acceptance criterion is met, Claude has rerun the tests and lint and they pass, the newest review says `approved`, and any reference doc the change made wrong is corrected.
