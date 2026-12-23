---
name: find-suppliers
description: Find wholesale suppliers and authorized distributors for a brand with Seller Assistant, rank who to contact first, and save the chosen ones. Use when the user asks where to buy a brand wholesale, who distributes it, or how to open a wholesale account.
---

# Find suppliers for a brand

Use the Seller Assistant MCP tools. Do not name suppliers or contact details from general knowledge.

## Check the brand first

1. Call `list_brand_analyses` with the brand name. If there is a finished analysis, read it with `get_brand_analysis`.
2. If `distribution_type` is `brand_direct` or `sold_by_amazon`, tell the user before you search.
3. Show the suppliers in `existing_suppliers`. The team already has these, and the search can miss them.
4. If there is no analysis, offer one, but do not block the search.

## Search

1. Call `list_supplier_searches` with the brand name. An old search is free to read. If it is finished, use it and give its date.
2. If there is none, call `search_supplier` with the `brand`. This uses one unit of the supplier search quota. Add `product_category`, `target_market`, `order_quantity`, or `preferred_location` only when the user gave them.
3. Poll `check_supplier_search_status` about every 5 seconds until the search is done or failed.
4. Call `get_supplier_search_results`.

## Rank who to contact

Put the suppliers in this order and give the reason for each one:

1. The brand itself. Ask it for a wholesale account or for the name of its authorized distributor.
2. Distributors with a high `match_confidence`. When several are equal, put a stated partnership with the brand first, then a section for the brand on the website, then a supplier that only sells the products.
3. All others.

Say what the notes do not confirm.

A search result does not prove that a supplier is authorized or accepts Amazon sellers. Tell the user to ask both questions before the first order.

For each supplier show the name, type, website, country, contact details, and one line from the notes. When there is no email or phone, say so once and point to the contact page of the website. Mark the ones the team already has (`is_added` is true).

## Next step

- Offer to save the suppliers where `is_added` is false. Show the name and website, and wait for a clear yes. Then call `list_suppliers` to check for a match, and `add_supplier` with `confirmed` as true for each one.
- Offer to write a short first email that asks for a wholesale account, the price list, the minimum order, and the rules for selling on Amazon. Write only what the user confirms about their business. Seller Assistant does not send it.
- When the user gets a price list from the supplier, offer to analyze it.
