# Customer Segmentation Analysis

**Oasis Infobyte Internship | Track: Data Analytics | Level 1, Task 2**

## Objective
Segment an e-commerce company's customers into distinct groups based on purchasing behaviour, using RFM analysis and K-Means clustering, so that each group can get a targeted marketing strategy.

## Dataset
Online Retail dataset (UCI, via Kaggle): 541,909 transactions from a UK online retailer, Dec 2010 to Dec 2011.

## Tools
Python, pandas, NumPy, scikit-learn (KMeans, StandardScaler), matplotlib, seaborn, Jupyter Notebook (Google Colab)

## What I did
- Cleaned the data: removed rows with no CustomerID, duplicates, cancelled orders and invalid values (392,692 rows and 4,338 customers remained)
- Descriptive statistics: average purchase value, purchase frequency and customer lifetime value
- Built the RFM table (Recency, Frequency, Monetary) for each customer
- Log transform and StandardScaler to reduce skewness and scale the features
- Chose K = 4 with the Elbow Method and silhouette scores
- Ran K-Means and visualised the clusters with scatter plots
- Profiled each cluster and gave each segment a marketing recommendation

## Key Findings
- Champions: 16.4% of customers, 64.9% of revenue
- Loyal regulars: 26.9% of customers, 23.6% of revenue
- Recent low spenders: 19.3% of customers, 5.2% of revenue
- Lapsed customers: 37.4% of customers, 6.2% of revenue

## Files
- `Customer_Segmentation.ipynb`: the full analysis notebook

## Note
The dataset is not included because of its size (about 42 MB). It is available on Kaggle (Online Retail dataset). 135,080 transactions without a customer ID were removed, so results describe identified customers only.
