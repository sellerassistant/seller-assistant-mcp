---
name: check-product
description: Check if one Amazon product is worth reselling, using Seller Assistant data on profit, ROI, fees, sales, competition, price history, and selling restrictions. Use when the user gives an ASIN or an Amazon product link and asks about profit, demand, fees, or if they can sell it.
---

# Check one Amazon product

Use the Seller Assistant MCP tools. Do not estimate fees, sales, or profit yourself.

## Get the data

1. Take the 10-character ASIN from the message or the Amazon link. Take the marketplace from the link domain.
2. Call `get_product` with `asin` and `domain`. If the user gave a cost, add `cost_of_goods`.
3. If the supplier sells by the case, set `price_type` to `case` and send `case_quantity`.
4. Call `check_product_restriction` to see if the account may sell the product. This needs a connected Amazon seller account. If there is none, say that the restriction is unknown.

## Give the answer

- Start with a short verdict and the main reason for it.
- Show profit, ROI, and margin only when the user gave a cost. If they did not, ask for it.
- Show estimated monthly sales, sales rank, the number of FBA and FBM offers, and the total fees.
- Compare the current price with the 30, 90, and 180-day averages. Say if the price is falling.
- List each warning flag, such as hazmat, meltable, fragile, or oversize.
- Say what package quantity the profit uses. A 2-pack listing needs two units from the supplier.
- Report the restriction status in plain words: allowed, approval required, not eligible, or ASIN not found.

A missing value is unknown, not zero. Sales numbers are estimates and do not guarantee a sale.

For more than one ASIN, use `start_restriction_check` for the restrictions, not one call per product.
