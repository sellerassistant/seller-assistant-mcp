---
name: review-repricer
description: Review the Seller Assistant repricer and find why products lose the Buy Box, sit at the minimum price, or fail to reprice. Use when the user asks about repricing results, Buy Box win rate, price wars, or a product whose price does not change.
---

# Review the repricer

Start with read-only tools. A change here can change live prices on Amazon within seconds.

## Check that the repricer can work

Call `get_repricer_performance` for the period. The default is the current week, and history covers 32 days at most. Read `current_health` first.

- If no product is active and in stock, that is the cause. A product without stock cannot win the Buy Box. Say so and stop.
- If repricing is off for the products, say so. Before you suggest turning it on, check that each product has a cost or a minimum price. Without one, the price can have no floor.
- Report the Buy Box win rate only when `known_status_products` is above 0. If it is 0, the rate is unknown, not 0%.

## Find why products lose the Buy Box

1. Call `list_repricer_products` with `listing_state` as `active` and `buybox_statuses` as `["eligible", "not_eligible"]`. These are in stock but not winning.
2. For each one compare `price`, `buybox_price`, and `resolved_min_price`:
   - The minimum is above the Buy Box price: the repricer cannot go lower. The user decides if a lower minimum still makes a profit.
   - The price is at or below the Buy Box price, but the product does not win: price is not the cause. Say this. Do not suggest a lower price.
   - The status is `not_eligible`: Amazon does not let this offer compete. The user checks the listing in Seller Central.

## Find other problems

1. Call `list_repricer_products` with `issue_types` for the problems that `next_actions` reports. A next action can also be a setup step and not a problem.
   - `no_cost`: no product cost, so a cost-based minimum price cannot work.
   - `no_postage`: a product that the seller ships has no shipping cost, so it has no profit and no cost-based minimum price.
   - `no_ceiling`: the strategy raises the price, but there is no maximum price, so the repricer holds it.
   - `on_floor`: the last price stopped at the minimum.
   - `capped`: the last price stopped at the maximum.
   - `limit_conflict`: the minimum is above the maximum.
   - `failed`: Amazon did not accept the last price.
   - `price_war`: competitors keep undercutting.
   - `inactive`: the listing is not active, but it has stock.
2. Call `get_repricer_history` for a product when the user asks why its price changed or did not change.
3. Call `list_repricer_strategies` to see which rules apply.

## Explain the result

- Start with the cause that affects the most products.
- Describe strategies in plain words, not by internal names.
- For each problem give the cause, the affected products, and one suggested fix.
- Give the `repricer_url` from `list_repricer_products` for the full list.

## Change something only after a clear yes

1. Show the exact change, the products it touches, and the current and new values.
2. Say that the change can update live prices.
3. Wait for a clear yes from the user, then send `confirmed` as true. Never set it on your own.

A strategy and a MAP price belong to the product (ASIN). Price limits and the on/off switch belong to one seller SKU. Use the matching ID from `list_repricer_products`. Ask the user for a missing cost. Never guess it.
