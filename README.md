# Sales Performance Dashboard (EDA & Visualization)

## Overview

This project performs Exploratory Data Analysis (EDA) on a retail sales dataset using Python. The objective is to analyze sales performance, identify trends, compare regional and product category sales, and generate meaningful business insights through data visualization.

## Objectives

* Perform data cleaning and exploratory data analysis.
* Analyze monthly sales trends.
* Compare sales across different regions.
* Analyze sales by product category.
* Study the relationship between Sales and Quantity.
* Visualize data using Matplotlib and Seaborn.
* Generate business insights from the dataset.

## Dataset

The project uses the **Sample Superstore** sales dataset containing information such as:

* Order Date
* Product Name
* Category
* Region
* Sales
* Quantity
* Discount
* Profit

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

## Project Structure

```
Sales-Performance-Dashboard
│
├── data
│   └── sales_data.csv
│
├── notebook
│   └── Sales_Performance_Dashboard.ipynb
│
├── images
│   ├── monthly_sales_trend.png
│   ├── region_sales.png
│   ├── category_sales.png
│   ├── region_pie_chart.png
│   ├── sales_vs_quantity.png
│   ├── sales_histogram.png
│   ├── sales_boxplot.png
│   └── correlation_heatmap.png
│
├── README.md
└── requirements.txt
```

## Visualizations

* Monthly Sales Trend
* Sales by Region
* Sales by Category
* Region-wise Sales Distribution (Pie Chart)
* Sales vs Quantity Scatter Plot
* Sales Distribution Histogram
* Sales Box Plot
* Correlation Heatmap

## Key Findings

* Monthly sales fluctuate over time.
* Technology products contribute the highest sales.
* Sales performance varies across different regions.
* Sales generally increase with quantity sold.
* Most transactions are low-value, with a few high-value outliers.
* Correlation analysis helps understand relationships among numerical variables.

## How to Run

1. Clone the repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open the notebook:

```
notebook/Sales_Performance_Dashboard.ipynb
```

4. Run all cells.

## Author

Naman Goyal
