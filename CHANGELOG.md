# Changelog

## 2.2.0

- Added eight skills: `check-product`, `analyze-price-list`, `research-brand`, `find-suppliers`, `check-restrictions`, `create-purchase-order`, `review-profit`, and `review-repricer`.
- Added Claude Code packaging in `.claude-plugin/`. Codex reads the same files.
- Added `.mcp.json` for clients that look for the MCP server under that name. It has the same content as `mcp.json`.
- Updated the tool list in the README to match the hosted server.

## 2.0.0

- Added the `seller-assistant` MCP server pointing at `https://mcp.sellerassistant.app/mcp`.
- Auth uses OAuth with a Seller Assistant account. No API key to configure.
- Version matches the MCP Registry entry `app.sellerassistant/seller-assistant` 2.0.0.
