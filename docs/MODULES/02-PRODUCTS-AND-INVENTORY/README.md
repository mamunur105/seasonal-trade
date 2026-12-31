# 02: Products and Inventory

## Purpose

Manage Products and Storages, and provide the inventory ledger that every stock change goes through.

## Scope

**In scope:** Products, Storages, stock by Product and Storage, the ledger, adjustments, and transfers.

**Out of scope:** purchase and sale transactions, market prices, and profit calculation.

## Features

- Product management
- Multiple Storage locations
- Product-wise and Storage-wise inventory
- Inventory ledger
- Stock adjustments
- Storage-to-Storage transfers
- Complete stock movement history

## Dependencies

- [01: Authentication and Organizations](../01-AUTH-AND-ORGANIZATIONS/README.md)

## Business Rules

STO-1 to STO-5, INV-1 to INV-4, NAV-2, NAV-6, NAV-7, and NAV-12 in [Business Requirements](../../DEVELOPMENT/BUSINESS_REQUIREMENTS.md).

## Important Constraints

- Stock changes only through ledger movements.
- A transfer stays within one Organization, and its two sides are recorded together.
- The ledger must support purchase receipts and sales, which arrive in later modules.
- New movement types need approval.
- Products is a main navigation item. Stock uses the tabs Current Stock, Movements, and Storages. See [Navigation](../../DEVELOPMENT/BUSINESS_REQUIREMENTS.md#navigation-and-page-structure).
- Adjustments, losses, and transfers are merged into Movements as filters, with no loss of recorded detail.
- Low-stock alerts are not approved (PD-35).

## Related ADRs

- [ADR-002: Multi-tenant architecture](../../DECISIONS/ADR-002-MULTI-TENANT-ARCHITECTURE.md)
- [ADR-003: Direct Permission Assignment](../../DECISIONS/ADR-003-DIRECT-PERMISSION-ASSIGNMENT.md)

## Open Questions

From the [pending decisions register](../../DECISIONS/README.md#pending-decisions-register): PD-16, PD-17, PD-18, PD-19, PD-20, PD-21, PD-24, PD-31, PD-35.

PD-21 (costing method) must be settled here because it determines what the ledger stores.

Local to this module:

- Are any product details needed beyond the name and unit that PUR-7 requires, and are categories or variants needed?
- Must an adjustment include a reason?
- What happens to a Product or Storage that is no longer used but has history?

## Implementation Status

**Not started.** No design has been written or approved.
