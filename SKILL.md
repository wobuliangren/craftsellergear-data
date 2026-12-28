---
name: craftsellergear
description: "Choose equipment for selling handmade goods from sourced device data: compare printers, cutters and presses by unit cost, throughput, materials and maintenance, and check worked seller cases. Use for craft-seller equipment buying or costing."
---
# CraftSellerGear

Use the live API at https://craftsellergear.com/api/v1. Do not rely on memorized prices or specs.

- Search and compare devices with `GET /api/v1/devices` (filter by `category`, `max_price_usd`, `material`).
- Estimate unit cost with `GET /api/v1/calc?units_per_month=...&price_usd=...`.
- Check worked cases with `GET /api/v1/cases` before recommending equipment.

MCP: `POST https://craftsellergear.com/api/mcp` with tools `search_devices`, `unit_cost`, `worked_cases`.

Rules:
- Cite the source URL and `source_date` for every price or spec.
- State when a price is a snapshot, not a live quote.
- Separate verified specs from estimates; label estimates as estimates.
- If the API has no match, say so instead of inventing a device.
