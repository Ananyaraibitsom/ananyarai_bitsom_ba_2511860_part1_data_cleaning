# Retail Orders — Data Cleaning, Validation & Excel Reporting

**Analyst:** Ananya Rai  
**Project Type:** Business Data Cleaning, Validation & Pivot Reporting  
**Tools Used:** Python 3.12 · pandas · openpyxl · Microsoft Excel · Matplotlib  

---

## Problem Summary

A retail company exports order-level sales data from multiple internal systems into a single consolidated file. Due to inconsistent data entry practices across systems, the exported dataset contains a range of data quality issues including format inconsistencies, missing values, invalid business entries, duplicate records, and calculation mismatches. This project delivers a fully cleaned, validated, and analysis-ready version of the dataset along with structured quality reports and pivot summaries for business review.

---

## Dataset Description

| Attribute | Value |
|-----------|-------|
| File | `raw_orders.xlsx` |
| Total Records | 300 |
| Total Fields | 19 |
| Time Period | FY 2023 |
| Domain | Retail — Multi-category product orders |

**Fields included:**  
`order_id`, `customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status`, `order_date`, `ship_date`, `quantity`, `unit_price`, `cost`, `discount`, `sales`, `profit`

---

## Repository Structure

```
part1_data_cleaning/
├── data/
│   ├── raw_orders.xlsx           ← Original dataset (unchanged)
│   └── cleaned_orders.xlsx       ← Cleaned, validated, enriched dataset
├── outputs/
│   ├── data_quality_report.xlsx  ← 8-sheet quality report
│   ├── pivot_summary.xlsx        ← 6-sheet pivot analysis
│   └── cleaning_log.md           ← Detailed log of all cleaning actions
├── screenshots/
│   ├── raw_data_preview.png      ← Raw data before cleaning
│   ├── cleaned_data_preview.png  ← Cleaned data with new columns
│   ├── pivot_summary_1.png       ← Regional performance + quality charts
│   └── pivot_summary_2.png       ← Category, ship mode & monthly trend
└── README.md
```

---

## Tools Used

- **Python 3.12** — Core data processing engine
- **pandas** — Data loading, transformation, aggregation
- **openpyxl** — Excel file generation with formatting and styling
- **Matplotlib** — Screenshot / preview chart generation
- **Excel** (manual review reference)

---

## Cleaning Steps Performed

### Step 1 — Text Field Standardisation
All ten text-based columns were cleaned using:
- `str.strip()` to remove leading/trailing whitespace
- `re.sub(r'\s+', ' ')` to collapse internal double spaces
- Controlled vocabulary mapping for categorical fields (segment, region, ship_mode, payment_status, order_status)
- `str.title()` for proper-noun fields (customer names, states, cities, categories)

### Step 2 — Date Parsing and Standardisation
A multi-format flexible date parser was built supporting five common formats. Both `order_date` and `ship_date` were parsed. Failures were categorised as `missing` or `invalid`. All valid dates were standardised to `YYYY-MM-DD` format.

### Step 3 — Duplicate Detection and Handling
- Full-row exact duplicates were detected and removed (keep=first).
- `order_id`-level duplicates with conflicting field values were identified and flagged with `data_quality_flag = "warning"` for human review.

### Step 4 — Discount Validation
Applied a three-tier validation:
1. Negative values → `NaN` + `discount_flag = "negative_invalid"`
2. Values exceeding 0.50 (50%) → `NaN` + `discount_flag = "excess_invalid"`
3. Null values → `0.0` + `discount_flag = "missing→0"`

### Step 5 — Calculated Column Generation
Seven new columns were added to the cleaned dataset:
- `cleaned_discount` — validated discount rate
- `calculated_sales` — derived from quantity, unit price, and cleaned discount
- `calculated_profit` — derived from calculated sales and cost
- `profit_margin` — profit as a proportion of calculated sales
- `shipping_delay_days` — calendar days between ship and order dates
- `order_month` — month number from order date
- `order_year` — year from order date
- `data_quality_flag` — record-level quality tag: `clean`, `warning`, or `invalid`

### Step 6 — Business Rule Enforcement
All seven business rules were applied (see table below). Cancelled and failed-payment orders were excluded from completed sales pivot analysis but retained in the data file for full audit transparency.

---

## Business Rules Applied

| Rule Area | Action Taken |
|-----------|-------------|
| Missing `region` | Filled with "Unknown"; counted in quality report |
| Missing `ship_mode` | Filled with "Unknown"; counted in quality report |
| Missing `discount` | Treated as 0.0 when other sales fields are valid |
| Negative `discount` | Flagged invalid; cleaned_discount set to NaN |
| Discount > 50% | Flagged invalid; cleaned_discount set to NaN |
| Cancelled orders | Excluded from completed sales pivot summaries |
| Failed payments | Excluded from completed sales pivot summaries |
| Refunded orders | Summarised separately in exception pivot (Sheet 5) |
| Ship date before order date | Flagged as "invalid" in data_quality_flag |

---

## Data Quality Issues Found

| Issue Type | Count | Severity |
|------------|-------|----------|
| Exact duplicate rows | 0 | — |
| Conflicting duplicate order_ids | 20 | ⚠ Warning |
| Missing order_date | 12 | ⚠ Warning |
| Invalid order_date (unparseable) | 6 | ✘ Invalid |
| Missing ship_date | 10 | ⚠ Warning |
| Ship date before order date | 8 | ✘ Invalid |
| Negative discount | 11 | ✘ Invalid |
| Discount > 50% | 10 | ✘ Invalid |
| Missing discount (treated as 0) | 9 | ⚠ Warning |
| Sales vs calculated mismatch | 18 | ⚠ Warning |
| **Records flagged Clean** | **235** | ✔ |
| **Records flagged Warning** | **36** | ⚠ |
| **Records flagged Invalid** | **29** | ✘ |

---

## Pivot Report Summary

| Sheet | Coverage |
|-------|----------|
| `1_Region_Sales` | Total sales, profit, and order count by region (sorted descending by sales) |
| `2_Category_Sales` | Sales, profit, and average margin by category and sub-category |
| `3_ShipMode_Orders` | Order count and average shipping delay by ship mode (sorted by volume) |
| `4_Segment_Margin` | Average profit margin, total sales and profit by customer segment |
| `5_Exception_Region` | Cancelled / Returned / Failed / Refunded order counts by region |
| `6_Monthly_Trend` | Monthly total sales, profit, and order count for FY 2023 |

Sheets 1 and 3 include descending sort on the primary metric. Sheet 5 provides an exception breakdown cross-tabulated by region and issue type.

---

## Key Business Insights

1. **Regional Performance:** Sales are distributed across North, South, East, and West regions; regional profit gaps indicate that some regions generate high revenue but thin margins — warranting a cost review.
2. **Category Concentration:** Electronics drives the highest absolute sales volume; Clothing shows the highest average profit margin among sub-categories.
3. **Shipping Exceptions:** 8 records were shipped before their recorded order date — a logistics data integrity problem requiring system-level investigation.
4. **Discount Discipline:** 21 records (7%) carry invalid discounts (negative or excessive), suggesting a need for validation controls at the point of entry in the order management system.
5. **Cancellation Rate:** Cancelled and failed-payment orders account for a notable share of total raw records. These must be consistently excluded from revenue reporting to avoid overstating business performance.
6. **Seasonal Trend:** Monthly sales show variability across FY 2023, with identifiable peaks that align with typical retail cycles (festive months).

---

## Assumptions and Limitations

- Discount ceiling of 50% was assumed based on common retail practice; no formal policy document was available.
- Ambiguous date formats (e.g., `01/02/2023`) were resolved by prioritising `DD/MM/YYYY` in keeping with the Indian retail context.
- All records are retained in `cleaned_orders.xlsx`; exclusions occur only at the pivot-analysis stage via filtering, not deletion.
- Conflicting duplicate `order_id` records require human domain review for final resolution; both versions are preserved.
- Profit margin is undefined (NaN) for records with invalid or missing sales figures.

---

## Screenshots

| File | Contents |
|------|----------|
| `raw_data_preview.png` | First 10 rows of raw data showing mixed-case issues, spaces, and null values |
| `cleaned_data_preview.png` | First 12 rows of cleaned data with `data_quality_flag` colour coding |
| `pivot_summary_1.png` | Regional sales bar chart, profit chart, quality pie, and discount flag summary |
| `pivot_summary_2.png` | Category sales, ship mode distribution, and monthly sales trend line chart |
