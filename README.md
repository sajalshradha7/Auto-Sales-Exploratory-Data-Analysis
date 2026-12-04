# Auto Sales – Exploratory Data Analysis

Exploratory data analysis of 2,747 auto sales records (89 customers, 19 countries) using Python.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Jupyter Notebook

## What I did
- Checked data types, duplicates and missing values
- Detected outliers in numerical columns using the IQR method
- Converted order dates to datetime and extracted year and month
- Analysed sales by country, deal size, product line and customer
- Plotted monthly sales trends, sales by product line and a correlation heatmap
- Scaled numerical features with StandardScaler
- Checked skewness and applied a Yeo-Johnson transform to the highly skewed SALES column

## Key findings
- The USA, Spain and France are the top three markets by sales.
- Medium-size deals bring in about 61% of total revenue; large deals have the highest average order value.
- 88 of 89 customers placed more than one order.
- 1,398 line items were sold above the MSRP.
- The Yeo-Johnson transform reduced SALES skewness from 1.16 to about 0.

## Files
- `Auto_Sales_EDA.ipynb` – analysis notebook
- `Auto_Sales.csv` – dataset
