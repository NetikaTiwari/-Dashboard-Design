# Sales Dashboard - Power BI

## Overview
This dashboard provides an analysis of sales data from the given dataset. It includes total sales, profit, orders, and visual insights into performance.

## Steps to Build

### Stage 1: Load Data
1. Open Power BI Desktop.
2. Go to **Home → Get Data → Text/CSV**.
3. Select `sales_data_sample.csv`.
4. Click **Load**.

### Stage 2: Data Cleaning
1. Go to **Data View**.
2. Ensure columns have correct data types (Sales, Profit, Quantity as Decimal/Whole Number, Dates as Date type).
3. If `Profit` is missing, create it:
   - Go to **Modeling → New Column**.
   - Formula: `Profit = SALES - (QuantityOrdered * PriceEach)` (Adjust as per your dataset).
4. Format numeric columns with 2 decimal places.

### Stage 3: Create Measures
1. Go to **Modeling → New Measure**:
   - **Total Sales**: `Total Sales = SUM(SALES)`
   - **Total Profit**: `Total Profit = SUM(Profit)`
   - **Total Orders**: `Total Orders = DISTINCTCOUNT(OrderNumber)`

### Stage 4: Visualizations
1. **Cards**:
   - Add 3 Cards: Total Sales, Total Profit, Total Orders.
   - Visualizations pane → **Card** → Drag the respective measure.
2. **Bar Chart**: Sales by ProductLine.
3. **Map Chart**: Sales by Country (if available).
4. **Line Chart**: Sales Trend over time.

### Stage 5: Apply Theme & Final Touch
1. Go to **View → Themes** and select a color theme.
2. Adjust font sizes, align visuals, and format backgrounds.

### Stage 6: Save & Export
1. Save file as `Sales_Dashboard.pbix`.
2. Export to PDF if needed.

---
**Note:** Adjust column names and calculations based on your dataset structure.
