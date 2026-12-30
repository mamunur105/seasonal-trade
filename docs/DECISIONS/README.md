# Decision Records

This directory is the source of truth for what has been decided and what has not.

- **Accepted** decisions are binding. See the [ADR index](#adr-index).
- **Pending** decisions are not approved. See the [pending decisions register](#pending-decisions-register). Do not implement anything that depends on one until it is resolved.

## ADR Index

| ADR | Title | Status | Date |
|---|---|---|---|
| [ADR-001](ADR-001-TECHNOLOGY-STACK.md) | Technology stack | Accepted | 2026-12-30 |
| [ADR-002](ADR-002-MULTI-TENANT-ARCHITECTURE.md) | Multi-tenant architecture | Accepted | 2026-12-30 |
| [ADR-003](ADR-003-DIRECT-PERMISSION-ASSIGNMENT.md) | Direct Permission Assignment | Accepted | 2026-12-30 |

## ADR Statuses

| Status | Meaning |
|---|---|
| Proposed | Under discussion. Must not be treated as approved. |
| Accepted | Explicitly approved by the user. Binding. |
| Rejected | Considered and declined. Kept for history. |
| Superseded | Replaced by a newer ADR, which it links to. |

## ADR Rules

1. Record every significant architectural or business-level technical decision in its own ADR.
2. Only explicit user approval moves an ADR to Accepted.
3. Never silently change an Accepted decision, and never rewrite an ADR to hide an earlier one.
4. To change an Accepted decision, write a new ADR that explains the reason and impact. After approval, mark the old ADR Superseded and link the two.
5. The only edits allowed to an Accepted ADR are its status, links to related decisions, and corrections that do not alter its meaning.
6. Number ADRs sequentially and never reuse a number. File name: `ADR-NNN-SHORT-TITLE.md`.

## ADR Template

```markdown
# ADR-NNN: Title

- **Status:** Proposed
- **Date:** YYYY-MM-DD

## Context
## Problem Statement
## Decision
## Alternatives Considered
## Consequences
## Related Decisions
```

## Pending Decisions Register

Every open question has one ID here. Other documents link to the ID instead of restating the question.

"Needed by" is the latest point at which the decision can be made without blocking or reworking a sub-project.

### Platform and Tooling

| ID | Decision needed | Needed by |
|---|---|---|
| PD-01 | Authentication provider or library, sign-in methods, and session strategy | Sub-project 01 design |
| PD-02 | Tenant isolation mechanism: database layout, and whether PostgreSQL row-level security backs up application checks | Sub-project 01 design |
| PD-06 | Versions of Next.js, Prisma, PostgreSQL and Node.js, and the package manager | Sub-project 01 implementation |
| PD-07 | When to use Server Actions and when to use Route Handlers | Sub-project 01 design |
| PD-08 | Test tools and continuous integration | Sub-project 01 implementation |
| PD-09 | Styling and supporting libraries (UI, validation, charts). Tailwind CSS is **proposed** for styling | Sub-project 01 implementation; charts by 06 |
| PD-10 | Hosting, deployment, environments, backup and recovery | Before first deployment |
| PD-11 | Caching, including whether Redis is needed | When a measured need appears |
| PD-12 | Background jobs or queues | When a feature needs them |
| PD-13 | File or object storage | When a feature needs it |
| PD-14 | External services such as email or SMS delivery | Sub-project 01 design, if sign-up or invitations need them |

### Organizations and Access

| ID | Decision needed | Needed by |
|---|---|---|
| PD-03 | Permission catalog and structure, including which permissions apply per Organization and which per Storage | Sub-project 01 design |
| PD-04 | Ownership: one or several Owners, and the rules for transfer | Sub-project 01 design |
| PD-05 | How a User joins or leaves an Organization, and what happens to their permissions | Sub-project 01 design |

### Inventory and Purchasing

| ID | Decision needed | Needed by |
|---|---|---|
| PD-16 | Units of measure, unit conversion, and quantity precision | Sub-project 02 design |
| PD-17 | Whether stock may go below zero | Sub-project 02 design |
| PD-18 | How current stock is derived: summed on read, or a maintained balance reconciled to the ledger | Sub-project 02 design |
| PD-19 | Opening stock entry, and any movement types beyond the confirmed list | Sub-project 02 design |
| PD-20 | Transfer process: completed in one step, or dispatched and received separately | Sub-project 02 design |
| PD-31 | Whether transfers can carry costs, and how those affect inventory value | Sub-project 02 design |
| PD-22 | How additional purchase expenses are divided across the products in a Purchase | Sub-project 03 design |
| PD-23 | Whether a Purchase must be fully allocated at once, or can be received in parts | Sub-project 03 design |
| PD-32 | Whether a Purchase records a supplier name as plain text. A supplier module is out of scope | Sub-project 03 design |

### Money, Sales, and Profit

| ID | Decision needed | Needed by |
|---|---|---|
| PD-15 | Currency and time zone rules: one per Organization or more, and rounding | Sub-project 01 design |
| PD-21 | Inventory costing method, such as FIFO, weighted average, or per-lot | Sub-project 02 design |
| PD-24 | How posted transactions are corrected, cancelled, or returned | Sub-project 02 design |
| PD-25 | Which expenses count in profit and loss, and whether any are allocated to products or Storages | Sub-project 04 design |
| PD-26 | Whether payments and outstanding balances are tracked for purchases and sales. Not requested so far | Sub-project 03 design |
| PD-27 | Market price definition: per Organization or per Storage, and how missing or old prices are handled | Sub-project 05 design |

PD-21 is listed early on purpose. Costing determines what the inventory ledger and purchase records must store, although profit is not calculated until sub-project 04.

### Data and Reporting

| ID | Decision needed | Needed by |
|---|---|---|
| PD-28 | Retention beyond five years, archiving, and what happens when an Organization is closed | Sub-project 01 design |
| PD-29 | Reporting year (calendar, fiscal, or seasonal) and export formats | Sub-project 06 design |
| PD-30 | Interface languages and localization | Sub-project 01 design |

### Resolving a Pending Decision

1. Present the options, trade-offs, and a recommendation to the user.
2. After approval, record the result: an ADR for a significant decision, or the module design for a local one.
3. Move the row to [Resolved](#resolved) with a link. Never reuse its ID.

### Resolved

None yet.
