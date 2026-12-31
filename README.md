# seasonal-trade

A multi-tenant SaaS platform for businesses that trade seasonal products. It records purchases, stock, sales, expenses, and market prices, and reports profit and loss.

> **Status:** documentation only. No application code exists, and no module design has been approved.

## Objectives

- Keep each Organization's data fully isolated
- Track stock per product and per Storage, with complete movement history
- Record costs and expenses once, without double-counting
- Preserve market price history
- Separate realized from unrealized profit and loss
- Support at least five years of historical analysis

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js / React |
| Language | TypeScript |
| Backend | Next.js server-side capabilities |
| Database | PostgreSQL |
| ORM | Prisma |

Authentication uses Better Auth with database sessions. Hosting and other technologies are undecided. See [Technology Stack](docs/DEVELOPMENT/TECHNOLOGY_STACK.md).

## High-Level Architecture

```mermaid
flowchart LR
    B[Browser] --> N[Next.js server]
    N --> A[Business logic and access checks]
    A --> D[(PostgreSQL via Prisma)]
```

- An **Organization** is one independent business and the data-isolation boundary.
- A **Storage** is a warehouse or shop inside an Organization. There is no Branch entity.
- **Permissions** are assigned directly to Users. There are no roles.
- **Stock** belongs to each Product and is derived from an inventory ledger, with balances kept per Product and Storage.

Details: [System Architecture](docs/DEVELOPMENT/SYSTEM_ARCHITECTURE.md).

## Documentation

**Start here:** [Development Workflow](docs/DEVELOPMENT/DEVELOPMENT_WORKFLOW.md) is mandatory for all contributors and AI agents.

| Topic | Documents |
|---|---|
| Product | [Project Overview](docs/DEVELOPMENT/PROJECT_OVERVIEW.md) · [Business Requirements](docs/DEVELOPMENT/BUSINESS_REQUIREMENTS.md) · [HTML Design Improvements](docs/DEVELOPMENT/HTML_DESIGN_IMPROVEMENTS.md) |
| Architecture | [System](docs/DEVELOPMENT/SYSTEM_ARCHITECTURE.md) · [Database](docs/DEVELOPMENT/DATABASE_DESIGN.md) · [Multi-tenancy](docs/DEVELOPMENT/MULTI_TENANT_ARCHITECTURE.md) · [Authentication and Authorization](docs/DEVELOPMENT/AUTHENTICATION_AUTHORIZATION.md) |
| Standards | [Security](docs/DEVELOPMENT/SECURITY_GUIDELINES.md) · [Coding](docs/DEVELOPMENT/CODING_STANDARDS.md) · [Testing](docs/DEVELOPMENT/TESTING_STRATEGY.md) · [Documentation](docs/DEVELOPMENT/DOCUMENTATION_RULES.md) |
| Decisions | [Accepted decisions and pending decisions register](docs/DECISIONS/README.md) |
| Modules | One README per sub-project, linked below |

## Roadmap

| # | Sub-project | Status |
|---|---|---|
| 01 | [Authentication and Organizations](docs/MODULES/01-AUTH-AND-ORGANIZATIONS/README.md) | Not started |
| 02 | [Products and Inventory](docs/MODULES/02-PRODUCTS-AND-INVENTORY/README.md) | Not started |
| 03 | [Purchases](docs/MODULES/03-PURCHASES/README.md) | Not started |
| 04 | [Sales and Expenses](docs/MODULES/04-SALES-AND-EXPENSES/README.md) | Not started |
| 05 | [Market Prices and Profit/Loss](docs/MODULES/05-MARKET-PRICES-AND-PROFIT-LOSS/README.md) | Not started |
| 06 | [Reports and Analytics](docs/MODULES/06-REPORTS-AND-ANALYTICS/README.md) | Not started |

**Next step:** requirement analysis and design for sub-project 01.
