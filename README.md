# AI Project Template

![GitHub License](https://img.shields.io/github/license/kreier/ai-project-template)
![GitHub Release](https://img.shields.io/github/v/release/kreier/ai-project-template)

A reusable documentation scaffold for repositories developed with AI coding
agents.

Copy these files into a new project:

    AGENTS.md
    ARCHITECTURE.md
    STATUS.md
    TODO.md
    CHANGELOG.md

Then ask an AI coding agent to inspect the repository and populate the
templates from the actual implementation.

## File responsibilities

| File | Purpose |
|---|---|
| `AGENTS.md` | How agents should work |
| `ARCHITECTURE.md` | How the system works |
| `STATUS.md` | Where the project is now |
| `TODO.md` | Where the project is going |
| `CHANGELOG.md` | What happened |

The files are deliberately separated so that an agent can load the amount
of context appropriate to the task.

## Quick Start

1. Copy the five Markdown files into your repository.
   (If you use this repo as a GitHub template, remove
   `.github/workflows/pages.yml`, which is only for this repository's status
   endpoint.)
2. Ask an AI coding agent to inspect the repository and initialize them.
3. Review the generated documentation.
4. Start future sessions with your task; the repository provides the context.

### Initialization prompt

```text
Inspect this repository (code, config, tests, and recent git history) and
populate AGENTS.md, ARCHITECTURE.md, STATUS.md, TODO.md, and CHANGELOG.md
from the actual implementation. Replace TODO placeholders only with verified
facts; leave unknowns explicitly marked. Keep AGENTS.md concise and avoid
duplicating ARCHITECTURE.md.
```

### Multi-agent compatibility

`AGENTS.md` is read natively by many AI coding agents. If you also use a tool
that looks for a different filename (for example `CLAUDE.md` or
`.github/copilot-instructions.md`), create a thin pointer file referencing
`AGENTS.md` instead of duplicating the instructions.
