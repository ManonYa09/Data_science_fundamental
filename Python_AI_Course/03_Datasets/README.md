# Synthetic teaching data
All rows are fictional. Currency fields ending in usd are US dollars and khr means Cambodian riel. No exchange rate is implied.
 
| File | One row represents | Analytical caution |
|---|---|---|
| coffee_shop_sales.csv | One café sale line, 1–24 January 2026 | Several purchases can share a date and branch. |
| retail_sales.csv | One single-product order, identified by order_id | Includes repeated rows, missing fields, text in a numeric field and inconsistent city labels. cost_usd is cost per unit. |
| inventory.csv | One SKU snapshot | Reserved units are included in on_hand. |
| customer_data.csv | One anonymous customer code | Missing city means unrecorded. |
| employee_data.csv | One fictional employee shift | Hours are shift hours, not weekly hours. |
| transactions.json | One ledger event | Negative units can represent a return. Preserve raw values on rejection. |
| menu.html | One saved café menu | A missing price needs review. |
