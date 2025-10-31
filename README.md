# **EMERALD-GLOBAL-ELECTRONICS-RETAILER-ANALYSIS**
This analysis tracks and evaluates Revenue, Profit, Profit Margin, and Delivery Performance across multiple regions to provide a comprehensive understanding of Emerald Global Electronics’ financial and operational efficiency. The metrics collectively highlight how effectively each region contributes to overall profitability, operational stability.

***

<img width="1000" height="750" alt="image" src="https://github.com/user-attachments/assets/bafc0ae9-6c5f-41f8-9f1a-ba45ba5e04de" />

***

## INTRODUCTION

Customer satisfaction, financial profitability, and operational efficiency are central to the success of Emerald Global Electronics. In today's data-driven world, comprehensive analytics can reveal what truly shapes business performance, from market segmentation and profitability to operational bottlenecks and seasonal revenue volatility. This project focuses on understanding how these key factors interact by analyzing a multi-table dataset containing information on global sales, profit margins, customer age groups, and order fulfillment status.
SQL Server Management Studio (SSMS) was used to extract, clean, and analyze the complex, multi-layered data, while Microsoft Excel provided a visual summary through dashboards and interactive components. The integration of both tools produced accurate, interpretable insights capable of guiding real-world decisions for strategic market diversification, margin optimization, and immediate operational improvements.
***

## Problem Statement
Many global electronics companies, including Emerald Global Electronics, operate with unjustified imbalances across market segments, profitability, and operational stability. Management often relies on generalized assumptions about high-volume markets and fails to acknowledge critical operational bottlenecks or hidden profit opportunities, leading to suboptimal resource allocation, missed sales potential, and unsustainable fulfillment processes.
This project aims to uncover measurable patterns behind these issues through structured analysis of global sales, operational, and customer data. Specifically, it seeks to:
Quantify the true financial cost of single-market reliance (US) versus the potential gains from scaling high-margin, low-volume markets (Australia).
Identify the root cause and severity of the 79% order fulfillment backlog to prioritize immediate operational restructuring.
Establish clear, data-driven targets for market diversification across international regions and underserved age demographics (Young Adults) to build a resilient and diversified revenue foundation.
***

## Project Objectives

The primary objectives for this strategic data analysis project are to:
1. Consolidate and Clean Data: Integrate multi-table data on global revenue, profit margins, customer demographics, and operational fulfillment status into a unified, analysis-ready dataset using SQL.
2. Evaluate Market & Profit Discrepancies: Examine the impact of variables such as country/market, profit margin (%), and revenue volume to determine the optimal profit-generating sales portfolio.
3. Analyze Demographic and Operational Influencers: Identify demographic trends influencing spending (e.g., the high revenue of the Senior segment) and quantify the exact impact of the 79% order fulfillment backlog on business stability.
4. Present Strategic Roadmap: Present key findings visually in Microsoft Excel to support clear, data-driven recommendations for operational crisis resolution, market diversification, and seasonal volatility mitigation.

---

## Business Questions
· Which products generate highest revenue and total profit across all stores
· Which country contribute the most to total revenue?
· Which Country has better profit margin?
· Which customer demography contribute revenue?
· What percentage of total orders were Delivered/pending?
· How does revenue vary by month?
The screecnshot below are the query for the business questions

<img width="1000" height="530" alt="image" src="https://github.com/user-attachments/assets/e957519d-96f9-453f-bcd7-21e0a1f2c145" />

<img width="1000" height="532" alt="image" src="https://github.com/user-attachments/assets/fb70f604-2f54-4084-95bd-827455118440" />


## Tools Used
Microsoft SQL Server (SSMS)
Microsoft Excel (PivotTables, Pivot Charts, slicers, and KPIs)

***
## DATA DESCRIPTION
The dataset contains five interrelated tables, each representing a specific entity in the Emerald Global Electronics
Data Source: Maven Analytics
Dataset: The dataset contains 5 tables which are; Exchange rate, Products, sales, Stores and accounts.
### Customers
· Customer Key
· Name
· Gender
· City
· State
· State Code
· Zip code
· Country
· Continents
· Birthday
### Exchange Rate:
· Date
· Currency
· Exchange
### Products
· Product key
· Brand
· Colour
· Unit cost USD
· Unit price USD
· Subcategory key
· Subcategory
· Category
### Sales
· Order No.
· Line item
· Order Date
· Delivery Date
· Customer Key
· Store key
· Product key
· Quantity
· Currency code
### Stores
· Store key
· Country
· State
· Square meter
· Date
***

## PHASE ONE: DATA COLLECTION
The data was sourced from Maven analytics which contained detailed information on Customers, Sales, Stores, Products and Exchange rate. These tables were imported into MySQL workbench for analysis.
## PHASE TWO: Data CLEANING
Before analysis, extensive data cleaning was performed using SQL queries to ensure data accuracy and consistency across all related tables. The dataset came with five tables; Customers, Sales, Stores, Products and Exchange rate. During the pre-processing, I removed duplicates and blanks using SQL functions.
I duplicated each table to preserve data integrity by creating a staged table using this query code;
Data quality checks were completed exclusively in SQL Server.
Duplicate Detection:
A ROW NUMBER () function grouped by Customer key and Product key confirmed that no duplicates existed.
***

## Fixing Date Format
The birthday column was converted from Varchar to DATE using:
Alter table customers drop column Birthay_raw
Alter table customers add Birthday_raw varchar (50)
Update Customers
set Birthday_raw = Birthday
After converting to from varchar to Date format, I noticed is still in MM/DD/YY, so it was converted to DD/MM/YYY using:
Update Customers
set Birthday= convert(varchar(10),TRY_CONVERT(date,birthday,103),23)
Where TRY_CONVERT(date,birthday,103) is not null
Cleaning the inconsistent casing or Space
The inconsistent casing/Space was managed using:
Update Customers
Set Name = trim(upper(name))
Update Customers
set city = trim(city)
Getting Customer's Age
The customer's name was extracted using:
Select name,Birthday,
year(getdate())-year(Birthday) Age
From customers
Outlier Checks:
MIN(), MAX(), and AVG() confirmed all ratings within range (0–2). No anomalies were detected.
Data Integration:
All tables were joined on excel using "Index match". This structure simplified complex and ensured consistency.
## PHASE THREE: EXPLORATORY ANALYSIS (MySQL and Excel)
In this stage, Key performance indicators such as total_ revenue, order fulfilment rate, average sales cycle, etc., were identified and extracted answer and queries were used to answer the business questions. After which, I connected the database through ODBC connector so as to import the cleaned tables to Excel. After the export to Excel, power query was used to merge the four tables together and using pivot tables to summarize the dataset, the key performance indicators were extracted and the business questions were answered.
***

## VISUALIZATION

See link for the Interactive Dashboard: https://docs.google.com/videos/d/1ktAnOF45IcivRQOP6ZA66hmkq_U_EFmbIVBogfYgo3g/edit?usp=sharing

<img width="1000" height="440" alt="image" src="https://github.com/user-attachments/assets/6c510856-7db6-4ace-a163-5d66313faf69" />

To facilitate clearer interpretation and more effective decision making, the cleaned and analyzed data was transformed into an interactive Excel dashboard. This dashboard was developed using a combination of Pivot Tables, Pivot Charts, Slicers, and dynamic formulas, enabling a visually engaging and user-friendly representation of key performance indicators (KPIs) and essential sales metrics.
The dashboard provides a comprehensive overview of sales performance, highlighting areas such as revenue drivers, sales optimization opportunities, and individual region performance. By consolidating these insights into an interactive format, the dashboard allows users to easily identify patterns, trends, and anomalies across various dimensions of the sales process supporting data driven analysis and strategic decision making.
## The main features of this dashboard include;
· KPI cards summarizing metrics
· Charts showing product performance, region performance, month trends, customer demography and products performance.
· Slicers for interactivity and easy filtering to explore the data better.
This dashboard enables stakeholders to monitor performance, identify trends, and make informed strategic decisions.
***

## KEY INSIGHTS

<img width="925" height="587" alt="image" src="https://github.com/user-attachments/assets/88f79912-5311-4af7-8da6-285a587ac364" />

The United States is the dominant market for Emerald Global Electronics, generating $29.87M, which is more than 4 times the revenue of the second-highest market, the United Kingdom ($7.08M). Germany ($5.41M) and Canada ($4.72M) follow, while Australia contributes the least ($2.71M).
This indicates a heavy reliance on the US market, highlighting an opportunity to diversify revenue streams by focusing on growth in other countries, particularly Australia and Canada. Additionally, marketing and operational strategies in high-performing markets like the US could be further optimized to maintain and expand revenue.


<img width="790" height="418" alt="image" src="https://github.com/user-attachments/assets/afa91b73-42ac-4033-ada7-252b4620fda9" />

The top five countries all achieved profit margins above 58%, showing consistent profitability across key markets. Australia leads marginally with 58.98%, less than 1% higher than other top performers.
The notably low performance of 58.33% venues could indicate limited menu diversity or less emphasis on customer experience

<img width="860" height="519" alt="image" src="https://github.com/user-attachments/assets/39964f99-5c65-4461-9950-d5e758cae5ab" />

Among the top five products analyzed, WWI Desktop stands out as the highest revenue-generating and most profitable product, with a total revenue of approximately $505,000 and a corresponding profit of about $338,000. This indicates that the product not only drives significant sales volume but also maintains a strong profit margin, reflecting its market competitiveness and customer preference.
The remaining four products primarily from the Adventure Work line also demonstrated commendable performance in both revenue and profit metrics, though they trailed behind WWI Desktop. Their steady contributions suggest that the company has a well-diversified product portfolio, with multiple offerings contributing meaningfully to overall profitability.

<img width="742" height="445" alt="image" src="https://github.com/user-attachments/assets/418d1e9e-6a69-44ff-8a6c-2e4c7c4a2130" />

The analysis of customer age demographics reveals that Senior customers are the most valuable segment for Emerald Global Electronics, contributing the highest total revenue of $20.59 million. This suggests that this age group likely exhibits higher purchasing power, greater brand loyalty, or a preference for premium products within the company's catalogue.
Adult and Mid-Aged customers followed closely, generating $12.33 million and $12.30 million, respectively. The negligible difference between these two categories indicates a balanced purchasing trend among both groups, reflecting a consistent demand pattern across middle-aged demographics.
Although Young Adults contributed comparatively less $10.54 million in total revenue this segment still represents a significant portion of the company's sales. Their growing technological adoption and potential for long-term customer retention make them a strategic target for future marketing efforts.
Overall, this distribution suggests that while Senior customers are currently the primary revenue drivers, Adults and Young Adults present strong opportunities for future growth through tailored marketing campaigns, product personalization, and loyalty programs.


<img width="843" height="495" alt="image" src="https://github.com/user-attachments/assets/47c1647a-84ab-4808-ac8e-0f739d37f844" />

The monthly revenue analysis shows notable fluctuations in sales performance throughout the year, highlighting clear seasonal patterns in customer purchasing behavior.
February recorded the highest total revenue of $7.84 million, followed closely by December ($7.50 million). These peaks are likely driven by holiday and promotional sales periods, during which consumer spending typically increases. The elevated performance in these months reflects the company's ability to capitalize on seasonal demand surges.
Conversely, April experienced the lowest revenue at $0.61 million, suggesting a post-holiday slowdown or potential inefficiencies in marketing and promotional strategies during that period.
Overall, the data indicates a strong correlation between seasonality and sales volume, emphasizing the importance of strategic sales planning. Emerald Global Electronics could benefit from implementing targeted promotions and stock optimization strategies during high-demand periods while developing initiatives to stimulate sales in traditionally slower months.

<img width="673" height="433" alt="image" src="https://github.com/user-attachments/assets/7f68ecb1-723a-49f2-b88a-38b58a98d44d" />

The analysis of order status reveals a significant imbalance between pending and delivered orders. Out of the total orders analyzed, 49,719 orders (79%) remain pending, while only 13,165 orders (21%) have been successfully delivered.
This disproportionately high rate of pending orders indicates potential challenges within the company's order fulfillment process, possibly linked to supply chain inefficiencies, inventory management issues, or delays in logistics coordination.
Such a trend could negatively impact customer satisfaction, brand reputation, and cash flow stability, as prolonged pending orders may lead to cancellations or reduced repeat purchases.
Addressing this concern would require streamlining operational workflows such as optimizing inventory control, strengthening supplier partnerships, and enhancing tracking systems to improve delivery efficiency and reduce the backlog of pending orders.

***

## LIMITATION OF THE ANALYSIS
Customer behavior metrics (e.g., repeat purchases and feedback) were not included
 This limitation restricts the ability to gain deeper insights into customer loyalty, satisfaction, and lifetime value, which are crucial for understanding long-term business growth.

· Return or refund data were not captured
 The absence of this data makes it difficult to accurately assess true net revenue and customer satisfaction levels, as returned or refunded products could significantly alter profitability figures.
· High volume of pending orders
 The large number of unfulfilled orders suggests either incomplete data updates or possible operational inefficiencies within the order fulfillment process. This reduces the reliability of delivery-related performance insights.

***

## RECOMMENDATION
· Enhance logistics and order management systems
 Streamline the supply chain to reduce the high volume of pending orders and ensure timely deliveries. This may involve improving coordination between warehouses, suppliers, and distribution channels.
· Increase investment in high-performing regions and markets
 Allocate more marketing and operational resources to countries and regions that consistently generate high revenue and profit margins to further maximize returns and market dominance.
· Adopt automation and strengthen vendor partnerships
 Implement automated processes or collaborate with reliable logistics vendors to improve delivery efficiency, accuracy, and customer satisfaction.
· Leverage trend monitoring for demand forecasting
 Continuously analyze monthly sales trends to forecast demand, plan promotional strategies, and optimize inventory management throughout the year.

 ***

 ## CONCLUSION
Emerald Global Electronics demonstrates a strong revenue base but faces notable operational and strategic challenges that could impact long-term growth and stability.
· Revenue–Efficiency Imbalance:
 Despite strong sales performance, the company exhibits a significant gap between revenue generation and delivery efficiency, indicating underlying logistical or operational constraints.
· Financial Reliance on a Single Market:
 The United States contributes the largest portion of total revenue ($29.87M), yet it is not the most profitable market. This over-reliance increases financial vulnerability and underscores the need for regional diversification.
· Critical Operational Backlog:
 A 79% pending order rate represents an urgent fulfillment challenge, posing risks to customer satisfaction, brand reputation, and sustained revenue performance across all regions.
· Untapped Market Segment:
 While the Senior customer segment drives the highest revenue ($20.59M), the Young Adult demographic remains underdeveloped, revealing an opportunity for targeted marketing and product repositioning.
· Seasonal Revenue Volatility:
 Revenue exhibits extreme fluctuations, with a sharp decline between March and April (down by 79%), followed by strong peaks during December and February, suggesting high seasonal dependence and potential cash flow instability.








