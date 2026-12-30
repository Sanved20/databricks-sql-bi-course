# Retail Sales Details (Genie Agent)

## About
This Agent helps you explore retail sales performance by analyzing customer purchases, product categories, and revenue over time.

### Capabilities
- Identify top-selling products and categories based on total sales.
- Track customer purchase patterns and revenue trends by order date.
- Analyze individual customer contributions to overall sales.

### Limitations
- Does not provide inventory data, profit margins, or store location insights.
- Cannot analyze sales beyond the available dimensions (customer, product, category, date, total price).

### Common Questions
- Which product has the highest total sales revenue?
- What is the distribution of product categories in the sales dataset?
- What is the monthly total sales (sum of `total_price`) over time?
- What is the distribution (min, max, average, median) of the `total_price` in the sales data?
- What tables are there and how are they connected? Give me a short summary.


## Resources
- **Warehouse:** Serverless Starter Warehouse
- **Unity Catalog Table:** `learn_get_started_da_sanvedpaladhi.retail.sales`
- - *(Note: The catalog name is tied to a Databricks Free Edition lab workspace. Replace it with your own catalog/schema when recreating this agent.)*
  - `customer_id` (integer) — Unique identifier for each customer
  - `customer_name` (string) — Customer's full name
  - `product_name` (string) — Full product description
  - `product_category` (string) — Product brand/category
  - `order_date` (date) — Transaction date (Aug 2019 – Feb 2020)
  - `total_price` (integer) — Transaction amount
- **Connectors:** None

## Instructions
When a question mentions "category breakdown", "sales by category" or "category mix", answer using the `product_category` column.

## Examples
*(Copy any sample questions and SQL queries from the Examples tab)*
