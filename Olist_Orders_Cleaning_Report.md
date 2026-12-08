# Data Cleaning & Quality Report

## Olist E-commerce — Orders Dataset

**Source file:** `olist_orders_dataset.csv`  
**Generated output:** `olist_orders_cleaned.csv`  
**Records processed:** 99,441  
**Original columns:** 8  
**Final columns:** 8  
**Temporary investigation flags created:** 7

---

## 1. Project Overview

The Olist Orders dataset was inspected and processed to identify data quality issues, investigate suspicious timestamps, and validate the consistency of existing records.

The objective was to make potential data quality problems easier to identify without inventing missing information, making unsupported corrections, or unnecessarily modifying the original records.

This project focused on data quality investigation and validation rather than aggressive data transformation.

## 2. Initial Data Inspection

The original dataset contained 99,441 records and 8 columns.

The following five timestamp columns were converted to Pandas datetime format:

- `order_purchase_timestamp`
- `order_approved_at`
- `order_delivered_carrier_date`
- `order_delivered_customer_date`
- `order_estimated_delivery_date`

All non-missing original timestamp strings followed the observed `YYYY-MM-DD HH:MM:SS` pattern.

All five columns passed timestamp parsing validation, with zero invalid timestamps detected.

## 3. Data Quality Investigation

### 3.1 Missing Values

| **Column** | **Missing values** |
|---|---:|
| `order_approved_at` | 160 |
| `order_delivered_carrier_date` | 1,783 |
| `order_delivered_customer_date` | 2,965 |

Missing values were preserved because their actual values could not be reliably established.

Among delivered orders, 9 records had missing delivery milestones:

- 1 missing carrier handoff timestamp only.
- 7 missing customer delivery timestamp only.
- 1 missing both timestamps.

### 3.2 Timestamp Chronology Issues

The investigation identified:

- 1,350 delivered orders where carrier handoff preceded approval.
- 23 delivered orders where customer delivery preceded carrier handoff.
- 14 delivered orders where carrier handoff preceded approval by more than 7 days.

These records were retained. Their suspicious conditions were identified using temporary investigation flags for further verification.

### 3.3 Canceled Order Inconsistencies

The investigation identified:

- 75 canceled orders with carrier handoff timestamps.
- 6 canceled orders with customer delivery timestamps.

The six orders with customer delivery timestamps also had plausible timestamp sequences.

These records were not automatically reclassified because their actual business status could not be independently verified.

### 3.4 Order Status Validation

Eight distinct order statuses were identified:

- delivered
- shipped
- canceled
- unavailable
- invoiced
- processing
- created
- approved

No missing status values or unexpected spelling variations were identified.

## 4. Data Handling Decisions

The following decisions guided the investigation:

1. Original order records were preserved.
2. Missing timestamps were not artificially filled.
3. Suspicious timestamps were not automatically corrected.
4. Order statuses were not changed.
5. No records were removed because of suspicious values.
6. Temporary Boolean flags were created to identify records requiring attention.
7. Temporary investigation columns were removed before the final export.

The objective was to preserve the original information while making data quality concerns transparent during the investigation.

## 5. Temporary Investigation Flags

Seven Boolean flags were created during the investigation:

| **Temporary flag column** | **Records flagged** |
|---|---:|
| `flag_missing_approval` | 160 |
| `flag_missing_delivery_milestones` | 9 |
| `flag_carrier_before_approval` | 1,350 |
| `flag_customer_before_carrier` | 23 |
| `flag_carrier_over_7_days_before_approval` | 14 |
| `flag_canceled_with_carrier_date` | 75 |
| `flag_canceled_with_delivery_date` | 6 |

These flags represented independent conditions and could overlap. Their counts should not be added to calculate the number of unique affected orders.

The flags were used for investigation and validation. They were subsequently removed and are **not included in the final exported dataset**.

## 6. Final Validation

The resulting dataset passed the following checks:

| **Validation** | **Result** |
|---|---:|
| Total records preserved | 99,441 |
| Unique order IDs | 99,441 |
| Missing order IDs | 0 |
| Duplicate order IDs | 0 |
| Duplicate complete rows | 0 |
| Temporary flags validated | Passed |
| Flag consistency assertions | Passed |
| Invalid timestamp parsing | 0 |
| Temporary flags removed before export | Confirmed |

The final exported dataset contains **99,441 records and 8 columns**, retaining the original column structure.

The five timestamp columns were converted to datetime during processing. When exported to CSV, their values are serialized as text; CSV itself does not preserve Pandas datetime data types.

## 7. Final Output

**Generated file:** `olist_orders_cleaned.csv`

The original dataset was not overwritten.

The exported dataset retains all 99,441 original order records and the original 8 columns. No records were deleted, and no unsupported corrections were applied.

The seven temporary investigation flags were excluded from the final export.

## 8. Conclusion

The Olist Orders dataset completed its data quality investigation, timestamp validation, and final structural checks.

The identified anomalies remain visible in the original data rather than being silently modified or discarded.

Some issues require verification against the original business records or source systems before actual corrections can be justified.

**Final decision:** The dataset has passed the documented structural and validation checks and is ready for further analysis, with its data quality limitations clearly documented.
