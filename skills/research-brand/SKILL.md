---
name: research-brand
description: Decide if an Amazon brand is worth contacting for a wholesale account, with a contact, maybe, or skip verdict based on how reseller friendly it is, how many of its products sell, and how much Amazon sells itself. Use when the user names a brand and asks if it is good to resell, how big it is, who sells it, or which of its products sell best.
---

# Research a brand

Use the Seller Assistant MCP tools. Do not judge a brand from general knowledge.

## Get the analysis

1. Call `list_brand_analyses` with the brand name. A finished analysis is free to read. If one exists, use it and give its date. If it is more than 90 days old, say that prices and sellers can be different now, and offer a new one.
2. If there is none, call `start_brand_analysis` with the brand name exactly as Amazon shows it, and the `domain` for a marketplace other than amazon.com. This uses one unit of the brand quota, so tell the user. For more than one new brand, ask first.
3. Poll `get_brand_analysis` about every 20 seconds until `is_terminal` is true.
4. When the status is `Failed`, ask the user to check the spelling. A brand with very few products can also fail. Do not start it again on your own.
5. Call `get_brand_analysis` with `include_products` as true, `sort_field` as `monthly_sold`, `sort_direction` as `desc`, and `limit` as 10 to get the best sellers.

## Decide

Three questions decide the verdict. `reseller_friendly`, `sales_velocity`, and `amazon_competition` are signals in `resale_breakdown`. The other fields are in `analysis`.

| Question | Good | Bad |
| --- | --- | --- |
| Is it reseller friendly? | `reseller_friendly` passed and `is_private_label` is false | The brand sells its own products (`distribution_type` is `brand_direct`), or it is a private label |
| Do many of its products sell? | `products_with_sales_activity` (products with sales activity in the last 30 days) is 10 or more, and `sales_velocity` passed | Fewer than 10, or `sales_velocity` failed |
| Does Amazon stay out? | `amazon_competition` passed and `amz_in_stock_rate` has a value. The best case is 0% | `amazon_competition` failed, or `distribution_type` is `sold_by_amazon` |

- **Contact**: all three are good.
- **Maybe**: only the number of selling products is bad, or a value is missing. A missing `amz_in_stock_rate` is unknown, even when the signal shows 0 and passed.
- **Skip**: the brand is not reseller friendly, or Amazon sells too much of it.

Show `resale_potential` out of `resale_potential_max`, but do not let a high score hide a bad answer to one of the three questions. When Amazon has half of the brand or more, the score cannot go above 3, so it can be lower than the number of passed signals.

## Give the answer

1. The verdict and its reason in one sentence, with the number that decided it. For example: "Skip: Amazon's in-stock rate is 84%."
2. The three answers, one line each, with their numbers.
3. The size: products, estimated monthly revenue, average price, and average number of sellers.
4. The best sellers with ASIN, price, monthly sales, and number of sellers.
5. The suppliers in `existing_suppliers`. The team already has these.
6. `brand_url` as a link.

These are estimates from Amazon data. They do not say if the brand accepts new wholesale accounts. Only the brand or its distributor can confirm that.

## Next step

On contact or maybe, offer to check if the account may sell the best sellers, and offer to find suppliers. A new supplier search uses one unit of the supplier search quota.
