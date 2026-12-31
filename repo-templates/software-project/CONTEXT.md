# Task Routing

Find the row that matches what you have. Open that contract and nothing else yet.

| You have | Go to |
|----------|-------|
| A new idea or feature | `stages/01-brief/CONTEXT.md` |
| An approved brief | `stages/02-design/CONTEXT.md` |
| An approved design | `stages/03-ticket/CONTEXT.md` |
| A small change that needs no design decision and fits in one ticket | `stages/03-ticket/CONTEXT.md` |
| A bug | Find the cause first, then `stages/03-ticket/CONTEXT.md` |
| A ticket to build, or a review sending one back | `stages/04-build/CONTEXT.md` |
| A build report with no review of that round | `stages/05-review/CONTEXT.md` |
| Approved work to ship | `stages/06-release/CONTEXT.md` |
| A typo, docs, or config fix | Make the change directly on `main` |

## Shared Resources

| Resource | Location | Contains |
|----------|----------|----------|
| Product | `docs/reference/product.md` | Who it is for, goals, non-goals |
| Architecture | `docs/reference/architecture.md` | Stack, components, boundaries |
| Conventions | `docs/reference/conventions.md` | Code and test rules the linter cannot check |
| Design system | `docs/reference/design-system.md` | Look, screen states, accessibility |
| Glossary | `docs/reference/glossary.md` | What this project's words mean |
| Decisions | `docs/adr/CONTEXT.md` | One line per decision, to pick which to read |
| Document guide | `docs/document-guide.md` | Where each kind of document belongs |
