# Seller Assistant

Plugin that connects your agent to [Seller Assistant](https://www.sellerassistant.app) through the official remote [Model Context Protocol](https://modelcontextprotocol.io/) server.

Check products, brands, and supplier price lists, find suppliers, check selling restrictions, and review profit and repricing in your Seller Assistant account, right from chat.

## Install

### Cursor

1. Open **Customize** in the sidebar.
2. Search for **Seller Assistant** in the marketplace.
3. Click **Install**, then finish the Seller Assistant sign-in.

If the plugin is not in the marketplace, add the MCP server from the [MCP](#mcp) section to your Cursor MCP settings.

### Claude Code and Codex: ask your AI

Paste this into Claude Code or Codex:

```
Install the Seller Assistant plugin from https://github.com/sellerassistant/seller-assistant-mcp. Use the install commands in its README, then tell me how to sign in.
```

### Claude Code

```
claude plugin marketplace add sellerassistant/seller-assistant-mcp
claude plugin install seller-assistant@seller-assistant
```

Or, inside a session:

```
/plugin install seller-assistant --marketplace sellerassistant/seller-assistant-mcp
```

Start a new session, run `/mcp`, choose `seller-assistant`, and sign in with your Seller Assistant account.

### Codex

```
codex plugin marketplace add sellerassistant/seller-assistant-mcp
codex plugin add seller-assistant@seller-assistant
codex mcp login seller-assistant
```

The last command opens the Seller Assistant sign-in page.

## Skills

| Skill | Ask it | What you get |
| --- | --- | --- |
| `check-product` | "Is B0CZ552H67 worth buying at $8?" | Buy, maybe, or skip, with the reason |
| `analyze-price-list` | "Which items in this supplier file make money?" | The leads that pass your buying criteria, each with a verdict |
| `research-brand` | "Is Cambro a good brand to resell?" | Contact, maybe, or skip: is it reseller friendly, does it sell, does Amazon stay out |
| `find-suppliers` | "Who sells Cambro wholesale?" | Suppliers in the order to contact them |
| `check-restrictions` | "Which of these can I sell?" | Sell now, needs approval, cannot sell |
| `create-purchase-order` | "What should I reorder with $5,000?" | What to buy next, as draft purchase orders |
| `review-profit` | "Which products lose money?" | Real profit, losing SKUs, best and worst suppliers |
| `review-repricer` | "Why am I losing the Buy Box?" | Pricing problems and a fix for each one |

The verdicts use your own buying criteria from Seller Assistant. If you have not set any, they use the Seller Assistant defaults and say so.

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
