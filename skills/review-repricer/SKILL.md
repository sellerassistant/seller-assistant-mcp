---
name: review-repricer
description: Review the Seller Assistant repricer and find why products lose the Buy Box, sit at the minimum price, or fail to reprice. Use when the user asks about repricing results, Buy Box win rate, price wars, or a product whose price does not change.
---

# Review the repricer

Start with read-only tools. A change here can change live prices on Amazon within seconds.

## Find the problems

1. Call `get_repricer_performance` for the period. The default is the current week, and history covers 32 days at most. The `next_actions` in the answer list the open problems with product counts.
2. Call `list_repricer_products` with `issue_types` for each problem that the answer reports:
   - `no_cost`: no cost, so a cost-based minimum price cannot work.
   - `no_ceiling`: the strategy raises the price, but there is no maximum price, so the repricer holds it.
   - `on_floor`: the last price stopped at the minimum.
   - `capped`: the last price stopped at the maximum.
   - `limit_conflict`: the minimum is above the maximum.
   - `failed`: Amazon did not accept the last price.
   - `price_war`: competitors keep undercutting.
3. Call `get_repricer_history` for a product when the user asks why its price changed or did not change.
4. Call `list_repricer_strategies` to see which rules apply.

## Explain the result

- Start with the Buy Box win rate and the problem that affects the most products.
- Describe strategies in plain words, not by internal names.
- For each problem give the cause, the affected products, and one suggested fix.
- Give `repricer_url` for the full list.

## Change something only after a clear yes

1. Show the exact change, the products it touches, and the current and new values.
2. Say that the change can update live prices.
3. Wait for a clear yes from the user, then send `confirmed` as true. Never set it on your own.

A strategy and a MAP price belong to the product (ASIN). Price limits and the on/off switch belong to one seller SKU. Use the matching ID from `list_repricer_products`. Ask the user for a missing cost. Never guess it.
