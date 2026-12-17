# -SWYNEX-Task1-Clean-Transaction-Records
Retail sales data cleaning and validation project completed as part of SWYNEX Data Analytics Internship.
# SWYNEX – Clean Transaction Records

## Project Overview
This project focuses on cleaning and validating retail sales transaction records as part of the SWYNEX Data Analyst Internship.

## Objectives
- Identify and remove duplicate transaction records.
- Detect missing values and invalid dates.
- Standardize category names.
- Validate numerical and categorical fields.
- Document all data cleaning activities.

## Dataset Summary

| Metric | Result |
|---|---:|
| Original Records | 525 |
| Duplicate Records Removed | 25 |
| Final Cleaned Records | 500 |
| Missing Unit Prices | 8 |
| Invalid Dates | 10 |

## Data Cleaning Activities
1. Removed 25 exact duplicate records.
2. Identified 8 missing unit_price values and preserved them as blanks.
3. Identified 10 invalid date entries and documented them for investigation.
4. Standardized category names by removing extra spaces and applying title case.
5. Validated quantity, unit_price, unit_cost and returned columns.

## Validation Results
- Invalid quantity values: 0
- Negative unit_price values: 0
- Negative unit_cost values: 0
- Invalid returned values: 0

## Project Files
- `SWYNEX_Task1_Cleaned_Retail_Sales.csv` – Cleaned transaction dataset.
- `SWYNEX_Task1_Cleaned_Retail_Sales.xlsx` – Workbook containing the original data, cleaned data and cleaning log.
- `SWYNEX Task 1 – Data Cleaning Report.docx` – Detailed project report.

## Tools Used
- Microsoft Excel
- Data Cleaning
- Data Validation
- GitHub

## Limitations
Missing unit prices and invalid dates were preserved because verified replacement information was unavailable. No estimated values were inserted.

## Internship
SWYNEX – Data Analyst Internship

## Author
Amaragani Avinash
