# LowK3y War Activity Tracker 0.1.1

- Fixed ranked-war report parsing. Torn's API v2 nests factions and member scores under `rankedwarreport.factions`; v0.1.0 looked only at top-level `factions`, producing “Faction not found in report” for valid responses. The existing top-level fallback is retained.
- Verified that the ranked-war list still uses `rankedwars` and that war IDs are unchanged. The launcher, score sorting, existing messages, read-only requests, API-key handling and update URLs are unchanged.
- Tested with mocked Torn API v2 responses, including a legacy response and error cases. Live Torn PDA and authenticated API calls were not tested.

Source: [Torn API v2 OpenAPI specification](https://www.torn.com/swagger/openapi.json), `FactionRankedWarResponse` and `FactionRankedWarReportResponse`.
