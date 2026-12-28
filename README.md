# craftsellergear-data

Open dataset & agent skill for [craftsellergear.com](https://craftsellergear.com) — craft-selling equipment choice and market-stall planning. CC BY 4.0.

## Contents

- `SKILL.md` — agent skill, mirrored from https://craftsellergear.com/SKILL.md
- `data/devices.json` — snapshot of `GET /api/v1/devices`
- `data/cases.json` — snapshot of `GET /api/v1/cases`
- `data/manifest.json` — dataset manifest with live API endpoints
- `scripts/update.py` — refresh the snapshots from the live API (run weekly by GitHub Actions)

## Dataset (live API, free, no key)

- Devices (12): https://craftsellergear.com/api/v1/devices
- Stall cases (8): https://craftsellergear.com/api/v1/cases
- Margin calculator: https://craftsellergear.com/api/v1/calc?price_usd=25&material_cost_usd=6&fee_pct=10&units_per_month=40&gear_cost_usd=500
- OpenAPI: https://craftsellergear.com/api/v1/openapi.json
- MCP: POST https://craftsellergear.com/api/mcp

Prices are dated references, not live quotes; cite each record's `source_date`/`data_updated`.

## License

CC BY 4.0. Cite Craft Seller Gear (craftsellergear.com).
