# Business Metrics and Calculation Rules

## Project: Rank Retail – Stockout vs. Overstock Margin Protector

**Data:** Synthetic Indian retail dataset (January–December 2025)
**Currency:** Indian Rupees (INR)

## 1. Sales Revenue

**Purpose:** Measure total revenue generated from product sales.

**Formula:**

`Sales Revenue = Sum of Net Sales (INR)`

**Calculated result:** ₹175.96 crore

## 2. Cost of Goods Sold (COGS)

**Purpose:** Measure the cost of products sold.

**Formula:**

`COGS = Sum of Cost of Goods Sold (INR)`

**Calculated result:** ₹146.36 crore

## 3. Gross Profit

**Purpose:** Measure profit generated before operating expenses.

**Formula:**

`Gross Profit = Sales Revenue - COGS`

**Calculated result:** ₹29.60 crore

## 4. Gross Profit Margin

**Purpose:** Measure the percentage of sales revenue retained as gross profit.

**Formula:**

`Gross Profit Margin (%) = (Gross Profit / Sales Revenue) * 100`

**Calculated result:** 16.82% (weighted overall gross margin).

## 5. Inventory Reorder Rate

**Purpose:** Identify store-product inventory records that require replenishment based on the dataset's reorder level.

**Formula:**

`Reorder Rate (%) = (Records with Closing Stock < Reorder Level / Total Inventory Records) * 100`

**Calculated result:** 9.14% (16,451 of 180,000 records).

**Important:** This is a reorder indicator, not a confirmed stockout rate.

## 6. Stockout Rate

**Purpose:** Measure how frequently products experience actual stockouts.

A confirmed stockout requires evidence that inventory was unavailable when customer demand occurred.

**Project limitation:** The monthly inventory dataset contains no records with zero closing stock. Monthly snapshots may also miss stockouts occurring between reporting dates.

Therefore, an actual stockout rate cannot be reliably calculated from the available data.

## 7. Lost Sales Value

**Purpose:** Estimate revenue that may have been lost because of insufficient inventory.

**Conceptual formula:**

`Lost Sales Value = Lost Demand Units * Applicable Selling Price`

**Project limitation:** Lost demand units are unavailable. Therefore, lost sales value is not calculated.

Lost sales must remain separate from recorded sales revenue.

## 8. Inventory Coverage (Months)

**Purpose:** Estimate how long the December closing inventory can support demand at the average monthly sales rate.

**Formula:**

`Average Monthly Demand = Annual Units Sold / 12`

`Stock Coverage (Months) = December Closing Stock / Average Monthly Demand`

This calculation is performed at the store-product level.

## 9. Potential Overstock

**Purpose:** Identify store-product combinations with inventory coverage exceeding the project's screening threshold.

**Screening rule:**

`Stock Coverage (Months) > 12`

Records exceeding 12 months of coverage are classified as Potential Overstock.

**Calculated results:**
- Potential overstock combinations: 2,022
- Share of store-product combinations: 13.48%
- Inventory value associated with flagged combinations: ₹5.53 crore

**Important:** ₹5.53 crore represents the full inventory value of flagged combinations, not confirmed excess inventory value or recoverable capital.

The 12-month threshold is an analytical screening assumption, not a universal retail benchmark. Perishable products may require stricter thresholds.

## 10. Inventory Value

**Purpose:** Estimate the cost value of current inventory.

**Formula:**

`Current Inventory Value = Closing Stock * Unit Cost`

**Potential Overstock Inventory Value:**

The project sums current inventory value for combinations classified as Potential Overstock.

This should not be interpreted as the value of inventory units that can necessarily be eliminated.

## 11. ABC Product Classification

**Purpose:** Prioritize products based on their contribution to total revenue.

Products are aggregated at product level and ranked by revenue contribution.

**Classification rules:**
- A: Products contributing approximately the first 80% of cumulative revenue.
- B: Products contributing approximately the next 15%.
- C: Products contributing the remaining 5%.

**Project results:**
- A: 224 products
- B: 136 products
- C: 140 products

ABC classification supports inventory prioritization and resource allocation.

## 12. Replenishment Recommendation

**Purpose:** Estimate the replenishment quantity for priority A products classified as Critical or High risk.

**Risk classification:**
- Critical: Stock coverage below 1 month.
- High: Stock coverage from 1 month to below 2 months.
- Normal: Stock coverage from 2 months to below 12 months.
- Potential Overstock: Stock coverage of 12 months or more.

**Target stock assumption:**

`Target Stock = Average Monthly Demand * 2`

Target stock is rounded up to the next whole unit.

**Replenishment formula:**

`Replenishment Quantity = MAX(Target Stock - Closing Stock, 0)`

**Project results:**
- Priority A Critical/High combinations: 3,075
- Estimated replenishment quantity: 55,083 units
- Estimated procurement cost: ₹6.17 crore

The two-month target is an analytical assumption, not a supplier-confirmed replenishment policy.

## 13. Estimated Procurement Cost

**Purpose:** Estimate the purchase cost of recommended replenishment units.

**Formula:**

`Estimated Procurement Cost = Replenishment Quantity * Unit Cost`

**Calculated result:** ₹6.17 crore.

This is an estimate, not an approved purchase order. Supplier lead times, open purchase orders, warehouse availability, and safety stock were not incorporated.

## Metrics Not Calculated

The following metrics were not calculated because the required data or validated methodology was unavailable:

- Actual stockout rate.
- Lost sales value.
- Confirmed excess inventory value.
- Inventory turnover based on average inventory value.
- Forecast accuracy.
- Logistics delay rate, because all supplied logistics records show Delivered status.

## General Calculation Rules

- All monetary values are expressed in INR.
- The dataset is synthetic and intended for analytical demonstration.
- Sales analysis uses transaction-level records.
- Inventory analysis uses monthly store-product records.
- December 2025 is used as the latest inventory snapshot.
- Annual demand is calculated from the available 2025 sales records.
- Inventory valuation uses product unit cost.
- Missing or invalid records are investigated before calculations.
- Screening indicators must not be presented as confirmed operational events.
- Historical associations must not automatically be interpreted as causal relationships.