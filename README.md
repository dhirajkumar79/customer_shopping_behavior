# 🛍️ Customer Shopping Behavior Analysis

## 📌 Project Overview

Customer Shopping Behavior Analysis is a data analytics project focused on understanding customer purchasing patterns, spending habits, product preferences, and subscription behavior.

The project uses **Python, SQL (PostgreSQL), and Power BI** to clean, transform, analyze, and visualize customer shopping data.

An interactive dashboard is developed to present important business metrics and insights, helping businesses understand their customers and make data-driven decisions.

## 🎯 Project Objectives

- Analyze customer purchasing and spending behavior.
- Understand customer subscription patterns.
- Identify top-performing product categories.
- Analyze revenue and sales across different age groups.
- Examine the relationship between discounts and customer spending.
- Compare purchasing behavior across genders and shipping methods.
- Generate actionable business insights using SQL queries and dashboards.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning and preprocessing |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Jupyter Notebook | Exploratory data analysis |
| PostgreSQL | Database management |
| SQL | Business data analysis |
| SQLAlchemy | Database connection |
| Power BI | Interactive dashboard and visualization |

## 📂 Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── Customer_shopping_behavior.ipynb
│
├── sql_query_customer_shopping_behavior.sql
│
├── Dashboard.png
│
├── customer_shopping_behavior_project.csv
│
├── README.md
│
└── requirements.txt
```

## 📊 Dashboard Overview

The Customer Behavior Dashboard provides an interactive overview of customer shopping patterns and business performance.

### Dashboard Preview

![Customer Behavior Dashboard](Dashboard.png)

### Key Performance Indicators (KPIs)

The dashboard highlights three major business metrics:

| KPI | Value |
|---|---:|
| Total Number of Customers | 3.9K |
| Average Purchase Amount | $59.76 |
| Average Review Rating | 3.75 |

### Dashboard Visualizations

**1. Customer Subscription Status**

- Displays the percentage of subscribed and non-subscribed customers.
- 27% of customers have subscriptions.
- 73% of customers do not have subscriptions.

**2. Revenue by Category**

- Compares revenue generated across product categories.
- Categories include Clothing, Accessories, Footwear, and Outerwear.

**3. Sales by Category**

- Shows the number of sales across different product categories.
- Helps identify the categories generating the highest sales volume.

**4. Revenue by Age Group**

- Analyzes revenue contributions from different customer age groups.
- Helps understand which age segments contribute most to business revenue.

**5. Sales by Age Group**

- Compares the number of purchases across age groups.
- Helps identify customer segments with higher purchasing activity.

### Interactive Dashboard Filters

The dashboard includes the following slicers:

- Subscription Status (Yes/No)
- Gender (Female/Male)
- Product Category
- Shipping Type

These filters allow users to explore customer behavior from different perspectives.

## 🐍 Python Data Cleaning & Preprocessing

Python was used to clean and transform the raw customer shopping dataset before loading it into PostgreSQL.

### 1. Import Libraries and Load Dataset

```python
import pandas as pd
import numpy as np

df = pd.read_csv("customer_shopping_behavior project.csv")

df.head()
```

### 2. Check Missing Values

```python
df.isnull().sum()
```

### 3. Handle Missing Values

Missing review ratings were filled using the median review rating of their respective product categories.

```python
df['Review Rating'] = (
    df.groupby('Category')['Review Rating']
    .transform(lambda x: x.fillna(x.median()))
)
```

### 4. Standardize Column Names

```python
df.columns = df.columns.str.lower()

df.columns = df.columns.str.replace(' ', '_')

df = df.rename(columns={
    'purchase_amount_(usd)': 'purchase_amount'
})
```

### 5. Create Age Groups

Customers were divided into four age groups using quantile-based segmentation.

```python
labels = [
    'Young Adult',
    'Adult',
    'Middle_aged',
    'Senior'
]

df['age_group'] = pd.qcut(
    df['age'],
    q=4,
    labels=labels
)
```

### 6. Create Purchase Frequency Days

Purchase frequency categories were converted into numerical day values.

```python
frequency_mapping = {
    'Fortnightly': 14,
    'Weekly': 7,
    'Monthly': 30,
    'Quarterly': 90,
    'Annually': 365,
    'Bi_Weekly': 14,
    'Every 3 Months': 90
}

df['purchase_frequency_days'] = (
    df['frequency_of_purchases'].map(frequency_mapping)
)
```

### 7. Remove Unnecessary Column

After checking that the discount and promotional code columns contained equivalent information, the redundant column was removed.

```python
df = df.drop('promo_code_used', axis=1)
```

## 🗄️ SQL Business Analysis

The cleaned dataset was loaded into PostgreSQL, where SQL queries were used to answer important business questions.

### 1. Revenue Generated by Male vs. Female Customers

```sql
SELECT
    gender,
    SUM(purchase_amount) AS revenue
FROM customer
GROUP BY gender;
```

### 2. Customers Who Used Discounts but Spent Above Average

```sql
SELECT
    customer_id,
    purchase_amount
FROM customer
WHERE discount_applied = 'Yes'
AND purchase_amount > (
    SELECT AVG(purchase_amount)
    FROM customer
);
```

### 3. Top 5 Products with the Highest Average Review Rating

```sql
SELECT
    item_purchased,
    ROUND(AVG(review_rating::numeric), 2)
        AS avg_product_rating
FROM customer
GROUP BY item_purchased
ORDER BY AVG(review_rating) DESC
LIMIT 5;
```

### 4. Average Purchase Amount by Shipping Type

```sql
SELECT
    shipping_type,
    ROUND(AVG(purchase_amount), 2)
        AS avg_purchase_amount
FROM customer
WHERE shipping_type IN ('Standard', 'Express')
GROUP BY shipping_type;
```

### 5. Compare Spending Between Subscribers and Non-Subscribers

```sql
SELECT
    subscription_status,
    COUNT(customer_id) AS customer_count,
    ROUND(AVG(purchase_amount), 2) AS avg_spend,
    ROUND(SUM(purchase_amount), 2) AS total_revenue
FROM customer
GROUP BY subscription_status
ORDER BY total_revenue, avg_spend DESC;
```

### 6. Top 5 Products with the Highest Discount Percentage

```sql
SELECT
    item_purchased,
    COUNT(
        CASE
            WHEN discount_applied = 'Yes' THEN 1
        END
    ) * 100.0 / COUNT(*) AS discount_percentage
FROM customer
GROUP BY item_purchased
ORDER BY discount_percentage DESC
LIMIT 5;
```

### 7. Customer Segmentation: New, Returning, and Loyal

```sql
WITH customer_type AS (
    SELECT
        customer_id,
        previous_purchases,
        CASE
            WHEN previous_purchases = 1 THEN 'New'
            WHEN previous_purchases BETWEEN 2 AND 10
                THEN 'Returning'
            ELSE 'Loyal'
        END AS customer_segment
    FROM customer
)

SELECT
    customer_segment,
    COUNT(*) AS number_of_customers
FROM customer_type
GROUP BY customer_segment;
```

### 8. Top 3 Most Purchased Products Within Each Category

```sql
WITH item_counts AS (
    SELECT
        category,
        item_purchased,
        COUNT(customer_id) AS total_orders,
        ROW_NUMBER() OVER (
            PARTITION BY category
            ORDER BY COUNT(customer_id) DESC
        ) AS item_rank
    FROM customer
    GROUP BY category, item_purchased
)

SELECT
    item_rank,
    category,
    item_purchased,
    total_orders
FROM item_counts
WHERE item_rank <= 3;
```

### 9. Repeat Buyers and Subscription Status

```sql
SELECT
    subscription_status,
    COUNT(customer_id) AS repeat_buyers
FROM customer
WHERE previous_purchases > 5
GROUP BY subscription_status;
```

### 10. Revenue Contribution by Age Group

```sql
SELECT
    age_group,
    SUM(purchase_amount) AS total_revenue
FROM customer
GROUP BY age_group
ORDER BY total_revenue DESC;
```

## 🔄 Data Analysis Workflow

1. **Data Loading:** Imported the customer shopping dataset using Pandas.
2. **Data Exploration:** Examined dataset structure, statistical summaries, and missing values.
3. **Data Cleaning:** Handled missing review ratings and removed redundant columns.
4. **Feature Engineering:** Created age groups and converted purchase frequency into numerical days.
5. **Database Integration:** Connected Python to PostgreSQL using SQLAlchemy.
6. **SQL Analysis:** Executed 10 business-related SQL queries to extract insights.
7. **Dashboard Development:** Created visualizations and interactive filters to monitor customer behavior.
8. **Business Insights:** Identified important customer purchasing and revenue patterns.

## 💡 Business Insights

The dashboard provides an overview of:

- Overall customer count and average purchase amount.
- Customer subscription distribution.
- Revenue and sales performance across product categories.
- Revenue contribution from different age groups.
- Shopping patterns across different customer segments.
- Opportunities to improve customer subscriptions and retention.

## 🏁 Conclusion

This project demonstrates the practical application of Python, SQL, PostgreSQL, and Power BI in solving real-world business problems.

By combining data cleaning, feature engineering, SQL-based analysis, and interactive visualizations, the project transforms raw customer shopping data into meaningful business insights.

These insights can help retail businesses understand customer preferences, evaluate product performance, improve marketing strategies, and make better business decisions.

---

**Project Name:** Customer Shopping Behavior Analysis

**Domain:** Retail / E-commerce Analytics

**Tools:** Python | SQL | PostgreSQL | Power BI

**Author:** [Your Name]
