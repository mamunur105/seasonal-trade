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
| Ledger | Current stock always equals the total of recorded movements | INV-1, INV-3 |
| Transfers | Source and destination both change, or neither does, and total stock is unchanged | STO-5 |
| Purchases | Splitting stock across Storages does not change the total cost | PUR-3, PUR-4 |
| Market prices | A new price leaves earlier records unchanged | MKT-3 |
| Profit and loss | Each cost and expense is counted once | EXP-2, PNL-4 |
| Concurrency | Simultaneous stock changes do not corrupt stock | INV-3 |
| History | Reports remain correct and usable with five years of data | RPT-6 |

Whether a transfer passes through an in-transit state is open (PD-20). If it does, total stock includes stock in transit.

## Rules

1. Write tests with the feature, not afterwards.
2. A bug fix includes a test that fails without the fix.
3. Do not skip, weaken, or delete a failing test to make a run pass.
4. Tests are independent and use invented data.
5. Never run tests against a production database.
6. Report results truthfully, including failures and anything that was not run.
