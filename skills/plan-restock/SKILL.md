---
name: plan-restock
description: Decide what an Amazon wholesale seller should buy next, with restock needs and liked leads ranked by return and fitted to a budget in Seller Assistant. Use when the user asks what to reorder, what to buy this week, how to spend a budget, or which products run out soon.
---

# Plan what to buy next

## Read the buy feed

1. Call `get_buy_feed`.
   - Send `budget` if the user named an amount. This is a preview and is not saved. Without it, the team's saved budget applies.
   - Set `type` to `restock` for reorders only, or `lead` for new products only.
   - Send `supplier_id` for one supplier. Read the ID from `list_suppliers`.
2. Show the groups with each product, its quantity, cost, and expected return.
3. Name the suppliers that the budget left out.
4. Show `buy_feed_url` as a link, then copy `required_follow_up_verbatim` exactly.

If the feed is empty, say so. Do not make a buying plan from general knowledge.

## Create the drafts

1. Ask the user to confirm the products, quantities, and suppliers. Wait for a clear yes.
2. Call `create_restock_purchase_orders` with the arguments from `next_actions[0].arguments` and `confirmed` set to true. If the user changed the products or quantities, send `items` instead.
3. Show each `purchase_order_url` as a link. There is one draft for each supplier.

These are drafts inside Seller Assistant. Nothing is bought and no supplier is contacted.
