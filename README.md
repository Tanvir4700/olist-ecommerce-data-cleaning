# Olist E-commerce Data Cleaning Project

A practical data-quality investigation project using Python and Pandas on the Brazilian Olist e-commerce dataset.

## Project Overview

This project focuses on investigating, validating, and documenting data quality issues in real-world e-commerce order data.

The goal is to identify inconsistencies, preserve original records, avoid unsupported corrections, and document findings transparently.

## Dataset

**Dataset:** Brazilian E-Commerce Public Dataset by Olist  
**Source:** [Kaggle — Olist Brazilian E-Commerce Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)  
**File processed:** `olist_orders_dataset.csv`  
**Original records:** 99,441  
**Original columns:** 8

The Orders dataset contains order identifiers, customer identifiers, order statuses, and timestamps describing the order lifecycle.

**Dataset license:** CC BY-NC-SA 4.0.

The original dataset is not included in this repository. Download it from the original Kaggle source before running the notebook.

## Tools & Technologies

- Python
- Pandas
- Google Colab
- Jupyter Notebook

## Work Completed

### 1. Data Inspection

- Inspected dataset structure and column types.
- Examined missing values.
- Checked unique categories and order statuses.
- Investigated duplicate records and identifiers.

### 2. Timestamp Validation

- Converted five timestamp columns into datetime format.
- Inspected original timestamp string formats.
- Tested timestamp parsing.
- Investigated chronological inconsistencies between order milestones.

### 3. Data Quality Investigation

Identified and documented:

- Missing approval and delivery timestamps.
- Carrier handoff preceding approval.
- Customer delivery preceding carrier handoff.
- Unusually long negative approval-to-carrier gaps.
- Canceled orders containing delivery-related timestamps.

### 4. Investigation Flags

Created seven temporary Boolean flags to identify suspicious or incomplete records without automatically modifying the original values.

These flags were used during investigation and validation, then removed before the final export.

### 5. Final Validation

- Confirmed all 99,441 records were preserved.
- Verified unique order identifiers.
- Checked for duplicate records.
- Tested investigation flag consistency using assertions.
- Removed temporary investigation columns before export.

## Project Files

| **File** | **Description** |
|---|---|
| `Ghost_Olist_Cleaning_01.ipynb` | Reproducible investigation and cleaning notebook |
| `Olist_Orders_Cleaning_Report.md` | Detailed data-quality findings and cleaning decisions |
| `README.md` | Project overview and documentation |

## Important Data Handling Decisions

This project prioritizes data integrity over cosmetic corrections.

- Missing timestamps were preserved when their actual values could not be established.
- Suspicious chronological records were flagged rather than automatically corrected.
- Order statuses were not changed based on assumptions.
- No records were deleted solely because of identified anomalies.
- Temporary investigation flags were removed before exporting the final dataset.
- The original source dataset was kept separate from the processed output.

## Reproducing the Project

1. Download `olist_orders_dataset.csv` from the original Kaggle source.
2. Open the notebook in Google Colab.
3. Upload the CSV into the execution environment.
4. Run the notebook cells in order.
5. The notebook generates `olist_orders_cleaned.csv`.

## Final Result

The final Orders dataset retains all 99,441 original records and its original 8 columns.

Five timestamp columns were converted to datetime during processing. Data-quality issues were investigated and documented, while unsupported corrections and unnecessary record deletion were avoided.

The resulting dataset is suitable for further analysis with the documented limitations taken into account.

---

**Project status:** Orders dataset investigation and cleaning completed.

**Author:** [Tanvir4700](https://github.com/Tanvir4700)
