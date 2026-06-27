# Cleaning Log — Retail Orders Dataset

**Analyst:** Ananya Rai  
**Dataset:** raw_orders.xlsx (300 records, 19 fields)  
**Scope:** Business Data Cleaning, Validation & Excel Reporting  
**Date Processed:** June 2024  

---

## 1. Issues Identified

### 1.1 Text Field Irregularities
- `customer_name`: Leading/trailing whitespace, inconsistent internal spacing (e.g., `"  Rohan Mehta"`, `"Vikram  Nair"`).
- `segment`: Mixed case values — `"Consumer"`, `"CORPORATE"`, `"home office"`, `"Home  Office"` — all referring to the same three segments.
- `region`: Lowercase variants (`"north"`, `"SOUTH"`) and null entries.
- `state` / `city`: Inconsistent capitalisation, leading spaces.
- `category` / `sub_category`: Mixed case (`"Electronics"`, `"FURNITURE"`, `"clothing"`).
- `ship_mode`, `payment_status`, `order_status`: Uppercase and lowercase variants throughout, null `ship_mode` entries.

### 1.2 Date Issues
- `order_date`: 12 entries missing; 6 entries containing non-parseable text strings; two date formats in use (`YYYY-MM-DD` and `DD/MM/YYYY`).
- `ship_date`: 10 entries missing; 4 entries invalid text; 8 records where ship date precedes order date (negative delay).

### 1.3 Duplicate Records
- 0 exact duplicate rows (all 300 records are unique at the row level).
- 20 records share a duplicate `order_id` with conflicting field values (e.g., differing `order_status` or `sales` amounts). These represent data entry conflicts, not identical rows.

### 1.4 Discount Anomalies
- 11 records carry **negative discount** values (e.g., `-0.23`), which are logically invalid.
- 10 records carry **discounts exceeding 50%** (range 0.51–1.50), breaching the accepted business rule ceiling.
- 9 records have a **null discount** field.

### 1.5 Sales / Profit Calculation Mismatches
- 18 records show a discrepancy of more than ₹1.00 between the stored `sales` value and the value computed from `quantity × unit_price × (1 – discount)`. These indicate data entry or system extraction errors.

### 1.6 Order Status Consistency
- `Cancelled` orders and orders with `Failed` payment status were identified as contributing to raw sales totals — this is incorrect per business rules.

---

## 2. Cleaning Actions Performed

### Text Standardisation
- Applied strip + single-space normalisation to all 10 text fields using Python `str.strip()` and `re.sub(r'\s+', ' ', ...)`.
- Applied `str.title()` to: `customer_name`, `state`, `city`, `category`, `sub_category`.
- Applied controlled vocabulary mapping to: `segment` → {Consumer, Corporate, Home Office}; `region` → {North, South, East, West}; `ship_mode` → {Standard Class, First Class, Second Class, Same Day}; `payment_status` → {Completed, Failed, Pending, Refunded}; `order_status` → {Delivered, Cancelled, Processing, Returned, Shipped}.

### Date Standardisation
- Implemented a multi-format date parser supporting: `%Y-%m-%d`, `%d/%m/%Y`, `%m/%d/%Y`, `%d-%m-%Y`, `%Y/%m/%d`.
- All successfully parsed dates converted to `YYYY-MM-DD` output format in `cleaned_orders.xlsx`.
- `shipping_delay_days` = `ship_date_clean − order_date_clean` (in whole days).
- `order_month` and `order_year` extracted from parsed `order_date_clean`.

### Duplicate Handling
- Exact duplicate check performed on the full row. Zero rows removed in this dataset.
- Conflicting `order_id` records (20 total) retained in the cleaned file with `data_quality_flag = "warning"`. They are **not deleted** to preserve audit trail; the evaluator/business owner must decide which version to retain.

### Discount Cleaning
- Negative discounts → `cleaned_discount = NaN`, `discount_flag = "negative_invalid"`.
- Discounts > 0.50 → `cleaned_discount = NaN`, `discount_flag = "excess_invalid"`.
- Null discounts → `cleaned_discount = 0.0`, `discount_flag = "missing→0"`.
- Valid discounts (0.00–0.50) → `cleaned_discount = original_discount`, `discount_flag = "ok"`.

---

## 3. Business Rules Applied

| Rule | Action |
|------|--------|
| Missing `region` | Filled with "Unknown"; counted in quality report |
| Missing `ship_mode` | Filled with "Unknown"; counted in quality report |
| Missing `discount` | Treated as 0 when all other sales fields are valid |
| Negative `discount` | Flagged invalid; set to NaN in `cleaned_discount` |
| Discount > 50% | Flagged invalid; set to NaN in `cleaned_discount` |
| Cancelled orders | Excluded from completed sales pivot summaries |
| Failed payments | Excluded from completed sales pivot summaries |
| Refunded orders | Separately summarised in exception pivot (Sheet 5) |
| Ship date before order date | Flagged as invalid; `data_quality_flag = "invalid"` |

---

## 4. Assumptions Made

1. A discount value of `null` is interpreted as "no discount applied" (i.e., 0%) when `quantity`, `unit_price`, and `cost` are all present and valid.
2. Discount values are expected to fall in the range [0.00, 0.50]. No business document was provided specifying the exact ceiling; 50% was applied as a reasonable commercial threshold.
3. `calculated_sales = quantity × unit_price × (1 − cleaned_discount)` is the authoritative sales figure wherever the stored `sales` value conflicts.
4. `calculated_profit = calculated_sales − (quantity × cost)`.
5. Conflicting duplicate `order_id` records are retained for human review rather than arbitrarily selecting one version.
6. Records with `order_status = "Returned"` are treated similarly to refunds and excluded from net completed sales summaries.

---

## 5. Records Removed

| Action | Count |
|--------|-------|
| Exact duplicate rows removed | 0 |
| Records excluded from sales analytics (Cancelled/Failed) | ~62 (filtered at pivot stage, not deleted) |

No records were permanently deleted from `cleaned_orders.xlsx`. All 300 post-deduplication records are present with their respective `data_quality_flag`.

---

## 6. Records Flagged

| Flag | Count | Meaning |
|------|-------|---------|
| `clean` | 235 | No issues detected |
| `warning` | 36 | Minor issues (duplicate IDs, missing dates) requiring review |
| `invalid` | 29 | Serious issues (ship-before-order, invalid discount, unparseable dates) |

---

## 7. Limitations

- The dataset is synthetic/exported from multiple internal systems; business context for some fields (e.g., exact discount ceiling, regional taxonomy) was inferred rather than confirmed from source documentation.
- Date format ambiguity: formats like `01/02/2023` could mean 1 Feb or 2 Jan. The parser prioritises `DD/MM/YYYY` for the Indian retail context, which may misclassify edge cases.
- Profit margin is undefined for records with `calculated_sales = 0` or invalid discount; these are left as `NaN` rather than imputed.
- Sales mismatch detection uses a tolerance of ₹1.00 to allow for rounding differences; mismatches below this threshold are not flagged.
- Conflicting duplicate `order_id` resolution requires domain knowledge; automated selection was avoided deliberately.
