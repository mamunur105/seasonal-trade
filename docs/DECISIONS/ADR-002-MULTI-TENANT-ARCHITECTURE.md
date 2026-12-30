# ADR-002: Multi-Tenant Architecture

- **Status:** Accepted
- **Date:** 2026-12-30

## Context

The platform serves many independent businesses. A User can create or belong to several of them. A business may hold stock in several warehouses and shops.

## Problem Statement

What is the unit of tenancy, how do physical locations relate to it, and where is isolation enforced?

## Decision

1. The **Organization** is the tenant and the data-isolation boundary. One Organization represents exactly one independent business.
2. A User can create or belong to multiple Organizations.
3. All business data belongs to exactly one Organization and is never mixed with another's.
4. A **Storage** is an inventory location inside one Organization. It is not a tenant.
5. There is **no Branch entity** in the current business model.
6. Tenant authorization is enforced on the server, at the data-access layer, for every Organization-scoped operation.

This decision does not choose the database layout or the technical isolation mechanism. That is **PD-02** in the [pending decisions register](README.md#pending-decisions-register).

## Alternatives Considered

The approved requirements stated this model directly. These alternatives are recorded for context:

| Alternative | Why it does not fit |
|---|---|
| Treat each Storage as a tenant | Transfers and multi-location purchases would cross tenant boundaries |
| Add a Branch level between Organization and Storage | Excluded by the requirements |
| One tenant per User | A User can belong to several businesses, and a business can have several Users |

## Consequences

**Positive**

- One clear boundary for security, queries, and reporting.
- Transfers and split purchases stay within one tenant.

**Negative**

- Every Organization-scoped read and write needs a verified Organization context.
- A missed check could expose another business's data, so isolation needs dedicated tests. See [Testing Strategy](../DEVELOPMENT/TESTING_STRATEGY.md).
- Introducing branches later would require a new ADR and a data migration.

## Related Decisions

- [ADR-001: Technology stack](ADR-001-TECHNOLOGY-STACK.md)
- [ADR-003: Direct Permission Assignment](ADR-003-DIRECT-PERMISSION-ASSIGNMENT.md)
- Database layout and isolation checks: [PD-02](README.md#resolved), Accepted
- Pending: PD-28
