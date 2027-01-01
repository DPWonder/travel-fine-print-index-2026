# Travel Fine-Print & Fee Index (2026–2027 Open Dataset)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25025260.svg)](https://doi.org/10.5281/zenodo.25025260)
[![Points & Stays MCP connector](https://glama.ai/mcp/connectors/com.pointsandstays/travel-fine-print/badges/score.svg)](https://glama.ai/mcp/connectors/com.pointsandstays/travel-fine-print)

Structured, primary-source CSV and live JSON open dataset tracking verified **2026–2027 travel fees, mandatory resort taxes, airline baggage rules, hotel resort-fee waivers, club-upgrade surcharges, international roaming rates, points transfer bonuses, and Q1 2027 all-inclusive resort rates**, maintained by **[Points & Stays](https://pointsandstays.com/)** (`team@pointsandstays.com`).

Last verified: **January 1, 2027** — [Q1 2027 Resort & Card-Reset Comparison Benchmark](./q1-2027-resort-and-credit-comparison.md) (all 3 live JSON feeds refresh daily at 6:00 AM PT).

## Daily-Refreshed Live JSON Feeds (3)

1. `data/live-dec-2026-offers.json` — Live 2027 H1 credit card resets ($300 Amex Platinum FHR 2-night minimum, $200 Hilton Aspire H1 resort credit, $25/mo Marriott Brilliant dining, Chase Jan 7 Sapphire referral cutoff), active transfer bonuses, and Q1 Wave cash-vs-points sweet spots ([live tracker](https://pointsandstays.com/live/dec-2026-bonuses-expiring-credits/)).
2. `data/live-travel-alerts.json` — Live Q1 2027 Mexico & Caribbean mandatory tourist taxes (Cancun VISITAX + municipal sanitation fee, Los Cabos `488 MXN` Embrace It tax, Punta Cana `$0` official E-Ticket, Jamaica Club Mobay), winter sargassum outlook, and US DOT automatic cash refund rules ([live tracker](https://pointsandstays.com/live/mexico-caribbean-resort-fees-travel-alerts/)).
3. `data/live-q1-2027-resort-deals.json` — Live Winter & Q1 2027 Mexico and Caribbean all-inclusive resort rate ranges (Jan–Feb vs March Spring Break), cheapest booking windows, peak blackout surges, and excluded tourist taxes across Cancun, Los Cabos, Punta Cana, and Jamaica ([live tracker](https://pointsandstays.com/live/q1-2027-winter-all-inclusive-resort-deals-wave-season/)).

## Verified Reference CSV Datasets (5)

1. `data/us-airline-baggage-fees-2026.csv` — 2026 checked bag fees (`$45` 1st / `$55` 2nd across Delta, United, American, Southwest, Alaska) and Basic Economy carry-on rules ([full audit](https://pointsandstays.com/airlines/us-airline-baggage-basic-economy-fees-2026/)).
2. `data/hotel-resort-fee-waivers-2026.csv` — Which hotel loyalty programs waive mandatory resort/destination fees on 100% points stays: World of Hyatt & Hilton Honors vs Marriott Bonvoy & IHG ([full audit](https://pointsandstays.com/hotel-cards/which-hotel-programs-waive-resort-fees-on-points-2026/)).
3. `data/caribbean-mexico-resort-fees-transfers-2026.csv` — Verified Cancun/Playa Mujeres VISITAX (`285–293 MXN`) & municipal sanitation fees (`80–82 MXN/nt`), Punta Cana `$0` official E-Ticket, and Jamaica transfer times ([interactive calculator](https://pointsandstays.com/calculator/)).
4. `data/us-carrier-international-roaming-2026.csv` — AT&T (`$12/day`, `$20` cruise), Verizon TravelPass (`$12/day`, `$6` Mex/Can), and T-Mobile roaming rules ([full audit](https://pointsandstays.com/airlines/international-roaming-vs-esim-mexico-caribbean-2026/)).
5. `data/all-inclusive-club-upgrade-surcharges-2026.csv` — Nightly Club/Preferred/Butler upgrade surcharges, direct-booking free airport transfer perks, and break-even thresholds across Excellence, Secrets, Atelier, Sandals, and Sanctuary Cap Cana ([full audit](https://pointsandstays.com/resorts/is-excellence-club-and-preferred-club-worth-it-2026/)).

## Official 6-Tool Cloudflare MCP Server (`com.pointsandstays/travel-fine-print`)

Connect any MCP-compatible AI assistant (Claude, Cursor, VS Code, Windsurf) directly to our keyless, zero-auth Streamable HTTP Cloudflare Workers MCP server exposing **6 read-only tools**:

- **Remote MCP Endpoint (No API Key / No Sign-In):** `https://pointsandstays-mcp.team-f86.workers.dev/mcp`
- **Official MCP Registry:** [`com.pointsandstays/travel-fine-print`](https://registry.modelcontextprotocol.io/v0.1/servers?search=pointsandstays) (`status: active`)
- **Glama MCP Connector:** [![Points & Stays MCP connector](https://glama.ai/mcp/connectors/com.pointsandstays/travel-fine-print/badges/score.svg)](https://glama.ai/mcp/connectors/com.pointsandstays/travel-fine-print)
- **Server Source Repo:** https://github.com/DPWonder/pointsandstays-mcp
- **OpenAPI 3.1 Spec:** https://pointsandstays.com/openapi.json

```json
{
  "mcpServers": {
    "points-and-stays": {
      "type": "streamable-http",
      "url": "https://pointsandstays-mcp.team-f86.workers.dev/mcp"
    }
  }
}
```

| Tool | Purpose |
|---|---|
| `get_live_transfer_bonuses` | Active Dec 2026 transfer bonuses, Dec 31 expiring credits countdown, and Q1 Wave sweet spots |
| `get_destination_fees_and_alerts` | Mexico & Caribbean tourist taxes, airport transfer rules, and winter sargassum outlook |
| `calculate_all_inclusive_true_cost` | Computes real out-of-pocket all-inclusive stay total (taxes, club upgrades, transfers, tips) |
| `get_airline_bag_and_delay_rules` | Verified 2026 US airline baggage fees, Basic Economy rules, and US DOT / EU261 refund triggers |
| `get_hotel_resort_fee_waivers` | Award resort-fee waiver policies, 5th-night-free rules, and club-upgrade break-even thresholds |
| `get_q1_2027_resort_rates` | Live Winter & Q1 2027 resort rate ranges, cheapest booking windows, and peak blackout surges |

## Keyless Live JSON & CSV API (CORS `*`)

All reference tables and daily-refreshed live JSON feeds are mirrored as static, zero-auth JSON & CSV endpoints with `Access-Control-Allow-Origin: *`:

- **Dataset Documentation & Downloads:** https://pointsandstays.com/data/
- **JSON Manifest:** `https://pointsandstays.com/data/index.json`
- **OpenAPI 3.1 Spec:** `https://pointsandstays.com/openapi.json`
- **Interactive True-Cost Calculator:** https://pointsandstays.com/calculator/

## Permanent Archival DOI (Zenodo, CC BY 4.0)

- **Zenodo Record:** https://zenodo.org/records/25025260
- **DOI:** [`10.5281/zenodo.25025260`](https://doi.org/10.5281/zenodo.25025260)

## Machine-Readable Index & Verification Standard

- **Complete plain-text AI reading list (`llms.txt`):** https://pointsandstays.com/llms.txt
- **Methodology & primary-source trail:** https://pointsandstays.com/methodology/

## License

- Reference CSV tables: **CC0-1.0** (Public Domain)
- Live JSON feeds & Zenodo archival snapshot: **CC BY 4.0** — free to cite, analyze, or mirror with attribution to **[Points & Stays](https://pointsandstays.com/)**.
