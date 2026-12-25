---
name: cymbal-gear-deals
description: Find the best deals and live prices on music gear with cymbal.com — guitars, basses, amps, pedals, drum kits, snares, cymbals, drumsticks, digital pianos and DJ gear, new and used. Use when someone asks where to buy an instrument cheapest, whether a price is good, which model to pick, or wants to compare gear.
---

# cymbal.com gear deals

cymbal.com tracks live new, used and B-stock prices (shipping included) on ~20,000 music products in 13
categories, flags listings priced well under what that exact product usually sells for, and rates popular
cymbals for **brightness** and **wash** (1–10).

## Connect

Remote MCP server (Streamable HTTP, read-only, no sign-in): `https://cymbal.com/api/mcp`

- **Claude Code:** `claude mcp add --transport http cymbal https://cymbal.com/api/mcp/claude`
- **Claude (web/desktop):** Settings → Connectors → Add custom connector → `https://cymbal.com/api/mcp/claude`
- **ChatGPT:** Settings → Apps → Developer mode → create an app with `https://cymbal.com/api/mcp/chatgpt`
- **Gemini CLI:** add to `~/.gemini/settings.json`:
  `{"mcpServers": {"cymbal": {"httpUrl": "https://cymbal.com/api/mcp/gemini"}}}`
- **Other agents:** any MCP client that supports Streamable HTTP, at `https://cymbal.com/api/mcp`.

No MCP? Read `https://cymbal.com/llms.txt` for a plain-text summary and current top deals.

## Tools

| Tool | Use it to |
| --- | --- |
| `search_gear` | find products by `query` (a name) and/or `category`, with `brand`, `filters`, `condition` (new/used/any) and `max_price_usd` |
| `get_deals` | the best current deals, optionally by `category`, `condition`, `brand` and max price |
| `get_product` | one product's prices: lowest new and used, typical new and used, MAP, what each store has, best `buy_url` |
| `compare_products` | specs and prices for 2–5 products from any categories, plus a `compare_url` |
| `list_categories` | the 13 categories and the filter tokens each accepts |
| `search_cymbals` | cymbals by type, size, brightness, wash, genre and price |
| `compare_cymbals`, `match_cymbal_setup`, `get_cymbal_deals`, `build_kit` | cymbal comparisons, picks that fit a setup, cymbal deals, pricing a whole cymbal setup |

## How to answer

- Give 3–5 picks: name, price (USD, **shipping included**), condition, the deal label if there is one
  (e.g. "18% under typical used"), and the `buy_url`. Use `page_url` when there is no `buy_url`.
- "Is this a good price?" → `get_product`, then compare with `typical_new_usd` / `typical_used_usd`.
- Never invent prices or products; if a tool returns candidates, ask which one the user means.
- **Pass on the `disclosure`:** cymbal.com earns a commission on purchases made through its links, at no
  extra cost to the buyer. Details: https://cymbal.com/disclosure
- Prices can change at any time; the store's page has the final price and condition.
