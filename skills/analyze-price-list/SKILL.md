---
name: analyze-price-list
description: Analyze a supplier price list with Seller Assistant to find products worth reselling on Amazon. Use when the user attaches or pastes a wholesale price list, manifest, or CSV/Excel file with UPC, EAN, or ASIN codes and costs, or asks which items from a supplier are profitable.
---

# Analyze a supplier price list

Use the Seller Assistant MCP tools. Do not estimate fees, sales, or profit yourself.

## Start the analysis

1. If the user means a list they already analyzed, call `list_price_lists` and use that list. Do not start a new one.
2. For a new file, read a few rows to find the columns. Each item needs an `identifier` (UPC, EAN, or ASIN) and a `cog` (cost). `title` and `supplier_sku` are optional.
3. Check if the cost is for one unit or for a case. For a case price, set `price_type` to `case` and send `supplier_case_quantity`. If the file does not make this clear, ask the user. A wrong unit makes every profit number wrong.
4. Confirm the Amazon marketplace if the user did not name it.
5. Call `start_price_list_analysis` with the mapped items. The user's saved cost settings apply unless they give other values.
6. Poll `check_price_list_status` about every 20 seconds until it is no longer `Processing`. Report progress only when it changes.

If the status is `Failed` or `Limit Reached`, tell the user and stop. Do not fill the gap with your own numbers.

## Show the leads

1. Call `get_price_list_leads`. The default result has the items that pass the team's buying criteria.
2. For other criteria, set `result_set` to `custom` and send `filters`, for example `roi_fba`, `profit_fba`, `sales_est`, or `bsr`.
3. Number the leads. For each one show the title, the ASIN as a link to `amazon_url`, cost, selling price, profit, ROI, and estimated monthly sales.
4. Give `price_list_url` so the user can see the full list in Seller Assistant.

## Next step

- When the results have `can_check_restrictions` set to true, offer to check if the account may sell the leads. Use `start_restriction_check` with the `item_id` values as `price_list_item_ids`, poll `check_restriction_status`, then call `get_restriction_check_results`.
- Offer a draft purchase order from all or some of the leads. Do not create it before the user confirms the items and quantities.
