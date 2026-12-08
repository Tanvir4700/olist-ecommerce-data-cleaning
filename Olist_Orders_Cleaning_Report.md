# **Data Cleaning & Quality Report**

## **Olist E-commerce — Orders Dataset**

**Output file:** `olist_orders_cleaned.csv`  
**Source file:** `olist_orders_dataset.csv`  
**Records processed:** 99,441  
**Original columns:** 8  
**Final columns:** 15  
**Additional investigation flags:** 7

---

## **1\. Project Overview**

The Olist Orders dataset was inspected and processed to identify data quality issues, investigate suspicious timestamps, validate existing records, and make potential problems easier to identify.

The objective was to improve the dataset's usability without inventing missing information or making unsupported corrections.

## **2\. Initial Data Inspection**

The dataset contained 99,441 records and 8 columns.

The five timestamp columns were converted to Pandas datetime format:

* `order_purchase_timestamp`  
* `order_approved_at`  
* `order_delivered_carrier_date`  
* `order_delivered_customer_date`  
* `order_estimated_delivery_date`

All non-missing original timestamp strings followed the observed `YYYY-MM-DD HH:MM:SS` pattern.

All five columns passed timestamp parsing validation, with zero invalid timestamps detected.

## **3\. Data Quality Investigation**

### **3.1 Missing Values**

| Column | Missing values |
| :---- | :---- |
| `order_approved_at` | 160 |
| `order_delivered_carrier_date` | 1,783 |
| `order_delivered_customer_date` | 2,965 |

Missing values were preserved because their actual values could not be reliably established.

Among delivered orders, 9 records had missing delivery milestones:

* 1 missing carrier handoff timestamp only.  
* 7 missing customer delivery timestamp only.  
* 1 missing both timestamps.

### **3.2 Timestamp Chronology Issues**

The investigation identified:

* 1,350 delivered orders where carrier handoff preceded approval.  
* 23 delivered orders where customer delivery preceded carrier handoff.  
* 14 delivered orders where carrier handoff preceded approval by more than 7 days.

These records were retained and flagged for further verification.

### **3.3 Canceled Order Inconsistencies**

The investigation identified:

* 75 canceled orders with carrier handoff timestamps.  
* 6 canceled orders with customer delivery timestamps.

The six orders with customer delivery timestamps also had plausible timestamp sequences.

These records were not automatically reclassified because their actual business status could not be independently verified.

### **3.4 Order Status Validation**

Eight distinct order statuses were identified:

* delivered  
* shipped  
* canceled  
* unavailable  
* invoiced  
* processing  
* created  
* approved

No missing status values or unexpected spelling variations were identified.

## **4\. Cleaning Decisions**

The following decisions were applied:

1. Original order records were preserved.  
2. Missing timestamps were not artificially filled.  
3. Suspicious timestamps were not automatically corrected.  
4. Order statuses were not changed.  
5. No records were removed because of suspicious values.  
6. Additional Boolean flags were created to identify records requiring attention.

The objective was to preserve the original information while making data quality concerns transparent.

## **5\. Investigation Flags Added**

Seven Boolean columns were added:

| Flag column | Records flagged |
| :---- | :---- |
| `flag_missing_approval` | 160 |
| `flag_missing_delivery_milestones` | 9 |
| `flag_carrier_before_approval` | 1,350 |
| `flag_customer_before_carrier` | 23 |
| `flag_carrier_over_7_days_before_approval` | 14 |
| `flag_canceled_with_carrier_date` | 75 |
| `flag_canceled_with_delivery_date` | 6 |

These flags are independent conditions and may overlap. Their counts should not be added to calculate unique affected orders.

## **6\. Final Validation**

The resulting dataset passed the following checks:

| Validation | Result |
| :---- | :---- |
| Total records preserved | 99,441 |
| Unique order IDs | 99,441 |
| Missing order IDs | 0 |
| Duplicate order IDs | 0 |
| Duplicate complete rows | 0 |
| Unexpected missing values in new flags | 0 |
| Flag data types | All Boolean |
| Flag consistency assertions | Passed |
| Invalid timestamp parsing | 0 |

The final dataset contains 99,441 records and 15 columns.

## **7\. Final Output**

**Generated file:** `olist_orders_cleaned.csv`

The original dataset was not overwritten.

The cleaned output retains the original order information and includes seven additional investigation flags.

## **8\. Conclusion**

The Orders dataset has completed its initial data quality investigation, validation, and flagging process.

The identified anomalies remain visible rather than being silently modified or discarded.

Some issues require verification against the original business records or source systems before any actual corrections can be justified.

**Final decision:** The dataset is structurally validated and ready for further analysis, with documented data quality limitations.

&nbsp;