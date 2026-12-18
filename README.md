# Comprehensive Sales & Business Analysis

## Project Overview
This project analyzes 12 months of electronics sales data using Python. The goal is to understand sales performance, customer purchasing patterns, and business trends.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Dataset
The dataset contains 12 monthly sales CSV files from January to December 2019. These files were combined into one dataset for analysis.

## Data Cleaning
- Combined all 12 monthly files.
- Removed completely empty rows.
- Removed duplicate records.
- Removed repeated header rows.
- Converted quantity, price, and order date columns to appropriate data types.
- Created additional columns for Month, Hour, City, and Sales.

## Key Findings

1. **Best Sales Month:** December recorded the highest revenue, approximately $4.61 million.
2. **Lowest Sales Month:** January recorded the lowest revenue, approximately $1.82 million.
3. **Top City:** San Francisco generated the highest revenue, approximately $8.25 million.
4. **Peak Order Time:** 7 PM had the highest number of orders.
5. **Popular Product Combination:** Lightning Charging Cable and iPhone were purchased together most frequently.

## Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Revenue | $34,465,537.94 |
| Total Orders | 178,437 |
| Products Sold | 208,812 |
| Average Order Value | $193.15 |

## Project Files
- `Sales_Business_EDA.ipynb` – Complete analysis notebook.
- `Cleaned_Sales_Data.csv` – Cleaned dataset.
- PNG chart files – Visualizations generated during analysis.

## Conclusion
The analysis shows that December was the strongest sales month, San Francisco was the highest-revenue city, and evening hours had high order activity. Product combination analysis also identified frequently purchased items that could support product bundling strategies.

This project helped me practice data cleaning, exploratory data analysis, feature engineering, grouping, aggregation, and data visualization using Python.
