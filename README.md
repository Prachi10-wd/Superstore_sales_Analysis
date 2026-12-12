# Superstore Sales & Profitability Analysis
### Microsoft Excel | Data Cleaning | Power Query | Pivot Tables | Dashboard

## 1. Project Overview

This project focuses on analyzing Superstore sales data to understand business performance, profitability, customer segments, regional distribution and shipping operations.

The project was developed using Microsoft Excel, with Power Query for data cleaning and transformation, Pivot Tables for data analysis and Pivot Charts for dashboard visualization.

The primary objective is to transform raw sales data into meaningful business insights that can support better business decisions.

## 2. Dataset Information

- **Dataset:** Superstore Sales Dataset
- **Source:** Kaggle
- **Format:** CSV
- **Dataset Link:** https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

## 3. Tools & Technologies Used

- Microsoft Excel
- Power Query Editor
- Pivot Tables
- Pivot Charts
- Excel Formulas
- Slicers
- Data Visualization

## 4. Project Workflow

### Step 1: Data Import

- Downloaded the Superstore Sales dataset from Kaggle in CSV format.
- Imported the dataset into Microsoft Excel using Data → Get Data → From Text/CSV.
- Loaded the original dataset into the workbook.

### Step 2: Data Cleaning & Preprocessing Using Power Query

Imported the original CSV file into Power Query Editor for cleaning and transformation.

The following operations were performed:

**1. Removed Unnecessary Columns**
- Removed the Row ID column as it was not required for the analysis.
- Removed the Product Name column to simplify the dataset.

**2. Corrected Data Types**
- Changed Order Date from Text to Date.
- Changed Sales and Profit to Currency.
- Changed Discount to Percentage.
- Corrected other column data types as required.

**3. Handled Date Conversion Errors**
- Initially encountered errors while converting Order Date from Text to Date.
- Investigated the issue and identified a mismatch between the dataset's US date format (MM/DD/YYYY) and the system's regional settings.
- Changed the locale from India to United States to correctly interpret the dates.

**4. Feature Engineering**
Created additional columns to support analysis:

- Taken_days_toDeliver: Calculated using Ship Date minus Order Date.
- Address: Merged City, State and Country columns.
- Total_Amount: Initially created using Sales multiplied by Quantity.
- Discount_Amount: Created to calculate the discount value.
- Bill_Amount: Created by subtracting Discount Amount from Total Amount.
- Profit_Status: Classified records as Loss or Profit based on Profit values.
- Order_Year: Extracted from Order Date.
- Order_Quarter: Extracted from Order Date.

*Note: The Total_Amount, Discount_Amount and Bill_Amount calculations should be validated against the original Sales field before using them in the final analysis.*

**5. Duplicate Record Investigation**
- Investigated potential duplicate entries using Order ID, Product ID, Quantity and Bill Amount.
- Identified two matching records associated with Order ID US-2014-150119.
- Inspected the records and performed duplicate removal.

**6. Loaded Cleaned Data**
- Loaded the transformed dataset back into the Excel workbook.
- Maintained separate sheets for raw and cleaned data.

### Step 3: Dashboard Development

Created an interactive Superstore Sales Dashboard using Pivot Tables, Pivot Charts and slicers.

**Key Performance Indicators (KPIs)**

- Total Sales
- Total Profit
- Total Quantity Sold
- Total Orders

**Visualizations Developed**

1. Monthly Sales and Profit Trend – Line Chart
2. Year-wise Sales Trend – Line Chart
3. Sales by Shipping Mode – Bar Chart
4. Customer/Order Record Distribution by Region – Doughnut Chart
5. Total Sales by Customer Segment – Pie Chart
6. Quantity Sold by Sub-Category – Column Chart
7. Average Delivery Days by Shipping Mode – Bar Chart
8. Profit Status Analysis – Loss vs Profit

**Interactive Elements**

- Category Slicer
- Profit Status Slicer

## 5. Key Business Questions

The dashboard helps explore the following business questions:

- Which customer segment contributes the highest sales?
- How are sales distributed across different regions?
- Which shipping mode generates the highest sales?
- How do sales and profit change over time?
- Which product sub-categories sell the highest quantities?
- How does average delivery duration vary across shipping modes?
- What is the distribution of profitable and loss-making transactions?

## 6. Key Insights

To be finalized after validating the calculated metrics and dashboard results.

Preliminary observations include:

- Consumer segment contributes the highest sales.
- Standard Class accounts for the largest sales contribution among shipping modes.
- West has the highest regional record count.
- 2017 records the highest annual sales among the years displayed.
- Binders lead the displayed Office Supplies sub-category quantity comparison.

## 7. Skills Demonstrated

- Data Import and Data Cleaning
- Data Transformation using Power Query
- Data Type Conversion and Locale Handling
- Feature Engineering
- Duplicate Record Investigation
- KPI Development
- Pivot Table Analysis
- Data Visualization
- Interactive Dashboard Development
- Business-oriented Data Analysis

## 8. Conclusion

This project provided practical experience in transforming raw retail sales data into an interactive analytical dashboard using Microsoft Excel.

It demonstrates the use of Excel and Power Query for data preparation, exploratory analysis and business performance visualization.


## 📊 Dashboard Preview

![Superstore Sales Dashboard](images/dashboard.png)


