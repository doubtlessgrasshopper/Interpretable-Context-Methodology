# {{PROJECT_NAME}}

{{PROJECT_SUMMARY}}

## Set Up This Repo

This repo was just created from a template. Open it in Claude Code and type `setup`. You answer one short list of questions, and setup fills in the files and then deletes this section.

## Install and Run

The commands are in the Commands table in [AGENTS.md](AGENTS.md).

## How Work Happens Here

Each piece of work goes through the folders in [stages/](stages/), in number order. Every stage writes a plain file you can edit before the next stage reads it. Small changes skip ahead: [CONTEXT.md](CONTEXT.md) shows where each kind of work starts.

| To see | Open |
|--------|------|
| What the product is and is not | [docs/reference/product.md](docs/reference/product.md) |
| How it is built | [docs/reference/architecture.md](docs/reference/architecture.md) |
| Why it is built that way | [docs/adr/](docs/adr/) |
| What is being worked on | Type `status` in Claude Code. Approved work waits as an open pull request. |
| Where a new document should go | [docs/document-guide.md](docs/document-guide.md) |

The structure follows the [Interpretable Context Methodology](https://github.com/RinDig/Interpretable-Context-Methodology) by Jake Van Clief.
