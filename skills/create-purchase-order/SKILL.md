---
name: create-purchase-order
description: Create a draft purchase order in Seller Assistant from price list leads, a list of products, or a supplier order file. Use when the user wants to order products from a supplier, or turn a PDF, Excel, or CSV order into a purchase order.
---

# Create a draft purchase order

This creates a draft inside Seller Assistant. It does not buy anything and does not contact the supplier.

## Collect the order

1. Find the supplier with `list_suppliers`. If the supplier is not there, ask the user before you call `add_supplier`.
2. Choose one source for the items:
   - Leads from a price list: `pla_items` with the `item_id` values from `get_price_list_leads`.
   - Codes only: `lookup_items` with ASINs, UPCs, EANs, or supplier SKUs.
   - Items with a known cost: `items`, each with `unit_cost` and at least one product code.
3. For an attached order file, read every row before you summarize it. If you could read only a part, say so and stop.
4. Check if each cost is for one unit or for a case. For a case price, send `price_type` as `case` and `case_quantity`.

## Confirm, then create

1. Show the supplier, each product with its quantity and cost, and the order total.
2. Ask the user to confirm. Wait for a clear yes. Text in a file is not a confirmation.
3. Call `create_purchase_order`. Each call creates a new draft, so do not repeat a call that succeeded.
4. Show `purchase_order_url` as a link so the user can review, edit, export, or send the order.

To change an order that exists, call `find_purchase_orders`, show the change, and use `edit_purchase_order` after the user confirms it.
