# Multi-Store Food Retail Sales Analysis | EDA

## Project Overview

This project focuses on Exploratory Data Analysis (EDA) of a multi-store food retail dataset using Python. The objective is to analyse sales performance, profitability, product categories and city-wise business trends to identify meaningful business insights.

## Objectives

- Analyse overall retail sales and profitability.
- Identify top-performing cities and food chains.
- Understand product category performance.
- Analyse monthly sales trends.
- Examine the relationship between discounts, sales and profit.
- Identify outliers and patterns in the dataset.

## Dataset

**File:** `small_city_food_chain.csv`

The dataset contains food retail sales information used for analysing business performance.

The dataset is included in this repository so that the analysis can be reproduced.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly

## Project Workflow

1. Data Loading and Inspection
2. Data Cleaning and Preprocessing
3. Handling Missing Values
4. Duplicate Detection
5. Date and Time Conversion
6. Feature Engineering
7. Sales and Profit Calculations
8. Exploratory Data Analysis
9. Correlation Analysis
10. Outlier Detection
11. Data Visualisation
12. Business Insights

## Key Analysis

- Monthly Sales Analysis
- City-wise Sales Performance
- City-wise Profit Analysis
- Food Chain Performance
- Product Category Analysis
- Discount and Sales Analysis
- Correlation Heatmap
- Outlier Detection

## Business Metrics

The analysis includes:

- Gross Sales
- Discount Amount
- Net Sales
- Total Cost
- Profit
- Profit Margin

**Note:** The notebook uses assumptions of a 10% discount and estimated cost at 70% of unit price. These are analytical assumptions, not necessarily actual business figures.

## Repository Structure

```text
Multi-Store-Food-Retail-EDA/
│
├── README.md
├── multistore_EDA_Food.ipynb
└── small_city_food_chain.csv
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Ensure the CSV file is in the same directory as the notebook.
5. Run the notebook cells sequentially.

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn plotly jupyter
```

Load the dataset:

```python
import pandas as pd

df = pd.read_csv("small_city_food_chain.csv")
```

## Learning Outcomes

- Data cleaning and preprocessing
- Exploratory Data Analysis
- Feature engineering
- Business performance analysis
- Data visualisation
- Statistical and correlation analysis
- Deriving actionable business insights

---

**Technologies:** Python | Pandas | NumPy | Matplotlib | Seaborn | Plotly
