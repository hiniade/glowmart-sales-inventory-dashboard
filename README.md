 GlowMart Nigeria Ltd – Sales & Inventory Intelligence Dashboard

 Project Overview

This project was developed as part of the SkillAhead Data Analytics Challenge 2026.

The objective was to resolve a business conflict between the Sales and Inventory departments of GlowMart Nigeria Ltd using datadriven insights and business intelligence.

The analysis covers sales transactions, customer behaviour, product performance, profitability, and inventory allocation across five Nigerian cities between 2022 and 2024.



 Business Problem

GlowMart management faced conflicting views regarding declining sales performance.

* The Sales Manager claimed that inventory shortages were causing lost sales.
* The Inventory Manager argued that stock allocation was based on available forecasts and historical demand.

Management required a single dashboard capable of identifying:

* Revenue performance
* Citylevel demand patterns
* Brand performance
* Profitability
* Customer loyalty
* Inventory allocation opportunities



 Dataset

The project uses four related tables:

 Fact Table

* Sales

 Dimension Tables

* Customers
* Products
* Date

Data Coverage:

* 15,000 Transactions
* 500 Customers
* 90 Products
* 4 Brands
* 5 Cities
* Period: 2022–2024



 Data Model

A Star Schema model was implemented using:

* Sales[CustomerID] → Customers[CustomerID]
* Sales[ProductID] → Products[ProductID]
* Sales[OrderDate] → Date[Date]



 KPIs Implemented

* Total Revenue
* Gross Profit
* Gross Profit Margin %
* Total Transactions
* Average Order Value (AOV)
* Total Units Sold
* Revenue by City
* Revenue by Brand
* Total Discount Amount
* YearoverYear Revenue Growth %
* Transactions per Customer
* Revenue per Customer



 Dashboard Pages

 Executive Overview

Provides a highlevel summary of business performance.

 City Performance & Demand Dashboard

Analyzes demand, supply allocation, and geographic revenue performance.

 Customer Value & Loyalty Dashboard

Measures customer retention, spending behaviour, and loyalty trends.

 Profitability Dashboard

Evaluates profitability, margins, discount impact, and brand performance.

 Strategic Recommendation Center

Provides datadriven recommendations for inventory allocation and business growth.



 Key Findings

* Abuja exhibited signs of undersupply and potential lost revenue.
* Kano showed evidence of overallocation relative to demand.
* Port Harcourt consistently delivered strong sales performance.
* Customer engagement remained healthy with strong repeat purchasing behaviour.
* Brand profitability varied significantly across locations.



 Tools Used

* Microsoft Power BI Desktop
* DAX
* Power Query
* Excel


 Business Recommendations

1. Increase inventory allocation in undersupplied cities.
2. Reduce inventory exposure in oversupplied regions.
3. Adopt demanddriven inventory planning.
4. Monitor city performance monthly using demand and growth indicators.
5. Prioritize highperforming brands while managing concentration risk.
