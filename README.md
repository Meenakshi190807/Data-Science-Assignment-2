# Data-Science-Assignment-2
Skillnexis-Data Science-Assignment 2
1. Dataset Details
Description	Value
Total Records	200
Total Orders	200
Total Customers	200
Total Revenue	₹24,20,107
2. SQL Queries
Query 1: Find Top 10 Customers by Revenue
SELECT
    customer_name,
    SUM(total_price) AS total_spent
FROM sales
GROUP BY customer_name
ORDER BY total_spent DESC
LIMIT 10;

Output:
Customer Name	Total Spent
Lynn Garrison	47,940
Debbie Turner	44,990
Megan Charles	44,620
Michelle Beltran	42,471
Rick Sanford	41,211
Patrick Watson	37,680
Christopher Meyer	37,320
Todd Barnes	36,152
Stephanie Martinez	34,576
Kimberly Alvarado	31,752
Query 2: Calculate Average Order Value
SELECT
    AVG(total_price) AS average_order_value
FROM sales;

Output:
Average Order Value
12,100.54
Query 3: Find Total Revenue
SELECT
    SUM(total_price) AS total_revenue
FROM sales;

Output:
Total Revenue
24,20,107
Query 4: Find Number of Orders
SELECT
    COUNT(order_id) AS total_orders
FROM sales;

Output:
Total Orders
200
3. Result / Conclusion
1. Lynn Garrison is the highest-spending customer, with a total purchase value of ₹47,940.
2. The average order value is ₹12,100.54.
3. The total revenue generated is ₹24,20,107.
4. The dataset contains 200 orders from 200 unique customers
