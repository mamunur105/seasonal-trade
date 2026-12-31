# Project Overview

## Purpose

Seasonal Trade is a multi-tenant SaaS platform for managing businesses that trade seasonal products. It records what a business buys, where it is stored, what it sells, and what it earns.

## Objectives

- Keep each business's data fully isolated.
- Track stock per product and per Storage, with a complete movement history.
- Record purchase costs and expenses once, without double-counting.
- Preserve market price history.
- Report realized and unrealized profit and loss separately.
- Provide at least five years of history for analysis.

## Glossary

Use these terms consistently in documentation, code, and the interface.

| Term | Meaning |
|---|---|
| Organization | One independent business. The tenant and data-isolation boundary. |
| User | A person with an account. Can create or belong to multiple Organizations. |
| Owner | A User with protected, full access to an Organization. Not a role. |
| Permission | A specific action a User is allowed to perform, assigned directly to that User. |
| Storage | A warehouse, shop, or other physical location where an Organization holds stock. |
| Product | An item an Organization trades. Can be held in multiple Storages. |
| Base Unit | The one unit in which a Product's stock is held, such as kg or Piece. |
| Bundle | An optional custom unit of a Product, defined by its Conversion Quantity. Active, or deactivated for new transactions. |
| Conversion Quantity | How many Base Units one Bundle equals. |
| Transaction Unit | The Base Unit or active Bundle selected on a Purchase or Sale line. Quantity and price both refer to it. |
| Purchase | One buying transaction. Can contain multiple Products. |
| Allocation | The distribution of the full purchased quantity across Storages. |
| Direct purchase-related cost | A cost of a specific Purchase, such as transport. Included in inventory cost. |
| General business expense | An operating expense, such as rent or salaries. Not part of Product cost, but included in overall profit/loss. |
| Sale | One selling transaction. Can contain multiple Products. |
| Transfer | A recorded movement of stock between two Storages in one Organization. |
| Inventory movement | One ledger entry that changes stock of a Product in a Storage. |
| Inventory ledger | The full record of inventory movements, from which current stock is derived. The authoritative source for stock. |
| Stock balance | The maintained quantity of one Product in one Storage, updated together with each inventory movement. |
| Reconciliation | Comparing stock balances with the inventory ledger to detect any discrepancy. |
| Market price | A timestamped price recorded for a Product. |
| Realized profit/loss | Profit or loss from completed Sales. |
| Unrealized profit/loss | Estimated profit or loss on unsold stock, using the latest available market price. |

## Out of Scope

These need explicit approval before being introduced:

- A Branch entity
- Role-based access control or permission bundles
- A supplier management module
- A customer management or CRM module, including loyalty, credit limits, reminders, and customer analytics

Basic customer details are in scope. See [Business Requirements](BUSINESS_REQUIREMENTS.md#customers).

## Roadmap

Sub-projects are built in this order. Each one has its own design, approval, and implementation cycle.

| # | Sub-project | Status |
|---|---|---|
| 01 | [Authentication and Organizations](../MODULES/01-AUTH-AND-ORGANIZATIONS/README.md) | Not started |
| 02 | [Products and Inventory](../MODULES/02-PRODUCTS-AND-INVENTORY/README.md) | Not started |
| 03 | [Purchases](../MODULES/03-PURCHASES/README.md) | Not started |
| 04 | [Sales and Expenses](../MODULES/04-SALES-AND-EXPENSES/README.md) | Not started |
| 05 | [Market Prices and Profit/Loss](../MODULES/05-MARKET-PRICES-AND-PROFIT-LOSS/README.md) | Not started |
| 06 | [Reports and Analytics](../MODULES/06-REPORTS-AND-ANALYTICS/README.md) | Not started |

## Related Documents

- [Business Requirements](BUSINESS_REQUIREMENTS.md)
- [System Architecture](SYSTEM_ARCHITECTURE.md)
- [Decision Records](../DECISIONS/README.md)
