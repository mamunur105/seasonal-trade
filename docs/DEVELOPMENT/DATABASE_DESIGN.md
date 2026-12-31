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
| A new market price is a new record. | MKT-3 |
| Each permission change leaves an audit record with the approved fields only. | ACC-5 |
| A pending invitation holds the permissions selected by the Owner. | ORG-17 |
| A member's departure leaves an audit record. Its fields are open (PD-34). | ORG-23 |
| Historical records remain intact after a member leaves. | ORG-24 |
| Sessions are stored in the database. | [ADR-004](../DECISIONS/ADR-004-AUTHENTICATION-STRATEGY.md) |

## Proposed Design Rules

To be confirmed in the sub-project 01 design:

1. Store money and quantities in exact numeric types, never floating point. Precision depends on PD-15 and PD-16.
2. Store timestamps in UTC and convert for display. Keep the business date separate from the record creation time.
3. Enforce integrity with database constraints as well as application validation.
4. Run each multi-step business operation in one database transaction. Design explicitly for concurrent stock changes, including retries after write conflicts.
5. Do not hard-delete financial, inventory, or price records. Correction rules depend on PD-24.
6. Index for Organization-scoped and date-range queries, and verify against realistic five-year data volumes.
7. Make every schema change through a reviewed migration. Never edit a migration that has been applied to a shared environment.

## Open Decisions

PD-15 to PD-24, PD-28, PD-31, and PD-34 in the [pending decisions register](../DECISIONS/README.md#pending-decisions-register).
