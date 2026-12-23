---
name: review-profit
description: Review the real profit of an Amazon business with Seller Assistant, including the SKUs that lose money, the best and worst suppliers, and products with missing costs. Use when the user asks how much they made, why profit changed, or which products or suppliers to drop.
---

# Review Amazon profit

This skill only reads data. It needs a connected Amazon seller account and a plan with Profitability.

## Read the numbers

1. Call `get_profitability_summary` for the period. The default is the last 30 days, compared with the 30 days before.
2. Call `list_profitability_skus` with `sort` as `net_profit`, `direction` as `asc`, and `limit` as 5 to find the SKUs that lose the most money.
3. Call `get_profitability_breakdown` with `by` as `supplier`, one time with `order` as `best` and one time as `worst`.
4. For a trend by month, use `get_profitability_pnl`.

## Explain the result

- Start with net profit, margin, and the change from the previous period.
- Name the cost lines that moved the most: refunds, Amazon fees, product cost, ads, or account costs.
- When `units_without_cost` is above 0, the real profit is lower than `net_profit`. Say this first and give `net_profit_costed_units`.
- When `meta.data_complete` is false, say that the numbers can still change.
- Do not compare a payout from `get_payouts` with the profit of the same dates. A payout covers Amazon's own settlement period.
- Show only the rows that answer the question, and link to `profitability_url` for the rest.

## Suggest next steps

Suggest what to do with each losing SKU and give the number behind it. To add missing costs, list the SKUs with `cost_data` as `without`, and ask the user for each cost. Never guess a cost. `set_sku_costs` can change live prices for products with repricing on, so show the exact change and wait for a clear yes.
