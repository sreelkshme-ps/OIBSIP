# EDA on Retail Sales Data

**Oasis Infobyte Internship | Track: Data Analytics | Level 1, Task 1**

## Objective
Perform an Exploratory Data Analysis (EDA) on a retail sales dataset to uncover sales patterns, customer behaviour and actionable business insights.

## Dataset
Retail Sales Dataset by Mohammad Talib (Kaggle): 1,000 transactions with Date, Customer ID, Gender, Age, Product Category, Quantity, Price per Unit and Total Amount.

## Tools
Python, pandas, NumPy, matplotlib, seaborn, Jupyter Notebook (Google Colab)

## What I did
- Data inspection: shape, data types and null value check
- Descriptive statistics (mean, median, mode, standard deviation)
- Time series analysis: monthly and quarterly sales trends
- Customer demographics: age groups and gender breakdown
- Product analysis: revenue by category and top 10 product types
- Correlation heatmap of numerical variables
- Extra analysis: spending by gender and category, and average transaction value by age group
- Conclusion with 3 business recommendations

## Key Findings
- Price per Unit is strongly linked to Total Amount (correlation 0.85). Quantity is weaker (0.37) and Age has almost no effect.
- Q2 and Q4 are the strongest quarters, and Q3 is the weakest.
- Women spend more on Beauty and Clothing. Men spend more on Electronics.
- Younger customers (18-25) have the highest average transaction value.

## Files
- `EDA_Retail_Sales.ipynb`: the full analysis notebook
- `retail_sales_dataset.csv`: the dataset

## Note
The dataset has no product names, so "top 10 products" is based on product types (Category + Price per Unit). January 2024 has very little data and is excluded from the trend conclusions.
