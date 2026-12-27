# Sales_analysis
From Raw Transactions to Business Insights  An end-to-end SQL analysis project using 650,000 rows of synthetic retail transaction data to solve 40 practical business questions using MySQL.  The project focuses on extracting meaningful business insights through SQL queries, aggregation, conditional logic, and advanced analytical techniques.
# SQL Sales Analysis | MySQL Portfolio Project

## From Raw Transactions to Business Insights

An end-to-end MySQL sales analysis project using **650,000 rows of synthetic retail transaction data** and **40 practical business questions**. The analysis explores sales performance, customer behavior, product performance, geography, payment methods, discounts, and order statuses.

> **Dataset note:** The PDF describes a synthetic dataset with 650,000 rows. Add the actual CSV file separately if you have permission to share it. The SQL scripts below assume a table named `transactions` with the columns listed in the dataset section.

## Project Overview

- **Database:** MySQL
- **Table:** `transactions`
- **Dataset size:** 650,000 rows (synthetic)
- **Business questions solved:** 40
- **Main SQL topics:** Aggregation, `GROUP BY`, `HAVING`, `LIMIT`, `OFFSET`, `CASE`, subqueries, CTEs, and window functions.

## Dataset Dictionary

| Column | Description |
|---|---|
| `Order_ID` | Unique order identifier |
| `Customer_ID` | Customer identifier |
| `Gender` | Customer gender |
| `Age` | Customer age |
| `Division` | Geographical division |
| `District` | Geographical district |
| `Category` | Product category |
| `Product` | Product name |
| `Quantity` | Units purchased |
| `Unit_Price` | Price per unit |
| `Discount_Pct` | Discount percentage; some values are NULL |
| `Sales_Amount` | Sales value after discount |
| `Payment_Method` | Payment method, e.g. Cash, Card, bKash, Nagad |
| `Order_Status` | Delivered, Pending, Cancelled, Returned |

## SQL Questions & Solutions

All questions and SQL solutions from the 40-query analysis are documented below. Run them against the `transactions` table.

### Section 1 — Aggregation & GROUP BY (Q1–Q9)

#### Q1. Find the total sales for each category.

```sql
SELECT
    Category,
    SUM(Sales_Amount) AS total_sales
FROM transactions
GROUP BY Category
ORDER BY total_sales DESC;
```

#### Q2. Find the order count in each district.

```sql
SELECT
    District,
    COUNT(Order_ID) AS total_orders
FROM transactions
GROUP BY District
ORDER BY total_orders DESC;
```

#### Q3. Calculate revenue, quantity sold, and average price for each product.

```sql
SELECT
    Product,
    SUM(Sales_Amount) AS total_revenue,
    SUM(Quantity) AS total_quantity,
    ROUND(AVG(Unit_Price), 2) AS avg_price
FROM transactions
GROUP BY Product
ORDER BY total_revenue DESC;
```

#### Q4. Find the number of unique customers in each division.

```sql
SELECT
    Division,
    COUNT(DISTINCT Customer_ID) AS customers
FROM transactions
GROUP BY Division
ORDER BY customers DESC;
```

#### Q5. Calculate the average discount percentage for each category, excluding NULL values.

```sql
SELECT
    Category,
    ROUND(AVG(Discount_Pct), 2) AS avg_discount
FROM transactions
WHERE Discount_Pct IS NOT NULL
GROUP BY Category
ORDER BY avg_discount DESC;
```

#### Q6. Calculate total sales for each payment method.

```sql
SELECT
    Payment_Method,
    SUM(Sales_Amount) AS total_revenue
FROM transactions
GROUP BY Payment_Method
ORDER BY total_revenue DESC;
```

#### Q7. Count orders by status in each district.

```sql
SELECT
    District,
    Order_Status,
    COUNT(Order_ID) AS orders
FROM transactions
GROUP BY District, Order_Status
ORDER BY District, orders DESC;
```

#### Q8. Calculate the quantity sold by gender and category.

```sql
SELECT
    Gender,
    Category,
    SUM(Quantity) AS total_quantity
FROM transactions
GROUP BY Gender, Category
ORDER BY Category, total_quantity DESC;
```

#### Q9. Find the average customer age per division.

```sql
SELECT
    Division,
    ROUND(AVG(Age), 0) AS avg_age
FROM transactions
GROUP BY Division;
```

### Section 2 — GROUP BY & HAVING (Q10–Q17)

#### Q10. Find categories with total sales greater than 100,000,000.

```sql
SELECT
    Category,
    SUM(Sales_Amount) AS total_revenue
FROM transactions
GROUP BY Category
HAVING SUM(Sales_Amount) > 100000000;
```

#### Q11. Find districts with at least 50,000 orders.

```sql
SELECT
    District,
    COUNT(Order_ID) AS total_orders
FROM transactions
GROUP BY District
HAVING COUNT(Order_ID) >= 50000
ORDER BY total_orders DESC;
```

#### Q12. Find categories that have more than 3 distinct products.

```sql
SELECT
    Category,
    COUNT(DISTINCT Product) AS unique_products
FROM transactions
GROUP BY Category
HAVING COUNT(DISTINCT Product) > 3;
```

#### Q13. Find payment methods with an average sale greater than 5,000.

```sql
SELECT
    Payment_Method,
    ROUND(AVG(Sales_Amount), 2) AS avg_sales
FROM transactions
GROUP BY Payment_Method
HAVING AVG(Sales_Amount) > 5000;
```

#### Q14. Find districts with at least 100,000 units sold.

```sql
SELECT
    District,
    SUM(Quantity) AS quantity_sold
FROM transactions
GROUP BY District
HAVING SUM(Quantity) >= 100000
ORDER BY quantity_sold DESC;
```

#### Q15. Find customers who have placed more than 10 orders.

```sql
SELECT
    Customer_ID,
    COUNT(Order_ID) AS total_orders
FROM transactions
GROUP BY Customer_ID
HAVING COUNT(Order_ID) > 10
ORDER BY total_orders DESC;
```

#### Q16. Find categories with an average discount greater than 5.5%.

```sql
SELECT
    Category,
    ROUND(AVG(Discount_Pct), 2) AS avg_discount
FROM transactions
GROUP BY Category
HAVING AVG(Discount_Pct) > 5.5;
```

#### Q17. Find division-district combinations with sales above 300,000,000.

```sql
SELECT
    Division,
    District,
    SUM(Sales_Amount) AS total_sales
FROM transactions
GROUP BY Division, District
HAVING SUM(Sales_Amount) > 300000000
ORDER BY Division, total_sales DESC;
```

### Section 3 — ORDER BY, LIMIT & OFFSET (Q18–Q23)

#### Q18. Find the top 5 districts by sales.

```sql
SELECT
    District,
    SUM(Sales_Amount) AS total_sales
FROM transactions
GROUP BY District
ORDER BY total_sales DESC
LIMIT 5;
```

#### Q19. Find the 10 products with the highest quantity sold.

```sql
SELECT
    Product,
    SUM(Quantity) AS quantity_sold
FROM transactions
GROUP BY Product
ORDER BY quantity_sold DESC
LIMIT 10;
```

#### Q20. Find the top 5 customers by purchase value, including their order counts.

```sql
SELECT
    Customer_ID,
    COUNT(Order_ID) AS total_orders,
    SUM(Sales_Amount) AS total_sales
FROM transactions
GROUP BY Customer_ID
ORDER BY total_sales DESC
LIMIT 5;
```

#### Q21. Find the 3 payment methods with the lowest average sale.

```sql
SELECT
    Payment_Method,
    ROUND(AVG(Sales_Amount), 2) AS avg_sales
FROM transactions
GROUP BY Payment_Method
ORDER BY avg_sales ASC
LIMIT 3;
```

#### Q22. Find districts ranked 6–10 by unique customer count.

```sql
SELECT
    District,
    COUNT(DISTINCT Customer_ID) AS customers
FROM transactions
GROUP BY District
ORDER BY customers DESC
LIMIT 5 OFFSET 5;
```

#### Q23. Find products ranked 11–20 by sales.

```sql
SELECT
    Product,
    SUM(Sales_Amount) AS total_sales
FROM transactions
GROUP BY Product
ORDER BY total_sales DESC
LIMIT 10 OFFSET 10;
```

### Section 4 — CASE Statements & Conditional Aggregation (Q25–Q36)


#### Q25. Count completed, pending, and cancelled orders for each division.

```sql
SELECT
    Division,
    SUM(CASE WHEN Order_Status = 'Delivered'
             THEN 1 ELSE 0 END) AS completed,
    SUM(CASE WHEN Order_Status = 'Pending'
             THEN 1 ELSE 0 END) AS pending,
    SUM(CASE WHEN Order_Status = 'Cancelled'
             THEN 1 ELSE 0 END) AS cancelled
FROM transactions
GROUP BY Division;
```

#### Q26. Compare completed and cancelled sales by district.

```sql
SELECT
    District,
    SUM(CASE WHEN Order_Status = 'Delivered'
             THEN Sales_Amount ELSE 0 END) AS completed_sales,
    SUM(CASE WHEN Order_Status = 'Cancelled'
             THEN Sales_Amount ELSE 0 END) AS cancelled_sales
FROM transactions
GROUP BY District
ORDER BY completed_sales DESC;
```

#### Q27. Calculate sales by payment method and gender.

```sql
SELECT
    Payment_Method,
    SUM(CASE WHEN Gender = 'Male'
             THEN Sales_Amount ELSE 0 END) AS male_sales,
    SUM(CASE WHEN Gender = 'Female'
             THEN Sales_Amount ELSE 0 END) AS female_sales
FROM transactions
GROUP BY Payment_Method;
```

#### Q28. Calculate quantity sold by age group and division.

```sql
SELECT
    Division,
    CASE
        WHEN Age < 25 THEN 'Under 25'
        WHEN Age <= 40 THEN '25-40'
        ELSE 'Above 40'
    END AS age_group,
    SUM(Quantity) AS quantity_sold
FROM transactions
GROUP BY Division, age_group
ORDER BY Division, age_group;
```

#### Q29. Show delivered, cancelled, and returned order counts by district, keeping districts with at least 5 completed orders.

```sql
SELECT
    District,
    SUM(CASE WHEN Order_Status = 'Delivered'
             THEN 1 ELSE 0 END) AS completed,
    SUM(CASE WHEN Order_Status = 'Cancelled'
             THEN 1 ELSE 0 END) AS cancelled,
    SUM(CASE WHEN Order_Status = 'Returned'
             THEN 1 ELSE 0 END) AS returned
FROM transactions
GROUP BY District
HAVING SUM(CASE WHEN Order_Status = 'Delivered'
                THEN 1 ELSE 0 END) >= 5;
```

#### Q30. Find categories with completed sales greater than 150,000.

```sql
SELECT
    Category,
    SUM(CASE WHEN Order_Status = 'Delivered'
             THEN Sales_Amount ELSE 0 END) AS completed_sales
FROM transactions
GROUP BY Category
HAVING SUM(CASE WHEN Order_Status = 'Delivered'
                THEN Sales_Amount ELSE 0 END) > 150000;
```

#### Q31. Calculate the percentage of orders completed per division.

```sql
SELECT
    Division,
    ROUND(
        SUM(CASE WHEN Order_Status = 'Delivered'
                 THEN 1 ELSE 0 END) * 100.0 / COUNT(*),
        2
    ) AS completed_pct
FROM transactions
GROUP BY Division
ORDER BY completed_pct DESC;
```

#### Q32. Calculate revenue by discount band, excluding NULL discount values.

```sql
SELECT
    CASE
        WHEN Discount_Pct = 0 THEN 'No discount'
        WHEN Discount_Pct <= 8 THEN '1-8%'
        WHEN Discount_Pct <= 15 THEN '9-15%'
        ELSE 'Above 15%'
    END AS discount_band,
    SUM(Sales_Amount) AS total_revenue
FROM transactions
WHERE Discount_Pct IS NOT NULL
GROUP BY discount_band
ORDER BY total_revenue DESC;
```

#### Q33. Find the top 10 customers by returned sales, with returned orders and completed sales.

```sql
SELECT
    Customer_ID,
    SUM(CASE WHEN Order_Status = 'Returned'
             THEN 1 ELSE 0 END) AS returned_orders,
    SUM(CASE WHEN Order_Status = 'Returned'
             THEN Sales_Amount ELSE 0 END) AS returned_sales,
    SUM(CASE WHEN Order_Status = 'Delivered'
             THEN Sales_Amount ELSE 0 END) AS completed_sales
FROM transactions
GROUP BY Customer_ID
ORDER BY returned_sales DESC
LIMIT 10;
```

#### Q34. Find the top 5 districts by average completed order value, considering districts with at least 10 delivered orders.

```sql
SELECT
    District,
    ROUND(AVG(Sales_Amount), 2) AS avg_order_value
FROM transactions
WHERE Order_Status = 'Delivered'
GROUP BY District
HAVING COUNT(*) >= 10
ORDER BY avg_order_value DESC
LIMIT 5;
```

#### Q35. Show page 2 of categories, with 5 categories per page, ranked by revenue.

```sql
SELECT
    Category,
    SUM(Sales_Amount) AS total_revenue
FROM transactions
GROUP BY Category
ORDER BY total_revenue DESC, Category
LIMIT 5 OFFSET 5;
```

#### Q36. Find the top 5 products by revenue for Cash or Card payments.

```sql
SELECT
    Product,
    SUM(Sales_Amount) AS total_revenue
FROM transactions
WHERE Payment_Method IN ('Cash', 'Card')
GROUP BY Product
ORDER BY total_revenue DESC
LIMIT 5;
```

### Section 5 — Advanced SQL Analysis (Q37–Q40)

#### Q37. Calculate each division's share of total sales.

```sql
SELECT
    Division,
    SUM(Sales_Amount) AS total_sales,
    ROUND(
        SUM(Sales_Amount) * 100.0 /
        (SELECT SUM(Sales_Amount) FROM transactions),
        2
    ) AS contribution_pct
FROM transactions
GROUP BY Division
ORDER BY total_sales DESC;
```

#### Q38. Find customers who purchased from at least 6 categories and generated more than 20,000 in sales.

```sql
SELECT
    Customer_ID,
    COUNT(DISTINCT Category) AS categories,
    SUM(Sales_Amount) AS total_revenue
FROM transactions
GROUP BY Customer_ID
HAVING COUNT(DISTINCT Category) >= 6
   AND SUM(Sales_Amount) > 20000
ORDER BY categories DESC;
```



#### Q40. Create a category summary with the top 10 categories by net sales.

```sql
SELECT
    Category,
    COUNT(Order_ID) AS total_orders,
    COUNT(DISTINCT Customer_ID) AS customers,
    SUM(Quantity) AS total_quantity,
    SUM(Quantity * Unit_Price) AS gross_sales,
    ROUND(AVG(Discount_Pct), 2) AS avg_discount,
    SUM(Sales_Amount) AS net_sales
FROM transactions
GROUP BY Category
ORDER BY net_sales DESC
LIMIT 10;
```

## Key Business Insights

Selected findings reported in the project outputs:

- **Electronics** is the leading category by net sales at approximately **2.42B**.
- **Dhaka Division** contributes approximately **45.38%** of total sales.
- **Cash** is the highest-revenue payment method in the reported results.
- **Dhaka District** has the highest order count in the reported results.
- **Camera** is the leading product by revenue in the product-level analysis.
- **Beauty** has the highest average discount percentage in the reported category comparison.

> These are results from the synthetic dataset shown in the accompanying analysis. Re-run the SQL against your copy of the data to reproduce them.

## Tools & Technologies

- MySQL
- SQL
- MySQL Workbench / TablePlus
- Git & GitHub

## Learning Outcomes

This project strengthened practical skills in:
- Translating business questions into SQL queries.
- Aggregating and filtering transactional data.
- Applying conditional aggregation with `CASE`.
- Building ranked and paginated result sets.
- Using subqueries, CTEs, and window functions.
- Interpreting query results as business insights.

## Project Presentation

The accompanying 43-page PDF contains the original questions, SQL queries, and example outputs.

## Author

**Saif Mahmud**

- GitHub: [SaifMahmudSM](https://github.com/SaifMahmudSM)
- LinkedIn: [saifmahmudsm](https://linkedin.com/in/saifmahmudsm)

---

If you find this project useful, feel free to explore the solutions and share your feedback.
