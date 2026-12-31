# Intermediate-Assessment---Codeathon
### a) Importing the Dataset
Opened Power BI Desktop.
Imported the CSV file using Get Data → Text/CSV.
Clicked Transform Data to open Power Query Editor.
### b) Data Cleaning ### i) Handling Missing Values
Checked the dataset for missing values.
Replaced missing Product values with "Unknown".
Calculated missing UnitPrice, Sales, Cost and Profit using the available columns.
## Formulas used:
**UnitPrice** = Sales / Quantity
if [UnitPrice] = null then [Sales] / [Quantity] else [UnitPrice]
**Sales** = Quantity × UnitPrice
if [Sales] = null then [Quantity] * [UnitPrice] else [Sales]
**Cost** = Sales − Profit
if [Cost] = null then [Sales] - [Profit] else [Cost]
**Profit** = Sales − Cost
if [Profit] = null then [Sales] - [Cost] else [Profit]
### ii) Removing Duplicate Rows
Selected the required columns.
Used Remove Duplicates in Power Query to remove duplicate records.
### iii) Standardizing OrderDate
Changed the OrderDate column data type to Date.
Applied a consistent date format (dd-MM-yyyy).
### c) Loading the Cleaned Dataset
Checked the cleaned data.
Clicked Close & Apply to load the data into Power BI.
Verified the final dataset in Data View.

**Q2: Visualizations and Insights**
**a) Pie Chart – Order Distribution by Region******
Created a Pie Chart.
Added Region to Legend and OrderID to Values.
Selected Count of OrderID.
The chart shows the number and percentage of orders in each region.
**b) Column Chart – Top 5 Trending Products******
Created a Clustered Column Chart.
Added Product to the X-axis and Count of OrderID to the Y-axis.
Applied a Top 5 filter.
Sorted the products in descending order.
The chart shows the five most frequently ordered products.
**c) Line Chart – Profit Trend Over Time**
Created a Line Chart.
Added OrderDate to the X-axis and Profit to the Y-axis.
Selected Sum of Profit.
The chart shows how profit changes over different months and years.


### Q3: DAX Calculations 
a) Calculated Table – EastRegionOrders
Created a new calculated table using the New Table option.
Used the FILTER function to display only orders from the East region.
**DAX Formula:**
EastRegionOrders =
FILTER(
    SalesData_1000Rows_WithIssues,
    SalesData_1000Rows_WithIssues[Region] = "East"
)
b) Calculated Column – ProfitCostDifference
Created a new calculated column using the New Column option.
Calculated the difference between Profit and Cost.
**DAX Formula:**
ProfitCostDifference =
SalesData_1000Rows_WithIssues[Profit] - SalesData_1000Rows_WithIssues[Cost]

c) Calculated Measure – TotalProfit

Created a new measure using the New Measure option.
Used the SUM function to calculate the total profit.
**DAX Formula:**
TotalProfit =
SUM(SalesData_1000Rows_WithIssues[Profit])
