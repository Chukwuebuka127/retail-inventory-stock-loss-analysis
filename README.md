# Retail Inventory Management & Stock Loss Analysis

![Microsoft Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Data Cleaning](https://img.shields.io/badge/Data_Auditing_%26_QA-0A66C2?style=for-the-badge)
![PivotTables](https://img.shields.io/badge/PivotTables_%26_Slicers-2B579A?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## 1. Executive Summary

Inventory shrinkage is a significant operational challenge in the retail industry, directly affecting profitability, working capital, and inventory efficiency. Without effective monitoring, stock discrepancies can accumulate unnoticed, resulting in substantial financial losses.

In this project, I conducted an end-to-end analysis of retail inventory performance across multiple branches to identify patterns of stock loss, assess financial exposure, and uncover the products and operational areas contributing most significantly to inventory shrinkage.

The analysis covered **$411,698.05 in gross sales revenue** and identified **$7,747.90 in direct stock loss costs**, equivalent to **3,079 lost units**. These losses represent **1.88% of gross sales revenue** and **5.65% of gross profit ($137,051.55)**.

Using Microsoft Excel, I performed data cleaning, data validation, financial calculations, multi-dimensional PivotTable analysis, and interactive dashboard development to transform raw inventory records into actionable business insights.

The final dashboard provides management with a consolidated view of inventory performance, highlighting high-loss branches, vulnerable product categories, seasonal loss patterns, and individual SKUs requiring closer monitoring.

---

## 2. Business Problem & Analytical Objectives

Retail businesses often prioritize revenue generation while overlooking operational inefficiencies that gradually erode profitability. Inventory discrepancies, product damage, spoilage, and inadequate stock controls can create significant financial exposure if left unaddressed.

The objective of this project was to investigate inventory losses and identify the areas requiring management attention.

The analysis focused on five key business questions:

1. **Branch Performance:** Which retail branches experience the highest inventory losses, and how significant are these losses across the business?

2. **Product Category Exposure:** Which product categories contribute the most to inventory shrinkage in terms of financial value and lost units?

3. **Inventory Loss Trends:** How do stock losses fluctuate over time, and are there identifiable periods of increased inventory risk?

4. **SKU-Level Loss Concentration:** Which individual products account for the largest proportion of total stock loss costs?

5. **Operational Prioritization:** Where should management concentrate inventory monitoring and loss-prevention efforts to achieve the greatest potential financial impact?

---

## 3. Dataset Overview & Data Cleaning Methodology

The dataset contained retail transaction and inventory information across multiple branches, product categories, and 20 individual SKUs over a 12-month reporting period (January–December 2025).

The dataset included transactional sales information, product pricing, quantities sold, cost of goods sold, gross income, and physical inventory discrepancies.

Before conducting the analysis, I implemented a structured data preparation process using the `clean data` worksheet.

### Data Cleaning and Validation Activities

* **Data Structure Standardization:** Reviewed column headers, standardized date formats, and ensured consistent data types across numerical, currency, and categorical fields.

* **Data Integrity Checks:** Examined the dataset for missing values, duplicate records, invalid entries, and inconsistencies that could affect analytical accuracy.

* **Financial Calculation Validation:** Verified calculated fields, including gross sales revenue, gross profit, lost units, and stock loss cost.

* **Inventory Loss Valuation:** Applied the calculation:

  `Stock Loss Cost = Lost Units × Unit Cost`

  This established a consistent financial measurement of inventory shrinkage across products and branches.

* **Data Consistency:** Reviewed numerical entries and inventory movement records to ensure the dataset was suitable for aggregation and further analysis.

---

## 4. Analytical Architecture & Excel Implementation

The project followed a structured analytical workflow designed to separate data preparation, analysis, and executive reporting.

### Tools & Techniques Used

* **Microsoft Excel:** Data preparation, financial analysis, and reporting.
* **Data Cleaning:** Data standardization and quality assurance.
* **Excel Formulas:** Financial calculations and KPI development.
* **PivotTables:** Multi-dimensional data aggregation and analysis.
* **PivotCharts:** Visualization of inventory loss patterns.
* **Slicers:** Interactive filtering and dashboard exploration.
* **Excel Dashboard:** Executive-level reporting and decision support.

### Workbook Architecture

| Worksheet Layer | Purpose & Technical Implementation |
| :--- | :--- |
| **`clean data`** | Primary dataset containing standardized transaction records, inventory movement information, and validated financial calculations. |
| **`Analysis pivot 1` – `pivot 4`** | Four PivotTables analyzing stock loss by branch, product category, month, and individual SKU. |
| **`Dashboard`** | Interactive reporting interface featuring four KPI cards, four charts, and Branch and Category slicers. |

This modular structure separates the underlying dataset from analytical calculations and executive reporting, making the workbook easier to navigate and maintain.

---

## 5. Key Findings & Strategic Business Insights

The analysis revealed several important patterns in the distribution of inventory losses across branches, product categories, individual SKUs, and reporting periods.

### 5.1 Executive KPI Snapshot

| Metric | Value | Business Interpretation |
| :--- | :--- | :--- |
| **Gross Sales Revenue** | **$411,698.05** | Total revenue generated across all branches. |
| **Gross Profit** | **$137,051.55** | Profit generated before inventory shrinkage write-offs. |
| **Gross Profit Margin** | **33.29%** | Gross profit as a percentage of sales revenue. |
| **Total Stock Loss Cost** | **$7,747.90** | Financial value of recorded inventory losses. |
| **Total Lost Units** | **3,079 units** | Total inventory units recorded as lost. |
| **Stock Loss / Revenue** | **1.88%** | Stock loss cost relative to gross sales revenue. |
| **Stock Loss / Gross Profit** | **5.65%** | Stock loss cost relative to gross profit. |

### 5.2 Product Category Analysis

**Beverages & Dairy emerged as the largest contributor to inventory loss costs.**

The category recorded **$3,260.40**, representing approximately **42.1% of total financial shrinkage**.

Products such as *Orange Juice 1L, Cheddar Cheese 250g,* and *Greek Yogurt 500g* contributed to the category's inventory exposure.

This finding highlights the importance of effective stock rotation, storage management, and inventory monitoring, particularly for products with shorter shelf lives.

### 5.3 SKU-Level Loss Concentration

The analysis identified two products with particularly high financial loss values:

* **Extra Virgin Olive Oil 750ml:** $1,101.60
* **Electric Toothbrush Refills:** $1,050.00

Combined, these products accounted for **$2,151.60**, representing approximately **27.8% of total stock loss costs** across the 20-SKU catalog.

This concentration suggests that management could potentially achieve meaningful loss reductions by prioritizing inventory controls around a relatively small number of high-impact products.

### 5.4 Branch-Level Inventory Performance

**Westside recorded the highest stock loss cost among the three retail branches.**

| Branch | Stock Loss Cost | Share of Total Loss |
| :--- | :--- | :--- |
| **Westside** | **$2,962.90** | **38.2%** |
| **Northgate** | **$2,506.80** | **32.4%** |
| **Downtown** | **$2,278.20** | **29.4%** |

Westside accounted for approximately **38.2% of total inventory losses**, exceeding Northgate by $456.10 and Downtown by $684.70.

This identifies Westside as the primary branch requiring further operational investigation and closer inventory monitoring.

### 5.5 Monthly Inventory Loss Trends

The monthly analysis revealed that inventory losses were not evenly distributed throughout the reporting period.

Key observations included:

* Higher inventory losses during the first quarter (January–March).
* A downward trend through the second quarter.
* A renewed increase in July.
* Greater stability during the fourth quarter.

These fluctuations suggest that inventory monitoring should account for seasonal and operational variations rather than relying exclusively on periodic stock reconciliation.

---

## 6. Actionable Business Recommendations

Based on the analytical findings, the following recommendations were developed to help management improve inventory accountability and reduce financial exposure.

### 1. Prioritize High-Loss SKU Monitoring

* Introduce more frequent cycle counts and inventory reconciliation for Extra Virgin Olive Oil 750ml and Electric Toothbrush Refills.
* Implement additional stock verification procedures for these products.
* Prioritize monitoring efforts around these two SKUs, which collectively account for approximately 27.8% of total stock loss costs.

### 2. Conduct a Targeted Operational Audit at Westside

* Investigate Westside's goods receiving, stock handling, and inventory reconciliation procedures.
* Review point-of-sale recording accuracy and potential stock discrepancies.
* Benchmark its inventory management practices against Northgate and Downtown to identify operational weaknesses.

### 3. Strengthen Perishable Inventory Management

* Implement stricter First-In, First-Out (FIFO) procedures for products within the Beverages & Dairy category.
* Introduce regular expiration-date checks and improved storage monitoring.
* Improve demand-based replenishment planning to minimize avoidable spoilage and product write-offs.

### 4. Introduce Periodic Inventory Audits During High-Risk Periods

* Increase inventory monitoring frequency during January–March and July.
* Schedule bi-weekly spot checks during these periods.
* Investigate discrepancies early to prevent recurring inventory losses and improve stock accountability.

---

## 7. Project Deliverables

The completed project includes:

* Cleaned and structured Excel dataset.
* Validated financial and inventory calculations.
* Four analytical PivotTables.
* Four interactive dashboard visualizations.
* Executive KPI reporting.
* Branch and Category slicers.
* Documented business findings and operational recommendations.

---

## 8. Repository Structure & How to Use

```text
Retail-Inventory-Management-Analysis/
│
├── Retail_Inventory_Stock_Loss_Analysis.xlsx
│   └── Cleaned data, analytical PivotTables,
│       and interactive Excel dashboard
│
└── README.md
    └── Project documentation,
        analytical findings, and recommendations
