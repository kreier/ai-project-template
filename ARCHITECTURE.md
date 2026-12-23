# Architecture

This document describes the current architecture of the project.

It should explain **how the system works**, not serve as a development diary
or task list.

---

## Overview

<!--
Give a concise description of the complete system.

A new developer should be able to understand the major components after
reading this section.
-->

TODO: Describe the overall architecture.

---

## System diagram

<!--
Use a simple ASCII diagram or a Mermaid block where useful.

Example:

    Data source
        |
        v
    Processing
        |
        v
    Database
        |
        v
    API
        |
        v
    Frontend
-->

TODO: Add a system diagram if useful.

---

## Components

### Component 1

TODO: Describe the component, its responsibility, and important interfaces.

### Component 2

TODO: Describe the component.

<!--
Add or remove component sections as appropriate.
-->

---

## Data flow

<!--
Describe how important data moves through the system.

Questions to answer:
- Where does data originate?
- How is it transformed?
- Where is it stored?
- How is it consumed?
-->

TODO: Describe important data flows.

---

## External interfaces

<!--
Document important APIs, repositories, services, protocols, or other
interfaces with systems outside this repository.
-->

TODO: Document external interfaces.

---

## Important invariants

These rules must not be violated without an explicit architectural decision.

- TODO: Add invariant.
- TODO: Add invariant.
- TODO: Add invariant.

<!--
Examples:

- The database is the authoritative source of truth.
- Generated JSON must never be edited manually.
- The frontend must remain deployable as a static application.
- Credentials must never be exposed to clients.
-->

---

## Persistence and data storage

TODO: Describe databases, files, caches, or other persistent storage.

---

## Build and deployment architecture

TODO: Describe how the project is built and deployed.

---

## Security architecture

TODO: Document relevant authentication, authorization, credential,
and trust-boundary decisions.

---

## Architectural decisions

<!--
Record decisions that future developers or AI agents should understand.

For substantial decisions, explain:
1. What was decided?
2. Why?
3. What alternatives were considered?
4. What constraints does the decision create?
-->

### Decision: TODO

**Decision:** TODO

**Reason:** TODO

**Consequences:** TODO

---

## Known architectural limitations

<!--
Document intentional limitations or technical debt that future agents should
not accidentally "fix" without understanding the reason.
-->

- TODO

---

## Keeping this document current

Update this document when:

- components are added or removed;
- responsibilities change;
- data flow changes;
- important interfaces change;
- architectural invariants change;
- significant architectural decisions are made.

Do not add implementation details that are likely to become stale unless
they are architecturally significant.
