================================================================================
DAX DEPO: BUSINESS INTELLIGENCE & DATA MODELING PROJECT SUMMARY
================================================================================

1. EXECUTIVE OVERVIEW
--------------------------------------------------------------------------------
Built an end-to-end Power BI data model and reporting solution designed to 
evaluate regional, financial, product, and customer performance. The project 
translates raw multi-table transactional data into a fully relational Star 
Schema equipped with specialized DAX measures and structured matrix analytics.


2. DATA PREPARATION & CLEANING
--------------------------------------------------------------------------------
- Data Integration: Consolidated and validated 6 source datasets:
  * Sales_Fact
  * Returns_Fact
  * Customer_Dim
  * Product_Dim
  * Date_Dim
  * Region_Dim

- Data Type & Date Normalization: Resolved field type inconsistencies across key 
  joins, formatted primary date parameters into standard short-date representations 
  (yyyy-MM-dd), and established robust temporal attributes for time intelligence.

- Calculated Contextual Attributes:
  * Profit: Calculated row-level net revenue within the fact table using:
    Profit = SalesAmount - Cost
  * Customer Full Name: Merged individual name fields (FirstName + LastName) to 
    enable clean customer-level aggregation.
  * ReturnFlag: Implemented cross-table lookup logic using LOOKUPVALUE to 
    dynamically map order return statuses from Returns_Fact back to corresponding 
    sales transactions while handling missing/null return contexts seamlessly.


3. DATA MODELING & STAR SCHEMA CONSTRUCTION
--------------------------------------------------------------------------------
- Established a clean Star Schema architecture with Sales_Fact at the center.

- Applied strict 1-to-Many single-direction filters between dimension lookup 
  tables (Customer_Dim, Product_Dim, Date_Dim, Region_Dim) and fact tables to 
  optimize DAX query performance.

- Linked Sales_Fact and Returns_Fact through a specialized 1-to-1 relationship 
  with bi-directional filter propagation to allow accurate cross-filtering 
  between sales and return records.


4. ADVANCED DAX MEASURES & ANALYTICS LIBRARY
--------------------------------------------------------------------------------
Organized all dynamic metrics inside a dedicated _Measures table, covering core 
business performance, filter evaluation contexts, and period-over-period growth:

A. Core Financials:
   - Total Sales
   - Total Cost
   - Total Profit
   - Return Rate = (Returned Quantity / Sold Quantity)
   - Average Sale per Transaction

B. Time Intelligence & Period Analysis:
   - YTD Sales: Year-to-Date revenue aggregation.
   - YoY Sales Growth: Year-over-Year percentage comparison.
   - MoM Sales Difference: Month-over-Month absolute change using DATEADD.
   - Running Total Sales: Cumulative sales tracking over continuous date contexts.

C. Advanced Filter & Segment Logic:
   - Sales All Regions: Demonstrates explicit filter override behavior using 
     CALCULATE and ALL across regional boundaries.
   - High Margin Sales & Sales Performance Category: Dynamic conditional 
     metrics filtering transactions based on profitability thresholds.


5. REPORT LAYOUT & VISUAL DESIGN
--------------------------------------------------------------------------------
Organized the reporting interface into an intuitive, modular structure designed 
for executive review:

- Executive KPI Header: High-level summary cards showing core metrics at a glance
  * Total Sales: $848.40K
  * Total Profit: $162.17K
  * Return Rate: 9.42%

- Focused Matrix Breakdown: Grouped data insights into 4 distinct Matrix tables:
  1. Financial & Sales Summary (Regional profitability & margin performance)
  2. Time Intelligence & Growth (Monthly execution, MoM change, and YTD)
  3. Product Category Analysis (Product margin slicing and return rates)
  4. Customer Segment & Context Analysis (Segment metrics and filter evaluations)
================================================================================