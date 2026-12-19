# Task 3: Cleaning Data

**Oasis Infobyte Data Analytics Internship | Level 1**

## Objective
Clean a messy dataset by handling missing values, invalid entries, data types and inconsistencies, so it is ready for analysis.

## Dataset
[Cafe Sales - Dirty Data for Cleaning Training]([https://www.kaggle.com/](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training)) by Ahmed Mohamed (Kaggle)
- 10,000 rows, 8 columns of cafe sales transactions
- Contains missing values, "ERROR" and "UNKNOWN" entries and wrong data types

## Cleaning Steps
1. Converted "ERROR" and "UNKNOWN" to NaN
2. Fixed data types (numeric columns and dates)
3. Checked for duplicates (none found)
4. Recovered missing numeric values using menu prices and Total Spent = Quantity x Price Per Unit
5. Recovered missing Items where the price matched only one menu item
6. Dropped 26 rows (0.26%) that could not be recovered
7. Filled missing Item, Payment Method and Location with "Unknown"
8. Kept 460 missing dates as empty instead of inventing them
9. Validated that totals and item prices are consistent
10. Added Month and Day of Week columns

## Result
- Original: 10,000 rows, 8 columns
- Cleaned: 9,974 rows, 10 columns

## Files
- `DataAnalytics-L1-CleaningData.ipynb`: Colab notebook with notes after each output
- `dirty_cafe_sales.csv`: original dataset
- `cleaned_cafe_sales.csv`: cleaned dataset

## Tools
Python, Pandas, NumPy, Google Colab
