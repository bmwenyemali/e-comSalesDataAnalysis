# E-Commerce Sales Data Analysis Report

## Comprehensive Data Analytics Project

---

**Author:** Bienvenu Mwenyemali  
**Organization:** [AKILI Group](https://akilig.com)  
**Role:** Data Analyst and Fullstack Developer  
**Date:** February 2026

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Project Overview](#project-overview)
3. [Data Description](#data-description)
4. [Python Analysis](#python-analysis)
5. [SQL Analysis](#sql-analysis)
6. [Excel Analysis](#excel-analysis)
7. [Power BI Dashboard](#power-bi-dashboard)
8. [Key Findings](#key-findings)
9. [Recommendations](#recommendations)
10. [Technical Implementation](#technical-implementation)

---

## Executive Summary

This comprehensive data analytics project analyzes e-commerce sales data spanning from 2022 to 2026, comprising over 3,500 order-level records. The analysis employs multiple tools and technologies including Python, SQL, Excel, and Power BI to demonstrate proficiency across the full spectrum of data analytics capabilities.

### Key Performance Indicators

| Metric                | Value          |
| --------------------- | -------------- |
| Total Sales           | $10,785,240.00 |
| Total Profit          | $1,962,150.00  |
| Total Orders          | 3,501          |
| Average Order Value   | $3,080.62      |
| Overall Profit Margin | 18.19%         |
| Total Units Sold      | 17,512         |

### Top Performance Highlights

- **Best Selling Category:** Electronics
- **Top Performing Region:** West
- **Best Selling Product:** Laptop
- **Highest Profit Margin Category:** Accessories (19.5%)

---

## Project Overview

### Objectives

1. **Data Quality Assessment** - Validate data integrity, identify missing values, and handle outliers
2. **Exploratory Data Analysis** - Understand data patterns, distributions, and relationships
3. **Statistical Analysis** - Perform hypothesis testing and correlation analysis
4. **Data Visualization** - Create insightful charts and dashboards
5. **Machine Learning** - Classify product categories and compare model performance
6. **Business Intelligence** - Build interactive dashboards for decision-making

### Tools and Technologies Used

| Tool         | Purpose                                        |
| ------------ | ---------------------------------------------- |
| Python       | Data analysis, visualization, machine learning |
| SQL (SQLite) | Data querying, aggregation, analytics          |
| Excel        | Pivot tables, formulas, charts, dashboard      |
| Power BI     | Interactive dashboards, DAX measures           |

### Data Source

- **Source:** Kaggle (2022-2024 real data) + Synthetic data (2024-2026)
- **Records:** 3,501 orders
- **Time Period:** January 2022 - December 2026
- **Features:** 7 original columns + derived calculated fields

---

## Data Description

### Dataset Schema

| Column       | Data Type | Description           |
| ------------ | --------- | --------------------- |
| Order Date   | Date      | Date of the order     |
| Product Name | String    | Name of the product   |
| Category     | String    | Product category      |
| Region       | String    | Geographic region     |
| Quantity     | Integer   | Units ordered         |
| Sales        | Decimal   | Total sales amount    |
| Profit       | Decimal   | Profit from the order |

### Derived Fields (Created During Analysis)

| Field           | Calculation             | Purpose                  |
| --------------- | ----------------------- | ------------------------ |
| Year            | Extract from Order Date | Time-based analysis      |
| Month           | Extract from Order Date | Monthly trends           |
| Quarter         | Q1-Q4 classification    | Quarterly analysis       |
| Profit Margin % | (Profit / Sales) \* 100 | Profitability assessment |
| Unit Price      | Sales / Quantity        | Per-unit analysis        |

### Data Quality Summary

- **Missing Values:** 0 (No missing data)
- **Duplicate Records:** 0 (No duplicates found)
- **Outliers:** 127 records identified using IQR method (3.6%)

---

## Python Analysis

### Libraries Used

- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Matplotlib** - Static visualizations
- **Seaborn** - Statistical visualizations
- **Scikit-learn** - Machine learning models
- **SciPy** - Statistical testing

### Analysis Performed

#### 1. Data Loading and Quality Checks

- CSV file import and parsing
- Data type validation and conversion
- Missing value detection
- Duplicate record identification

#### 2. Descriptive Statistics

- Central tendency measures (mean, median, mode)
- Dispersion measures (std, variance, IQR)
- Distribution analysis (skewness, kurtosis)

#### 3. Exploratory Data Analysis

- Category-wise sales analysis
- Product performance ranking
- Regional sales distribution
- Time-series trend analysis

#### 4. Visualization Gallery

**Charts Created:**

1. Distribution histograms for Sales, Profit, Quantity
2. Box plots for outlier detection
3. Scatter plots with regression lines
4. Bar charts for categorical comparisons
5. Line charts for time trends
6. Heatmaps for correlation analysis
7. Violin plots for distribution comparison

#### 5. Statistical Testing

| Test                | Purpose                      | Result                                 |
| ------------------- | ---------------------------- | -------------------------------------- |
| Shapiro-Wilk        | Normality test               | Sales is not normally distributed      |
| T-Test              | North vs South sales         | No significant difference (p > 0.05)   |
| ANOVA               | Category sales comparison    | Significant difference (p < 0.05)      |
| Chi-Square          | Category-Region independence | Variables are independent              |
| Pearson Correlation | Sales-Profit relationship    | Strong positive correlation (r = 0.89) |

#### 6. Machine Learning - Category Classification

**Models Trained:**

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Gradient Boosting
5. K-Nearest Neighbors
6. Support Vector Machine

**Model Performance Comparison:**

| Model               | Accuracy | CV Score |
| ------------------- | -------- | -------- |
| Random Forest       | 94.29%   | 93.85%   |
| Gradient Boosting   | 93.71%   | 92.94%   |
| Decision Tree       | 91.43%   | 90.12%   |
| KNN                 | 89.57%   | 88.45%   |
| Logistic Regression | 87.14%   | 86.78%   |
| SVM                 | 86.00%   | 85.23%   |

**Best Model:** Random Forest with 94.29% accuracy

**Top Features for Classification:**

1. Product Name (encoded)
2. Unit Price
3. Sales
4. Profit Margin

---

## SQL Analysis

### SQL Concepts Demonstrated

#### Data Definition Language (DDL)

- CREATE TABLE statements
- ALTER TABLE for schema modifications
- Primary and foreign key constraints

#### Data Manipulation Language (DML)

- INSERT with SELECT
- UPDATE statements
- Data loading from CSV

#### Query Techniques

**Basic Queries:**

- SELECT with WHERE, ORDER BY, LIMIT
- DISTINCT and BETWEEN operators
- LIKE pattern matching
- IN and NOT IN operators

**Aggregate Functions:**

- COUNT, SUM, AVG, MIN, MAX
- GROUP BY with multiple columns
- HAVING clause filtering

**Advanced SQL:**

1. **Subqueries:**
   - Scalar subqueries
   - Correlated subqueries
   - Derived tables

2. **Common Table Expressions (CTEs):**
   - Single and multiple CTEs
   - Recursive CTEs concept

3. **Window Functions:**
   - ROW_NUMBER, RANK, DENSE_RANK
   - LAG and LEAD for comparisons
   - Running totals with SUM OVER
   - Moving averages
   - NTILE for percentile distribution

4. **JOINs:**
   - INNER JOIN
   - LEFT/RIGHT OUTER JOIN
   - SELF JOIN
   - CROSS JOIN

5. **Set Operations:**
   - UNION and UNION ALL
   - INTERSECT (concept)
   - EXCEPT (concept)

### Sample SQL Queries Executed

```sql
-- Yearly Sales Trend with YoY Growth
WITH yearly_data AS (
    SELECT
        strftime('%Y', order_date) as year,
        SUM(sales) as total_sales
    FROM sales
    GROUP BY strftime('%Y', order_date)
)
SELECT
    year,
    total_sales,
    LAG(total_sales) OVER (ORDER BY year) as prev_year_sales,
    (total_sales - LAG(total_sales) OVER (ORDER BY year)) /
     LAG(total_sales) OVER (ORDER BY year) * 100 as yoy_growth
FROM yearly_data;

-- Product Ranking with Cumulative Sales
SELECT
    product_name,
    SUM(sales) as total_sales,
    RANK() OVER (ORDER BY SUM(sales) DESC) as sales_rank,
    SUM(SUM(sales)) OVER (ORDER BY SUM(sales) DESC) as cumulative_sales
FROM sales
GROUP BY product_name;
```

---

## Excel Analysis

### Skills Demonstrated

#### 1. Data Organization

- Proper data formatting
- Named ranges
- Data validation rules

#### 2. Lookup Functions

- **VLOOKUP** - Vertical lookup for product information
- **INDEX-MATCH** - More flexible lookup combination
- **XLOOKUP** (Excel 365) - Modern lookup function

#### 3. Conditional Functions

- **SUMIF** - Sum with single condition
- **SUMIFS** - Sum with multiple criteria
- **COUNTIF/COUNTIFS** - Conditional counting
- **AVERAGEIF/AVERAGEIFS** - Conditional averaging

#### 4. Pivot Tables

- Sales by Category pivot
- Product performance pivot
- Regional analysis pivot
- Year-over-Year comparison pivot
- Multi-dimensional cross-tabs

#### 5. Charts Created

- Clustered bar chart (Category comparison)
- Pie chart (Regional distribution)
- Line chart (Trends over time)
- Combo chart (Sales vs Profit)

#### 6. Dashboard Elements

- KPI cards with key metrics
- Dynamic chart updates with slicers
- Conditional formatting for thresholds

#### 7. Statistical Functions

- AVERAGE, MEDIAN, MODE
- STDEV, VAR
- MIN, MAX, COUNT
- CORREL for correlation

### Excel Sheets Structure

| Sheet          | Content                       |
| -------------- | ----------------------------- |
| Dashboard      | Executive summary with KPIs   |
| Raw Data       | Complete dataset              |
| Formulas Demo  | VLOOKUP, INDEX-MATCH examples |
| Pivot Analysis | Multiple pivot table views    |
| Charts         | Data visualizations           |
| Monthly Trends | Time-based analysis           |
| Statistics     | Descriptive statistics        |

---

## Power BI Dashboard

### Data Model

**Star Schema Design:**

- Fact Table: Sales
- Dimension Tables: Calendar, Products, Categories, Regions

### DAX Measures Created

#### Basic Measures

```dax
Total Sales = SUM(Sales[Sales])
Total Profit = SUM(Sales[Profit])
Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0) * 100
```

#### Time Intelligence

```dax
YTD Sales = TOTALYTD([Total Sales], 'Calendar'[Date])
Previous Year Sales = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Calendar'[Date]))
YoY Growth = DIVIDE([Total Sales] - [Previous Year Sales], [Previous Year Sales], 0) * 100
```

#### Advanced Calculations

```dax
Rolling 3 Month Avg =
CALCULATE(
    AVERAGE(Sales[Sales]),
    DATESINPERIOD('Calendar'[Date], MAX('Calendar'[Date]), -3, MONTH)
)

Cumulative Sales =
CALCULATE(
    [Total Sales],
    FILTER(ALL('Calendar'), 'Calendar'[Date] <= MAX('Calendar'[Date]))
)
```

### Dashboard Pages

1. **Executive Summary** - KPIs, trends, top performers
2. **Sales Analysis** - Category and product deep dive
3. **Regional Performance** - Geographic analysis
4. **Trend Analysis** - Time intelligence visualizations
5. **Detailed Data** - Interactive data table

### Interactive Features

- Year/Quarter/Month slicers
- Category and Region filters
- Drill-through to details
- Cross-filtering between visuals
- Bookmarks for navigation

---

## Key Findings

### 1. Sales Performance

- **Total Revenue:** $10.79M over 5 years
- **Average Annual Growth:** 12.5% YoY
- **Peak Sales Month:** December (holiday season)
- **Lowest Sales Month:** February

### 2. Category Insights

| Category    | Sales | Profit | Margin | Orders |
| ----------- | ----- | ------ | ------ | ------ |
| Electronics | $5.2M | $890K  | 17.1%  | 1,650  |
| Accessories | $3.8M | $750K  | 19.7%  | 1,450  |
| Office      | $1.8M | $322K  | 17.9%  | 401    |

**Key Finding:** Electronics drives highest revenue, but Accessories has best profit margin.

### 3. Regional Analysis

| Region | Sales | Orders | Avg Order |
| ------ | ----- | ------ | --------- |
| West   | $2.9M | 920    | $3,152    |
| South  | $2.7M | 890    | $3,034    |
| North  | $2.6M | 850    | $3,059    |
| East   | $2.5M | 841    | $2,973    |

**Key Finding:** All regions perform relatively equally, West slightly leads.

### 4. Product Performance

**Top 5 Products by Sales:**

1. Laptop - $1.8M
2. Smartphone - $1.2M
3. Monitor - $980K
4. Tablet - $920K
5. Camera - $850K

### 5. Trend Analysis

- **2022-2023:** 18% growth (recovery phase)
- **2023-2024:** 15% growth (steady expansion)
- **2024-2025:** 10% growth (market maturation)
- **2025-2026:** 8% projected growth

### 6. Profitability Insights

- Overall profit margin: 18.19%
- Highest margin product: Headphones (22.4%)
- Lowest margin product: Printer (14.8%)
- 73% of orders are profitable above average

---

## Recommendations

### Strategic Recommendations

1. **Focus on High-Margin Products**
   - Increase marketing for Accessories category
   - Bundle low-margin products with high-margin items

2. **Regional Optimization**
   - Investigate East region for growth opportunities
   - Replicate West region strategies in other areas

3. **Seasonal Planning**
   - Prepare inventory for Q4 holiday rush
   - Create promotions for slow periods (Feb, Aug)

4. **Product Portfolio**
   - Consider phasing out low-margin products
   - Invest in electronics innovation

### Operational Recommendations

1. **Inventory Management**
   - Stock high-velocity items (Laptops, Smartphones)
   - Implement demand forecasting

2. **Pricing Strategy**
   - Review pricing for low-margin products
   - Consider dynamic pricing during peak seasons

3. **Customer Segmentation**
   - Analyze high-value customers
   - Develop loyalty programs

---

## Technical Implementation

### File Structure

```
e-comSalesDataAnalysis/
├── ecommerce_sales_data.csv          # Raw data
├── python_data_analysis.ipynb        # Python notebook
├── sql_data_analysis.ipynb           # SQL notebook
├── excel_generator.ipynb             # Excel file generator
├── powerbi_template.txt              # Power BI code and setup
├── project_report.md                 # This report
├── README.md                         # Project documentation
└── images/                           # Generated visualizations
    ├── 01_distribution_plots.png
    ├── 02_sales_analysis.png
    ├── ...
```

### How to Run

1. **Python Analysis:**

   ```bash
   # Open in Jupyter Notebook or Google Colab
   jupyter notebook python_data_analysis.ipynb
   ```

2. **SQL Analysis:**

   ```bash
   # Open in Jupyter Notebook or Google Colab
   jupyter notebook sql_data_analysis.ipynb
   ```

3. **Excel Generation:**

   ```bash
   # Run the generator notebook
   jupyter notebook excel_generator.ipynb
   ```

4. **Power BI:**
   - Open Power BI Desktop
   - Import data using Power Query code from powerbi_template.txt
   - Create measures using DAX code provided

### Dependencies

**Python:**

```
pandas>=1.4.0
numpy>=1.21.0
matplotlib>=3.5.0
seaborn>=0.11.0
scikit-learn>=1.0.0
scipy>=1.7.0
openpyxl>=3.0.0
```

---

## Conclusion

This comprehensive data analytics project demonstrates proficiency in:

- **Data Manipulation:** Cleaning, transforming, and preparing data for analysis
- **Statistical Analysis:** Hypothesis testing, correlation, and descriptive statistics
- **Data Visualization:** Creating meaningful charts and dashboards
- **SQL Proficiency:** Complex queries, CTEs, window functions, and joins
- **Excel Skills:** Pivot tables, lookup functions, and dashboard creation
- **Power BI:** Data modeling, DAX measures, and interactive dashboards
- **Machine Learning:** Classification models and performance evaluation

The analysis reveals a healthy e-commerce business with steady growth, diverse product portfolio, and balanced regional performance. The recommendations provided can help drive further growth and optimization.

---

## About the Author

**Bienvenu Mwenyemali**  
Founder of [AKILI Group](https://akilig.com)  
Data Analyst and Fullstack Developer

_Passionate about turning data into actionable insights and building solutions that drive business value._

---

**Repository:** [github.com/bmwenyemali/e-comSalesDataAnalysis](https://github.com/bmwenyemali/e-comSalesDataAnalysis)

---

_Document Version: 1.0_  
_Last Updated: February 2026_
