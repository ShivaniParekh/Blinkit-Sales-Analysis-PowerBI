# Blinkit Sales Analysis - Power BI Report

## Project Overview
This Power BI Report provides a detailed analysis of Blinkit's sales data to uncover insights into revenue trends, customer preferences, and outlet performance. The project transforms raw sales data into an interactive dashboard, allowing stakeholders to make data-driven decisions regarding inventory and outlet management.

## Dashboard Screenshot
![Blinkit Sales Dashboard](BlinkitSales.gif)

🔗 **Live Dashboard:** [View Power BI Report](https://app.powerbi.com/view?r=eyJrIjoiMjYxZmY3YzItOTAyNy00ODFkLWI0MDEtNzNlZDkyOWU2YzgzIiwidCI6IjVmZjFhNjdjLTEwZmItNDMzNy04ZTEzLWI2NTI0M2IxMTA1NiJ9&pageName=4d0d5b7070bd563abb3e)  


## Report vs. Dashboard
This project is a **Power BI Report** consisting of a single, highly interactive page. While often referred to as a dashboard in common parlance, it is technically a report as it contains multiple visualizations and interactive slicers within a single `.pbix` file.

## Key Visualizations & Charts
The report includes the following visual elements:

* **KPI Cards (Top Header):**
    * **Total Sales:** Summarizes overall revenue ($1.20M).
    * **Average Sales:** Shows the mean value per transaction ($141).
    * **Number of Items:** Displays the total count of products sold (8,523).
    * **Average Rating:** Represents the average customer satisfaction score (3.9).
* **Line Chart (Outlet Establishment Year):** Tracks sales performance over time (2012–2022).
* **Donut Chart (Fat Content):** Breaks down total sales by product fat content (Low Fat vs. Regular).
* **Donut Chart (Outlet Size):** Displays sales distribution across Medium, Small, and High-sized outlets. 
* **Horizontal Bar Chart (Item Type):** anks product categories like Fruits, Snacks, and Household items by total revenue.
* **Clustered Bar Chart (Fat by Outlet):** Compares Low Fat vs. Regular sales segmented by Outlet Tiers.
* **Funnel Chart (Outlet Location):** Visualizes the sales volume hierarchy across Tier 1, Tier 2, and Tier 3 locations.
* **Matrix/Table (Outlet Type):** A comprehensive breakdown of metrics (Sales, Items, Rating, Visibility) categorized by Supermarket and Grocery store types.

## Filters & Slicers
To enable deep-dive analysis, the report features a **Filter Panel** on the left:
* **Outlet Location Type:** Filter data by Tier 1, Tier 2, or Tier 3.
* **Outlet Size:** Filter by Small, Medium, or High capacity.
* **Item Type:** Drill down into specific product categories.
* **Clear All Slicers Button:** A custom button to reset all filters to their default state instantly.

## DAX Measures Used
The following **DAX (Data Analysis Expressions)** were created to power the KPIs and matrix visuals:

### 1. Total Sales
Used to calculate the overall revenue generated.
```dax
Total Sales = SUM('Blinkit Data'[Sales])
```

### 2. Average Sales
Calculates the mean sales value per transaction.
```dax
Avg Sales = AVERAGE('Blinkit Data'[Sales])
```

### 3. Number of Items
Counts the total number of items sold across all categories.
```dax
No of Items = COUNTROWS('Blinkit Data')
```

### 4. Average Rating
Determines the average customer satisfaction score.
```dax
Avg Rating = AVERAGE('Blinkit Data'[Rating])
```

### 5. Item Visibility
Used in the Outlet Type table to show how visible products are in stores.
```dax
Avg Visibility = AVERAGE('Blinkit Data'[Item Visibility])
```