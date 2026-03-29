# Superstore Sales Analysis

**Exploratory data analysis of a retail superstore's 4-year sales data to surface actionable profitability insights.**

---

## Business Problem

A retail superstore has four years of transaction data across three product categories, four geographic regions, and three customer segments. Despite growing sales revenue, profit margins are inconsistent. This project answers the question: **Where is the business making money, where is it losing it, and what should management do differently?**

---

## Dataset

| Detail | Value |
|---|---|
| Source | [Kaggle — Sample Superstore](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) |
| Rows | ~9,994 transactions |
| Columns | 21 (Order details, Geography, Product, Sales, Profit, Discount) |
| Date Range | 2016 – 2019 |

**Key columns used:**
- `Order Date`, `Ship Date` — for time-series analysis
- `Category`, `Sub-Category`, `Product Name` — for product-level analysis
- `Region`, `State`, `City` — for geographic analysis
- `Segment` — Consumer / Corporate / Home Office
- `Sales`, `Profit`, `Discount` — financial metrics
- `Profit Margin` — derived column: `(Profit / Sales) × 100`

---

## Tools & Libraries

| Tool | Purpose |
|---|---|
| Python 3.11 | Core programming language |
| pandas | Data loading, cleaning, aggregation |
| matplotlib | Base charting engine |
| seaborn | Statistical charts and heatmaps (muted theme throughout) |
| plotly | Interactive charts (available in environment) |
| openpyxl | Excel export support |
| Jupyter Notebook | Literate analysis environment |

---

## Key Findings

- **Discounting kills profit:** Transactions with discounts above 20% average a net loss. Discounts above 40% almost always result in negative profit.
- **Technology is the star:** Technology has the highest sales revenue *and* the best profit margins across all regions. Copiers and Phones are the most profitable sub-categories.
- **Furniture is a liability:** Tables and Bookcases generated negative total profit over four years despite significant sales volume — they are being sold below their effective cost after discounts.
- **Q4 demand surges every year:** Sales consistently spike in October–December. Profit does not spike at the same rate, suggesting excessive promotional discounting is eroding the holiday-season windfall.
- **The Central region underperforms:** Central generates strong sales but has the weakest profit margin of any region — a sign of structural discount overuse or an unfavourable product mix.

---

## Project Structure

```
superstore-project/
├── data/
│   └── superstore.csv          # Raw dataset (source: Kaggle)
├── notebooks/
│   └── analysis.ipynb          # Full analysis — all 9 sections
├── outputs/
│   ├── 01_sales_by_category.png
│   ├── 02_profit_by_subcategory.png
│   ├── 03_sales_profit_by_region.png
│   ├── 04_margin_heatmap_region_category.png
│   ├── 05_monthly_sales_trend.png
│   ├── 06_monthly_profit_trend.png
│   ├── 07_sales_by_segment_pie.png
│   ├── 08_profit_by_segment.png
│   └── 09_discount_vs_profit.png
├── venv/                        # Python virtual environment (not committed)
└── README.md
```

---

## How to Run Locally

**Prerequisites:** Python 3.9 or later installed.

```bash
# 1. Clone or download the project folder
cd superstore-project

# 2. Activate the virtual environment
#    macOS / Linux:
source venv/bin/activate
#    Windows:
venv\Scripts\activate

# 3. Launch Jupyter
jupyter notebook

# 4. Open notebooks/analysis.ipynb and run all cells (Cell → Run All)
```

All 9 charts will be saved automatically to `outputs/` and a final summary will print at the bottom of the notebook.

---

## Credentials

This project was completed as part of a data analytics portfolio demonstrating skills acquired through:

- **Google Data Analytics Professional Certificate** — Coursera / Google
  *Foundations of data analysis, data cleaning, SQL, Tableau, R*

- **Google Advanced Data Analytics Professional Certificate** — Coursera / Google
  *Python, statistical analysis, regression modelling, machine learning fundamentals*

---

*Analysis by Bandreddysrisailohith — 2026*
