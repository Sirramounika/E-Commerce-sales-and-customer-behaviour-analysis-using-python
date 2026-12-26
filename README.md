# E-Commerce Sales and Customer Behaviour Analysis Using Python

## Project Overview

This project focuses on analysing e-commerce sales data to understand sales performance, customer purchasing behaviour, product demand, and sales trends using Python.

The analysis was performed using Python and its data analysis libraries.

## Dataset Information

- **Dataset:** Online Retail
- **Source:** UCI Machine Learning Repository
- **Period:** December 2010 – December 2011
- **Dataset Type:** Real-world retail transaction data
- **Dataset Link:** https://archive.ics.uci.edu/dataset/352/online+retail

- **Note:** Download the dataset and place the CSV file in the same folder as the Jupyter Notebook before running the analysis.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Analysis Questions

1. Which products generate the highest sales revenue?
2. Which countries contribute the most revenue?
3. What are the monthly and weekly sales trends?
4. Which products have the highest quantity sold?
5. What is the Average Order Value (AOV)?
6. Who are the most valuable customers?
7. Are there any unusual transactions or outliers?
8. What percentage of transactions were cancelled?
9. Which products show increasing or declining demand?
10. Is there a relationship between product price and quantity purchased?

## Project Findings

**Q1. Highest Sales by Product**
- Identified the top 10 products based on sales revenue.
- DOTCOM POSTAGE generated the highest sales revenue.

**Q2. Revenue by Country**
- The United Kingdom generated the highest revenue.
- The Netherlands, EIRE, Germany, and France were also among the top revenue-generating countries.

**Q3. Monthly and Weekly Sales Trends**
- Monthly sales revenue fluctuated throughout the year.
- November 2011 recorded the highest monthly revenue.
- Weekly sales revenue also fluctuated, with Week 50 recording the highest and Week 21 the lowest sales in the analysis.
- The highest weekly revenue was 380,408 during 14–20 November 2011.
- The lowest weekly revenue was 84,383 during 25 April–1 May 2011.

**Q4. Highest Quantity Sold by Product**
- Identified the top 10 products based on total quantity sold.
- WORLD WAR 2 GLIDERS ASSTD DESIGNS recorded the highest quantity sold, with 53,847 units.

**Q5. Average Order Value**
- The average order value was approximately 482.44 per invoice.

**Q6. Most Valuable Customers**
- Identified the top 10 customers based on their total purchase value.
- Customer spending varied across the dataset.

**Q7. Outlier Detection**
- Used boxplots to identify unusual values in Quantity and UnitPrice.
- Visualised potential outliers in the transaction data.

**Q8. Cancellation Percentage**
- Calculated the percentage of cancelled invoices.
- Approximately 15% of unique invoices were cancelled.

**Q9. Product Demand**
- Analysed monthly product demand to observe changes in purchasing patterns.
- Compared product quantities across months.

**Q10. Price and Quantity Relationship**
- Calculated the correlation between UnitPrice and Quantity.
- The correlation was approximately -0.0012, indicating almost no linear relationship between these two variables in the analysed data.

## Business Recommendations

1. **Manage Popular Products:** Maintain sufficient stock of products with high sales quantities.
2. **Improve Low-Performing Products:** Consider promotions and discounts to improve demand.
3. **Focus on Major Markets:** Continue focusing on the UK market while exploring opportunities in other countries.
4. **Understand Customer Behaviour:** Identify valuable customers and offer suitable loyalty rewards.
5. **Monitor Sales Trends:** Use monthly and weekly sales patterns to plan inventory and marketing activities.
6. **Reduce Cancellations:** Investigate cancellation reasons and improve the ordering process.

## Conclusion

This project helped analyse e-commerce sales data and identify patterns in product sales, customer purchasing behaviour, and revenue trends. The analysis provides useful insights that can support better business decisions.

## Dataset Source

UCI Machine Learning Repository – Online Retail Dataset

https://archive.ics.uci.edu/dataset/352/online+retail



