# Rank Retail – Stockout vs. Overstock Margin Protector

### Retail Inventory & Profitability Analysis Using Python

## Project Overview

Rank Retail is a retail analytics project designed to investigate inventory availability, excess stock, sales performance, and profitability across a synthetic Indian retail business.

The project combines sales, inventory, product, customer, promotion, seasonal planning, store, and logistics data to identify business risks and support better inventory decisions.

The primary objective is to balance product availability with inventory investment while protecting retail margins.

**Dataset:** Synthetic Indian retail data
**Analysis Period:** January–December 2025
**Stores:** 30
**Products:** 500
**Total Dataset Records:** 462,905
**Tools:** Python, Pandas, Matplotlib, Jupyter Notebook

## Business Problem

Retail businesses face two major inventory challenges:

1. **Insufficient inventory:** Products may have inadequate stock to meet customer demand, creating potential availability and sales risks.
2. **Excess inventory:** Products may remain in stock longer than justified by demand, tying up working capital and increasing inventory holding risk.

Both situations can affect profitability and operational efficiency.

This project investigates these challenges and develops analytical recommendations using historical retail data.

## Project Objectives

- Inspect and clean retail datasets.
- Analyse sales trends and customer purchasing patterns.
- Evaluate product, category, and store profitability.
- Identify products and stores with elevated inventory replenishment risk.
- Identify potential overstock using inventory coverage.
- Apply ABC analysis to classify products by revenue contribution.
- Estimate replenishment quantities and procurement costs.
- Develop data-driven inventory optimization recommendations.

## Dataset Description

The project uses eight synthetic CSV datasets.

| Dataset | Records | Description |
|---|---:|---|
| Site Details | 30 | Store and location information |
| Customer Demographics | 6,000 | Customer profiles and segments |
| Product Information | 500 | Product details, categories and pricing |
| Promotions and Discounts | 120 | Promotional campaigns |
| Monthly Seasonal Planning | 1,800 | Store-level seasonal planning |
| Sales Data | 173,171 | Retail sales transactions |
| Inventory Data | 180,000 | Monthly inventory records |
| Logistics Data | 101,284 | Logistics and delivery records |
| **Total** | **462,905** | |

**Note:** All records are synthetically generated for educational and portfolio purposes. They do not represent actual company or customer information.

## Tools and Technologies

- **Python:** Primary programming language.
- **Pandas:** Data manipulation, cleaning, aggregation and analysis.
- **Matplotlib:** Data visualization.
- **Jupyter Notebook:** Interactive analysis and documentation.

## Project Workflow

The project is divided into seven analytical phases.

### Phase 1 – Data Inspection

- Examined dataset dimensions and column structures.
- Checked missing values and duplicate records.
- Validated primary and foreign key relationships.
- Checked date formats and numerical ranges.
- Verified inventory accounting consistency.

### Phase 2 – Data Cleaning

- Converted date columns into appropriate datetime formats.
- Checked numerical values and business rules.
- Validated sales revenue, discounts and cost calculations.
- Investigated loss-making transactions.
- Preserved unverified shelf-life values rather than making unsupported corrections.
- Exported cleaned datasets separately into the processed folder.

### Phase 3 – Exploratory Data Analysis

- Analysed category-wise and monthly sales.
- Compared store and regional revenue.
- Examined customer segments and payment methods.
- Analysed promotional and non-promotional sales.
- Investigated inventory health and reorder patterns.
- Reconciled sales quantities with inventory records.

### Phase 4 – Sales and Profitability Analysis

- Calculated gross profit and weighted gross margin.
- Compared category, product and store profitability.
- Analysed discount levels and their relationship with margins.
- Investigated loss-making transactions.
- Compared promotional and non-promotional profitability.

### Phase 5 – Stockout Risk Analysis

- Examined inventory reorder records.
- Identified high-risk categories, products and stores.
- Analysed recurring store-product reorder patterns.
- Investigated regional inventory risk.

**Important:** The monthly snapshots contain no zero-closing-stock records. Therefore, the analysis identifies potential replenishment risk rather than confirmed stockouts or lost sales.

### Phase 6 – Overstock Analysis

- Calculated annual demand by store and product.
- Used December 2025 closing stock as the latest inventory snapshot.
- Calculated stock coverage in months.
- Flagged store-product combinations with more than 12 months of coverage as potential overstock.
- Estimated inventory value associated with flagged combinations.
- Analysed overstock by category, subcategory, store and product.

### Phase 7 – Inventory Optimization

- Applied ABC classification using cumulative revenue contribution.
- Combined ABC categories with store-level inventory coverage.
- Identified Critical, High, Normal and Potential Overstock records.
- Prioritized low-coverage A-category products.
- Calculated replenishment quantities using a two-month target.
- Estimated procurement costs using product unit costs.

## Key Business Findings

### 1. Sales and Profitability

| Metric | Result |
|---|---:|
| Total Net Sales | ₹175.96 crore |
| Cost of Goods Sold | ₹146.36 crore |
| Gross Profit | ₹29.60 crore |
| Weighted Gross Margin | 16.82% |

Personal Care recorded the highest category gross margin at approximately 17.27%.

The analysis also identified 7,225 loss-making transactions, representing approximately 4.17% of sales transactions.

### 2. Stockout and Replenishment Risk

- 16,451 inventory records were classified as Reorder.
- Grocery had the highest reorder percentage at 19.17%.
- 105 Grocery store-product combinations showed recurring reorder patterns in at least 50% of monthly observations.

These findings indicate potential inventory availability risks, not confirmed stockouts.

### 3. Overstock Analysis

| Metric | Result |
|---|---:|
| Store-product combinations | 15,000 |
| Potential overstock combinations | 2,022 |
| Potential overstock inventory value | ₹5.53 crore |
| Share of December inventory value | 15.96% |

Electronics contributed approximately 84.2% of the identified potential overstock value.

The ₹5.53 crore represents the full inventory value of flagged combinations, not the recoverable excess inventory value.

### 4. ABC Analysis

| Category | Products | Revenue Contribution |
|---|---:|---:|
| A | 224 | 79.90% |
| B | 136 | 15.04% |
| C | 140 | 5.07% |

A-category products generated the largest share of revenue and received the highest replenishment priority.

### 5. Inventory Optimization

The analysis identified 3,075 A-category store-product combinations with less than two months of stock coverage.

| Inventory Risk | Records | Replenishment Units |
|---|---:|---:|
| Critical | 1,204 | 37,020 |
| High | 1,871 | 18,063 |
| **Total** | **3,075** | **55,083** |

Estimated procurement cost:

| Inventory Risk | Estimated Cost |
|---|---:|
| Critical | ₹4.11 crore |
| High | ₹2.06 crore |
| **Total** | **₹6.17 crore** |

These are theoretical planning estimates based on a two-month stock target, not confirmed purchase requirements.

## Business Recommendations

1. Prioritize Critical A-category products for replenishment review.
2. Monitor high-revenue products with low stock coverage.
3. Review purchasing quantities for products with excessive stock coverage.
4. Investigate Electronics inventory accumulation and store-level overstock patterns.
5. Review discount strategies to protect gross margins.
6. Incorporate supplier lead times, safety stock and open purchase orders before finalizing replenishment decisions.
7. Improve inventory monitoring using more frequent stock-level data.

## Project Structure

Retail-Stockout-vs.-Overstock-Margin-Protector/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── python/
│   ├── 01_Data_Inspection.ipynb
│   ├── 02_Data_Cleaning.ipynb
│   ├── 03_Exploratory_Data_Analysis.ipynb
│   ├── 04_Sales_and_Profitability.ipynb
│   ├── 05_Stockout_Analysis.ipynb
│   ├── 06_Overstock_Analysis.ipynb
│   └── 07_Inventory_Optimization.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore

## Limitations

- The dataset is synthetic and does not represent actual retail operations.
- December 2025 sales data is available only through December 28.
- Monthly inventory snapshots may not capture stockouts occurring within a month.
- Logistics records are all marked Delivered, limiting delivery-performance analysis.
- The 12-month overstock threshold and two-month replenishment target are analytical assumptions.
- Supplier lead times, open purchase orders and safety stock are not incorporated.
- Some products have zero shelf-life values that remain unverified.

## Conclusion

Rank Retail demonstrates how Python-based retail analytics can connect sales performance, profitability and inventory management.

By combining ABC classification, inventory coverage and replenishment calculations, the project provides a structured approach to identifying inventory risks and prioritizing purchasing decisions.

The analysis highlights the importance of balancing product availability, working capital and gross margin to support more informed retail inventory decisions.

---

**Project Type:** Data Analytics Portfolio Project
**Domain:** Retail Analytics and Inventory Management
**Data:** Synthetic Indian Retail Dataset