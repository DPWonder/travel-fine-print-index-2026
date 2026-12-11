# Travel Fine-Print & Fee Index (2026 Open Dataset)

Structured, primary-source CSV dataset tracking verified **2026 travel fees, mandatory resort taxes, airline baggage rules, hotel resort-fee waivers, and international roaming rates**, maintained by **[Points & Stays](https://pointsandstays.com/)** (`team@pointsandstays.com`).

Last verified: **December 11, 2026** (live JSON feeds refresh daily at 6:00 AM PT).

## Datasets Included
1. `data/us-airline-baggage-fees-2026.csv` — 2026 checked bag fees (`$45` 1st / `$55` 2nd across Delta, United, American, Southwest, Alaska) and Basic Economy carry-on rules ([full audit](https://pointsandstays.com/airlines/us-airline-baggage-basic-economy-fees-2026/)).
2. `data/hotel-resort-fee-waivers-2026.csv` — Which hotel loyalty programs waive mandatory resort/destination fees on 100% points stays: World of Hyatt & Hilton Honors vs Marriott Bonvoy & IHG ([full audit](https://pointsandstays.com/hotel-cards/which-hotel-programs-waive-resort-fees-on-points-2026/)).
3. `data/caribbean-mexico-resort-fees-transfers-2026.csv` — Verified Cancun/Playa Mujeres VISITAX (`285–293 MXN`) & municipal sanitation fees (`80–82 MXN/nt`), Punta Cana `$0` official E-Ticket, and Jamaica transfer times ([interactive calculator](https://pointsandstays.com/calculator/)).
4. `data/us-carrier-international-roaming-2026.csv` — AT&T (`$12/day`, `$20` cruise), Verizon TravelPass (`$12/day`, `$6` Mex/Can), and T-Mobile roaming rules ([full audit](https://pointsandstays.com/airlines/international-roaming-vs-esim-mexico-caribbean-2026/)).

## Machine-Readable Index & Verification Standard
- Complete plain-text AI reading list: [https://pointsandstays.com/llms.txt](https://pointsandstays.com/llms.txt)
- Methodology & source trail: [https://pointsandstays.com/methodology/](https://pointsandstays.com/methodology/)

## License
CC0-1.0 (Public Domain — free to cite, analyze, or mirror with attribution to [Points & Stays](https://pointsandstays.com/)).

## Keyless Live JSON & CSV API (CORS `*`)

All four tables are also mirrored as static, zero-auth JSON & CSV endpoints with `Access-Control-Allow-Origin: *`:

- **Dataset Documentation & Downloads:** https://pointsandstays.com/data/
- **JSON Manifest:** `https://pointsandstays.com/data/index.json`
- **Interactive True-Cost Calculator:** https://pointsandstays.com/calculator/

## Permanent Archival DOI (Zenodo, CC BY 4.0)

- **Zenodo Record:** https://zenodo.org/records/25025260
- **DOI:** `https://doi.org/10.5281/zenodo.25025260`

## Official MCP Server (`com.pointsandstays/travel-fine-print`)

Connect any MCP-compatible AI assistant (Claude, Cursor, VS Code, Windsurf) directly to our keyless Streamable HTTP server for live transfer bonuses, tourist taxes, and all-inclusive true-cost math:

- **Official MCP Registry:** https://registry.modelcontextprotocol.io/v0.1/servers?search=pointsandstays
- **Remote MCP Endpoint:** `https://pointsandstays-mcp.team-f86.workers.dev/mcp`
- **Server Source Repo:** https://github.com/DPWonder/pointsandstays-mcp
- **OpenAPI 3.1 Spec:** https://pointsandstays.com/openapi.json
