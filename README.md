# ElectroHub — Power BI Sales Performance Dashboard (2020–2023)

**Analyst:** Nwankwo Emmanuel  
**Tool:** Microsoft Power BI Desktop  
**Data:** ElectroHub retail sales dataset  
**Period:** 2020–2023 | 3,510 transactions  
**Portfolio:** [View Full Portfolio](https://www.notion.so/Emmanuel-Nwankwo-Data-AI-Automation-Portfolio-34d2848d0dba80bd9f6fc5fd419f3c63)  
**GitHub:** [github.com/Emmapluz](https://github.com/Emmapluz)  
**LinkedIn:** [Nwankwo Emmanuel](https://www.linkedin.com/in/emmanuel-uchenna-nwankwo)

---

## Dashboard Preview

![ElectroHub Sales Performance Dashboard](electrohub_powerbi_dashboard.png)

---

## Project Overview

An interactive Power BI sales performance dashboard built on ElectroHub retail sales data, covering 3,510 transactions across four years (2020–2023). The project answers 8 real business requirements using a star schema data model, Power Query data transformations, DAX measures for period comparison analysis, and five different visual types across four report pages.

This is the third project in my data analyst portfolio — demonstrating Power BI as a tool after Python (health data EDA) and Excel (financial modelling). Same analytical thinking, different tool.

---

## Data Model — Star Schema (6 Tables)

```
                    ┌─────────────────┐
                    │   Fact Table    │
                    │  3,510 rows     │
                    └────────┬────────┘
                             │
          ┌──────────────────┼──────────────────┐
          │                  │                  │
   ┌──────┴──────┐   ┌───────┴──────┐   ┌──────┴──────┐
   │ Dim Product │   │Dim Customers │   │Dim Promotion│
   │  30 products│   │ 50 customers │   │ 5 categories│
   └─────────────┘   └──────────────┘   └─────────────┘
          │
   ┌──────┴──────────────────────────┐
   │         Date Relationships       │
   │  Data Table 1 → ACTIVE           │
   │  Data Table 2 → INACTIVE         │
   │  (enables dual-period comparison)│
   └──────────────────────────────────┘
          │
   ┌──────┴──────┐
   │Measures Table│
   │ (standalone) │
   └─────────────┘
```

**Relationships:**
- Dim Product → Fact Table via ProductID (one-to-many, active)
- Dim Customers → Fact Table via CustomerID (one-to-many, active)
- Dim Promotion → Fact Table via PromotionID (one-to-many, active)
- Data Table 1 → Fact Table via Date (one-to-many, **active**)
- Data Table 2 → Fact Table via Date (one-to-many, **inactive** — activated via USERELATIONSHIP in DAX measures for period comparison)

---

## Power Query Transformations

All calculated columns were created in Power Query Editor before loading to the data model:

| Column | Source | Calculation |
|---|---|---|
| Price Per Unit (INR) | Merged from Dim Product | Left outer join on ProductID |
| Discount Percentage | Merged from Dim Promotion | Left outer join on PromotionID |
| Total Sales | Calculated | Units Sold × Price Per Unit |
| Discount Value | Calculated | Total Sales × Discount% ÷ 100 |
| Net Sales | Calculated | Total Sales − Discount Value |
| Profit | Calculated | Net Sales × 10% |
| Order ID | Index column | Starting from 1 |

Null discount values replaced with 0 for orders with no promotion applied.

---

## DAX Measures

All measures stored in a standalone Measures Table (best practice — keeps measures separate from data tables):

```dax
-- Date Tables (auto-generated from data range)
Data Table 1 = CALENDARAUTO()
Data Table 2 = CALENDARAUTO()

-- Period 2 Net Sales
-- Uses inactive relationship via USERELATIONSHIP
-- Enables dual-period comparison alongside Period 1
Sum of Net Sales = 
CALCULATE(
    SUM('Fact Table'[Net Sales]),
    ALL('Data Table 1'),
    USERELATIONSHIP(
        'Data Table 2'[Date],
        'Fact Table'[Date (dd/mm/yyyy)]
    )
)

-- Period 2 Total Profit
Total Profit = 
CALCULATE(
    SUM('Fact Table'[Profit]),
    ALL('Data Table 1'),
    USERELATIONSHIP(
        'Data Table 2'[Date],
        'Fact Table'[Date (dd/mm/yyyy)]
    )
)

-- Period 2 Quantity Sold
Quantity Sold = 
CALCULATE(
    SUM('Fact Table'[Units Sold]),
    ALL('Data Table 1'),
    USERELATIONSHIP(
        'Data Table 2'[Date],
        'Fact Table'[Date (dd/mm/yyyy)]
    )
)
```

**How the period comparison works:**
Data Table 1 has an active relationship with the Fact Table. Data Table 2 has an inactive relationship. The three DAX measures use USERELATIONSHIP to activate the Data Table 2 relationship on demand — allowing users to select two independent date ranges simultaneously and compare Sales, Profit and Quantity side by side in the same visuals.

---

## Business Requirements

| # | Requirement | Visual | Page |
|---|---|---|---|
| 1 | Top/Bottom 5 products by Sales, Profit and Quantity | 6 Bar Charts with Top N filters | Top/Bottom 5 |
| 2 | Sales trends over time (daily, monthly, quarterly, annually) | Line Chart with date hierarchy drill-down | Overview |
| 3 | Relationship between Sales and Profit | Scatter Chart (no summarisation) | Overview |
| 4 | Compare Sales/Profit/Quantity between two user-selected periods | Clustered Bar Charts + DAX USERELATIONSHIP measures | Period Comparison |
| 5 | Average discount by promotion category | Bar Chart | Overview |
| 6 | Total number of orders | Card Visual | Overview |
| 7 | Order detail table with dynamic visual filters | Table Visual + 4 Slicers (Date, Customer, Product, Promotion) | Visual Table |
| 8 | Sales by city geographic distribution | Map Visual with bubble sizing | Overview |

---

## Report Pages

**Page 1 — Overview**
Main dashboard page containing five visuals: geographic sales map, total orders KPI card, average discount by promotion category bar chart, profit vs net sales scatter chart, and annual sales trend line chart.

**Page 2 — Top/Bottom 5 Analysis**
Six bar charts showing the top 5 and bottom 5 products by net sales, profit and quantity sold — using visual-level Top N filters.

**Page 3 — Period Comparison**
Three clustered bar charts showing net sales, total profit and quantity sold for two independently selectable date periods — powered by DAX USERELATIONSHIP measures and Edit Interactions configuration.

**Page 4 — Visual Table**
Detailed order-level table with four dynamic slicers (Date, Customer Name, Product Name, Promotion Category) that interact with each other using visual-level filters on a DAX measure to enable cross-dimension filtering.

---

## Key Findings

**Finding 1 — Sales recovered strongly in 2023**
Net sales dipped from ₹31.4M (2020) to ₹28.6M (2022) before recovering to a 4-year high of ₹32.3M in 2023 — a 12.9% recovery in a single year.

**Finding 2 — Weekend Flash Sale dominates discounting**
Average discount of 23K — nearly 3x higher than Summer Sale (7K) and significantly above Clearance Sale (18K). Festive Diwali offers almost no discount (0K) despite being a major commercial period.

**Finding 3 — Consistent profit margins across all transactions**
The scatter chart reveals a near-perfect linear relationship between profit and net sales across all 3,510 transactions — confirming consistent margin application regardless of product, customer or promotion category.

**Finding 4 — Geographic sales concentration**
The map visual shows clear concentration of sales volume in specific Indian cities — indicating both current market strength and potential white-space opportunity in underserved regions.

---

## Project Files

```
electrohub-powerbi-sales-dashboard/
├── Sales_Data_Analysis.pbix    (Power BI file)
├── electrohub_powerbi_dashboard.png  (dashboard screenshot)
└── README.md
```

---

## Related Portfolio Projects

| Project | Tool | Link |
|---|---|---|
| Nigeria Health Indicators EDA | Python | [View](https://github.com/Emmapluz/nigeria-health-analysis) |
| Dangote Cement Financial Analysis | Excel | [View](https://github.com/Emmapluz/dangote-cement-financial-analysis) |
| Nigeria Health SQL Analysis | SQL Server | [View](https://github.com/Emmapluz/nigeria-health-sql-analysis) |

---

## About the Analyst

Health educator transitioning into data analysis and AI automation. Background in health education (B.Ed., University of Uyo) and fintech operations (Moniepoint Microfinance Bank). Building expertise in Python, SQL, Power BI, Excel and n8n AI automation with a focus on health and finance businesses.

Certified Financial Analyst — 365 Careers, Udemy (December 2025)

- 📍 Lagos, Nigeria
- 💼 [LinkedIn](https://www.linkedin.com/in/emmanuel-uchenna-nwankwo)
- 🗂️ [Portfolio](https://www.notion.so/Emmanuel-Nwankwo-Data-AI-Automation-Portfolio-34d2848d0dba80bd9f6fc5fd419f3c63)
- 💻 [GitHub](https://github.com/Emmapluz)
- 📖 [Medium](https://medium.com/@e.u.nwankwo93)
