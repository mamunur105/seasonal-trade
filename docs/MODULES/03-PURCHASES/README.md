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
- Allocation of purchased quantities across Storages
- Purchase history

## Dependencies

- [01: Authentication and Organizations](../01-AUTH-AND-ORGANIZATIONS/README.md)
- [02: Products and Inventory](../02-PRODUCTS-AND-INVENTORY/README.md), for the ledger

## Business Rules

PUR-1 to PUR-6, EXP-1, and EXP-2 in [Business Requirements](../../DEVELOPMENT/BUSINESS_REQUIREMENTS.md).

## Important Constraints

- Allocation distributes quantities. It never copies the Purchase or its costs.
- Allocated quantity never exceeds purchased quantity.
- A Purchase and its stock receipts are recorded consistently.
- Additional purchase expenses recorded here must not be counted again as general expenses in [04](../04-SALES-AND-EXPENSES/README.md).

## Related ADRs

- [ADR-002: Multi-tenant architecture](../../DECISIONS/ADR-002-MULTI-TENANT-ARCHITECTURE.md)
- [ADR-003: Direct Permission Assignment](../../DECISIONS/ADR-003-DIRECT-PERMISSION-ASSIGNMENT.md)

## Open Questions

From the [pending decisions register](../../DECISIONS/README.md#pending-decisions-register): PD-22, PD-23, PD-26, PD-32. Results from PD-21 and PD-24 also apply.

Local to this module:

- Which kinds of additional purchase expense are needed, such as transport or labour?
- Can expenses be added after stock from the Purchase has been sold?

## Implementation Status

**Not started.** No design has been written or approved.
