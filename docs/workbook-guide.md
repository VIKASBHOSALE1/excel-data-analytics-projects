# Workbook Guide

This guide summarizes the included worksheets and gives a practical order for working through them. The workbooks are learning artifacts: inspect formulas and source rows before relying on any result for business decisions.

## 1. Excel_Practice_Workbook.xlsx

| Worksheet | What it covers |
| --- | --- |
| `01_Text_Functions` | Cleans inconsistent text and demonstrates `TRIM`, `UPPER`, `LOWER`, `PROPER`, `LEN`, duplicate checks, and text extraction/splitting examples. |
| `02_Statistical_Functions` | Practice data for salary and date analysis, with examples such as `SUM`, `SUMIF`, `SUMIFS`, `SMALL`, and `LARGE`. |
| `Data Validatation` | Data validation rules, lookup examples, and dependent country/city dropdown practice. The sheet name is preserved as it appears in the workbook. |
| `Learnings` | Reference notes on `VLOOKUP` versus `XLOOKUP`, counting functions, and business scenarios for Excel functions. |
| `Shortcuts` | Examples for text extraction/combination, email-style strings, dates, and keyboard-driven Flash Fill practice. |

### Suggested practice sequence

1. Read the `Learnings` reference sheet.
2. Work through the text-cleaning examples and compare raw values with cleaned results.
3. Complete the statistical exercises using the supplied sample employee-style records.
4. Try the validation and dependent-list examples; change an input to see how the allowed values respond.
5. Finish with the `Shortcuts` sheet and practice the displayed shortcut examples.

## 2. Excel_Project - Retail sales and customer analysis.xlsx

| Worksheet | What it covers |
| --- | --- |
| `Project` | Project brief, dataset context, and staged instructions for cleaning and analysis. |
| `Raw_Sales` | Source transaction rows, including inconsistent dates, payment/status casing, a repeated order, a text quantity, and a missing status for cleaning practice. |
| `Raw_Customer` | Customer master records with inconsistent name formatting. |
| `Customer` | Customer reference data with a cleaned customer-name field. |
| `Products` | Product IDs, names, and categories used to enrich sales records. |
| `Cleaned_Sales` | Prepared transaction data with lookup/check fields and sales calculations. |
| `Cleaning_log` | Records issues and suggested actions, including duplicate handling, whitespace, invalid quantity, dates, and text standardization. |
| `Analysis` | Customer and product analysis, including totals, rankings, city/category views, and top-customer calculations. |
| `Dashboard` | Summary KPIs for orders, completed orders, net sales, and average sales value. |

### Suggested project workflow

1. Read the `Project` sheet and inspect `Raw_Sales`, `Raw_Customer`, and `Products`.
2. Use `Cleaning_log` as a checklist. Validate duplicates, dates, quantities, missing statuses, spelling/casing, and whitespace before analysis.
3. Compare the raw records to `Customer` and `Cleaned_Sales`; verify lookup matches and calculated amounts.
4. Review `Analysis` and trace a few results back to the cleaned records.
5. Use `Dashboard` as the final summary view. Recalculate the workbook after edits.

## Formula and compatibility notes

- The workbooks contain formulas, including `XLOOKUP`; the retail analysis also includes `UNIQUE` and other dynamic-array formulas. Microsoft Excel 365 or Excel 2021 and later is recommended. Older spreadsheet applications may not support every formula.
- Some formula results are cached in the workbook. Recalculation behavior depends on the spreadsheet application and its calculation settings.
- The workbook uses Excel features such as tables, dropdown validation, and dashboard formatting. Their appearance can differ in other spreadsheet applications.

## Data and interpretation notes

- The practice workbook includes human-style sample names and email-like examples; the retail workbook includes customer names and IDs. Treat the values as sample project data, and verify their provenance and redistribution rights before reusing or sharing them elsewhere.
- The project brief describes a practical learning simulation. Check the raw rows, cleaning decisions, and formulas before treating any dashboard value as a validated business result.

