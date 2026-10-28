# Prompt Library

A versioned reference database of reusable AI prompts. Each prompt lives in its own folder with every version kept side by side, so originals are never lost.

## Catalogue

| # | Prompt | Category | Tags | Original | Latest |
|---|--------|----------|------|----------|--------|
| 1 | Build the dashboard foundation | Setup | `dashboard`, `html`, `csv-import`, `validation`, `data-model` | [v1](prompts/01-dashboard-foundation/v1.md) | [v2](prompts/01-dashboard-foundation/v2.md) |
| 2 | Create executive KPI cards | Reporting | `kpi`, `gross-profit`, `operating-margin`, `drilldown`, `chart` | [v1](prompts/02-executive-kpi-cards/v1.md) | [v2](prompts/02-executive-kpi-cards/v2.md) |
| 3 | Show revenue growth correctly | Reporting | `revenue`, `growth`, `mom`, `yoy`, `trend-chart`, `filters` | [v1](prompts/03-revenue-growth/v1.md) | [v2](prompts/03-revenue-growth/v2.md) |
| 4 | Build an operating cost explorer | Analysis | `costs`, `cogs`, `opex`, `drilldown`, `export`, `bar-chart` | [v1](prompts/04-operating-cost-explorer/v1.md) | [v2](prompts/04-operating-cost-explorer/v2.md) |
| 5 | Compare budget against actuals | Analysis | `budget`, `variance`, `favorable-unfavorable`, `csv-import` | [v1](prompts/05-budget-vs-actuals/v1.md) | [v2](prompts/05-budget-vs-actuals/v2.md) |
| 6 | Create a monthly profit and loss report | Reporting | `p&l`, `income-statement`, `ytd`, `margins`, `print-layout`, `reconciliation` | [v1](prompts/06-monthly-pnl/v1.md) | [v2](prompts/06-monthly-pnl/v2.md) |
| 9 | Track overdue customer invoices | Cash & Working Capital | `accounts-receivable`, `aging`, `invoices`, `credits`, `cutoff` | [v1](prompts/09-ar-aging/v1.md) | [v2](prompts/09-ar-aging/v2.md) |
| 10 | Plan supplier payments | Cash & Working Capital | `accounts-payable`, `suppliers`, `payment-planning`, `cash-forecast`, `export` | [v1](prompts/10-supplier-payment-planner/v1.md) | [v2](prompts/10-supplier-payment-planner/v2.md) |
| 11 | Measure product contribution | Analysis | `product-profitability`, `contribution-margin`, `unit-economics`, `ranking` | [v1](prompts/11-product-contribution/v1.md) | [v2](prompts/11-product-contribution/v2.md) |
| 12 | Add a break-even calculator | Planning | `break-even`, `calculator`, `sliders`, `what-if`, `chart` | [v1](prompts/12-break-even-calculator/v1.md) | [v2](prompts/12-break-even-calculator/v2.md) |
| 15 | Audit the calculations before sharing | Quality Assurance | `audit`, `testing`, `margins`, `percentage-points`, `reconciliation`, `exports` | [v1](prompts/15-calculation-audit/v1.md) | [v2](prompts/15-calculation-audit/v2.md) |

### By category

- **Setup:** [#1 Build the dashboard foundation](prompts/01-dashboard-foundation/v2.md)
- **Reporting:** [#2 Create executive KPI cards](prompts/02-executive-kpi-cards/v2.md), [#3 Show revenue growth correctly](prompts/03-revenue-growth/v2.md), [#6 Create a monthly profit and loss report](prompts/06-monthly-pnl/v2.md)
- **Analysis:** [#4 Build an operating cost explorer](prompts/04-operating-cost-explorer/v2.md), [#5 Compare budget against actuals](prompts/05-budget-vs-actuals/v2.md), [#11 Measure product contribution](prompts/11-product-contribution/v2.md)
- **Cash & Working Capital:** [#9 Track overdue customer invoices](prompts/09-ar-aging/v2.md), [#10 Plan supplier payments](prompts/10-supplier-payment-planner/v2.md)
- **Planning:** [#12 Add a break-even calculator](prompts/12-break-even-calculator/v2.md)
- **Quality Assurance:** [#15 Audit the calculations before sharing](prompts/15-calculation-audit/v2.md)

### Collections

**Finance dashboard series** (source: Hamidullah Khan, PhD - social post comment thread (screenshots captured 2026-10-28)). Prompts #1–#15 build one HTML finance dashboard step by step. Run #1 first, then the others in any order, and finish with #15 to audit the result. Prompts #7, #8, #13, and #14 were not in the screenshots; add them when you have them.

## How to find a prompt

- **Browse:** use the catalogue table or the category list above.
- **Search on GitHub:** press `/` in the repo and search by tag, e.g. `tags: budget`.
- **Search locally:** `grep -rl "variance" prompt-library/prompts` or `grep -l "category: Analysis" prompt-library/prompts/*/v2.md`.

## How versions work

- `v1.md` is the original, transcribed word for word. It is never edited.
- `v2.md` (and later `v3.md`, ...) is a refined version. Each one ends with a **What changed** section explaining the edits.
- The highest version number is the one to use; the catalogue's **Latest** column always points to it.
- Placeholders in square brackets, like `[business name]`, are what you fill in before using a prompt.

## Adding a prompt

1. Copy [`TEMPLATE.md`](TEMPLATE.md) into `prompts/NN-short-name/v1.md` and paste the original prompt.
2. If it can be improved, save the improved copy as `v2.md` with a **What changed from v1** list.
3. Add a row to the catalogue table above.

## Metadata fields

Every file starts with front matter:

| Field | Meaning |
|-------|---------|
| `id` | Folder name, unique per prompt |
| `title` | Short descriptive name |
| `version` | 1 for the original, 2+ for refinements |
| `status` | `original` or `refined` |
| `category` | Broad grouping used in the catalogue |
| `tags` | Keywords for searching |
| `placeholders` | Values to fill in before use |
| `depends_on` | Prompts that should be run first |
| `source` | Where the original came from |
| `added` | Date added (YYYY-MM-DD) |
