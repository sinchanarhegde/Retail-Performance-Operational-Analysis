# Retail Performance & Operational Analysis

Python analysis of the public **Sample Superstore** retail dataset (order lines, 2020-2023) covering profitability, discounting, shipping time and sales trends. This is a practice dataset, not data from a real company.

## Data preparation
- Checked data types, missing values and date logic (no order ships before it is placed).
- Standardised text columns (whitespace) and kept Postal Code as text.
- Duplicate check: rows identical in every column except the row identifier are removed. Repeated Order ID + Product ID rows with different quantity, discount or sales are legitimate order lines and are kept.

## Feature engineering
- `Shipping Days` (Ship Date - Order Date) and `Profit Margin` (Profit / Sales).
- Profit tiers by order-line profit (High / Medium / Loss) and a margin tier (Loss-making / Low / Healthy), both built with vectorised `np.select`.
- `Discount Flag` built with `np.where`.

## Analysis
- Sales, profit and quantity by category, region and sub-category; average discount by sub-category.
- Products that are frequently discounted but loss-making; high-sales, low-profit sub-categories.
- Profit margin by discount band, and always-discounted customers compared with all other customers.
- States with above-average shipping time, ranked by how far they are above the average.
- Monthly sales trend, month-over-month change, same-month comparison across years, and year-over-year growth.
- Customer-level sales, orders and average order value, and a customer profitability segmentation.

## Performance notes
- Converting low-cardinality text columns to `category` dtype reduces memory.
- `np.select` / `np.where` replace row-by-row `apply()`; the notebook compares both approaches.

## Tools
Python, Pandas, NumPy, Matplotlib, Google Colab.
