# Which gift products are bought together? Retail basket analysis

![Dashboard](outputs/dashboard.png)

A portfolio project for a fictional gift retailer that wants bundle ideas. It finds products bought together in the UCI Online Retail data and recommends two pairs for a small future test.

**Short answer:** test **Round Snack Boxes Set of 4 Woodland + Spaceboy Lunch Box** and **Set of 4 Knick Knack Tins Doily + Set of 3 Regency Cake Tins**. Both appear together about three times as often as their individual popularity predicts. Co-purchasing does not prove a discount would lift sales; the data has no cost or stock information.

## Scope
- **Data:** UCI Online Retail, Germany only, September to November 2011 (three complete months)
- **Result:** 161 eligible invoices, 1,065 distinct products, 120 pairs seen at least 5 times
- **Skills shown:** data cleaning, SQL (CTEs, self-joins, window functions), Python (pandas, matplotlib), dashboard design, decision-focused reporting

## Method
1. Drop CustomerID on load. It is never used.
2. Separate C-prefix cancellations; exclude non-positive quantities or prices and non-product codes.
3. Build one distinct product list per invoice, so multiple units don't inflate pair counts.
4. For each pair, count invoices containing both. **Support** = that count ÷ all eligible invoices.
5. Compare with individual popularity using **lift** = pair support ÷ (support A × support B) and confidence.
6. Separate design-variant pairs (same item, another design) from cross-product pairs, and recommend only the latter.

## Findings
- The most frequent pairs are mostly the same item in two designs, such as two Charlotte bag designs (11 invoices). They show multi-design buying, not bundle ideas.
- Two cross-product pairs stand out:

| Pair | Invoices | Support | Lift | First-item buyers who add the second |
|---|---|---|---|---|
| Round Snack Boxes Set of 4 Woodland + Spaceboy Lunch Box | 9 | 5.6% | 2.8× | 28% |
| Set of 4 Knick Knack Tins Doily + Set of 3 Regency Cake Tins | 7 | 4.3% | 3.9× | 39% |

Full write-up: [docs/decision_brief.md](docs/decision_brief.md). Cleaning decisions: [docs/cleaning_notes.md](docs/cleaning_notes.md).

## Limitations
- Small sample: each recommended pair rests on 7–9 invoices, so lift is unstable.
- No cost, margin or stock data, so profitability and availability are unknown.
- One country and one season; many orders look like trade buyers. Data are from 2010–2011.

## Repo structure
```
├── README.md
├── data/                  # put Online_Retail.xlsx here (not committed)
├── src/
│   ├── bundle_analysis.py # Python pipeline -> CSVs + dashboard
│   └── load_to_sqlite.py  # loads the data into SQLite for the SQL version
├── sql/bundle_analysis.sql
├── outputs/               # dashboard.png, pairs.csv, cleaning_log.csv, ten_invoices.csv
└── docs/                  # decision_brief.md, cleaning_notes.md
```

## Reproduce
```bash
pip install -r requirements.txt
# 1. Download Online_Retail.xlsx from the UCI link below into data/

# Python version (writes the dashboard and CSVs to outputs/)
python src/bundle_analysis.py --file data/Online_Retail.xlsx --country Germany --start 2011-09 --end 2011-11 --out outputs

# SQL version
python src/load_to_sqlite.py data/Online_Retail.xlsx data/retail.db
sqlite3 data/retail.db < sql/bundle_analysis.sql
```
The SQL and Python versions were cross-checked: all 120 pairs match on invoice counts, support and lift. The SQL version does not tag design-variant pairs; that step is in Python only.

## Credit and privacy
- Data: Chen, D. (2015). *Online Retail*. UCI Machine Learning Repository. https://archive.ics.uci.edu/dataset/352/online+retail (CC BY 4.0)
- Customer IDs are dropped on load and appear nowhere in this repo.
- The retailer is fictional; the data are real 2010–2011 transactions from a UK-based online retailer.
- Code is MIT licensed (see LICENSE); the dataset keeps its own licence.
