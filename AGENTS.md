# AI Agent Instructions

This file is the primary entry point for AI agents working on this repository.

## Repository orientation

Before making significant changes, orient yourself using the repository
documentation and the actual source code.

Read these documents as appropriate:

- `STATUS.md` — current implementation state and immediate next steps
- `ARCHITECTURE.md` — system architecture and design decisions
- `TODO.md` — outstanding and planned work
- `CHANGELOG.md` — recent history and historical context

For a substantial feature, refactoring, or architectural change, read all
of the above before proposing an implementation.

Also inspect the relevant source code, configuration, and tests.
Check `git status` and recent commits when they help explain current work.

Do not assume that documentation is more current than the source code.
If documentation and implementation disagree, investigate the discrepancy
and resolve it deliberately.

When the user gives a task, first understand the existing implementation
and its architectural constraints before proposing changes.

Prefer the smallest change that correctly solves the requested problem.
Avoid unrelated refactoring.

---

## Project purpose

<!--
Describe what this repository does.

This section should answer:
"What is this project and why does it exist?"
-->

TODO: Describe the project.

---

## Source of truth

<!--
Identify authoritative sources of information.

Examples:
- database
- CSV files
- API
- generated source
- configuration
- external repository

If generated files exist, explicitly identify where their source data lives.
-->

TODO: Describe the authoritative source(s).

---

## Architecture constraints

<!--
Rules that must not be violated without an explicit architectural decision.

Examples:
- generated files must not be edited manually;
- browser code must never contain credentials;
- API compatibility must be preserved;
- a particular directory is generated;
- a particular service must remain stateless.
-->

TODO: Document important architectural invariants.

---

## Repository structure

<!--
Briefly explain the important directories and files.

Keep this short. Do not turn this into a copy of the entire file tree.
-->

TODO: Describe the important parts of the repository.

---

## Development

<!--
Document the commands needed to work on the project.

Examples:

    npm install
    npm run dev
    npm test
    npm run build

Only include commands that actually exist.
-->

TODO: Document installation, development, testing, and build commands.

---

## Testing

<!--
Explain how changes should be verified.

Include:
- unit tests
- integration tests
- type checking
- linting
- build verification
- manual testing where necessary
-->

TODO: Describe the testing strategy.

---

## Generated files

<!--
List generated files and explain how they are produced.

Generated files should generally not be manually edited.
-->

TODO: Document generated files.

---

## External services and dependencies

<!--
Document important external systems.

Examples:
- GitHub
- Cloudflare
- databases
- APIs
- deployment platforms
-->

TODO: Document important external dependencies.

---

## Configuration and secrets

<!--
Explain where configuration comes from and where secrets are stored.

NEVER put actual secrets in this document.
-->

TODO: Document configuration and secret handling.

---

## Git workflow

<!--
Document project-specific Git conventions.

Examples:
- branch naming
- commit conventions
- pull requests
- release process
-->

TODO: Document Git workflow if special rules exist.

---

## Agent boundaries

Ask for confirmation before:

- performing destructive or irreversible actions (deleting data, resetting git
  history, force-pushing, dropping tables);
- changing CI/CD, deployment, infrastructure, or authentication configs
  unless explicitly requested;
- making external side effects (publishing packages, deploying, sending
  messages, modifying remote issues/PRs) unless requested;
- making broad architectural changes outside the requested scope.

Never:

- commit or expose secrets, tokens, or credentials;
- bypass, disable, or delete failing tests or checks to make a run pass;
- claim a check or build passed without actually running it.

---

## Documentation maintenance

When making a significant change:

- update `ARCHITECTURE.md` if the architecture changes;
- update `STATUS.md` if the current implementation state changes;
- update `TODO.md` when tasks are completed, removed, or added;
- update `CHANGELOG.md` for significant technical or user-visible changes;
- update `AGENTS.md` only when the project's development rules or
  architectural constraints change.

Do not update documentation merely to create noise for trivial changes.

---

## General development rules

- Understand the existing implementation before changing it.
- Prefer small, testable changes.
- Preserve working functionality.
- Do not introduce unnecessary dependencies.
- Do not replace an existing architectural pattern without a reason.
- Do not modify generated files as a substitute for modifying their source.
- Keep secrets and credentials out of source code.
- Run the relevant tests after making changes.
- Run the production build when applicable.
- Report honestly what was verified, what failed, and what was not run.
- Avoid unrelated changes.
- If documentation and implementation disagree, investigate rather than
  silently choosing one.
