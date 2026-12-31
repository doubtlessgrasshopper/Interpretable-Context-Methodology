# Setup

Read this when the human types `setup`. Ask every question below in one message, with the defaults, so they can answer in one reply. Then do the steps under "After the Answers".

These questions set up the project. They are not about its first feature, which starts at stage 01.

### Q1: What is the project called?
- Placeholder: `{{PROJECT_NAME}}`
- Files: `AGENTS.md`, `README.md`
- Default: the repo name

### Q2: In a sentence or two, what does it do, who is it for, and what do they do today without it?
- Placeholder: `{{PROJECT_SUMMARY}}` (one sentence, what and for whom)
- Files: `AGENTS.md`, `README.md`
- Required: this is the one question with no default
- Derive: `{{TARGET_USER}}`, `{{PROBLEM}}`, `{{GOALS}}` (two to four bullets) in `docs/reference/product.md`

### Q3: What will it deliberately not do?
- Placeholder: `{{NON_GOALS}}`
- Files: `docs/reference/product.md`
- Default: `- None set yet`

### Q4: What is it built with, and are there hard limits, such as versions, offline use, cost, or privacy?
- Placeholders: `{{STACK}}`, `{{LIMITS}}`
- Files: `docs/reference/architecture.md`
- Default: `undecided` for the stack, `- None set yet` for the limits
- Derive: `{{INSTALL_COMMAND}}`, `{{RUN_COMMAND}}`, `{{TEST_COMMAND}}`, `{{LINT_COMMAND}}` in `AGENTS.md`. Use the stack's usual commands. If the stack is undecided, write `undecided` in each.
- Derive: the stack's usual entries at the end of `.gitignore`

### Q5: Does it have a screen? If so, on which platforms, and which two or three products should it feel like?
- Placeholders: `{{UI_PLATFORMS}}`, `{{UI_LOOK}}`
- Files: `docs/reference/design-system.md`
- Default: yes, with both `undecided`
- If NO: delete `docs/reference/design-system.md`, the "Screens" sections of `docs/specs/TEMPLATE-design.md` and `docs/tickets/TEMPLATE.md`, and every line naming `design-system.md` in `CONTEXT.md`, `stages/02-design/CONTEXT.md`, `stages/05-review/CONTEXT.md`, `stages/05-review/references/review-checklist.md`, and `docs/document-guide.md`. In `AGENTS.md`, take "UI designer" out of Claude's role.

### Q6: How does it reach users: an app store, a website, a package, a device, or not released at all?
- Placeholder: `{{RELEASE_TARGET}}`
- Files: `stages/06-release/references/runbook.md`
- Default: `undecided`
- If NOT RELEASED: delete `stages/06-release/`, the table rows naming it in `CONTEXT.md` and `docs/document-guide.md`, and "06" from the Roles table in `AGENTS.md`. In `docs/tickets/CONTEXT.md`, change "Stage 06, or nothing" to "Nothing".

### Q7: What do you always send back in code review? Real examples work best.
- Placeholder: `{{HOUSE_RULES}}`
- Files: `docs/reference/conventions.md`
- Default: `- None set yet`
- Example: "Functions that return null for an error." / "Comments that repeat the code."

---

## After the Answers

1. Replace every placeholder and make the deletions the answers call for.
2. Run this. Every placeholder is filled when it prints nothing:

   ```
   grep -rnE '\{\{[A-Z_]+\}\}' --include='*.md' --exclude-dir=setup .
   ```

3. Show the human `AGENTS.md` and `docs/reference/product.md`, and make their corrections.
4. Delete the "Set Up This Repo" section from `README.md`, the `setup` row from the Triggers table in `AGENTS.md`, and the `setup/` folder.
5. Commit to `main` and push.
6. Offer to change two GitHub settings that a template cannot carry over: allow only squash merging, with the pull request title as the commit message, and delete branches automatically after merging.
7. List anything still marked `undecided`, and offer to start stage 01 with the first feature.
