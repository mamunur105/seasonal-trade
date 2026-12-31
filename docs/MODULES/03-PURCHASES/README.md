# 03: Purchases

## Purpose

Record what an Organization buys, what it costs, and which Storages receive it.

## Scope

**In scope:** Purchases, their direct purchase-related costs, allocation to Storages, and history.

**Out of scope:** supplier management, sales, and general business expenses.

## Features

- Purchase transactions
- Multiple Products per Purchase
- Purchase cost tracking
- Quantity and price entered in the Base Unit or any active Bundle of the Product
- Direct purchase-related costs, included in inventory cost
- Placement of the full purchased quantity in one Storage by default, with an optional Split across Storages
- Adding a missing Product from the New Purchase product selector
- Purchase history

## Dependencies

- [01: Authentication and Organizations](../01-AUTH-AND-ORGANIZATIONS/README.md)
- [02: Products and Inventory](../02-PRODUCTS-AND-INVENTORY/README.md), for the ledger

## Business Rules

PUR-1 to PUR-13, PUR-15, PUR-16, PRD-5 to PRD-9, PRD-12, EXP-1 to EXP-3, INV-5, NAV-2, and NAV-8 in [Business Requirements](../../DEVELOPMENT/BUSINESS_REQUIREMENTS.md).

## Important Constraints

- Allocation distributes quantities. It never copies the Purchase or its costs.
- Allocated quantity always equals purchased quantity (PUR-15).
- Each line preserves its entered values and the Conversion Quantity used (PRD-7). See [Products and Units](../../DEVELOPMENT/BUSINESS_REQUIREMENTS.md#products-and-units).
- Adding a Product follows the [approved purchase flow](../../DEVELOPMENT/BUSINESS_REQUIREMENTS.md#purchases). It creates the same Product record as [02](../02-PRODUCTS-AND-INVENTORY/README.md) and is subject to the same server-side permission and Organization checks.
- A Purchase and its stock receipts are recorded consistently. Each receipt and its balance update are atomic ([ADR-006](../../DECISIONS/ADR-006-STOCK-LEDGER-AND-BALANCE.md)).
- Direct purchase-related costs recorded here must not be counted again as general expenses in [04](../04-SALES-AND-EXPENSES/README.md).

## Related ADRs

- [ADR-002: Multi-tenant architecture](../../DECISIONS/ADR-002-MULTI-TENANT-ARCHITECTURE.md)
- [ADR-003: Direct Permission Assignment](../../DECISIONS/ADR-003-DIRECT-PERMISSION-ASSIGNMENT.md)
- [ADR-005: Product units](../../DECISIONS/ADR-005-PRODUCT-UNITS.md)
- [ADR-006: Stock ledger and maintained balance](../../DECISIONS/ADR-006-STOCK-LEDGER-AND-BALANCE.md)

## Open Questions

From the [pending decisions register](../../DECISIONS/README.md#pending-decisions-register): PD-22, PD-26, PD-32. Results from PD-21, PD-24, PD-33, PD-36, PD-37, and PD-40 also apply.

Local to this module:

- Which direct purchase-related costs are needed besides transport?
- Can direct purchase-related costs be added after stock from the Purchase has been sold?

## Implementation Status

**Not started.** No design has been written or approved.
