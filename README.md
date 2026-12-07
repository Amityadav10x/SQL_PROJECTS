# SQL Analysis Portfolio

A collection of SQL case studies on retail sales, vehicle listings, customer churn and road safety. Start with the Walmart analysis for a dataset, table definition, feature engineering and business queries in one project. Use Cars24 to review window functions and Superstore to review sales and profitability queries.

| Case study | Question | Files |
| --- | --- | --- |
| Walmart sales | Which product lines generate the highest invoiced totals, and how does performance vary by branch and time? | [SQL](Walmart_Sales_Analysis/Quiries%20I%20Have%20Solved%20Through%20Out%20this%20Project.sql) · [CSV](Walmart_Sales_Analysis/WalmartSalesData.csv.csv) · [Report](Walmart_Sales_Analysis/Wal_Mart%20Analysis%20Report_.pdf) |
| Cars24 | How do used-car listings and prices vary by brand, geography and vehicle characteristics? | [Overview](Cars_24%20Data%20Analysis/Readme.md) · [SQL](Cars_24%20Data%20Analysis/Cars_24_Data_Analysis.sql) · [CSV](Cars_24%20Data%20Analysis/cars24%20DataSet.csv) |
| Superstore | How do sales and profit vary across products, customers and locations? | [Overview](Super_Store_Data_Analysis/Super_Store_Data_Analysis.md) · [SQL](Super_Store_Data_Analysis/SuperStore_DataSet_Analysis.sql) · [CSV](Super_Store_Data_Analysis/Superstore_Dataset.csv) |
| Adidas sales | How do sales volume and operating profit differ by product, geography and sales method? | [Overview](Adidas%20Sales%20Analysis/Readme.md) · [SQL](Adidas%20Sales%20Analysis/Adidas%20Sales%20Analysis.sql) · [CSV](Adidas%20Sales%20Analysis/Adidas%20DataSet.csv) |
| Customer churn | How does recorded churn vary across banking customer segments? | [SQL](Customer_Churn_Analysis/Bank_Customer_Churn_Analysis.sql) · [CSV](Customer_Churn_Analysis/Bank_churn.csv) |
| Road safety | How do accident counts, severity and casualties vary across locations and driving conditions? | [Overview](Road%20Accidents%20Analysis/Readme.md) · [SQL](Road%20Accidents%20Analysis/Road%20Accidents%20Analysis.sql) · [Dataset archive](Road%20Accidents%20Analysis/Road_Accident_Dataset.zip) |

[Open the Walmart walkthrough](Walmart_Sales_Analysis/README.md)

## Walmart sales example

The included CSV has **1,000 rows and 1,000 distinct invoice IDs**. Summing the tax-inclusive `Total` column by product line puts **Food and beverages** first at **56,144.844**, followed by **Sports and travel** at **55,122.8265**. The difference is about **1.9%** of the second category's total. This comparison is a starting point for checking whether the lead holds across branches. The invoice total measures sales value including tax. A profitability comparison requires a separate margin or income measure.

## Run the Walmart example in MySQL

1. Download the SQL and CSV from the table above. Run the database creation statement and select `salesDataWalmart` as the active schema. Run the `CREATE TABLE` statement.
2. Import the CSV into `sales` before running the feature-engineering statements. Map headers such as `Invoice ID` to `invoice_id`, `Product line` to `product_line`, `Tax 5%` to `VAT`, `Payment` to `payment_method`, and `Date` to the script’s `data` column. Parse the source dates and times during import.
3. Run the sections that add and populate the day, month and time-of-day fields once per fresh table. Then run the analysis queries individually. The exploratory month-name preview references `date`. Use `data` to match the supplied table definition. To check the example result, run the following query.

```sql
SELECT
    product_line,
    SUM(total) AS total_including_tax
FROM sales
GROUP BY product_line
ORDER BY total_including_tax DESC;
```

## Run the other case studies

Import each case study's input independently and map the table and column names to its script. Scripts such as Adidas and Road Accidents use SQL Server-style names. Review statements and schema assumptions before execution. The repository contains exploratory SQL for multiple case studies, with project-specific setup and dataset documentation where supplied.

---

**Amit Yadav** · [Portfolio](https://amityadav-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/yadavamit10x) · [GitHub](https://github.com/Amityadav10x)
