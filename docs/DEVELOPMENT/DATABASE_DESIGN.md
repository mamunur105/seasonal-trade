# Database Design

This page holds conceptual relationships and design rules. It is **not a schema**. Tables, columns, and Prisma models are designed in each module and need approval before implementation.

## Conceptual Model

```mermaid
erDiagram
    USER }o--o{ ORGANIZATION : "belongs to"
    ORGANIZATION ||--o{ STORAGE : has
    ORGANIZATION ||--o{ PRODUCT : has
    ORGANIZATION ||--o{ PURCHASE : records
    ORGANIZATION ||--o{ SALE : records
    ORGANIZATION ||--o{ EXPENSE : records
    ORGANIZATION ||--o{ CUSTOMER : saves
    PURCHASE }o--|{ PRODUCT : contains
    SALE }o--|{ PRODUCT : contains
    CUSTOMER |o--o{ SALE : "associated with"
    PRODUCT ||--o{ MARKET_PRICE : "priced by"
    PRODUCT ||--o{ INVENTORY_MOVEMENT : "moved by"
    STORAGE ||--o{ INVENTORY_MOVEMENT : "location of"
    PRODUCT ||--o{ STOCK_BALANCE : "held as"
    STORAGE ||--o{ STOCK_BALANCE : "location of"
```

Names are conceptual. The diagram omits permissions, audit records, transfers, and allocations, which are defined in their module designs.

## Requirements From Approved Rules

Rule IDs refer to [Business Requirements](BUSINESS_REQUIREMENTS.md).

| Requirement | Source |
|---|---|
| All Organizations share one PostgreSQL database. | [PD-02](../DECISIONS/README.md#resolved) |
| Every Organization-owned business record contains `organization_id`. | PD-02, ORG-3, ORG-4 |
| Relationships use the stable Organization identifier, never the name. | ORG-13, ORG-14 |
| Related records always belong to the same Organization. | ORG-4, STO-2 |
| Stock is identified by Product and Storage together. | STO-4 |
| Each movement references the transaction that caused it. | INV-4 |
| Allocation holds quantities without repeating the Purchase cost. | PUR-3, PUR-4 |
| Each Product has one Base Unit and any number of Bundles, each with a Conversion Quantity and an active or deactivated status. | PRD-1 to PRD-3, PRD-12 |
| A Base Unit cannot change once the Product has a transaction, and a Conversion Quantity cannot change once the Bundle has been used. | PRD-10, PRD-11 |
| Inventory movements hold Base Unit quantities. | PRD-6 |
| Stock is never edited directly and never falls below zero. | INV-5, INV-6 |
| The ledger is the source of truth. One balance is maintained per Product and Storage, updated in the same database transaction as its movement, and changed in no other way. | [ADR-006](../DECISIONS/ADR-006-STOCK-LEDGER-AND-BALANCE.md) |
| Balances can be reconciled to the ledger, so that any discrepancy is detected. | ADR-006 |
| The Stock section has no balance of its own. | INV-8 |
| The allocations of a Purchase line add up to its full quantity. | PUR-15 |
| Each Purchase and Sale line stores the entered values, the Conversion Quantity used, and the Base Unit quantity. | PRD-7, PRD-8 |
| A new market price is a new record. | MKT-3 |
| Each permission change leaves an audit record with the approved fields only. | ACC-5 |
| A pending invitation holds the permissions selected by the Owner. | ORG-17 |
| A member's departure leaves an audit record. Its fields are open (PD-34). | ORG-23 |
| Historical records remain intact after a member leaves. | ORG-24 |
| Sessions are stored in the database. | [ADR-004](../DECISIONS/ADR-004-AUTHENTICATION-STRATEGY.md) |

## Proposed Design Rules

To be confirmed in the sub-project 01 design:

1. Store money and quantities in exact numeric types, never floating point. Precision depends on PD-15 and PD-36.
2. Store timestamps in UTC and convert for display. Keep the business date separate from the record creation time.
3. Enforce integrity with database constraints as well as application validation.
4. Run each multi-step business operation in one database transaction. Design explicitly for concurrent stock changes, including retries after write conflicts.
5. Do not hard-delete financial, inventory, or price records. Correction rules depend on PD-24.
6. Index for Organization-scoped and date-range queries, and verify against realistic five-year data volumes.
7. Make every schema change through a reviewed migration. Never edit a migration that has been applied to a shared environment.

## Open Decisions

PD-15, PD-19, PD-21, PD-22, PD-24, PD-28, PD-31, PD-34, and PD-36 to PD-40 in the [pending decisions register](../DECISIONS/README.md#pending-decisions-register).
