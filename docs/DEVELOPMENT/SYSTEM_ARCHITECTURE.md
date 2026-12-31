# System Architecture

This page describes the high-level structure. Detailed designs are written per module when each sub-project begins.

**Status:** the technologies, tenant rules, [API interface](#api-interface), and [stock ledger and balance](../DECISIONS/ADR-006-STOCK-LEDGER-AND-BALANCE.md) are Accepted. The rest of the layering below is a **proposed** baseline, to be confirmed in the sub-project 01 design.

## Overview

```mermaid
flowchart TD
    B[Browser: React interface] --> E[API: Next.js Route Handlers]
    E --> S[Business logic by module]
    S --> D[Data-access layer: tenant and permission enforcement]
    D --> P[Prisma]
    P --> DB[(PostgreSQL)]
```

## Proposed Layers

| Layer | Responsibility | Must not |
|---|---|---|
| Interface | Display data and collect input | Decide authorization or hold business rules |
| API (Route Handlers) | Validate input, call business logic, return safe results | Query the database directly |
| Business logic | Apply business rules and coordinate transactions | Depend on interface code |
| Data access | Establish the User and Organization context, enforce access, run queries | Accept an unverified Organization ID |

## API Interface

Approved in [PD-07](../DECISIONS/README.md#resolved):

- Route Handlers are the application's only API interface. Server Actions are not used.
- The web application uses the Route Handler API. If a mobile app is built in the future, it will use the same API.
- Business logic lives in shared server-side functions or services, so it is never implemented twice.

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

1. **One source for stock.** Only the inventory ledger changes stock. Purchases, sales, transfers, and adjustments all record movements through it. The maintained balance is updated only with its movement and is reconciled to the ledger ([ADR-006](../DECISIONS/ADR-006-STOCK-LEDGER-AND-BALANCE.md)).
2. **Atomic business operations.** A transaction and its inventory movements succeed or fail together.
3. **One source for each calculation.** Stock, cost, and profit rules each live in one place and are reused by reports.
4. **Preserved history.** Financial, inventory, and price records are not silently overwritten.
5. **Verified context.** Every Organization-scoped operation runs with a verified User and Organization.

## Open Decisions

PD-10 to PD-13 in the [pending decisions register](../DECISIONS/README.md#pending-decisions-register).

## Related Documents

- [Multi-Tenant Architecture](MULTI_TENANT_ARCHITECTURE.md)
- [Authentication and Authorization](AUTHENTICATION_AUTHORIZATION.md)
- [Database Design](DATABASE_DESIGN.md)
