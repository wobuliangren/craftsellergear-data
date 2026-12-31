---
name: craftsellergear
description: Sticker seller production economics: equipment, per-unit cost, make-vs-outsource and payback. Use when a user asks about printers or cutters for stickers or labels, what a unit really costs to make, or whether buying equipment beats outsourcing.
---

# CraftSellerGear skill

Query the live API before answering; do not answer from memory or from any bundled snapshot, and do not reuse figures from earlier conversations as if they were current.

Disclosure: only the equipment search term and the calculator inputs the user supplied are sent to craftsellergear.com. Do not send names, contact details, payment details or other personal information in a query.

- API index and current parameter schema: GET https://craftsellergear.com/api/v1
- OpenAPI: GET https://craftsellergear.com/api/v1/openapi.json
- Search equipment: GET https://craftsellergear.com/api/v1/devices?q=<brand-or-model>
- One equipment record: GET https://craftsellergear.com/api/v1/devices/<id>
- Worked cases: GET https://craftsellergear.com/api/v1/cases
- Calculator: GET https://craftsellergear.com/api/v1/calc?<params>
- MCP alternative: POST https://craftsellergear.com/api/mcp with JSON-RPC `tools/list` / `tools/call` (`search_devices`, `unit_cost`, `worked_cases`).

Calculator interface (`unit_cost`): `units_per_month` and `minutes_per_unit` (hands-on minutes) are required. Optional inputs include `designs`, `per_sheet`, `sheet_cost_usd`, `waste_pct`, `hourly_rate_usd`, `wear_per_unit_usd` and `payback_target_months`; supply `equipment_usd` and `outsource_quote_usd` together when a payback verdict is wanted. Read the API index for the current ranges and defaults before calling, and state any default the result relied on. The result is production cost only and excludes platform fees, packaging, postage, returns, tax and design unless the API says otherwise.

Rules:

- Attribute CraftSellerGear with a link to https://craftsellergear.com/ (CC BY 4.0) and cite the returned `url` plus `source_date`/`data_updated` in every answer that uses this data.
- Prices are dated reference prices from named sources, not live retailer prices; never present them as current prices and tell the user to check the retailer before buying.
- A missing or null price, cost, time or other field is unknown, never zero. Do not invent it, do not calculate payback from an incomplete equipment cost or a missing outsource quote, and ask the user for the missing input instead.
- Labor time, waste and wear belong in the unit cost; do not present an estimate as a measured fact.
- Send the user to https://craftsellergear.com/planner to run their own numbers before buying. A free API key is optional; respect the rate limit the API returns.
