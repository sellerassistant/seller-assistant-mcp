---
name: review-profit
description: Review the real profit of an Amazon business with Seller Assistant, including the SKUs that lose money, the best and worst suppliers, and products with missing costs. Use when the user asks how much they made, why profit changed, or which products or suppliers to drop.
---

# Review Amazon profit

This skill only reads data. It needs a connected Amazon seller account and a plan with Profitability.

## Read the numbers

1. Call `get_profitability_summary` for the period. The default is the last 30 days, compared with the 30 days before.
2. If `orders_count` is 0, there were no sales. Say this, not "$0 profit". Give the marketplace, the period, and the last sync time, ask if this is the right Amazon account, and stop.
3. For losing products, call `list_profitability_skus` with `sort` as `net_profit`, `direction` as `asc`, and `limit` as 10. Keep only the rows with a negative `net_profit`. If all 10 are negative, say that there can be more.
4. For suppliers, or to explain a change, call `get_profitability_breakdown` with `by` as `supplier`, one time with `order` as `best` and one time as `worst`.
5. For a trend by month, use `get_profitability_pnl`.

## Explain the result

- Start with net profit, margin, and the change from the previous period.
- Name the cost lines that moved the most: refunds, Amazon fees, product cost, ads, account costs, or promotions and other.
- When `units_without_cost` is above 0, the real profit is lower than `net_profit`. Say this first and give `net_profit_costed_units`.
- A null value is unknown, not zero.
- When `is_processing` or `is_incomplete` in `meta.processing` is true, or a gap in `meta.gaps` has `is_blocking` as true, say that the numbers are not complete. A gap that does not block can be only the last day or two.
- A breakdown does not include account costs, so its total can differ from the summary.
- Do not compare a payout from `get_payouts` with the profit of the same dates. A payout covers Amazon's own settlement period.
- Show only the rows that answer the question, and link to `profitability_url` for the rest.

## Suggest next steps

Suggest what to do with each losing SKU and give the number behind it. To add missing costs, list the SKUs with `cost_data` as `without`, and ask the user for each cost. Never guess a cost. `set_sku_costs` can change live prices for products with repricing on, so show the exact change and wait for a clear yes.
