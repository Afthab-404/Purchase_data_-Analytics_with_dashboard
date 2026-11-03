Excel dashboard analyzing bike purchasing behavior across income, age, gender, and commute distance using data cleaning, PivotTable-style summaries, charts, KPIs, and customer segmentation.
Project Overview
This project explores customer bike-purchasing behavior using a dataset of 1,000 customer records. The goal is to understand how income, age group, gender, and commute distance relate to whether a customer purchases a bike.

Business Questions
1. Does customer income relate to bike purchasing?
2. Which age groups have higher bike purchase rates?
3. How do purchase rates compare by gender?
4. How does commute distance relate to bike purchasing?

Project Workflow
1. Understand the Dataset
Reviewed the customer attributes and the bike purchase outcome.
2. Define the Analysis
Selected income, age brackets, gender, and commute distance as the main comparison dimensions.
3. Clean and Prepare Data
- Converted income values from currency-formatted text into numeric values.
- Recalculated age brackets: Adolescent (under 31), Middle Age (31–54), and Old (55+).
- Organized the data as a filterable Excel table.
4. Build Summary Tables
For each analysis dimension, calculated:
- Number of customers who purchased a bike
- Number of customers who did not purchase a bike
- Total number of customers
- Purchase rate = Yes purchases / Total customers
Income was grouped into five bands to support comparison.
5. Visualize the Results
Created four column charts showing bike purchases by:
- Income group
- Age group
- Gender
- Commute distance
6. Build the Dashboard
Created KPI cards for total customers, bike purchases, non-purchases, and overall purchase rate. Arranged the four charts into a single dashboard sheet.
7. Filtering
The workbook provides Excel table filters on the cleaned dataset. Native Excel PivotTable slicers have not yet been added, and the summary tables are pivot-style aggregates rather than native PivotTable objects.
Key Findings
Metric	Result
Total customers	1,000
Purchased a bike	481
Did not purchase	519
Overall purchase rate	48.1%


- Income: The $30K–$60K group had a 53.2% purchase rate, compared with 40.1% among customers earning $30K or less.
- Age: Middle Age customers had a 54.6% purchase rate, compared with 35.5% for Adolescents and 31.2% for Old customers.
- Gender: Female customers had a 48.9% purchase rate versus 47.4% for Male customers, a relatively small difference.
- Commute distance: The 2–5 Miles group had the highest observed purchase rate (58.6%), while the 10+ Miles group had the lowest (29.7%).
These are descriptive associations, not proof that any customer attribute causes a purchase.
Workbook Structure
Worksheet	Contents
Dashboard	KPI cards and four charts
Cleaned Dataset	Prepared customer data with table filters
Pivot Tables	Pivot-style purchase summaries and rates
Analysis Guide	Steps, methods, and interpretation notes


How to Use
1. Download or clone this repository.
2. Open Bike_Purchase_Analysis_Dashboard.xlsx in Microsoft Excel.
3. Review the Dashboard sheet for headline metrics and charts.
4. Use Pivot Tables to compare category-level counts and purchase rates.
5. Use filters in Cleaned Dataset to inspect customer segments.
6. To extend the project, create native Excel PivotTables and connect slicers to them through PivotTable Analyze > Insert Slicer and Report Connections.
Business Recommendations
- Explore the middle-age segment further because it has a higher observed purchase rate.
- Test campaigns targeted at customers commuting 2–5 miles.
- Compare income groups while accounting for segment size.
- Validate these patterns with additional data before making causal or budget-allocation decisions.
Future Improvements
- Add native PivotTables and connected slicers for an interactive dashboard.
- Add charts comparing purchase rates, not just counts.
- Include region, occupation, and education segmentation.
- Refresh the dashboard with new customer data.
Project Files
- Bike_Purchase_Analysis_Dashboard.xlsx — completed analysis workbook
- README.md — project documentation
Conclusion
This project demonstrates an end-to-end Excel analytics workflow: data preparation, customer segmentation, summary calculations, KPI reporting, visualization, and business interpretation.
