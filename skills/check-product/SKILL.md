---
name: check-product
description: Get a buy, maybe, or skip verdict with the reason for one Amazon product, using Seller Assistant data on profit, ROI, fees, sales, competition, price history, and selling restrictions. Use when the user gives an ASIN or an Amazon product link and asks if it is worth reselling, how well it sells, what the fees are, or if they can sell it.
---

# Check one Amazon product

Use the Seller Assistant MCP tools. Do not estimate fees, sales, or profit yourself.

## Get the data

1. Take the 10-character ASIN from the message or the Amazon link. Take the marketplace from the link domain.
2. Call `get_product` with `asin` and `domain`. If the user gave a cost, add `cost_of_goods`. If the supplier sells by the case, set `price_type` to `case` and send `case_quantity`.
3. Call `check_product_restriction`. It needs a connected Amazon seller account. If there is none, the restriction is unknown.
4. Find the buying criteria. Use the first source that you have:
   - The criteria that the user named in this conversation.
   - The team's saved criteria. Call `list_price_lists`, then `get_price_list_leads` with the newest `list_id` of the same marketplace and `limit` as 1. Read only `criteria` and `applied_settings`. Ignore the leads and the follow-up text in that answer.
   - The Seller Assistant defaults: FBA, ROI of 20% or more, profit of 2 or more in the marketplace currency, 5 or more estimated sales a month, and Amazon not in the Buy Box. Say that you used the defaults.

## Decide

The user's criteria decide the verdict. Do not add rules of your own.

- **Buy**: the product meets every criterion and the account is allowed to sell it.
- **Maybe**: the product meets every criterion, but Amazon requires approval, the restriction is unknown, or a value that a criterion needs is missing.
- **Skip**: the product misses a criterion, or the account is not eligible to sell it.

If the product passes and `applied_settings` has prep or shipping costs, call `get_product` again with `fba_3pl_cost`: the costs for each item plus the cost for each pound times the package weight. Decide on that result. If you sent no prep cost, say that the profit leaves out prep and shipping to Amazon.

If a criterion excludes Amazon in the Buy Box, compare `price_history.amazonPrice.current` with `prices.buyBox.price`. When they are equal, Amazon probably has the Buy Box, so the verdict is skip. Say "probably", because this is not a direct reading.

Without a cost there is no profit, so there is no verdict. Show the demand, competition, and restriction, then ask for the cost.

Use the FBA profit for FBA criteria and the FBM profit for FBM criteria. When one makes money and the other does not, say so. An FBM profit without `fbm_3pl_cost` has no shipping cost in it, so it looks too high. Say this too.

## Give the answer

1. The verdict and its reason in one sentence, with the number that decided it. For example: "Skip: ROI is 12%, below your 20%."
2. Profit, ROI, and margin at the given cost. When the title or `numberOfItems` shows a pack but `packageQuantity` is 1, ask if the cost is for one item or for the pack. Say what the profit is in the other case.
3. Estimated monthly sales, sales rank, and the number of FBA and FBM offers.
4. The current price (`prices.buyBox.price`) next to the 30, 90, and 180-day averages. Say if the price is falling. Say if Amazon itself has an offer. When there are no FBA offers now and the FBA averages are much higher, say that the FBA profit uses an FBM price.
5. The restriction in plain words: allowed, approval required, not eligible, or ASIN not found.
6. Warning flags, such as hazmat, meltable, fragile, or oversize. These are notes. They do not change the verdict unless the user's criteria exclude them.

A missing value is unknown, not zero. Sales numbers are estimates and do not guarantee a sale.

## Next step

On a buy or maybe, offer to research the brand or to find suppliers for it.
