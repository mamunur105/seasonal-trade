# 06: Reports and Analytics

## Purpose

Turn recorded data into reports and graphs that show how an Organization is performing over time.

## Scope

**In scope:** reports and historical graphs based on data from earlier modules.

**Out of scope:** new transaction types and customer analytics.

**Prohibited:** reports that combine data from multiple Organizations (RPT-7).

## Features

- Business performance reports, monthly and yearly
- Purchase and sales reports, including product-wise history
- Inventory reports, including stock by Storage
- Expense reports
- Realized and unrealized profit/loss reports
- Purchase, selling, and market price trends
- Historical graphs and analytics
- At least five years of historical data

## Dependencies

All earlier modules:

- [01: Authentication and Organizations](../01-AUTH-AND-ORGANIZATIONS/README.md)
- [02: Products and Inventory](../02-PRODUCTS-AND-INVENTORY/README.md)
- [03: Purchases](../03-PURCHASES/README.md)
- [04: Sales and Expenses](../04-SALES-AND-EXPENSES/README.md)
- [05: Market Prices and Profit/Loss](../05-MARKET-PRICES-AND-PROFIT-LOSS/README.md)

## Business Rules

ORG-4, ORG-7, ORG-13, RPT-1 to RPT-7, PNL-1, EXP-3, PRD-8, PRD-9, PRD-12, PRD-13, INV-7, INV-8, NAV-2, and NAV-8 in [Business Requirements](../../DEVELOPMENT/BUSINESS_REQUIREMENTS.md).

## Important Constraints

- Every report, graph, and export covers exactly one Organization. No setting, permission, configuration, or approval process may enable combined Organization reporting. This restriction is permanent (RPT-7).
- Reports reuse the calculations from earlier modules and do not redefine stock, cost, or profit.
- Reports and exports follow the same isolation and permission rules as other data.
- Realized and unrealized figures are always labelled separately.
- Reports uses the tabs Profit, Purchases, Sales, Stock, and Expenses. See [Navigation](../../DEVELOPMENT/BUSINESS_REQUIREMENTS.md#navigation-and-page-structure). Every approved report must be reachable from them.
- Performance is verified with realistic five-year data volumes.

## Related ADRs

- [ADR-002: Multi-tenant architecture](../../DECISIONS/ADR-002-MULTI-TENANT-ARCHITECTURE.md)
- [ADR-003: Direct Permission Assignment](../../DECISIONS/ADR-003-DIRECT-PERMISSION-ASSIGNMENT.md)
- [ADR-006: Stock ledger and maintained balance](../../DECISIONS/ADR-006-STOCK-LEDGER-AND-BALANCE.md)

## Open Questions

From the [pending decisions register](../../DECISIONS/README.md#pending-decisions-register): PD-29, and PD-09 for charts. PD-11 and PD-12 apply only if measured performance requires them. Results from PD-21, PD-28, PD-39, and PD-40 also apply.

Local to this module:

- Which reports matter most for the first release?
- Should reports compare one season with another?
- Which report tabs hold the price trends (RPT-3) and the monthly and yearly performance reports (RPT-5)?

## Implementation Status

**Not started.** No design has been written or approved.
