# Documentation Rules

These rules are mandatory for every contributor, including AI coding agents.

## Where Information Belongs

Each fact has one home. Other documents link to it.

| Information | Location |
|---|---|
| Confirmed business rules | [Business Requirements](BUSINESS_REQUIREMENTS.md) |
| Terms, scope, and roadmap | [Project Overview](PROJECT_OVERVIEW.md) |
| Accepted decisions | [ADRs](../DECISIONS/README.md#adr-index) |
| Open questions | [Pending decisions register](../DECISIONS/README.md#pending-decisions-register) |
| Technical guidance | `docs/DEVELOPMENT/` |
| Module scope and status | The README in each `docs/MODULES/` directory |
| Module designs and plans | The same module directory, created when the module begins |

## Decision Governance

1. Follow approved decisions, and never change one independently.
2. If a requirement conflicts with an approved decision, stop and report it.
3. Analyze the impact and obtain explicit user approval before documenting a changed decision.
4. Preserve history by following the [ADR rules](../DECISIONS/README.md#adr-rules).

The full process is in [Development Workflow](DEVELOPMENT_WORKFLOW.md#decision-governance).

## Stating Certainty

| Label | Use for |
|---|---|
| Confirmed, Approved, or Accepted | Something the user explicitly approved |
| Proposed | A suggestion awaiting approval |
| Open or Pending | A question with no selected answer |

Never present an assumption as a fact. If information is missing, add it to the pending decisions register.

## If Documents Disagree

Stop and report the conflict. Do not choose a side silently. While it is unresolved, a newer Accepted ADR takes precedence over an older one, and an Accepted ADR takes precedence over general guidance.

## When to Update

| Change | Update |
|---|---|
| A decision is approved | ADR or module design, the register, and affected pages |
| A business rule is approved or changed | Business Requirements and affected modules |
| A module changes stage | Its README, the [roadmap](PROJECT_OVERVIEW.md#roadmap), and the [root README](../../README.md) |
| A technology is approved | [Technology Stack](TECHNOLOGY_STACK.md) |

Update documentation as part of the same task as the change.

## Identifiers

- Business rule IDs (`PUR-3`), decision IDs (`PD-21`), and ADR numbers are permanent.
- Never renumber or reuse them. Mark a withdrawn rule as withdrawn.

## Writing Style

1. Write in clear, professional English.
2. Use the [glossary](PROJECT_OVERVIEW.md#glossary) terms.
3. Prefer short sections, lists, and tables.
4. Use relative links within the repository, and check them after moving or renaming a file.
5. Use ISO dates: `YYYY-MM-DD`.
6. Do not include secrets or real customer data.

## Module Statuses

`Not started` → `In design` → `Awaiting approval` → `In progress` → `In verification` → `Complete`
