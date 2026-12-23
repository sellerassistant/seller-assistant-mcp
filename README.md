# Seller Assistant

Plugin that connects your agent to [Seller Assistant](https://www.sellerassistant.app) through the official remote [Model Context Protocol](https://modelcontextprotocol.io/) server.

Analyze supplier price lists, check selling restrictions, build purchase orders, and review the repricer in your Seller Assistant account, right from chat.

## Install

1. Open **Customize** in the sidebar.
2. Search for **Seller Assistant** in the marketplace.
3. Click **Install**, then finish the Seller Assistant sign-in.

## Skills

| Skill | What it does |
| --- | --- |
| `analyze-price-list` | Finds the products worth buying in a supplier price list |
| `check-product` | Checks profit, demand, competition, and restrictions for one ASIN |
| `create-purchase-order` | Turns leads, a product list, or an order file into a draft purchase order |
| `plan-restock` | Shows what to buy next within a budget and drafts one order per supplier |
| `review-profit` | Explains profit, losing SKUs, and the best and worst suppliers |
| `review-repricer` | Finds Buy Box and pricing problems and suggests fixes |

Every skill asks for your confirmation before it creates an order or changes a price or a cost.

## MCP

```json
{
  "mcpServers": {
    "seller-assistant": {
      "type": "http",
      "url": "https://mcp.sellerassistant.app/mcp"
    }
  }
}
```

Seller Assistant hosts the server. The transport is Streamable HTTP and there is nothing to install locally.

## Sign-in

The server uses OAuth. When the plugin connects, a Seller Assistant sign-in page opens. Sign in with your Seller Assistant account and approve access. You do not need an API key, and the client never sees your password.

## Before you connect

- MCP Server is available on the Seller Assistant **Business plan and higher**, and during the free trial with trial limits.
- Checking selling restrictions and repricing also need a connected Amazon seller account.
- Profitability tools need a connected Amazon seller account and the same access as the Profitability pages.
- The MCP connection uses the same account and the same allowances as the web app and the extension.

## What agents can do

| Area | Capabilities |
| --- | --- |
| Account | Read the connected account context: active team, marketplaces, suppliers, warehouses |
| Products | Look up a product and its data, including fees and sales estimates |
| Price List Analyzer | List price lists, start an analysis, check its status, and get the resulting leads |
| Restriction Checker | Check a single product, start a bulk check, follow its status, and get the results |
| Purchase Orders | Find, create, and edit purchase orders, including from price list leads, a supplier order file, or the buy feed |
| Repricer | List repriced products and switch them on or off, manage and assign strategies, set price limits and MAP, read history and performance |
| SKU costs | Read and set the costs behind profit calculations |
| Suppliers | List, add, and update suppliers, and search for new ones with AI |
| Brand analysis | Start an analysis, list analyses, and read a result |
| Product identifiers | Save an ASIN and its UPC or EAN as a permanent match for your team |
| Profitability | Read summaries, SKU lists, breakdowns, P&L, and payouts |

### Tools

Read-only: Check Price List Status, Check Product Restriction, Check Restriction Status, Check Supplier Search Status, Find Purchase Orders, Get Account Context, Get Brand Analysis, Get Buy Feed, Get Next Actions, Get Payouts, Get Price List Leads, Get Product, Get Profitability Breakdown, Get Profitability Pnl, Get Profitability Summary, Get Repricer History, Get Repricer Performance, Get Restriction Check Results, Get Supplier Search Results, List Brand Analyses, List Price Lists, List Profitability Skus, List Repricer Products, List Repricer Strategies, List Restriction Checks, List Sku Costs, List Supplier Searches, List Suppliers.

Write or delete: Add Supplier, Assign Repricer Strategy, Clear Repricer Strategy Override, Create Purchase Order, Create Repricer Strategy, Create Restock Purchase Orders, Delete Repricer Strategy, Edit Purchase Order, Edit Repricer Strategy, Match Product Identifiers, Search Supplier, Set Repricer Map Price, Set Repricer Product Limits, Set Repricer Product Status, Set Sku Costs, Start Brand Analysis, Start Price List Analysis, Start Restriction Check, Update Next Action, Update Supplier.

The hosted server is the source of truth for tool names and schemas.

## Notes

- The agent cannot buy anything from a supplier. It can draft a purchase order inside Seller Assistant and shows the supplier, quantities, and costs first.
- Price list analysis and restriction checks run in the background. A large file can take several minutes.
- Use `https://mcp.sellerassistant.app/mcp` exactly. A trailing slash, a missing `/mcp` path, or the `www` domain will fail.
- If you get an authorization error, remove the server, add it again, and finish the sign-in.

## Docs

- MCP page: https://www.sellerassistant.app/mcp/
- What is Seller Assistant MCP Server: https://help.sellerassistant.app/en/articles/15181770-what-is-seller-assistant-mcp-server
- How to connect MCP Server to Claude: https://help.sellerassistant.app/en/articles/15193011-how-to-connect-mcp-server-to-claude
- MCP Registry: `app.sellerassistant/seller-assistant`

## License

MIT
