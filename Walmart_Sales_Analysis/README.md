# Walmart sales analysis

Which categories lead on invoice value, and does the ranking hold across branches? This MySQL case study explores product mix, branch performance and the timing of purchases.

[SQL queries](Quiries%20I%20Have%20Solved%20Through%20Out%20this%20Project.sql) · [Source CSV](WalmartSalesData.csv.csv) · [Analysis report](Wal_Mart%20Analysis%20Report_.pdf) · [Business questions](Questions%20Used%20To%20Analyse%20the%20Data%20Using%20SQL.txt)

## Findings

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


## Check the import

Compare the row count with the number of distinct invoice IDs. Both should be 1,000. For the most frequently purchased category, count invoices. For unit volume, sum `quantity`. The script's VAT field stores a tax amount, so averaging it answers a question about average tax paid per invoice.

---

**Amit Yadav** · [Portfolio](https://amityadav-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/yadavamit10x) · [GitHub](https://github.com/Amityadav10x)
