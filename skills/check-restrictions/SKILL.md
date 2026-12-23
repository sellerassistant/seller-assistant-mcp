---
name: check-restrictions
description: Check which Amazon products an account may sell, for one ASIN or a whole list, and group them into sell now, needs approval, and cannot sell. Use when the user asks if they are gated, ungated, restricted, or approved for products, a price list, or a brand.
---

# Check selling restrictions

Use the Seller Assistant MCP tools. Restrictions are different for each seller account, so never answer from general knowledge. This needs a connected Amazon seller account in the marketplace region. If there is none, say so and stop.

## Run the check

1. If the user means an earlier check, call `list_restriction_checks` and use its `restriction_id`. This is free. A new bulk check uses restriction quota.
2. For one ASIN, call `check_product_restriction`.
3. For more than one, call `start_restriction_check` with one source only:
   - `asins` with `marketplace_id`. Read the ID from `get_account_context`.
   - `price_list_item_ids` with the `item_id` values from `get_price_list_leads`. Send 200 or fewer, all from one marketplace.
4. For a brand, get its best sellers from `get_brand_analysis` with `include_products` as true, and check those ASINs. The result is for these products, not for the whole brand.
5. If the account has more than one seller in the region, ask which one to use and send `seller_account_id`.
6. Poll `check_restriction_status` about every 20 seconds until `is_terminal` is true, then call `get_restriction_check_results`. When `has_more` is true, read the next page.

## Give the answer

1. Start with the counts from `summary`.
2. Group the products:
   - **Sell now**: `ALLOWED_TO_SELL`.
   - **Needs approval**: `APPROVAL_REQUIRED`. The user applies in Seller Central. Do not promise that Amazon approves it.
   - **Cannot sell**: `NOT_ELIGIBLE`.
   - **Not checked**: `ERROR` or `ASIN_NOT_FOUND`. This is unknown, not allowed.
3. For a long list, show the products that the user can sell now and give the counts for the rest.

Give the date of an old check. Amazon can change a restriction at any time.

## Next step

Offer to check the profit of the products that the user can sell now.
