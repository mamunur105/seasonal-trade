# Business Requirements

These are the confirmed business rules. Each has a stable ID that designs, tests, and reviews can cite. Changing a rule requires user approval under the [Development Workflow](DEVELOPMENT_WORKFLOW.md#decision-governance).

Unanswered questions are in the [pending decisions register](../DECISIONS/README.md#pending-decisions-register), shown here as `PD-NN`.

## Organizations

| ID | Rule |
|---|---|
| ORG-1 | One Organization represents exactly one independent business. |
| ORG-2 | A User can create or belong to multiple Organizations. |
| ORG-3 | Products, purchases, sales, expenses, inventory, market prices, and reports belong to an Organization. |
| ORG-4 | Data from different Organizations is never mixed. |
| ORG-5 | There is no Branch entity in the current scope. |

## Access

| ID | Rule |
|---|---|
| ACC-1 | Permissions are assigned directly to individual Users. |
| ACC-2 | There are no roles or role-based permission bundles. |
| ACC-3 | Permission assignments are scoped appropriately. |
| ACC-4 | Owners retain full access to their Organizations, and ownership is protected. |
| ACC-5 | Permission changes are auditable. |
| ACC-6 | Unauthorized Users cannot escalate permissions. |

Open: PD-03, PD-04, PD-05.

## Storage

| ID | Rule |
|---|---|
| STO-1 | An Organization can have multiple Storages. |
| STO-2 | Each Storage belongs to exactly one Organization. |
| STO-3 | A Product can exist in multiple Storages. |
| STO-4 | Stock is tracked separately for each Product in each Storage. |
| STO-5 | Every transfer between Storages is recorded with its source, destination, quantity, date, and transaction history. |

Open: PD-20, PD-31.

## Inventory Ledger

| ID | Rule |
|---|---|
| INV-1 | Every inventory change is recorded as a movement in the ledger. |
| INV-2 | Confirmed movement types are purchase receipt, transfer out, transfer in, sale, and stock adjustment. Any other type needs approval. |
| INV-3 | Current stock is derived consistently from recorded movements. |
| INV-4 | Movement history is preserved and traceable to the transaction that caused it. |

Open: PD-16 to PD-19, PD-24.

## Purchases

| ID | Rule |
|---|---|
| PUR-1 | One Purchase represents one business transaction and can contain multiple Products. |
| PUR-2 | Purchased quantities can be allocated across multiple Storages. |
| PUR-3 | Distributing stock never duplicates the Purchase or its costs. |
| PUR-4 | Purchase costs are recorded once and linked to the relevant Purchase. |
| PUR-5 | Allocation and later stock movements are traceable. |
| PUR-6 | Purchase history is preserved. |

Open: PD-22, PD-23, PD-26, PD-32.

## Sales

| ID | Rule |
|---|---|
| SAL-1 | One Sale can contain multiple Products. |
| SAL-2 | Sales history is preserved. |

Open: PD-24, PD-26.

## Customers

| ID | Rule |
|---|---|
| CUS-1 | Basic customer details can be saved: name, phone, address, and optional notes. |
| CUS-2 | A customer can be associated with Sales for future reference. |
| CUS-3 | CRM features are not introduced without approval. |

A supplier management module is not required.

## Expenses

| ID | Rule |
|---|---|
| EXP-1 | All relevant expenses and costs are accounted for. |
| EXP-2 | No expense or cost is counted twice. |

Open: PD-22, PD-25.

## Market Prices

| ID | Rule |
|---|---|
| MKT-1 | Market prices can be entered periodically for an Organization's Products. |
| MKT-2 | Every market price is timestamped. |
| MKT-3 | A newer price never overwrites an older record. |
| MKT-4 | Users can view price trends and historical comparisons. |

Open: PD-27.

## Profit and Loss

| ID | Rule |
|---|---|
| PNL-1 | Realized and unrealized profit/loss are always distinguished. |
| PNL-2 | Realized profit/loss comes from completed Sales. |
| PNL-3 | Unrealized profit/loss is an estimate for unsold stock, using the latest available market price. |
| PNL-4 | Applicable purchase costs and expenses are included without double-counting. |

Open: PD-21, PD-25, PD-27. No profit formula is approved until PD-21 and PD-25 are resolved.

## Reporting and History

| ID | Rule |
|---|---|
| RPT-1 | Reports cover product-wise purchase history and product-wise sales history. |
| RPT-2 | Reports cover stock by Storage. |
| RPT-3 | Reports cover purchase price, selling price, and market price trends. |
| RPT-4 | Reports cover expenses and realized and unrealized profit/loss. |
| RPT-5 | Reports cover monthly and yearly business performance. |
| RPT-6 | Transactional and market price history is retained and available for at least five years, including in graphs. |

Open: PD-28, PD-29.

## Related Documents

- [Project Overview and glossary](PROJECT_OVERVIEW.md)
- [Database Design](DATABASE_DESIGN.md)
