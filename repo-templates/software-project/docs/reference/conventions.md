# Conventions

Code and test rules that the linter cannot check. If a tool can enforce a rule, put it in the tool's config and leave it out of here.

## House Rules

{{HOUSE_RULES}}

## Tests

- Each acceptance criterion gets a test that fails without the change.
- Tests go through the same interface callers use, so the inside can change freely.
- A bug fix starts with a test that reproduces the bug.

## Shared Values

Colors, sizes, timings, limits, and addresses are defined once and imported everywhere.

- Location: undecided

## Settings and Secrets

- List each variable's name and purpose in `.env.example`. Create that file with the first variable.
- Real values stay in `.env` or the host's secret store, and out of git.

## Dependencies

A new runtime dependency is named in the design with the reason for it. The builder adds only what the ticket names.
