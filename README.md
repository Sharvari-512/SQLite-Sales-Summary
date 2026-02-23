Sales Summary Using SQLite and Python

1. Objective
The goal of this task was to use SQL inside Python to extract basic sales insights from a small SQLite database and visualize the results.

2. Tools Used
- Python
- SQLite (sqlite3 module)
- pandas
- matplotlib
- Jupyter Notebook

3. Project Structure
- sales_summary.ipynb – Main notebook
- sales_data.db – SQLite database file
- sales_chart.png – Revenue visualization
- README.md – Project documentation

4. Database Details
A SQLite database (sales_data.db) was created with one table:

5. Table Name: sales
Column	Description
- id	Auto-increment primary key
- product	Makeup product name
- quantity	Units sold
- price	Price per unit
The dataset includes multiple makeup products such as Lipstick, Foundation, Mascara, Eyeliner, Blush, Compact Powder, Highlighter, Concealer, Primer, and Setting Spray.

6. SQL Query Used
SELECT 
    product,
    SUM(quantity) AS total_quantity,
    SUM(quantity * price) AS total_revenue
FROM sales
GROUP BY product
ORDER BY total_revenue DESC;

7. What This Does:
- Groups sales data by product
- Calculates total quantity sold
- Calculates total revenue per product
- Sorts products by revenue (highest first)

8. Visualization
A bar chart was created using matplotlib to show total revenue by product.
The chart helps identify top revenue-generating products.

9. Conclusion
This task demonstrates how SQL and Python can be combined to perform data extraction, analysis, and visualization efficiently in a single workflow.
