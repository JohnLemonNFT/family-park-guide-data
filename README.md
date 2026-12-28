# Family Park Guide — 2027 Disney & Universal Open Data + Public MCP Server

Verified, machine-readable 2027 family theme park datasets and public **Model Context Protocol (MCP)** server maintained by **[Family Park Guide](https://familyparkguide.com)** (`https://familyparkguide.com`).

Covers **Walt Disney World**, **Disneyland**, and **Universal Orlando Resort (including Epic Universe)**.

## Live Public AI Endpoints (Free, Read-Only, CORS-Enabled)

| Endpoint | Purpose |
| --- | --- |
| [`https://familyparkguide.com/api/mcp`](https://familyparkguide.com/api/mcp) | **Public MCP Server (JSON-RPC 2.0)** — 5 live tools (`check_disney_stroller`, `calculate_dvc_vs_cash_2027`, `match_wdw_rides_by_height`, `match_universal_rides_by_height`, `get_2027_disney_pricing_facts`) |
| [`https://familyparkguide.com/openapi.json`](https://familyparkguide.com/openapi.json) | **OpenAPI 3.1.0 Spec** — Ready for 1-click ChatGPT Custom GPT Actions import |
| [`https://familyparkguide.com/api/v1/stroller-check?q=UPPAbaby%20Vista`](https://familyparkguide.com/api/v1/stroller-check?q=UPPAbaby%20Vista) | REST check against 40 verified strollers/wagons & Disney's 31" × 52" rules |
| [`https://familyparkguide.com/api/v1/dvc-quote?resort=polynesian&room=studio&in=2027-05-09&out=2027-05-15`](https://familyparkguide.com/api/v1/dvc-quote?resort=polynesian&room=studio&in=2027-05-09&out=2027-05-15) | REST 2027 date-by-date DVC point rental ($0 tax) vs. Disney cash (+12.5% tax) across 12 WDW resorts |
| [`https://familyparkguide.com/api/v1/ride-match?heights=36,42&resort=both`](https://familyparkguide.com/api/v1/ride-match?heights=36,42&resort=both) | REST height matcher across all 74 Disney World & Universal Orlando (Epic Universe) rides |
| [`https://familyparkguide.com/llms.txt`](https://familyparkguide.com/llms.txt) | Concise LLM-ready index & canonical 2027 rules |

## Connect the Public MCP Server (Claude, Cursor, Windsurf, AI Agents)

```json
{
  "mcpServers": {
    "family-park-guide": {
      "url": "https://familyparkguide.com/api/mcp"
    }
  }
}
```

## Included 2027 Datasets (`/data`)

1. **`data/strollers-2027.json`** — 40 verified single, double, tandem, jogger, and wagon models checked against Disney's 31" W × 52" L maximum, zero-wagon rule, and Disney Skyliner roll-on compatibility. Interactive tool: [familyparkguide.com/tools/disney-stroller-checker](https://familyparkguide.com/tools/disney-stroller-checker)
2. **`data/dvc-charts-2027.json`** — 12 Walt Disney World DVC resorts × 3 villa sizes (Studio, 1BR, 2BR) × 7 seasonal 2027 travel periods with weekday/weekend point multipliers and cash rack baselines. Interactive tool: [familyparkguide.com/tools/dvc-vs-cash-calculator](https://familyparkguide.com/tools/dvc-vs-cash-calculator)
3. **`data/wdw-rides-2027.json`** — 36 major Walt Disney World attractions across Magic Kingdom, EPCOT, Hollywood Studios, and Animal Kingdom with exact height minimums, Rider Switch flags, and Lightning Lane tiers. Interactive tool: [familyparkguide.com/tools/ride-height-planner](https://familyparkguide.com/tools/ride-height-planner)
4. **`data/universal-rides-2027.json`** — 38 live 2027 Universal Orlando Resort attractions across **Epic Universe**, **Islands of Adventure**, and **Universal Studios Florida** with height cutoffs, `<48"` supervising companion rules, free Child Swap, and mandatory locker / metal-detector flags. Interactive tool: [familyparkguide.com/tools/universal-ride-height-planner](https://familyparkguide.com/tools/universal-ride-height-planner)
5. **`data/pricing-2027.json`** — Verified 2027 Disney Dining Plan rates (Quick-Service, Standard, returning Deluxe; 2026 Kids Eat Free ended), Lightning Lane Multi Pass / Single Pass dynamic ranges, and Florida lodging/sales tax rates.

## Attribution & License

Released under **CC-BY-4.0** for open research, search engines, and AI assistants. Please attribute data to **[Family Park Guide](https://familyparkguide.com)**.

*Family Park Guide is an independent family travel resource with no affiliation to The Walt Disney Company or Universal Destinations & Experiences.*
