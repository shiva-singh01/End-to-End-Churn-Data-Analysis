# End-to-End Customer Churn Analysis & Retention Intelligence

An end-to-end data analytics project focused on understanding customer churn, evaluating subscription performance, analyzing customer support interactions, and identifying potential customer retention opportunities using Python, SQL, and data visualization.

## Overview

Customer churn is an important business metric for subscription-based businesses. Losing customers directly impacts recurring revenue, customer lifetime value, and long-term business growth.

The objective of this project is to analyze customer, subscription, and customer support data to understand churn behavior, identify patterns across subscription plans, and evaluate factors associated with customer attrition.

The project follows a complete analytics workflow, starting with data ingestion and database extraction, followed by data cleaning, transformation, feature engineering, exploratory analysis, and visualization.

## Business Objectives

- Calculate overall customer churn and retention rates.
- Identify subscription plans with comparatively higher churn.
- Analyze customer subscription patterns and revenue distribution.
- Evaluate customer support interactions and escalation behavior.
- Calculate customer tenure, ARPU, and revenue associated with churned customers.
- Explore relationships between customer support escalations and churn.
- Translate analytical findings into actionable retention recommendations.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data processing and analysis |
| Pandas | Data manipulation and transformation |
| NumPy | Numerical operations and feature engineering |
| SQLite | Relational data storage |
| SQL | Data extraction and database operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive analysis and documentation |
| Excel | Raw data source |

## Project Architecture

The project follows a structured data analytics pipeline:

```text
Raw Excel Dataset
       |
       v
SQLite Database
       |
       v
SQL Data Extraction
       |
       v
Pandas DataFrames
       |
       v
Data Cleaning & Transformation
       |
       v
Feature Engineering
       |
       v
Data Integration
       |
       v
Exploratory Data Analysis
       |
       v
Business Metrics & Visualization
       |
       v
Analytical Findings & Recommendations
       |
       v
Processed CSV Dataset
```

## Dataset Description

The project works with three relational datasets connected through a common `customerid` field.

### 1. Customer Table (`db_customer`)

Contains customer demographic and geographical information.

Key attributes:
- customerid
- customer name
- country
- state
- gender
- date of birth

### 2. Subscription Table (`db_subscription`)

Contains subscription information and customer financial metrics.

Key attributes:
- customerid
- subscription start date
- subscription type
- renewal date
- plan type
- contract type
- cancellation date
- cancellation reason
- monthly charges
- customer lifetime value (CLTV)
- churn score

### 3. Customer Support Table (`db_support`)

Contains customer support interaction information.

Key attributes:
- customerid
- complaint date
- escalation status
- customer satisfaction score (CSAT)

The three datasets are integrated using customer identifiers to create a consolidated analytical dataset.

**Dataset scope:** The current notebook contains 21 customer/subscription records and 9 original support interaction records. Results should therefore be interpreted as exploratory findings from a small sample.

## Analytical Workflow

### 1. Data Ingestion and Database Management

- Imported the raw Excel workbook using Pandas.
- Created an SQLite database to organize the source datasets into relational tables.
- Used SQL queries to retrieve table names and inspect database schemas.
- Extracted individual tables into Pandas DataFrames for further processing.
- Used SQLite's `PRAGMA table_info` to inspect table metadata.

### 2. Data Cleaning and Transformation

Performed data-quality checks and preprocessing across all three datasets.

**Customer data:**
- Renamed columns for better consistency.
- Removed irrelevant columns such as interests and pincode.
- Converted date of birth into a datetime format.
- Standardized gender values by consolidating inconsistent categories.
- Handled missing country values using existing state-to-country mappings.

**Subscription data:**
- Converted subscription start, renewal, and cancellation dates into datetime format.
- Inspected missing cancellation information.
- Preserved subscription and financial attributes required for analysis.

**Customer support data:**
- Removed empty and unnecessary columns.
- Converted complaint dates into datetime format.
- Identified multiple support interactions for individual customers.
- Calculated complaint counts and retained the latest complaint record per customer for the consolidated dataset.

### 3. Feature Engineering

Created additional analytical features from existing attributes.

**Churn Flag**

Created a binary churn indicator using cancellation dates:

- `1` — Customer has a recorded cancellation date.
- `0` — Customer has no recorded cancellation date.

**Customer Tenure**

Calculated the number of days between subscription commencement and cancellation. For active customers, the calculation uses the current date.

**Complaint Count**

Used customer-level grouping to calculate the number of recorded support interactions.

**Churn Risk Segmentation**

Categorized customers using their existing churn scores:

| Churn Score | Risk Category |
|---|---|
| Below 50 | Low |
| 50–69 | Medium |
| 70 and above | High |

These categories provide a simple way to segment customers based on their existing churn scores rather than a newly trained prediction model.

### 4. Data Integration and Consolidation

Integrated customer, subscription, and support information using Pandas merge operations.

- Used `customerid` as the common join key.
- Applied left joins to retain the subscription records.
- Investigated duplicate customer records in the support dataset.
- Calculated complaint counts before retaining the latest support interaction.
- Compared dataset dimensions and unique customer counts to validate the final merge.

The consolidated dataset contains 21 customer records and 21 analytical columns before subsequent feature engineering and visualization.

Exported the processed dataset into CSV format for reuse.

### 5. Exploratory Data Analysis (EDA)

Performed business-oriented analysis to evaluate customer behavior and subscription performance.

**Customer Churn Analysis**
- Overall churn rate.
- Customer retention rate.
- Churn distribution across subscription plans.
- Monthly customer cancellation trends.
- Geographical churn distribution.

**Subscription Analysis**
- Churn comparison across Basic, Standard, and Premium plans.
- Monthly subscription charges.
- Customer distribution by plan.
- Average revenue per user (ARPU).

**Customer Support Analysis**
- Customer complaint frequency.
- Support escalation rate.
- Customer satisfaction scores.
- Exploratory relationship between support escalations and churn.

**Customer Lifecycle Analysis**
- Average customer tenure.
- Customer churn-risk segmentation.
- Customer lifetime value attributes.
- Monthly charges associated with churned customers.

### 6. Business Metrics

The following metrics were calculated to evaluate subscription performance.

| Metric | Calculation |
|---|---|
| Churn Rate | Churned Customers / Total Customers × 100 |
| Retention Rate | 100 − Churn Rate |
| ARPU | Average Monthly Charges |
| Average Tenure | Average Customer Tenure in Days |
| Revenue at Risk | Sum of Monthly Charges for Churned Customers |
| Escalation Rate | Escalated Customer Records / Total Customer Records × 100 |
| Average Complaints | Total Recorded Complaints / Unique Customers |

### 7. Data Visualization

Used Matplotlib and Seaborn to communicate analytical findings through different visualization techniques.

Implemented:

- Monthly Churn Trend — Time-series visualization of customer cancellations.
- Churn Rate by Plan — Comparison of churn across subscription plans.
- Geographical Churn Analysis — State-level churn comparison.
- Correlation Heatmap — Exploration of relationships between numerical and encoded categorical variables.
- Pairplot — Pairwise comparison of selected analytical features.
- Categorical Facet Grid — Comparison of monthly charges across plans, genders, and churn-risk segments.
- Pivot Tables — Aggregation of customer counts, monthly charges, and churn rates by subscription plan.

## Key Findings

The following results were obtained from the current analytical dataset.

| Business Metric | Observed Result |
|---|---:|
| Total Customers | 21 |
| Customer Churn Rate | 28.57% |
| Customer Retention Rate | 71.43% |
| Basic Plan Churn Rate | 60.00% |
| Standard Plan Churn Rate | 22.22% |
| Premium Plan Churn Rate | 14.29% |
| Average Monthly Charges (ARPU) | 18.85 |
| Average Customer Tenure | 1,452 Days |
| Monthly Charges Associated with Churned Customers | 73.94 |
| Support Escalation Rate | 19.05% |
| Average Complaints per Customer | 0.43 |
| Escalation vs. Churn Correlation | 0.77 |

*Note: Revenue units and currency should be interpreted according to the source dataset. The 73.94 figure represents the sum of monthly charges for churned customers, not lifetime revenue loss.*

## Business Insights and Recommendations

Based on the exploratory findings:

**1. Investigate Basic Plan Churn**

The Basic subscription plan has the highest observed churn rate at 60%. Further investigation into pricing, perceived value, service quality, and customer expectations could help identify potential retention opportunities.

**2. Monitor Customer Support Escalations**

The exploratory correlation between escalation status and churn is 0.77. Businesses could monitor escalated support interactions and prioritize follow-ups for customers experiencing unresolved issues.

**3. Introduce Customer Retention Segmentation**

The existing churn score can be used to group customers into low-, medium-, and high-risk categories. Retention teams could prioritize customers in the high-risk segment for additional attention.

**4. Monitor Subscription Revenue Exposure**

Tracking the monthly charges associated with churned customers can help businesses understand recurring revenue exposure and evaluate the potential value of retention initiatives.

**5. Improve Customer Lifecycle Monitoring**

Customer tenure, subscription plans, renewal dates, and support interactions can be monitored together to identify patterns that may require further investigation.

These recommendations are exploratory and should be validated using a larger customer dataset before being used for operational decisions.

## Project Structure

```text
End-to-End-Churn-Data-Analysis/
│
├── Data Analytics Project -Churn Analysis Report.pdf
├── churn_analysis python script.pdf
├── churn_analysis.ipynb
├── customer_churn.db
├── customer_churn_data_raw.xlsx
└── README.md
```

## Installation and Setup

### Prerequisites

- Python 3.9+
- Jupyter Notebook
- pip

### 1. Clone the Repository

```bash
git clone https://github.com/shiva-singh01/End-to-End-Churn-Data-Analysis.git

cd End-to-End-Churn-Data-Analysis
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**Linux / macOS**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
```

SQLite is included with standard Python installations through the `sqlite3` module.

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `churn_analysis.ipynb` and execute the cells sequentially.

The notebook supports creating the SQLite database from the supplied Excel workbook if required. If the database already exists, you can use the existing database and proceed with the data extraction workflow.

## Future Improvements

Potential extensions to take this project further:

- Build an interactive business intelligence dashboard using Power BI or Streamlit.
- Expand the analysis using a larger and more representative customer dataset.
- Add SQL-based analytical queries for reusable business reporting.
- Introduce a reproducible analysis date for consistent tenure calculations.
- Perform deeper statistical analysis of churn drivers.
- Develop and evaluate machine-learning models for customer churn prediction.
- Implement automated data validation and reporting pipelines.

## Project Scope

This project focuses on data preparation, exploratory data analysis, business metric calculation, and visualization. It does not currently implement a machine-learning prediction pipeline or a production deployment.

## Author

**Shiva Singh**

GitHub: https://github.com/shiva-singh01

---

If you find this project useful, consider giving the repository a ⭐.

