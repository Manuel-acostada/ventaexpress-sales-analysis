# VentaExpress Q4 2024 — Sales Data Cleaning & Analysis

Spreadsheet project from the **TripleTen Data Analyst** program. I cleaned a raw sales dataset from an electronics retailer (VentaExpress) and summarized its Q4 2024 performance to support inventory and sales decisions.

## Objective
Turn raw transaction data into a clean, reliable dataset and answer key business questions: total sales, best-selling products, top cities and best month.

## Tools
- Google Sheets (formulas, data cleaning, pivot tables, charts)

## Data cleaning
- Removed duplicate orders (final dataset: 753 transactions, 753 unique order IDs)
- Handled missing values in *Unit price* and *Total amount*
- Standardized inconsistent city names (e.g. "monterrey", "bogotá", "CALI") into a corrected City column
- Fixed product name accents (e.g. "Telefono" → "Teléfono")
- Standardized date formats

## Key results
| Metric | Result |
|---|---|
| Total Q4 sales | $2,944,421 |
| Transactions | 753 |
| Average sale per transaction | $3,904.57 |
| Best-selling product (units) | Tablet |
| City with highest sales | Monterrey |
| Best month | November |

Average unit price by category: Headphones $1,245.16 · Laptop $1,300.55 · Tablet $1,271.98 · Phone ≈ $1,256

## Recommendations
- Prioritize inventory and promotion for Tablets and Laptops, which lead in units sold.
- Strengthen operations in Monterrey and Mexico City, where sales are concentrated.
- Build up stock ahead of November, the strongest month.

## Limitations
- No cost or margin data, so the analysis measures revenue, not profitability.
- Only one quarter of data; no prior periods to compare against.
- No information on discounts applied.
- Tulum has only 9 records, too few for solid conclusions.

---
**Author:** Manuel Ernesto Acosta Tirado — Mechatronics Engineer & Data Analyst
