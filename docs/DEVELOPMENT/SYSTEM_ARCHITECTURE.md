# System Architecture

This page describes the high-level structure. Detailed designs are written per module when each sub-project begins.

**Status:** the technologies and tenant rules are Accepted. The layering below is a **proposed** baseline, to be confirmed in the sub-project 01 design.

## Overview

```mermaid
flowchart TD
    B[Browser: React interface] --> E[Server entry points: Next.js]
    E --> S[Business logic by module]
    S --> D[Data-access layer: tenant and permission enforcement]
    D --> P[Prisma]
    P --> DB[(PostgreSQL)]
```

## Proposed Layers

| Layer | Responsibility | Must not |
|---|---|---|
| Interface | Display data and collect input | Decide authorization or hold business rules |
| Server entry points | Validate input, call business logic, return safe results | Query the database directly |
| Business logic | Apply business rules and coordinate transactions | Depend on interface code |
| Data access | Establish the User and Organization context, enforce access, run queries | Accept an unverified Organization ID |

Server entry points include pages that load data, Server Actions, and Route Handlers. How they are divided is open (PD-07).

## Module Dependencies

```mermaid
flowchart LR
    M1[01 Auth and Organizations] --> M2[02 Products and Inventory]
    M2 --> M3[03 Purchases]
    M3 --> M4[04 Sales and Expenses]
    M4 --> M5[05 Market Prices and Profit/Loss]
    M5 --> M6[06 Reports and Analytics]
```

Later modules may also use earlier modules directly. Earlier modules must not depend on later ones.

## Architectural Principles

1. **One source for stock.** Only the inventory ledger changes stock. Purchases, sales, transfers, and adjustments all record movements through it.
2. **Atomic business operations.** A transaction and its inventory movements succeed or fail together.
3. **One source for each calculation.** Stock, cost, and profit rules each live in one place and are reused by reports.
4. **Preserved history.** Financial, inventory, and price records are not silently overwritten.
5. **Verified context.** Every Organization-scoped operation runs with a verified User and Organization.

## Open Decisions

PD-02, PD-07, PD-10 to PD-14, and PD-18 in the [pending decisions register](../DECISIONS/README.md#pending-decisions-register).

## Related Documents

- [Multi-Tenant Architecture](MULTI_TENANT_ARCHITECTURE.md)
- [Authentication and Authorization](AUTHENTICATION_AUTHORIZATION.md)
- [Database Design](DATABASE_DESIGN.md)
