---
name: analyze-price-list
description: Analyze a supplier price list with Seller Assistant and get the products worth reselling on Amazon, each with a buy or maybe verdict and the reason. Use when the user attaches or pastes a wholesale price list, manifest, or CSV/Excel file with UPC, EAN, or ASIN codes and costs, or asks which items from a supplier are profitable.
---

# Analyze a supplier price list

Use the Seller Assistant MCP tools. Do not estimate fees, sales, or profit yourself.

## Start the analysis

1. If the user means a list they already analyzed, call `list_price_lists` and use that list. Do not start a new one, because a new analysis uses quota.
2. For a new file, read a few rows to find the columns. Each item needs an `identifier` (UPC, EAN, or ASIN) and a `cog` (cost). `title` and `supplier_sku` are optional. Then send every row, not only the rows you read.
3. Check if the cost is for one unit or for a case. For a case price, set `price_type` to `case` and send `supplier_case_quantity`. If the file does not make this clear, ask the user. A wrong unit makes every profit number wrong.
4. Confirm the Amazon marketplace if the user did not name it.
5. Call `start_price_list_analysis` with the mapped items. The user's saved cost settings apply unless they give other values.
6. Poll `check_price_list_status` about every 20 seconds until `is_terminal` is true. Do not use the status in `list_price_lists` for this. Report progress only when it changes.

If the status is `Failed` or `Limit Reached`, tell the user and stop. Do not fill the gap with your own numbers.

## Decide

1. Call `get_price_list_leads`. The default result has only the items that pass the team's buying criteria. The `criteria` field has these rules in plain English. Show them, because they decide the verdict.
2. If the user names other criteria, set `result_set` to `custom` and send `filters`, for example `roi_fba`, `profit_fba`, `sales_est`, or `bsr`.
3. Give each lead a verdict. Do not add rules of your own.
   - **Buy**: it passes the criteria and `restriction` is `ALLOWED_TO_SELL`.
   - **Maybe**: it passes the criteria, but approval is required, the restriction is unknown, or it loses money at the current Buy Box (`buy_box_price` is below `break_even_price_fba`, or below `break_even_price_fbm` for FBM criteria).
   - **Skip**: it passes the criteria, but the account is not eligible to sell it.

## Show the leads

1. Start with the counts: how many products were analyzed, how many are leads, and how many are buy, maybe, and skip. When you have read only a part of the leads, count only those and say so.
2. Number the leads, buy first. For each one show the verdict with its reason, the title, the ASIN as a link to `amazon_url`, cost, `selling_price`, `buy_box_price`, profit, ROI, and estimated monthly sales. The profit uses `selling_price`, which can be an average and not the current price.
3. Add the flags: `warnings`, fragile, oversize, no offers (`total_offers` is 0), and no Buy Box price. Also show the team's own `notes`, `tags`, and likes, because they can already hold a decision.
4. Give `price_list_url` so the user can see the full list in Seller Assistant.
5. If there are no leads, say which criteria were used and offer to try one lower limit. Do not lower it on your own.

## Next step

- When `can_check_restrictions` is true and leads have an unknown restriction, offer to check them. Use `start_restriction_check` with the `item_id` values as `price_list_item_ids`, poll `check_restriction_status`, then call `get_restriction_check_results`.
- For a lead with no Buy Box price or a big gap between the two prices, offer a live check of that product.
- Copy `required_follow_up_verbatim` when the answer has it, and say which leads cannot be sold yet.
- Offer a draft purchase order from all or some of the leads. Do not create it before the user confirms the items and quantities.
