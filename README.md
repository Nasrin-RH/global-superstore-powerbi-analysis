# Global Superstore Sales Analysis Using Power BI

## Objective
The objective of this project is to analyse the Global Superstore dataset using Microsoft Power BI. The project focuses on data cleaning, basic data modeling, measure creation, and visualization of sales performance to identify useful business insights and trends.

## Dataset Information
**Dataset**: Global Superstore Dataset
**Source**: Kaggle
**Tool Used**: Microsoft Power BI Desktop
**Data Format**: CSV
**Purpose of Dataset**:
The dataset contains sales transaction information including orders, customers, products, categories, regions, sales, quantity, discounts, and profit. It was used to analyse sales performance and identify trends across different categories, customer segments, and time periods.

## Data Import
The Global Superstore CSV dataset was imported into Microsoft Power BI Desktop.
Steps followed:
1.	Opened Power BI Desktop.
2.	Selected Get Data → Text/CSV.
3.	Selected the Global Superstore CSV file.
4.	Opened the data in Power Query Editor for cleaning and preparation.

## Data Cleaning
The data was reviewed and cleaned using Power Query Editor before creating the report.
Cleaning and validation performed:
•	Verified data types for date, numerical, and text columns.
•	Confirmed Order Date and Ship Date were correctly recognized as Date fields.
•	Confirmed Sales and Profit were Decimal Number fields.
•	Confirmed Quantity was a Whole Number field.
•	Checked column quality for missing values and errors.
•	Postal Code contained approximately 81% empty values. Since it was not required for the main sales and profit analysis, the missing values were retained.
•	Checked categorical fields such as Category, Segment, Region, and Ship Mode for consistency.
•	Checked Order ID for duplicates. Duplicate Order IDs were retained because a single order can contain multiple product/order-line records.
•	Checked numerical ranges for Discount, Quantity, Sales, and Profit.
•	Checked the date ranges for Order Date and Ship Date.
•	No data errors requiring removal were identified during the validation.

## Data Modeling
The imported dataset was provided as a single table containing the required sales transaction fields.
The table was renamed to GlobalSuperstore for easier reference in Power BI.
Since the dataset contains only one table and does not provide separate dimension tables with valid foreign-key relationships, no artificial relationships were created. The report was therefore maintained as a single-table data model.

## Measures Created
Three basic DAX measures were created to support the report analysis:
•	Total Sales = SUM(GlobalSuperstore[Sales])
•	Total Profit = SUM(GlobalSuperstore[Profit])
•	Total Quantity = SUM(GlobalSuperstore[Quantity])
These measures were used in the KPI cards and report visualizations.


## Visualizations
Three main visualizations were created to analyse sales performance.

**Total Sales by Category**
A column chart was created using Category and Total Sales.
Observation:
Technology recorded the highest total sales, while Office Supplies recorded the lowest total sales. Furniture was positioned between the two categories.

**Total Sales Over Time**
A line chart was created using Order Date and Total Sales.
Observations:
•	Total Sales generally increased year by year.
•	The overall trend showed a fairly consistent upward pattern.
•	July recorded the lowest total sales.
•	December recorded the highest total sales.

**Total Sales by Segment**
A pie chart was created using Segment and Total Sales.
Observations:
•	Consumer contributed 51.05% of total sales.
•	Corporate contributed 30.64% of total sales.
•	Home Office contributed 18.30% of total sales.

## KPI Cards
Three KPI cards were added to display:
•	Total Sales
•	Total Profit
•	Total Quantity
## Key Insights
Based on the analysis, the following key insights were identified:
1.	Technology generated the highest sales among the three product categories.
2.	Office Supplies recorded the lowest sales among the categories.
3.	Total sales showed an overall increasing trend across the years.
4.	December recorded the highest monthly sales, while July recorded the lowest.
5.	The Consumer segment was the largest contributor to total sales at 51.05%.
6.	The Corporate segment contributed 30.64% of total sales.
7.	The Home Office segment contributed 18.30% of total sales.

## Final Report
The completed Power BI report combines KPI cards and visualizations to provide an overview of sales performance, sales trends, category performance, and customer segment contribution.
## Final Power BI Report Screenshot
 <img width="940" height="527" alt="image" src="https://github.com/user-attachments/assets/f0827193-2405-4a26-be2f-f3f3fd02d1dd" />










