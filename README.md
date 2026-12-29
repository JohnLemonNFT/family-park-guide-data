# Family Park Guide — 2027 Theme Park & Cruise Open Data + Remote MCP Server

Verified 2027 family trip-planning datasets, OpenAPI 3.1 REST endpoints, and a free remote **Model Context Protocol (MCP)** server for **Walt Disney World, Disneyland California, Universal Orlando (including Epic Universe), Disney Cruise Line, and LEGOLAND**.

- **Website (15 Free Single-Screen Planners):** https://familyparkguide.com
- **Remote MCP Endpoint (Streamable HTTP / JSON-RPC 2.0, No Auth Required):** `https://familyparkguide.com/api/mcp`
- **OpenAPI 3.1 Spec (ChatGPT Custom GPT Actions):** https://familyparkguide.com/openapi.json
- **LLM Context Index:** https://familyparkguide.com/llms.txt

## Quick Connect (Claude, Cursor, Windsurf, MCP Clients)

Add our zero-auth remote MCP server directly to any MCP client:

```json
{
  "mcpServers": {
    "family-park-guide": {
      "url": "https://familyparkguide.com/api/mcp"
    }
  }
}
```

## 10 Live MCP Tools

| Tool | What It Calculates |
| :--- | :--- |
| `check_disney_stroller` | Checks 50 stroller & wagon models (or custom inches) against Disney's 31" × 52" cap, zero-wagon rule, and Skyliner roll-on size |
| `calculate_dvc_vs_cash_2027` | Date-by-date 2027 DVC point rental ($0 hotel tax) vs. Disney Direct cash (+12.5% FL hotel tax) across 12 Deluxe DVC resorts |
| `match_wdw_rides_by_height` | Matches kids' heights across 36 Walt Disney World rides (Ride Together vs. Free Rider Switch) |
| `match_universal_rides_by_height` | Matches kids' heights across 38 Universal Orlando & Epic Universe rides (+ Child Swap & mandatory free locker alerts) |
| `match_disneyland_rides_by_height` | Matches kids' heights across 31 Disneyland Park & Disney California Adventure rides |
| `match_legoland_rides_by_height` | Matches kids' heights across 24 LEGOLAND FL & CA rides (+ confirms Stroller Wagons Allowed policy) |
| `estimate_universal_trip_2027` | 2027 Universal Orlando & Epic Universe all-in budget + Signature Express hotel break-even check |
| `estimate_disneyland_trip_2027` | 2027 Disneyland Anaheim budget with 17% lodging tax, $0 CA ticket tax & walkable Harbor Blvd savings |
| `estimate_disney_cruise_2027` | 2027 Disney Cruise Line true cost (Wish/Treasure/Destiny/Dream/Fantasy/Magic/Wonder, $16/$27.25 gratuities incl. infants, $10/hr nursery) |
| `get_2027_disney_pricing_facts` | Canonical 2027 Dining Plan rates, Lightning Lane dynamic ranges, DVC point tiers & stroller policies |

## 3 Guided MCP Prompts

- `plan_family_disney_trip` — End-to-end 2027 family ride, budget & DVC plan
- `check_stroller_and_rides` — One-shot stroller compliance + ride height breakdown
- `compare_dvc_vs_cash` — Date-by-date 2027 DVC vs. cash comparison

## Open JSON Datasets (`/data`)

- `data/strollers-2027.json` — 50 stroller & wagon dimensions + Skyliner roll-on rules
- `data/wdw-rides-2027.json` — 36 Walt Disney World rides + height & Lightning Lane tiers
- `data/universal-rides-2027.json` — 38 Universal Orlando & Epic Universe rides + locker rules
- `data/disneyland-rides-2027.json` — 31 Disneyland & DCA rides
- `data/legoland-rides-2027.json` — 24 LEGOLAND Florida & California rides
- `data/dvc-charts-2027.json` — 12 DVC resorts, 2027 point tiers & travel periods
- `data/pricing-2027.json` — 2027 Dining Plan, Lightning Lane & tax facts
- `data/best-months-2027.json` — 2027 month-by-month weather, crowd & Easter March 28 shift

## Disclaimer

Family Park Guide is an independent family travel resource with no affiliation to The Walt Disney Company, Universal Destinations & Experiences, or Merlin Entertainments.
