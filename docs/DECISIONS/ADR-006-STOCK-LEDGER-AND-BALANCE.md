# ADR-006: Stock Ledger and Maintained Balance

- **Status:** Accepted
- **Date:** 2026-12-31

## Context

Stock changes only through recorded movements (INV-1, INV-5) and is tracked separately for each Product in each Storage (STO-4). [PD-18](README.md#resolved) left open how current stock is derived from those movements.

This ADR covers how stock is held. Which part of the product presents it is a business rule: INV-7 and INV-8 in [Business Requirements](../DEVELOPMENT/BUSINESS_REQUIREMENTS.md#inventory-ledger).

## Problem Statement

How is current stock read efficiently without creating a second, conflicting record of it?

## Decision

The user approved:

1. The **inventory ledger** (stock movement ledger) is the authoritative source of truth.
2. A **maintained stock balance** is used for efficient reads.
3. Balances are maintained per Product and Storage.
4. Every movement and its corresponding balance update happen atomically, within the same database transaction.
5. No other process may directly modify a balance outside the authorized movement workflow.
6. **Reconciliation** compares maintained balances against the ledger.
7. Any discrepancy must be detectable through reconciliation.

This approval does not permit implementation. The design and plan of [sub-project 02](../MODULES/02-PRODUCTS-AND-INVENTORY/README.md) still need approval under the [Development Workflow](../DEVELOPMENT/DEVELOPMENT_WORKFLOW.md#module-workflow).

## Alternatives Considered

| Alternative | Trade-off |
|---|---|
| Add up the movements on every read | Simplest, with nothing to reconcile, but slower as history grows, and simultaneous Sales are harder to block safely |

## Consequences

**Positive**

- Current stock can be read without adding up the full history.
- The balance can always be checked against the ledger.

**Negative**

- Every stock change must write both the movement and the balance.
- Reconciliation must be designed, run, and monitored.

**Not decided here**

- How often reconciliation runs, and what happens when it finds a discrepancy. This is an open question in [sub-project 02](../MODULES/02-PRODUCTS-AND-INVENTORY/README.md#open-questions).
- Opening stock (PD-19, PD-38), costing (PD-21, PD-40), corrections (PD-24), and transfer costs (PD-31).

## Related Decisions

- [ADR-001: Technology stack](ADR-001-TECHNOLOGY-STACK.md)
- [ADR-002: Multi-tenant architecture](ADR-002-MULTI-TENANT-ARCHITECTURE.md)
- [ADR-005: Product units](ADR-005-PRODUCT-UNITS.md), which holds inventory in the Base Unit
- Stock derivation: [PD-18](README.md#resolved), Accepted
