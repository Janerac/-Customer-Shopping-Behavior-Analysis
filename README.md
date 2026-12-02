# 🛍️ Customer Shopping Behavior Analysis

## 📌 Project Overview

This project explores customer shopping behavior using Python, PostgreSQL, and Tableau.

The objective is to analyze customer purchasing patterns, understand customer segments, examine revenue trends, and present meaningful insights through data analysis and interactive visualizations.

## 🎯 Project Objectives

- Analyze customer purchasing behavior.
- Understand customer demographics and age groups.
- Explore purchasing patterns across product categories.
- Examine customer spending and revenue.
- Identify patterns related to discounts, subscriptions, and purchase frequency.
- Present insights through an interactive Tableau dashboard.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data analysis and preprocessing |
| Pandas | Data manipulation and cleaning |
| Google Colab | Development environment |
| PostgreSQL | Database querying and analysis |
| pgAdmin | SQL query execution and database management |
| Tableau | Interactive data visualization |
| GitHub | Project documentation and version control |

## 📂 Project Structure

```text
Customer-Shopping-Behavior/
│
├── data/
│   └── customer_shopping_behavior.csv
│
├── notebooks/
│   └── customer_shopping_project.ipynb
│
├── sql/
│   ├── queries.sql
│   └── screenshots/
│       └── age_group_revenue.png
│
├── visualizations/
│   ├── dashboard.png
│   ├── dashboard.pdf
│   └── dashboard.twbx
│
├── README.md
└── requirements.txt
```

## 🗄️ 1. Database Analysis – PostgreSQL

PostgreSQL was used to query and analyze customer shopping data.

The SQL analysis includes customer age-group classification and revenue aggregation.

**Example analysis:**
- Customer segmentation by age.
- Revenue analysis across customer age groups.

### SQL Query Results

| Age Group | Total Revenue |
|---|---:|
| 55+ | 69,590 |
| 25–34 | 45,400 |
| 45–54 | 45,370 |
| 35–44 | 43,463 |
| 18–24 | 29,258 |

## 🐍 2. Data Analysis – Python

Python and Pandas were used for data exploration, cleaning, and feature engineering.

### Data Preprocessing
- Inspected dataset structure and statistical summaries.
- Identified 37 missing values in customer review ratings.
- Imputed missing review ratings using category-wise median values.
- Standardized column names using snake_case.
- Created customer age groups using quantile-based binning.
- Converted purchase frequency into numerical days.
- Removed the redundant promo_code_used column after checking its consistency with discount_applied.

### Dataset Overview
- Total records: 3,900
- Original features: 18

## 📊 3. Data Visualization – Tableau

An interactive Tableau dashboard was developed to visualize customer shopping behavior and communicate analytical findings.

**Dashboard:** Customer Shopping Behavior Dashboard

[View Interactive Tableau Dashboard](https://public.tableau.com:9443/views/CustomerShoppingBehaviorDashboardJaneDSa/Dashboard1?:language=en-US&:display_count=n)

![Tableau Dashboard](visualizations/dashboard.png)

## 💡 Key Findings

- The 55+ age group generated the highest revenue among the age groups shown in the SQL query results.
- The 18–24 age group generated the lowest revenue among the displayed groups.
- Customer review ratings contained missing values that were addressed through category-wise median imputation.
- Purchase frequency was transformed into a numerical feature to support further analysis.

## 🚀 How to Run the Project

1. Clone this repository.
2. Install the required Python libraries.
3. Open the notebook in Google Colab or Jupyter Notebook.
4. Load the dataset from the data folder.
5. Execute the notebook cells.
6. Explore the SQL queries using PostgreSQL.
7. View the Tableau dashboard using the provided link.

## 👩‍💻 Author

Jane

**Project Focus:** Data Analysis | SQL | Python | Tableau
