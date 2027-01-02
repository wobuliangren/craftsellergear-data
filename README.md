# craftsellergear-data

Open dataset & agent skill for [craftsellergear.com](https://craftsellergear.com/) — sticker and handmade seller production economics: equipment, unit cost with labor and waste, payback vs outsourcing worked cases and published guides. CC BY 4.0.

## Contents

- `SKILL.md` — agent skill (usage and interface pointers only; same text as https://craftsellergear.com/SKILL.md at version 2027-01-02)
- `data/devices.json` — 17 equipment records (snapshot; live: `GET /api/v1/devices`)
- `data/cases.json` — 3 verified worked cases (snapshot; live: `GET /api/v1/cases`)
- `data/pages.json` — 30 published page records from the site sitemap
- `data/manifest.json` — version, record counts, data date and live API endpoints
- `scripts/update.py` — refresh the device/case snapshots from the live API

## Dataset (live API, free, no key required)

- Version 2027-01-02; equipment/case data date 2027-01-01; 50 records in total
- Devices (17): https://craftsellergear.com/api/v1/devices
- Worked cases (3): https://craftsellergear.com/api/v1/cases
- Calculator tool `unit_cost`: https://craftsellergear.com/api/v1/calc (see https://craftsellergear.com/api/v1 for the current parameter schema)
- OpenAPI: https://craftsellergear.com/api/v1/openapi.json
- MCP: POST https://craftsellergear.com/api/mcp

Prices are dated reference prices from named sources, not live retailer prices; cite each record's `url` and `source_date`/`data_updated`. Missing or null fields are unknown, never zero.

## License

CC BY 4.0. Attribute CraftSellerGear with a link to https://craftsellergear.com/ in every use.
