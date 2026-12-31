# Testing Strategy

Test tools and continuous integration are open (PD-08). This page defines what must be tested, not which tools to use.

## Test Levels

| Level | Covers |
|---|---|
| Unit | Calculations and business rules without a database |
| Integration | Business logic, data access, constraints, and transactions against a real PostgreSQL test database |
| End-to-end | A small number of critical user journeys |

Do not replace PostgreSQL with a mock or another database when testing isolation, constraints, or concurrency.

## Tenant Isolation Tests

Every module must show that a User of Organization A cannot do any of the following to Organization B:

- Read, list, search, or export its records
- Create, change, or remove its records
- Reference its records from a record in Organization A
- Learn that a specific record exists

## Authorization Tests

For each protected operation, test:

- A signed-out visitor
- A User without access to the Organization
- A member without the required permission
- A User who holds the permission only in a different Organization
- A member with the correct permission
- An Owner

Permission management is reserved for the Owner (ACC-7), so test that every non-Owner member is refused.

Also test attempts at self-escalation, attempts to reduce an Owner's access, and the audit record for each permission change.

## Business Rule Tests

Rule IDs refer to [Business Requirements](BUSINESS_REQUIREMENTS.md).

| Area | Must verify | Rules |
|---|---|---|
| Ledger | Current stock always equals the total of recorded movements, and cannot be edited directly | INV-1, INV-3, INV-5 |
| Stock balance | A movement and its balance update succeed or fail together, a balance cannot be changed any other way, and reconciliation detects a balance that differs from the ledger | [ADR-006](../DECISIONS/ADR-006-STOCK-LEDGER-AND-BALANCE.md) |
| Stock views | A Product's page and the Stock section show the same quantities | INV-7, INV-8 |
| Negative stock | A Sale beyond the available stock is rejected, and no operation leaves stock below zero | INV-6 |
| Transfers | Source and destination both change, or neither does, immediately and in one step, and total stock is unchanged | STO-5, STO-6 |
| Purchases | Splitting stock across Storages does not change the total cost, and a Purchase that is not fully allocated is rejected | PUR-3, PUR-4, PUR-15 |
| Units | Totals use the selected unit, stock changes by the Base Unit quantity, and editing a Product's units leaves existing transactions unchanged | PRD-5 to PRD-8 |
| Unit locks | A Base Unit with transactions and a used Conversion Quantity cannot be changed, and a deactivated Bundle is refused for new transactions but still shown in history | PRD-10 to PRD-12 |
| Breakdown | 121 Pieces of the Supari example display as 1 Pone + 10 Hali/Gonda + 1 Piece | PRD-13 |
| Opening stock | Opening stock entered with a new Product appears in the chosen Storage | PRD-14 |
| Sale estimate | The estimate updates when the price changes, indicates profit or loss, and excludes general business expenses | SAL-3, SAL-4 |
| Market prices | A new price leaves earlier records unchanged | MKT-3 |
| Profit and loss | Each cost and expense is counted once. Direct purchase-related costs are in inventory cost, and general business expenses are not | EXP-2, EXP-3, PNL-4, PUR-16 |
| Concurrency | Simultaneous stock changes do not corrupt stock | INV-3 |
| History | Reports remain correct and usable with five years of data | RPT-6 |

Expected cost and profit amounts cannot be tested until the costing method and level are approved (PD-21, PD-40).

## Rules

1. Write tests with the feature, not afterwards.
2. A bug fix includes a test that fails without the fix.
3. Do not skip, weaken, or delete a failing test to make a run pass.
4. Tests are independent and use invented data.
5. Never run tests against a production database.
6. Report results truthfully, including failures and anything that was not run.
