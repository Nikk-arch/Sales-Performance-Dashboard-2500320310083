# Sales Performance Dashboard

An interactive Retail and E-commerce Sales Analytics Dashboard built using **Python, Pandas, Plotly and Streamlit**.

This project uses real-world retail transaction data from the UCI Machine Learning Repository to clean, analyse and visualise sales performance through an interactive dashboard.

## 1. Project Overview

Retail businesses generate large amounts of transaction data containing product details, prices, quantities, customer information and order dates.

Analysing this data manually is time-consuming and makes it difficult to identify sales trends and business performance.

The purpose of this project is to transform raw retail data into meaningful business insights using Python and data visualisation techniques.

The dashboard provides information about:
- Total sales and revenue.
- Total orders and customers.
- Monthly sales trends.
- Top 10 products by revenue.
- Country-wise sales performance.
- Interactive data filtering.

## 2. Problem Statement

Retail and e-commerce companies generate thousands of sales transactions every day. These transactions contain valuable information, but analysing raw records manually makes it difficult to understand product performance, identify profitable markets and monitor monthly sales trends.

This project solves this problem by developing an interactive Sales Performance Dashboard that cleans, processes and analyses retail transaction data and presents the results through visualisations and key performance indicators (KPIs).

## 3. Objectives

- Load real-world retail sales data.
- Clean missing and duplicate records.
- Handle invalid dates and negative sales transactions.
- Calculate total revenue and other business KPIs.
- Identify the top 10 products by sales.
- Analyse monthly revenue trends.
- Compare sales across different countries.
- Build an interactive dashboard using Streamlit.
- Provide data filtering and CSV download functionality.

## 4. Features

### KPI Cards
The dashboard displays five important business indicators:

1. Total Sales
2. Total Orders
3. Total Quantity Sold
4. Total Customers
5. Average Order Value

### Sales Analysis
- Monthly sales trend.
- Top 10 products by revenue.
- Country-wise sales analysis.
- Quantity distribution.
- Unit price distribution.

### Interactive Filters
Users can filter the dashboard using:
- Date Range
- Country
- Product

### Data Quality Analysis
- Duplicate record detection.
- Missing value detection.
- Invalid date detection.
- Negative quantity detection.
- Negative price detection.

### Data Export
Users can download the filtered and cleaned sales data in CSV format.

## 5. Dataset

**Dataset Name:** Online Retail II

**Source:** UCI Machine Learning Repository

**Dataset Link:**

The dataset contains real-world transaction records from a UK-based online retailer.

### Important Columns

| Column | Description |
|---|---|
| Invoice | Invoice number |
| StockCode | Product code |
| Description | Product description |
| Quantity | Number of products purchased |
| InvoiceDate | Transaction date |
| Price | Unit price |
| Customer ID | Customer identifier |
| Country | Customer country |

## 6. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data cleaning and analysis |
| NumPy | Numerical calculations |
| Plotly | Interactive visualisations |
| Streamlit | Dashboard development |
| Openpyxl | Excel file handling |

## 7. Project Folder Structure

```text
Sales-Performance-Dashboard/
│
├── data/
│   └── online_retail_II.xlsx
│
├── app.py
│
├── requirements.txt
│
├── README.md
│
└── Documentation.docx
```

## 8. Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the Project Folder

```bash
cd Sales-Performance-Dashboard
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Run the Application

```bash
streamlit run app.py
```

The dashboard will open in your browser at:

```text
http://localhost:8501
```

## 9. Data Cleaning Methodology

The project uses Pandas to clean and prepare the raw dataset.

The following operations are performed:

1. Standardisation of column names.
2. Conversion of invoice dates into datetime format.
3. Conversion of quantity and price into numeric values.
4. Removal of duplicate records.
5. Handling of missing essential values.
6. Exclusion of cancelled invoices.
7. Exclusion of non-positive quantities and prices from sales KPIs.
8. Calculation of sales revenue.

### Revenue Formula

```text
Sales = Quantity × Price
```

Cancelled invoices and negative transactions are excluded from the positive-sales KPI calculations in this version.

## 10. KPI Definitions

| KPI | Definition |
|---|---|
| Total Sales | Sum of all included sales revenue |
| Total Orders | Number of unique invoices |
| Total Quantity | Total products sold |
| Total Customers | Number of unique customers |
| Average Order Value | Total Sales / Total Orders |

The dashboard displays sales in GBP (£), consistent with the dataset.

## 11. Dashboard Screenshots

Add your actual dashboard screenshots in this section.

### Main Dashboard
[Insert Main Dashboard Screenshot Here]

### Monthly Sales Trend
[Insert Monthly Sales Trend Screenshot Here]

### Top 10 Products
[Insert Top 10 Products Screenshot Here]

### Country-wise Sales Analysis
[Insert Country-wise Sales Screenshot Here]

### Interactive Filters
[Insert Dashboard Filters Screenshot Here]

## 12. Testing and Validation

The following test cases are used to verify the dashboard:

| Test Case | Expected Result |
|---|---|
| Dashboard loading | Dashboard opens successfully |
| KPI calculation | Correct KPI values are displayed |
| Monthly trend | Monthly revenue is displayed correctly |
| Top 10 products | Products are ranked by revenue |
| Country filter | Dashboard updates based on country |
| Date filter | Dashboard updates based on selected dates |
| Product filter | Selected product data is displayed |
| CSV download | Filtered data downloads successfully |

Sales totals should be compared with the source dataset after applying the same cleaning rules.

## 13. Limitations

- The dataset contains country information rather than standard North, South, East and West sales regions.
- The project uses Excel data and Python instead of Oracle SQL and Power BI.
- Results depend on the quality of the original dataset.
- Cancelled invoices and non-positive transactions are excluded from positive-sales KPIs.

## 14. Future Improvements

- Customer segmentation.
- Product category analysis.
- Sales forecasting.
- Customer purchase behaviour analysis.
- Return and cancellation analysis.
- Online dashboard deployment.
- Automated data-quality reporting.

## 15. Conclusion

The Sales Performance Dashboard demonstrates how real-world retail transaction data can be cleaned, analysed and converted into meaningful business insights.

Using Python and Pandas, the project processes raw sales data and calculates important business indicators. Plotly provides interactive visualisations, while Streamlit makes the dashboard easy to use.

This project helped develop practical skills in Python programming, data cleaning, data analysis, KPI calculation and interactive dashboard development.



---


Project: Sales Performance Dashboard

**Technologies:** Python | Pandas | Plotly | Streamlit
