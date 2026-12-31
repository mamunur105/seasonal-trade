# 02: Products and Inventory

## Purpose

Manage Products and Storages, and provide the inventory ledger that every stock change goes through.

## Scope

**In scope:** Products, Storages, stock by Product and Storage, the ledger, adjustments, and transfers.

**Out of scope:** purchase and sale transactions, market prices, and profit calculation.

## Features

- Product management, including editing
- One Base Unit per Product, with optional custom Bundles that can be deactivated
- Automatic breakdown of quantities into Bundles
- Opening stock entered while creating a Product
- Multiple Storage locations
- Product-wise and Storage-wise inventory
- Inventory ledger
- Stock adjustments
- Storage-to-Storage transfers
- Complete stock movement history

## Dependencies

- [01: Authentication and Organizations](../01-AUTH-AND-ORGANIZATIONS/README.md)

## Business Rules

PRD-1 to PRD-4, PRD-6, PRD-8 to PRD-14, STO-1 to STO-6, INV-1 to INV-8, NAV-2, NAV-6, NAV-7, and NAV-12 in [Business Requirements](../../DEVELOPMENT/BUSINESS_REQUIREMENTS.md).

## Important Constraints

- The Product is the primary owner of stock information, and Stock is a consolidated overview with no balance of its own (INV-7, INV-8).
- The ledger is the source of truth. Balances per Product and Storage are updated atomically with each movement and reconciled to the ledger ([ADR-006](../../DECISIONS/ADR-006-STOCK-LEDGER-AND-BALANCE.md)).
- Stock changes only through ledger movements, is never edited directly, and never falls below zero.
- A transfer stays within one Organization, and its two sides are recorded together and take effect immediately. There is no receiving step.
- Base Units and used Conversion Quantities are locked as described in PRD-10 to PRD-12.
- The ledger must support purchase receipts and sales, which arrive in later modules.
- New movement types need approval.
- The ledger holds Base Unit quantities only. See [Products and Units](../../DEVELOPMENT/BUSINESS_REQUIREMENTS.md#products-and-units).
- Products is a main navigation item. Stock uses the tabs Current Stock, Movements, and Storages. See [Navigation](../../DEVELOPMENT/BUSINESS_REQUIREMENTS.md#navigation-and-page-structure).
- Adjustments, losses, and transfers are merged into Movements as filters, with no loss of recorded detail.
- Low-stock alerts are not approved (PD-35).
- Approved prototype changes for Products and Stock are in [HTML Design Improvements](../../DEVELOPMENT/HTML_DESIGN_IMPROVEMENTS.md). They are not implemented.

## Related ADRs

- [ADR-002: Multi-tenant architecture](../../DECISIONS/ADR-002-MULTI-TENANT-ARCHITECTURE.md)
- [ADR-003: Direct Permission Assignment](../../DECISIONS/ADR-003-DIRECT-PERMISSION-ASSIGNMENT.md)
- [ADR-005: Product units](../../DECISIONS/ADR-005-PRODUCT-UNITS.md)
- [ADR-006: Stock ledger and maintained balance](../../DECISIONS/ADR-006-STOCK-LEDGER-AND-BALANCE.md)

## Open Questions

From the [pending decisions register](../../DECISIONS/README.md#pending-decisions-register): PD-19, PD-21, PD-24, PD-31, PD-35, PD-36, PD-37, PD-38, PD-40.

PD-21 (costing method) and PD-40 (costing level) are still pending. Both must be settled here because they determine what the ledger stores.

Local to this module:

- Are any product details needed beyond the name and units, and are categories or variants needed?
- Can adjustments, transfers, and opening stock be entered in Bundles, or only in the Base Unit?
- Do opening stock or a market price alone count as a transaction that locks the Base Unit (PRD-10)?
- Can a deactivated Bundle be reactivated, and can its name be used again?
- How often does reconciliation run, and what happens when it finds a discrepancy?
- Must an adjustment include a reason?
- What happens to a Product or Storage that is no longer used but has history?

## Implementation Status

**Not started.** No design has been written or approved.
