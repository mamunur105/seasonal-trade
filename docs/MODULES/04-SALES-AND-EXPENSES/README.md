# 04: Sales and Expenses

## Purpose

Record what an Organization sells and spends, and calculate realized profit and loss.

## Scope

**In scope:** Sales, basic customer details, expenses, and realized profit/loss.

**Out of scope:** CRM features, market prices, and unrealized profit/loss.

## Features

- Sales transactions
- Multiple Products per Sale
- Basic customer information
- Sales history
- Expense management
- Realized profit/loss
- Correct cost and expense allocation

## Dependencies

- [01: Authentication and Organizations](../01-AUTH-AND-ORGANIZATIONS/README.md)
- [02: Products and Inventory](../02-PRODUCTS-AND-INVENTORY/README.md), for stock and the ledger
- [03: Purchases](../03-PURCHASES/README.md), for product costs

## Business Rules

SAL-1, SAL-2, CUS-1 to CUS-3, EXP-1, EXP-2, PNL-1, PNL-2, PNL-4, PUR-11, NAV-2, and NAV-8 in [Business Requirements](../../DEVELOPMENT/BUSINESS_REQUIREMENTS.md).

## Important Constraints

- A Sale and its stock movements are recorded together.
- Customer details are limited to name, phone, address, and optional notes.
- New Sale does not offer Product creation (PUR-11).
- Sales uses the tabs All Sales and Customers. Expenses uses the tabs All Expenses and Categories. See [Navigation](../../DEVELOPMENT/BUSINESS_REQUIREMENTS.md#navigation-and-page-structure).
- Each cost and expense affects profit once, including expenses already recorded with a Purchase.
- Reported realized profit must be traceable to its Sales and costs.

## Related ADRs

- [ADR-002: Multi-tenant architecture](../../DECISIONS/ADR-002-MULTI-TENANT-ARCHITECTURE.md)
- [ADR-003: Direct Permission Assignment](../../DECISIONS/ADR-003-DIRECT-PERMISSION-ASSIGNMENT.md)

## Open Questions

From the [pending decisions register](../../DECISIONS/README.md#pending-decisions-register): PD-25. Results from PD-17, PD-21, PD-24, and PD-26 also apply.

Local to this module:

- When is a Sale "completed" for realized profit/loss?
- Can one Sale draw stock from several Storages?
- Are discounts, taxes, or delivery charges needed?
- Which customer details are required, and how are duplicates handled?
- Which expense categories are needed?

## Implementation Status

**Not started.** No design has been written or approved.
