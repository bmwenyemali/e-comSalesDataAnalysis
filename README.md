# E-Commerce Sales Data Analysis

A comprehensive data analytics project demonstrating proficiency in **Python, SQL, Excel, and Power BI** through the analysis of e-commerce sales data.

---

## Project Overview

This project analyzes an e-commerce sales dataset containing 3,500+ order-level records from 2022 to 2026. The analysis includes:

- Data quality assessment and cleaning
- Exploratory data analysis (EDA)
- Statistical hypothesis testing
- Data visualization
- Machine learning for product category classification
- Interactive dashboards

## Dataset

**Source:** Kaggle (2022-2024) + Synthetic data (2024-2026)

| Column       | Description                                         |
| ------------ | --------------------------------------------------- |
| Order Date   | Date of the order                                   |
| Product Name | Name of the product                                 |
| Category     | Product category (Electronics, Accessories, Office) |
| Region       | Geographic region (North, South, East, West)        |
| Quantity     | Units ordered                                       |
| Sales        | Total sales amount                                  |
| Profit       | Profit from the order                               |

## Key Metrics

| Metric        | Value   |
| ------------- | ------- |
| Total Sales   | $10.79M |
| Total Profit  | $1.96M  |
| Total Orders  | 3,501   |
| Profit Margin | 18.2%   |

## Project Structure

```
e-comSalesDataAnalysis/
|
├── ecommerce_sales_data.csv      # Raw dataset
├── python_data_analysis.ipynb    # Python analysis notebook
├── sql_data_analysis.ipynb       # SQL analysis notebook
├── excel_generator.ipynb         # Excel file generator
├── powerbi_template.txt          # Power BI M code and DAX measures
├── project_report.md             # Full project report
└── README.md                     # This file
```

## Analysis Components

### 1. Python Analysis (`python_data_analysis.ipynb`)

**Libraries Used:** pandas, numpy, matplotlib, seaborn, scikit-learn, scipy

**Skills Demonstrated:**

- Data loading and preprocessing
- Descriptive statistics
- Data visualization (histograms, scatter plots, box plots, heatmaps)
- Statistical testing (T-test, ANOVA, Chi-square, Correlation)
- Machine learning classification (Random Forest, Gradient Boosting, etc.)

**ML Model Performance:**
| Model | Accuracy |
|-------|----------|
| Random Forest | 94.3% |
| Gradient Boosting | 93.7% |
| Decision Tree | 91.4% |

### 2. SQL Analysis (`sql_data_analysis.ipynb`)

**Skills Demonstrated:**

- DDL and DML operations
- Complex queries with JOINs
- Subqueries and CTEs
- Window functions (ROW_NUMBER, RANK, LAG, LEAD)
- Aggregate functions and GROUP BY
- Date functions and time-based analysis

### 3. Excel Analysis (`excel_generator.ipynb`)

**Skills Demonstrated:**

- VLOOKUP and INDEX-MATCH
- SUMIF, COUNTIF, AVERAGEIF
- Pivot tables
- Charts (Bar, Pie, Line)
- Dashboard design
- Conditional formatting

### 4. Power BI Dashboard (`powerbi_template.txt`)

**Skills Demonstrated:**

- Power Query M code for ETL
- DAX measures (Time Intelligence, Ranking, KPIs)
- Data modeling (Star Schema)
- Interactive visualizations
- Dashboard navigation

## How to Run

### Python/SQL Notebooks

1. **Option A - Jupyter Notebook:**

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn scipy openpyxl
   jupyter notebook
   ```

2. **Option B - Google Colab:**
   - Upload the notebooks to Google Colab
   - Upload `ecommerce_sales_data.csv` when prompted

### Excel File

Run `excel_generator.ipynb` to generate the Excel file with all analysis.

### Power BI

1. Open Power BI Desktop
2. Transform Data > Advanced Editor
3. Paste the Power Query M code from `powerbi_template.txt`
4. Create measures using the DAX code provided

## Key Findings

1. **Electronics** is the highest revenue category ($5.2M)
2. **Accessories** has the best profit margin (19.7%)
3. **West** region leads in sales performance
4. Strong positive correlation between Sales and Profit (r = 0.89)
5. December is the peak sales month (holiday season)

## Visualizations

The analysis includes:

- Distribution plots
- Sales trend analysis
- Category and region comparisons
- Correlation heatmaps
- Box plots for outlier detection
- Scatter plots with regression lines

## Technologies Used

| Tool         | Version  | Purpose              |
| ------------ | -------- | -------------------- |
| Python       | 3.10+    | Data analysis, ML    |
| SQLite       | 3.x      | SQL queries          |
| Pandas       | 1.4+     | Data manipulation    |
| Scikit-learn | 1.0+     | Machine learning     |
| Power BI     | Desktop  | Dashboards           |
| Excel        | 365/2019 | Spreadsheet analysis |

## Future Improvements

- Add customer segmentation analysis
- Implement time series forecasting
- Create automated data pipeline
- Add real-time dashboard updates

---

## About the Author

**Bienvenu Mwenyemali**  
Founder of [AKILI Group](https://akilig.com)  
Data Analyst and Fullstack Developer

---

## License

This project is for educational and portfolio purposes.

---

**Star this repository if you found it helpful!**
