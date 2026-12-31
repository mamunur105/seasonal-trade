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
| ORG-6 | A User can work in multiple Organizations simultaneously and is not restricted to one active Organization at a time. |
| ORG-7 | A User can access data only within Organizations where they have the necessary permissions. |
| ORG-8 | Every Organization has an Owner. Ownership Transfer is not part of the approved scope. |
| ORG-9 | A User joins an existing Organization only through an email invitation sent by its Owner. |
| ORG-10 | An invited User has no access to the Organization until they have accepted the invitation and completed the required confirmation. |
| ORG-11 | The User who creates an Organization automatically becomes its Owner. |
| ORG-12 | Organization Name is the only information required to create an Organization. All other information is optional and can be added later. |
| ORG-13 | Organization Owners can edit their Organization's name. This does not change the Organization ID or affect existing Purchases, Sales, Inventory records, or Reports. |
| ORG-14 | Business records relate to an Organization through its stable identifier, never its name. |
| ORG-15 | An Organization invitation is valid for 7 days from the time it is sent. If it is not accepted in that time, it expires and its link cannot be used to join. |
| ORG-16 | After an invitation expires, the Organization Owner can send a new invitation to the same User. |
| ORG-17 | The Organization Owner selects the invited User's permissions when sending the invitation. |
| ORG-18 | To become a member, the invited User must sign in with the email address associated with the invitation and explicitly press Join. This is the confirmation required by ORG-10. |
| ORG-19 | The Organization Owner can cancel a pending invitation. |
| ORG-20 | The Organization Owner can remove existing members. |
| ORG-21 | A member can voluntarily leave an Organization. The Owner cannot leave their own Organization. |
| ORG-22 | When a member leaves an Organization, all their permissions in it are revoked. |
| ORG-23 | A member's departure is recorded in the audit log. |
| ORG-24 | Historical transactions and records remain intact after a member leaves. |

The invitation steps are in [Authentication and Authorization](AUTHENTICATION_AUTHORIZATION.md#organization-invitations).

Open: PD-34.

## Authentication

| ID | Rule |
|---|---|
| AUT-1 | Users sign in by email, using either a Magic Link or a one-time code (OTP). Both methods are supported. |
| AUT-2 | Password-based login is not part of the authentication model. |

## Access

| ID | Rule |
|---|---|
| ACC-1 | Permissions are assigned directly to individual Users. |
| ACC-2 | There are no roles or role-based permission bundles. |
| ACC-3 | Permissions are scoped at the Organization level. There are no separate Storage-level permissions. |
| ACC-4 | Owners retain full access to their Organizations, and ownership is protected. |
| ACC-5 | Every permission added or revoked is recorded in an audit log, limited to the [approved fields](AUTHENTICATION_AUTHORIZATION.md#audit). |
| ACC-6 | Unauthorized Users cannot escalate permissions. |
| ACC-7 | Only the Organization Owner can grant, change, or revoke member permissions. |
| ACC-8 | Non-Owner members cannot manage or delegate permissions. Permission delegation is not allowed. |

Open: PD-33.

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
| RPT-7 | Every report is specific to one Organization. Combining data from multiple Organizations in a report is not allowed, and no setting, permission, configuration, or approval process may enable it. This is a permanent rule within the approved project scope. |

Open: PD-28, PD-29.

## Related Documents

- [Project Overview and glossary](PROJECT_OVERVIEW.md)
- [Database Design](DATABASE_DESIGN.md)
