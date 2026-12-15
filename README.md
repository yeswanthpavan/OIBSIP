# Retail Sales Exploratory Data Analysis (EDA)

## 1. Project Overview

This project focuses on Exploratory Data Analysis (EDA) of retail sales data using Python.

The main objective is to analyze customer purchasing behaviour, identify sales trends, understand product category performance and discover useful business insights from retail transaction data.

## 2. Project Objectives

- Understand the retail sales dataset.
- Analyze overall sales performance.
- Identify monthly and quarterly sales trends.
- Understand customer demographics.
- Analyze sales and quantity by product category.
- Explore relationships between numerical variables.
- Identify useful insights to support business decisions.

## 3. Dataset Information

The dataset contains 1,000 retail transactions and 9 columns.

| Column | Description |
|---|---|
| Transaction ID | Unique transaction identifier |
| Date | Date of transaction |
| Customer ID | Customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Product Category | Purchased product category |
| Quantity | Number of units purchased |
| Price per Unit | Price of one unit |
| Total Amount | Total transaction value |

## 4. Tools and Technologies

- Python
- Pandas – Data manipulation and analysis
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Seaborn – Statistical visualization
- Jupyter Notebook – Development environment

## 5. Project Workflow

### Step 1: Data Loading
Imported the dataset into Python using Pandas.

### Step 2: Data Inspection
Checked dataset dimensions, column names, data types and statistical summaries.

### Step 3: Data Analysis
Performed descriptive and exploratory analysis to understand customer and sales behaviour.

### Step 4: Data Visualization
Created charts to identify patterns and trends in the dataset.

### Step 5: Insights
Interpreted the results and identified useful business observations.

## 6. Analysis Performed

The following analyses were performed:

1. Monthly Sales Analysis
2. Quarterly Sales Analysis
3. Gender Distribution
4. Gender-wise Sales Analysis
5. Revenue by Product Category
6. Quantity Sold by Product Category
7. Average Spending by Age Group
8. Correlation Analysis using a Heatmap

## 7. Key Findings

- Price per Unit has a strong positive correlation with Total Amount (approximately 0.85).
- Quantity has a moderate positive correlation with Total Amount (approximately 0.37).
- Age has a very weak negative correlation with Total Amount (approximately -0.06).
- Sales trends were explored across monthly and quarterly periods.
- Customer purchasing patterns were examined across gender and product categories.

**Note:** Correlation indicates association, not necessarily causation.

## 8. Project Structure

```text
DataAnalytics-L1-EDARetailSales/
│
├── data/
│   └── retail_sales_dataset.csv
│
├── notebooks/
│   └── Retail_Sales_EDA.ipynb
│
├── outputs/
│   └── Visualization charts
│
└── README.md
```

## 9. How to Run This Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Run the notebook cells sequentially.
5. Explore the generated visualizations and findings.

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

## 10. Limitations

- The dataset contains no individual product names, so individual product-level rankings cannot be calculated.
- The analysis is based on the available transaction records.
- Correlation does not establish a causal relationship.

## 11. Conclusion

This project provided practical experience in data exploration, statistical analysis and visualization using Python.

It helped develop an understanding of retail sales trends, customer purchasing behaviour and product category performance.

The project demonstrates the application of Python-based data analytics to extract meaningful insights from retail transaction data.

---

**Project Type:** Exploratory Data Analysis

**Domain:** Retail / Sales Analytics

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn

**Internship:** Oasis Infobyte – OIBSIP
