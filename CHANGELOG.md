# Changelog

## 2.1.0

- Added six skills: `analyze-price-list`, `check-product`, `create-purchase-order`, `plan-restock`, `review-profit`, and `review-repricer`.
- Added `.mcp.json` for directories that look for the MCP server under that name. It has the same content as `mcp.json`.
- Updated the tool list in the README to match the hosted server.

## 2.0.0

- Added the `seller-assistant` MCP server pointing at `https://mcp.sellerassistant.app/mcp`.
- Auth uses OAuth with a Seller Assistant account. No API key to configure.
- Version matches the MCP Registry entry `app.sellerassistant/seller-assistant` 2.0.0.
