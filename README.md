# beauty-wellness-data-analysis
Customer purchase trend analysis in the Beauty and Wellness industry using Data Science and Python.
# Week 2: Data Identification, Sourcing Strategy & Initial Analysis Planning

## Project Title
Customer Purchase Trend Analysis in the Beauty and Wellness Industry Using Data Science and Python.

## 1. Objective
The objective of this task is to identify publicly available datasets and prepare a strategy for collecting and analyzing data related to the Beauty and Wellness industry.

## 2. Potential Data Sources

1. Amazon Beauty Reviews:
https://cseweb.ucsd.edu/~jmcauley/datasets/amazon_v2/

2. Open Beauty Facts:
https://world.openbeautyfacts.org/

3. Google Trends:
https://trends.google.com/trends/

4. UCI Machine Learning Repository:
https://archive.ics.uci.edu/

5. Government Open Data:
https://www.data.gov.in/

## 3. Important Data Variables
- Product Name
- Brand Name
- Product Category
- Customer Ratings
- Customer Reviews
- Review Date
- Product Ingredients
- Search Trends

## 4. Data Collection Strategy
I will collect publicly available information from suitable datasets and organize it for analysis. The data will be selected based on its relevance, availability, reliability and quality.

## 5. Initial Data Analysis Plan
The following methods will be used:

- Descriptive Statistics
- Mean and Median
- Frequency Distribution
- Correlation Analysis
- Category-wise Comparison
- Trend Analysis

## 6. Visualization Techniques
- Bar Charts
- Line Charts
- Histograms
- Scatter Plots
- Box Plots

## 7. Data Quality Assessment
Data quality will be checked using:
- Accuracy
- Completeness
- Consistency
- Reliability
- Relevance
- Duplicate Records

## 8. Data Cleaning and Preprocessing
The collected data will be checked for missing values, duplicate records, incorrect formats and inconsistent category names. Dates and numerical values will be converted into suitable formats before analysis.

## 9. Hypothesis Testing Plan
The collected data will help explore differences in product popularity, customer ratings and changes in customer interest over time. Statistical methods and visualizations will be used to examine these patterns.

## 10. Tools
- Python
- Pandas
- Matplotlib
- Seaborn
- Microsoft Excel

## 11. Conclusion
This task provides a structured plan for identifying public data sources, collecting relevant information, evaluating data quality and planning exploratory data analysis for the Beauty and Wellness industry.

import pandas as pd
import numpy as np

# Beauty and Wellness Sample Dataset
data = {
    "Customer": ["Vasu", "Ravi", "Priya", "Vasu", "Kavi", "Ravi"],
    "Service": ["Facial", "Haircut", "Massage", "Facial", "Spa", "Haircut"],
    "Price": [1000, 500, 1500, 1000, np.nan, 500],
    "Rating": [5, 4, 5, 5, 3, 4],
    "City": ["Chennai", " chennai ", "Madurai", "Chennai", "Trichy", "CHENNAI"]
}

df = pd.DataFrame(data)

# Display Original Data
print("Original Data:")
print(df)

# 1. Check Missing Values
print("\nMissing Values:")
print(df.isnull().sum())

# 2. Remove Duplicate Records
df = df.drop_duplicates()

# 3. Handle Missing Values
df["Price"] = df["Price"].fillna(df["Price"].median())

# 4. Clean Inconsistent Text
df["City"] = df["City"].str.strip().str.title()

# 5. Detect Outliers
Q1 = df["Price"].quantile(0.25)
Q3 = df["Price"].quantile(0.75)
IQR = Q3 - Q1

lower = Q1 - 1.5 * IQR
upper = Q3 + 1.5 * IQR

outliers = df[(df["Price"] < lower) | (df["Price"] > upper)]

print("\nOutliers:")
print(outliers)

# 6. Final Cleaned Data
print("\nCleaned Data:")
print(df)

# 7. Save Cleaned Dataset
df.to_csv("beauty_wellness_cleaned.csv", index=False)

print("\nData Cleaning Completed Successfully!")

