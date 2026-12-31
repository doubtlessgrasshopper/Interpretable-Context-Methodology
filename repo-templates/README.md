# Repo Templates

Starting points for whole repos, where `workspaces/` holds pipelines you run inside this one.

| Template | For |
|----------|-----|
| [grill-to-ship](grill-to-ship/) | An app, service, or library that you and Claude plan with the [mattpocock skills](https://github.com/mattpocock/skills), a builder agent builds, and Claude reviews |

Each template's README says how to use it and where it departs from [`_core/CONVENTIONS.md`](../_core/CONVENTIONS.md).

## Publish One as a GitHub Template

GitHub templates are whole repos, so each folder here needs a repo of its own.

1. Create an empty repo with the folder's name.
2. Copy everything inside the folder to its root, including `.gitignore` and `.github/`, and push.
3. In the new repo's Settings, under General, check **Template repository**.

From then on, that repo is the template's home. Replace the folder here with a link to it, so there is only one copy to update.
