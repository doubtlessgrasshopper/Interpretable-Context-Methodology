# Repo Templates

Starting points for whole repos, where `workspaces/` holds pipelines you run inside this one.

| Template | For |
|----------|-----|
| [software-project](software-project/) | An app, service, or library that Claude designs and reviews and Gemini builds |

## Publish It as a GitHub Template

GitHub templates are whole repos, so this folder needs a repo of its own.

1. Create an empty private repo.
2. Copy everything inside `software-project/` to its root, including `.gitignore` and `.github/`, and push.
3. In the new repo's Settings, under General, check **Template repository**.

From then on, that repo is the template's home. Replace `software-project/` here with a link to it, so there is only one copy to update.

## Start a Project

1. On the template repo, choose **Use this template**, then **Create a new repository**.
2. Open the new repo in Claude Code and type `setup`.
3. Answer the seven questions in one reply. Only question 2, what the project does, needs an answer. The rest have defaults.
4. Describe the first feature. It starts at stage 01.

GitHub copies the template once. Later improvements to the template do not reach projects already made from it.

## Where It Departs from ICM

The template follows [`_core/CONVENTIONS.md`](../_core/CONVENTIONS.md), with these changes for software:

| ICM | Here | Why |
|-----|------|-----|
| Each stage writes to its own `output/` | Artifacts go in `docs/specs/` and `docs/tickets/` | A ticket is written, built, and reviewed in three stages, so it needs one place. Pull requests also link to it. |
| Outputs are not committed | Everything is committed | In software, the record of why is worth keeping |
| `status` checks for files in `output/` | `status` reads each ticket's newest round | Many tickets are open at once, at different stages |
| `CLAUDE.md` holds Layer 0 | `AGENTS.md` holds it and `CLAUDE.md` imports it | Agents from two companies read the same rules |
| No branching rules | One branch and one pull request per ticket | Tickets can be built at the same time, and a build can be reviewed from any machine |
| `setup/` stays in the workspace | `setup` deletes itself at the end | A project is set up once |

Contracts, checkpoints, audits, layers, one home per fact, and line limits are unchanged.

## Bringing In an Existing Project

The template only adds files beside the code, so a mature project can take it on in steps and stop at any of them.

1. **Overlay.** Add `AGENTS.md`, `CLAUDE.md`, `CONTEXT.md`, `stages/`, and any missing templates, merging with any that exist. If the project already uses `CONTEXT.md` as a glossary, move that to `docs/reference/glossary.md` first. Leave other docs where they are and point the Inputs tables at them. No code moves.
2. **Fill in as you go.** Write `product.md`, `architecture.md`, and `conventions.md` when the next feature needs them. Old specs and tickets stay as history.
3. **Tidy, only if it hurts.** Merge documents when two of them disagree.

Try step 1 on one project before doing the rest.
