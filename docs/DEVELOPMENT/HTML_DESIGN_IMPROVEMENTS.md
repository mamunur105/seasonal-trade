# HTML Design Improvements

Approved changes to the design prototype, [`seasonal-trade-design.html`](../../seasonal-trade-design.html).

- **Decision status:** Approved on 2026-12-31
- **Implementation status:** Not started. Changing the HTML file needs separate, explicit approval.
- **Source:** Section G of the Product, Stock and Inventory investigation report, delivered on 2026-12-31. The report itself is not stored in this repository.

These changes present stock as described in INV-7 and INV-8 in [Business Requirements](BUSINESS_REQUIREMENTS.md#inventory-ledger). They do not change the [approved navigation structure](BUSINESS_REQUIREMENTS.md#approved-structure).

## Approved Changes

| ID | Screen | Problem | Approved change |
|---|---|---|---|
| DSG-1 | Product page | Stock by Storage sits below units in a side panel | Move it to the top of the Overview tab |
| DSG-2 | Product page | "Edit product" is the main button | Make Adjust Stock the main button |
| DSG-3 | Product page | Transfer is offered at zero stock, but its dialog lists only Products with stock | Disable it, with a reason |
| DSG-4 | Product page, Stock movements | The Product name repeats on every row | Remove that column |
| DSG-5 | Product page, Stock movements | Adjustment and transfer rows open nothing | Show their details, or make them clearly not clickable |
| DSG-6 | Products list | It looks like a second stock list | Keep the total and add the "Out of stock" badge |
| DSG-7 | Stock, Current Stock | A row opens the general Product page | Open that Product's Stock movements |
| DSG-8 | Stock, Current Stock | Storage quantities are not clickable | Link them to the movements for that Product and Storage |
| DSG-9 | Stock, Movements | Sale and Purchase rows have no link to the Product | Make the Product name a link |
| DSG-10 | Stock, Movements | The breadcrumb omits the chosen Storage | Add the Storage name |
| DSG-11 | Stock | The subtitle does not explain the page's role | "Stock of all products, in each storage" |
| DSG-12 | Purchase details | "Where the stock went" has no link to the movements | Link the quantities |
| DSG-13 | Overview, for the Owner | There is no direct link to Stock | Point the inventory value to Stock |
| DSG-14 | Reports, Stock | It repeats the Current Stock table | Keep it (RPT-2), but lead with value |

DSG-5 was approved with both options. Which one is used is settled when the change is made.

## Kept As They Are

No screen or feature is removed. These parts work well and stay:

- One shared ledger behind every stock figure
- The Product preselected when Adjust Stock is opened from its page
- Links from a Purchase or Sale to its Products
- Filters in Movements

## Not Covered

These changes do not settle any [pending decision](../DECISIONS/README.md#pending-decisions-register). Low-stock alerts remain unapproved (PD-35). The "Out of stock" badge in DSG-6 marks only Products with no stock.
