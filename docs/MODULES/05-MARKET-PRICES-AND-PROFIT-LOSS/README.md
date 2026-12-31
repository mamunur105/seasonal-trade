# 05: Market Prices and Profit/Loss

## Purpose

Record market prices over time, and estimate the profit or loss on unsold stock.

## Scope

**In scope:** market price entry and history, unrealized profit/loss, and historical profitability analysis.

**Out of scope:** recording sales and calculating realized profit/loss, which belong to [04](../04-SALES-AND-EXPENSES/README.md). Automatic price feeds have not been requested.

## Features

- Periodic market price entry
- Timestamped market price history
- Historical price preservation
- Latest available market price
- Unrealized profit/loss
- Historical profitability analysis

## Dependencies

- [01: Authentication and Organizations](../01-AUTH-AND-ORGANIZATIONS/README.md)
- [02: Products and Inventory](../02-PRODUCTS-AND-INVENTORY/README.md), for unsold stock
- [03: Purchases](../03-PURCHASES/README.md), for product costs
- [04: Sales and Expenses](../04-SALES-AND-EXPENSES/README.md), for realized profit/loss

## Business Rules

MKT-1 to MKT-4, PNL-1 to PNL-4, and NAV-2 in [Business Requirements](../../DEVELOPMENT/BUSINESS_REQUIREMENTS.md).

## Important Constraints

- A new price never overwrites an earlier one.
- Unrealized profit/loss is always presented as an estimate, separate from realized profit/loss.
- Both calculations use the same costing method, which is not approved yet (PD-21), nor is the costing level (PD-40).
- Price history is retained for at least five years.

## Related ADRs

- [ADR-002: Multi-tenant architecture](../../DECISIONS/ADR-002-MULTI-TENANT-ARCHITECTURE.md)
- [ADR-003: Direct Permission Assignment](../../DECISIONS/ADR-003-DIRECT-PERMISSION-ASSIGNMENT.md)

## Open Questions

From the [pending decisions register](../../DECISIONS/README.md#pending-decisions-register): PD-27. Results from PD-15, PD-21, PD-36, PD-38, and PD-40 also apply.

Local to this module:

- How is a mistaken price corrected while its history is preserved?
- Can prices be entered for past dates?
- Should past unrealized profit/loss be recalculated or stored as snapshots?

## Implementation Status

**Not started.** No design has been written or approved.
