# 03: Purchases

## Purpose

Record what an Organization buys, what it costs, and which Storages receive it.

## Scope

**In scope:** Purchases, their costs and additional expenses, allocation to Storages, and history.

**Out of scope:** supplier management, sales, and general business expenses.

## Features

- Purchase transactions
- Multiple Products per Purchase
- Purchase cost tracking
- Additional purchase expenses
- Placement of the purchased quantity in one Storage by default, with an optional Split across Storages
- Adding a missing Product from the New Purchase product selector
- Purchase history

## Dependencies

- [01: Authentication and Organizations](../01-AUTH-AND-ORGANIZATIONS/README.md)
- [02: Products and Inventory](../02-PRODUCTS-AND-INVENTORY/README.md), for the ledger

## Business Rules

PUR-1 to PUR-14, EXP-1, EXP-2, NAV-2, and NAV-8 in [Business Requirements](../../DEVELOPMENT/BUSINESS_REQUIREMENTS.md).

## Important Constraints

- Allocation distributes quantities. It never copies the Purchase or its costs.
- Allocated quantity never exceeds purchased quantity.
- Adding a Product follows the [approved purchase flow](../../DEVELOPMENT/BUSINESS_REQUIREMENTS.md#purchases). It creates the same Product record as [02](../02-PRODUCTS-AND-INVENTORY/README.md) and is subject to the same server-side permission and Organization checks.
- Default placement in one Storage does not settle whether a Purchase can be partly allocated (PD-23).
- A Purchase and its stock receipts are recorded consistently.
- Additional purchase expenses recorded here must not be counted again as general expenses in [04](../04-SALES-AND-EXPENSES/README.md).

## Related ADRs

- [ADR-002: Multi-tenant architecture](../../DECISIONS/ADR-002-MULTI-TENANT-ARCHITECTURE.md)
- [ADR-003: Direct Permission Assignment](../../DECISIONS/ADR-003-DIRECT-PERMISSION-ASSIGNMENT.md)

## Open Questions

From the [pending decisions register](../../DECISIONS/README.md#pending-decisions-register): PD-22, PD-23, PD-26, PD-32. Results from PD-16, PD-21, PD-24, and PD-33 also apply.

Local to this module:

- Which kinds of additional purchase expense are needed, such as transport or labour?
- Can expenses be added after stock from the Purchase has been sold?

## Implementation Status

**Not started.** No design has been written or approved.
