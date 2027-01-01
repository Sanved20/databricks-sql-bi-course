# Basic Retail Details (Genie Agent)

## About
This agent is designed to provide a place to query the details of the customers dataset.

### Capabilities
- Analyze customer demographics and geographic distribution (state, city, region, district, etc.).
- Track units purchased, identify loyalty segments, and monitor customer activity over time.
- Evaluate shipping addresses and purchase validity periods for engagement timing.

### Limitations
- Does not include product-level purchase details or sales transaction histories.
- Cannot analyze marketing campaign effectiveness or customer communication interactions.
- Lacks information on payment methods or revenue generated per customer.

### Common Questions
- What is the distribution of customers across different states?
- What tables are there and how are they connected? Give me a short summary.
- How many customers do we have in CA?
- What is the distribution of customers by loyalty segment tiers?

## Resources
- **Warehouse:** Serverless Starter Warehouse
- **Unity Catalog Table:** learn_get_started_da_sanvedpaladhi.retail.customers
  - *(Note: The catalog name is tied to a Databricks Free Edition lab workspace. Replace it with your own catalog/schema when recreating this agent.)*
- **Connectors:** None 

## Instructions
When a question references a "loyalty tier" or "tier", answer using the loyalty_segment column. Treat segment 1 as the highest tier and segment 4 as the lowest. If a question is about geography, prefer state over country unless the user asks otherwise.

## Examples
How many customers do we have per state?

SELECT state, COUNT(*) AS customer_count
FROM customers
GROUP BY state
ORDER BY customer_count DESC;
