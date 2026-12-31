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
| [ADR-004](ADR-004-AUTHENTICATION-STRATEGY.md) | Authentication strategy | Accepted | 2026-12-31 |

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
| PD-08 | Test tools and continuous integration | Sub-project 01 implementation |
| PD-09 | Styling and supporting libraries (UI, validation, charts). Tailwind CSS is **proposed** for styling | Sub-project 01 implementation; charts by 06 |
| PD-10 | Hosting, deployment, environments, backup and recovery | Before first deployment |
| PD-11 | Caching, including whether Redis is needed | When a measured need appears |
| PD-12 | Background jobs or queues | When a feature needs them |
| PD-13 | File or object storage | When a feature needs it |

### Access and Membership

| ID | Decision needed | Needed by |
|---|---|---|
| PD-33 | The permission list, permission definitions, and naming convention, including which permission allows adding a Product during a Purchase (PUR-7). Who manages permissions is already approved (ACC-7, ACC-8) | Sub-project 01 design |
| PD-34 | Which fields a member departure entry in the audit log contains, and whether removal by the Owner is recorded and handled the same way as leaving voluntarily | Sub-project 01 design |

### Inventory and Purchasing

| ID | Decision needed | Needed by |
|---|---|---|
| PD-16 | Units of measure and the supported unit list, unit conversion, quantity precision, and whether a Product's unit can change after it has transactions | Sub-project 02 design |
| PD-17 | Whether stock may go below zero | Sub-project 02 design |
| PD-18 | How current stock is derived: summed on read, or a maintained balance reconciled to the ledger | Sub-project 02 design |
| PD-19 | Opening stock entry, and any movement types beyond the confirmed list | Sub-project 02 design |
| PD-20 | Transfer process: completed in one step, or dispatched and received separately | Sub-project 02 design |
| PD-31 | Whether transfers can carry costs, and how those affect inventory value | Sub-project 02 design |
| PD-35 | Whether low-stock alerts are needed, including thresholds, badges, and dashboard indicators. Not approved | Sub-project 02 design |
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

| ID | Status | Date | Decision | Not covered, still open |
|---|---|---|---|---|
| PD-01 | Accepted | 2026-12-30 | Passwordless email sign-in, supporting both Magic Link and OTP. No password-based login. See [Authentication Methods](../DEVELOPMENT/AUTHENTICATION_AUTHORIZATION.md#authentication-methods) | None. The library and session strategy were approved on 2026-12-31 ([D1](#follow-up-approvals)) |
| PD-02 | Accepted | 2026-12-30 | One shared PostgreSQL database, `organization_id` on Organization-owned records, and server-side membership and permission checks. See [Multi-Tenant Architecture](../DEVELOPMENT/MULTI_TENANT_ARCHITECTURE.md#database-layout) | None |
| PD-03 | Accepted | 2026-12-30 | Permissions assigned directly to Users at Organization level. No roles, bundles, or Storage-level permissions. See [Authorization Rules](../DEVELOPMENT/AUTHENTICATION_AUTHORIZATION.md#authorization-rules) | The permission list, definitions, and naming convention (PD-33). Who may grant permissions was approved on 2026-12-31 ([D2](#follow-up-approvals)) |
| PD-04 | Accepted | 2026-12-30 | The creator becomes the Owner, every Organization has an Owner, and there is no Ownership Transfer. See [Owner Protection](../DEVELOPMENT/AUTHENTICATION_AUTHORIZATION.md#owner-protection-and-escalation) | None. No other way to become an Owner is approved |
| PD-05 | Accepted | 2026-12-30 | Users join by email invitation from an Owner, with acceptance and confirmation before access. See [Organization Invitations](../DEVELOPMENT/AUTHENTICATION_AUTHORIZATION.md#organization-invitations) | Departure audit details (PD-34). The rest of the membership lifecycle was approved on 2026-12-31 ([D3](#follow-up-approvals)) |
| PD-06 | Accepted | 2026-12-30 | Latest stable Next.js, TypeScript, PostgreSQL, and Prisma, and the latest LTS release of Node.js, with pnpm as the package manager. Exact version numbers are set at project setup. See [Technology Stack](../DEVELOPMENT/TECHNOLOGY_STACK.md#versions-and-package-manager) | None |
| PD-07 | Accepted | 2026-12-30 | Route Handlers are the only API interface. Server Actions are not used. See [API Interface](../DEVELOPMENT/SYSTEM_ARCHITECTURE.md#api-interface) | None |
| PD-14 | Accepted | 2026-12-30 | Resend is the email provider for Magic Link, OTP, and Organization invitations. SMS is out of scope. See [Technology Stack](../DEVELOPMENT/TECHNOLOGY_STACK.md#email) | None |

### Follow-up Approvals

These approvals settle points that PD-01, PD-03, and PD-05 left open. D1 to D3 are the labels used in the approval request.

| Label | Completes | Status | Date | Decision | Still open |
|---|---|---|---|---|---|
| D1 | PD-01 | Approved | 2026-12-31 | Better Auth with database sessions, supporting Magic Link and Email OTP. No passwords. See [ADR-004](ADR-004-AUTHENTICATION-STRATEGY.md) | None |
| D2 | PD-03 | Approved | 2026-12-31 | Only the Organization Owner can grant, change, or revoke permissions. Delegation is not allowed. See [Permission Management](../DEVELOPMENT/AUTHENTICATION_AUTHORIZATION.md#permission-management) | PD-33 |
| D3 | PD-05 | Approved | 2026-12-31 | Permissions selected at invitation, joining by explicit confirmation, invitation cancellation, member removal, and voluntary departure. See [Organization Invitations](../DEVELOPMENT/AUTHENTICATION_AUTHORIZATION.md#organization-invitations) and [Leaving an Organization](../DEVELOPMENT/AUTHENTICATION_AUTHORIZATION.md#leaving-an-organization) | PD-34 |

## Approved Business Rules

These rules were approved directly by the user and are not pending. The full wording is in [Business Requirements](../DEVELOPMENT/BUSINESS_REQUIREMENTS.md).

| Rules | Approved decision | Date |
|---|---|---|
| ORG-8 | Every Organization has an Owner. Ownership Transfer is not part of the approved scope | 2026-12-30 |
| ORG-11, ORG-12 | Creating an Organization requires only a name, and the creator becomes its Owner | 2026-12-30 |
| ORG-13, ORG-14 | Owners can edit the Organization name. Identifiers and existing records are unaffected | 2026-12-30 |
| ORG-15, ORG-16 | Invitations are valid for 7 days, then expire. The Owner can send a new one | 2026-12-30 |
| ORG-17 to ORG-19 | The Owner selects permissions when inviting, the invitee signs in with the invited email and presses Join, and the Owner can cancel a pending invitation | 2026-12-31 |
| ORG-20 to ORG-24 | The Owner can remove members. Members can leave, but the Owner cannot. Leaving revokes all permissions, is audited, and keeps historical records | 2026-12-31 |
| ACC-5 | Permission changes are logged with five approved fields | 2026-12-30 |
| ACC-7, ACC-8 | Only the Owner manages permissions, and delegation is not allowed | 2026-12-31 |
| ORG-6 | A User can work in multiple Organizations simultaneously | 2026-12-30 |
| ORG-4, ORG-7 | Organization data is strictly isolated, and access requires permission in that Organization | 2026-12-30 |
| RPT-7 | Reports are always Organization-specific. Combined Organization reporting is prohibited | 2026-12-30 |
| NAV-1 to NAV-12 | Simplified navigation without submenus, page-level tabs, Products as a main item, and merged pages. No approved functionality is removed | 2026-12-31 |
| PUR-7 to PUR-11 | A Product can be added from the New Purchase product selector, with only a name and unit, without losing purchase data. Not available in New Sale | 2026-12-31 |
| PUR-12, PUR-13 | A Purchase goes to one Storage by default, with an optional Split. Costs are never duplicated | 2026-12-31 |
| PUR-14 | The purchase form shows the Product's unit, with no conversion or unit-based calculation. PD-16 stays open | 2026-12-31 |

**Label note:** the approval requests called Organization creation "PD-06" and invitation validity "PD-07". Those IDs belong to other decisions in this register: versions (PD-06) and the server interface (PD-07). The approved rules are therefore identified as ORG-11 and ORG-12 (creation), and ORG-15 and ORG-16 (invitation validity).
