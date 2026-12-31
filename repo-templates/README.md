# Repo Templates

Starting points for whole repos, where `workspaces/` holds pipelines you run inside this one.

| Template | For |
|----------|-----|
| [software-project](software-project/) | An app, service, or library that you and Claude plan with the [mattpocock skills](https://github.com/mattpocock/skills), Gemini builds, and Claude reviews |

## Publish It as a GitHub Template

GitHub templates are whole repos, so this folder needs a repo of its own.

1. Create an empty private repo.
2. Copy everything inside `software-project/` to its root, including `.gitignore` and `.github/`, and push.
3. In the new repo's Settings, under General, check **Template repository**.

From then on, that repo is the template's home. Replace `software-project/` here with a link to it, so there is only one copy to update.

## Start a Project

1. On the template repo, choose **Use this template**, then **Create a new repository**.
2. Open the new repo in Claude Code and type `setup`.
3. Answer its three questions.
4. Type `/mattpocock-skills:grill-with-docs` and your first idea. The first grilling also settles the stack, goals, rules, and look.

GitHub copies the template once. Later improvements to the template do not reach projects already made from it.

## How the Skills Fit

The skills run stages 01 to 03, and the stage contracts tell them where to write. `docs/agents/` holds what `/setup-matt-pocock-skills` would have written, so that command is not needed.

| Skill's habit | Here | Why |
|---------------|------|-----|
| The glossary is the root `CONTEXT.md` | It is `docs/reference/glossary.md`, and `CONTEXT-MAP.md` points there | ICM uses `CONTEXT.md` for routing |
| Specs and tickets go to GitHub issues or `.scratch/` | They go to `docs/specs/` and `docs/tickets/` | Both agents read them, and reports and reviews sit beside them |
| Tickets leave out file paths, which go stale | A ticket gets exact paths once nothing blocks it | Gemini builds from the ticket alone, without guessing |
| `implement` builds, reviews itself, and commits | Gemini builds, and Claude reviews in a fresh session | The builder should not be the only reviewer |

## Where It Departs from ICM

The template follows [`_core/CONVENTIONS.md`](../_core/CONVENTIONS.md), with these changes for software:

| ICM | Here | Why |
|-----|------|-----|
| Each stage writes to its own `output/` | Artifacts go in `docs/specs/` and `docs/tickets/` | A ticket is written, built, and reviewed in three stages, so it needs one place. Pull requests also link to it. |
| Outputs are not committed | Everything is committed | In software, the record of why is worth keeping |
| `status` checks for files in `output/` | `status` reads each ticket's newest round | Many tickets are open at once, at different stages |
| `CLAUDE.md` holds Layer 0 | `AGENTS.md` holds it and `CLAUDE.md` imports it | Agents from two companies read the same rules |
| No branching rules | One branch and one pull request per ticket | Tickets can be built at the same time, and a build can be reviewed from any machine |
| You go back by editing an earlier output by hand | A `rethink` verdict, specs that stay live, and a `retro` after each feature | Building teaches things the plan missed, and the tickets still waiting need to hear about it |
| `setup/` stays in the workspace | `setup` deletes itself at the end | A project is set up once |

Contracts, checkpoints, audits, layers, one home per fact, and line limits are unchanged.

## Bringing In an Existing Project

The template only adds files beside the code, so a mature project can take it on in steps and stop at any of them.

1. **Overlay.** Add `AGENTS.md`, `CLAUDE.md`, `CONTEXT.md`, `stages/`, and any missing templates, merging with any that exist. If the project already uses `CONTEXT.md` as a glossary, move that to `docs/reference/glossary.md` first. If its tickets are in GitHub issues or `.scratch/`, keep them there and say so in `docs/agents/issue-tracker.md`. Leave other docs where they are and point the Inputs tables at them. No code moves.
2. **Fill in as you go.** Let the next few grillings write `product.md`, `architecture.md`, and `conventions.md`. Old specs and tickets stay as history.
3. **Tidy, only if it hurts.** Merge documents when two of them disagree.

Try step 1 on one project before doing the rest.
