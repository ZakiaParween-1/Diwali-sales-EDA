# Diwali Sales Exploratory Data Analysis (EDA)

## Project Overview

Retail businesses experience massive sales during festive seasons like Diwali. Understanding customer purchasing behavior is essential for improving sales strategies, targeted marketing, and revenue generation.

This project performs **Exploratory Data Analysis (EDA)** on Diwali sales data to identify key customer segments, top-performing product categories, and high-revenue regions.

---

## Problem Statement

Retail businesses generate significant sales during festive seasons, but identifying the most profitable customer groups and product categories remains a challenge.

The key business questions are:

* Which customer segments contribute the most to sales?
* Which states generate maximum revenue?
* Which product categories perform best during Diwali?
* How can businesses improve targeted marketing strategies?

---

## Objective

The objective of this project is to analyze Diwali sales data and generate actionable business insights.

### Goals

* Clean and preprocess the dataset
* Handle missing values and irrelevant columns
* Analyze customer demographics
* Identify high-performing states and product categories
* Generate business recommendations

---

## Dataset Information

* Total Rows: **11,251**
* Total Columns: **15**
* Final Cleaned Dataset: **11,239 rows × 13 columns**

Features include:

* Customer ID
* Gender
* Age Group
* Marital Status
* State
* Occupation
* Product Category
* Orders
* Sales Amount

---

## Tools & Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Google Colab

---

## Data Cleaning Steps

* Loaded CSV dataset using Pandas
* Removed unnecessary columns:

  * Status
  * unnamed1
* Checked missing values
* Dropped null records
* Converted Amount column from float to integer
* Verified data structure using `.info()` and `.describe()`

---

## Exploratory Data Analysis Performed

### Customer Analysis

* Gender-wise analysis
* Age-group analysis
* Marital status analysis
* Occupation analysis

### Regional Analysis

* State-wise order count
* State-wise revenue contribution

### Product Analysis

* Product category vs revenue
* Product category vs order count

### Correlation Analysis

* Heatmap for numerical features:

  * Age
  * Orders
  * Amount

---

## Key Insights

### Customer Insights

* Female customers are the dominant buyers.
* Female customers also contribute higher overall spending.
* Customers aged **26–35 years** form the largest buyer group.
* Married customers show higher purchasing power.
* IT sector customers are among the highest spenders.

### Regional Insights

Top revenue-generating states:

1. Uttar Pradesh
2. Maharashtra
3. Karnataka

Uttar Pradesh has both:

* Highest number of orders
* Highest sales revenue

### Product Insights

* **Food** generates the highest sales revenue.
* **Clothing & Apparel** receives the highest number of orders.

---

## Business Recommendations

* Focus marketing campaigns on **female customers aged 26–35**
* Target top-performing states with region-specific offers
* Offer festive discounts for working professionals and married customers
* Increase inventory for Food and Clothing categories during Diwali season

---

## Conclusion

This project demonstrates how Exploratory Data Analysis helps businesses understand customer purchasing behavior and make data-driven decisions.

The insights from this analysis can help businesses:

* Improve targeted marketing
* Optimize inventory planning
* Increase festive season sales
* Enhance customer engagement

---

## Author

**Zakia Parween**
Aspiring Data Analyst
Skills: SQL | Python | Excel | Tableau | EDA
