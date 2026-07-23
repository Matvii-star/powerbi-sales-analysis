# Powerbi-Sales-Analysis

## Project Overview

This project analyzes retail sales data using Power BI. The goal was to build an interactive dashboard that tracks business performance, compares actual sales against targets, and provides insights into revenue, profit, product categories, and sales trends over time.

The project covers the complete analytics workflow:

* Data modeling
* Data transformation
* Calendar table creation
* DAX measures
* KPI reporting
* Interactive dashboard design

---

## Dataset

The dataset contains information about:

### Orders

* Order ID
* Order Date
* Customer Name
* State
* City

### Order Details

* Sales Amount
* Profit
* Quantity
* Category
* Sub-Category

### Sales Targets

* Monthly sales targets by category

---

## Data Model

A star-schema style model was created in Power BI.

Tables used:

* List of Orders
* Order Details
* Sales Target
* Calendar Table

The Calendar table was created manually and used as the central date dimension for time-based analysis.

Relationships were configured to support:

* Revenue analysis
* Target tracking
* Time intelligence calculations
* Category filtering

---

## Key Metrics

The dashboard includes the following KPIs:

* Total Orders
* Total Revenue
* Total Profit
* Profit Margin %
* Target Achievement %
* Month-over-Month Revenue Growth

---

## Dashboard Features

### Revenue Trend Analysis

Track revenue performance over time and identify growth patterns across months.

### Sales Target Tracking

Compare actual revenue against planned targets and monitor target achievement.

### Category Performance

Analyze revenue by product category and identify the strongest performing business segments.

### Sub-Category Analysis

Explore detailed product-level performance to identify top-selling product groups.

### Interactive Filtering

Users can filter the dashboard by:

* Category
* Month

All visuals update dynamically based on selected filters.

---

## Key Insights

Some observations from the analysis:

* Revenue shows an overall upward trend during the analyzed period.
* Electronics generated the highest revenue among all categories.
* Several months significantly exceeded planned sales targets.
* Performance varies considerably across product sub-categories.
* Target achievement can be monitored both overall and at category level.

---

## Skills Demonstrated

### Power BI

* Data Modeling
* Relationship Management
* Dashboard Design
* Interactive Reporting

### DAX

* Measures
* CALCULATE
* DATEADD
* DIVIDE
* Time Intelligence

### Business Analytics

* KPI Development
* Revenue Analysis
* Profitability Analysis
* Sales Performance Tracking
* Target vs Actual Analysis

---

## Dashboard Preview

Screenshots of the dashboard can be found in the `screenshots` folder.

---

## Author

Matvii Beskrovnyi

This project was created as part of my Data Analytics learning journey and portfolio development.
