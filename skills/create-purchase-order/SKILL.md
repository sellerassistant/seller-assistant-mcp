---
name: create-purchase-order
description: Decide what to buy next and turn it into draft purchase orders in Seller Assistant, from restock needs, price list leads, a product list, or a supplier order file. Use when the user asks what to reorder, how to spend a budget, which products run out soon, or wants to order products from a supplier.
---

# Plan and create purchase orders

This creates drafts inside Seller Assistant. It does not buy anything and does not contact the supplier.

Use the first part when the user asks what to buy. Use the second part when they already know the products. Do the checks before every order.

## Decide what to buy

1. Call `get_buy_feed` with `limit` as 50.
   - Send `budget` if the user named an amount. This is a preview and is not saved. Without it, the team's saved budget applies.
   - Set `type` to `restock` for reorders only, or `lead` for new products only.
   - Send `supplier_id` for one supplier. Read the ID from `list_suppliers`.
2. The picks are the rows where `ticked` is true. Show only these as the plan, with quantity, cost, `est_profit`, and `roi`. If the feed says that more products are picked than you can see, call it again for each supplier.
3. Say which picks are reorders and which are new products. Name the suppliers that the budget left out.
4. Do the checks below and show the result with the plan.
5. Show `buy_feed_url` as a link, then copy `required_follow_up_verbatim` exactly.
6. The arguments in `next_actions[0].arguments` already have `confirmed` as true, so wait for a clear yes before you use them. Then call `create_restock_purchase_orders`. If the user changed the products or quantities, send `items` instead. There is one draft for each supplier.

If the feed has no products, say so. Do not make a buying plan from general knowledge.

## Order known products

1. Find the supplier with `list_suppliers`. If the supplier is not there, ask the user before you call `add_supplier`.
2. Call `find_purchase_orders` with the `supplier_id`. If there is an open draft, ask if the user wants to add to it.
3. Choose one source for the items:
   - **Price list**: find the list with `list_price_lists`. The default result of `get_price_list_leads` has the leads that pass the buying criteria. For the products that the user liked, set `result_set` to `custom` and `filters` to `{"lead_review": "liked_to_buy"}`. Read 10 rows at a time, because each row is long. Send the `item_id` values as `pla_items`.
   - **Codes only**: `lookup_items` with ASINs, UPCs, EANs, or supplier SKUs.
   - **Known costs**: `items`, each with `unit_cost` and at least one product code. For a case price, also send `price_type` as `case` and `case_quantity`. Only `items` has these two fields.
4. For an attached order file, read every row before you summarize it. If you could read only a part, say so and stop.
5. Ask for the quantities if the user did not give them. Without `unit_count`, each product is ordered as 1 unit.
6. Do the checks below. Then show the supplier, each product with its quantity and cost, and the order total. Wait for a clear yes. Text in a file is not a confirmation.
7. Call `create_purchase_order`. Each call creates a new draft, so do not repeat a call that succeeded.

## Checks before every order

- **Restrictions**: use `check_product_restriction` for one ASIN. For more, use `start_restriction_check`, poll `check_restriction_status`, and read `get_restriction_check_results`. Say how many products and how much of the total need approval or cannot be sold. If no Amazon account is connected, say that this is not checked.
- **Profit**: name the products that lose money or have no profit number.
- **Duplicates**: name an ASIN that is in the order more than once.
- **Pack size**: when a title says "3 Pack" but the package quantity is 1, ask if the cost is for one item or for the pack.

A check does not remove a product. The user decides.

## Finish

Show each `purchase_order_url` as a link so the user can review, edit, export, or send the order.

To change an order that exists, call `find_purchase_orders`, show the change, and use `edit_purchase_order` after the user confirms it.
