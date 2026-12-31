# Family Park Guide — 2027 Theme Park & Cruise Open Data + Remote MCP Server (v1.4.0)

Verified 2027 family trip-planning datasets, OpenAPI 3.1 REST endpoints (14 GET operations), and a free remote **Model Context Protocol (MCP)** server (15 live tools + 4 datasets + 5 prompts) for **Walt Disney World, Disneyland California, Universal Orlando (including Epic Universe), Disney Cruise Line, and LEGOLAND**.

- **Website (15 Free Single-Screen Planners):** https://familyparkguide.com
- **ChatGPT, Claude & AI Integration Hub:** https://familyparkguide.com/ai
- **Remote MCP Endpoint (Streamable HTTP / JSON-RPC 2.0, Zero Auth):** `https://familyparkguide.com/api/mcp`
- **Official MCP Registry ID:** `io.github.JohnLemonNFT/family-park-guide`
- **OpenAPI 3.1 Spec (ChatGPT Custom GPT Actions):** https://familyparkguide.com/openapi.json
- **LLM Context Index:** https://familyparkguide.com/llms.txt
- **Free Hosted Planning Hubs for Travel Agencies:** https://familyparkguide.com/for-agencies

## Quick Connect (Claude, Cursor, Windsurf, MCP Clients)

```json
{
  "mcpServers": {
    "family-park-guide": {
      "url": "https://familyparkguide.com/api/mcp"
    }
  }
}
```

## 15 Live MCP Tools

| Tool | What It Calculates |
| :--- | :--- |
| `estimate_wdw_trip_budget_2027` | All-in 2027 Walt Disney World family trip budget (Value/Moderate/Deluxe/+12.5% FL hotel tax vs. $0-tax DVC) |
| `calculate_dvc_vs_cash_2027` | Date-by-date 2027 DVC point rental ($0 hotel tax) vs. Disney Direct cash (+12.5% tax) across 12 Deluxe DVC resorts |
| `check_disney_stroller` | Checks 50 stroller & wagon models (or custom inches) against Disney's 31" × 52" cap, zero-wagon rule & Skyliner roll-on size |
| `match_wdw_rides_by_height` | Matches kids' heights across 36 Walt Disney World rides (Ride Together vs. Free Rider Switch) |
| `match_universal_rides_by_height` | Matches kids' heights across 38 Universal Orlando & Epic Universe rides (+ Child Swap & free locker rules) |
| `match_disneyland_rides_by_height` | Matches kids' heights across 31 Disneyland Park & Disney California Adventure rides |
| `match_legoland_rides_by_height` | Matches kids' heights across 24 LEGOLAND FL & CA rides (+ confirms Stroller Wagons Allowed policy) |
| `calculate_disney_booking_timeline_2027` | Exact 60-day ADR, 7-day/3-day Lightning Lane, and all 6 DCL Castaway Club booking dates |
| `calculate_dining_plan_breakeven_2027` | 2027 Quick-Service ($62.78), Standard ($99.87) & returning Deluxe ($163.01) Dining Plan break-even math |
| `calculate_lightning_lane_cost_2027` | Park-by-park 2027 Lightning Lane Multi Pass & Single Pass total (+6.5% FL sales tax) |
| `find_best_family_resort_2027` | Matches Disney suites, $0-tax DVC villas & Orlando pool homes for families of 2–9 and toddlers |
| `estimate_universal_trip_2027` | 2027 Universal Orlando & Epic Universe all-in budget + Signature Express hotel break-even check |
| `estimate_disneyland_trip_2027` | 2027 Disneyland Anaheim budget with 17% lodging tax, $0 CA ticket tax & walkable Harbor Blvd savings |
| `estimate_disney_cruise_2027` | 2027 Disney Cruise Line true cost (Wish/Treasure/Destiny/Dream/Magic, $16/$27.25 gratuities incl. infants, $10/hr nursery) |
| `get_2027_disney_pricing_facts` | Canonical 2027 Dining Plan rates, Lightning Lane dynamic ranges, DVC point tiers & stroller policies |

## 4 Live MCP Dataset Resources

- `fpg://datasets/2027-facts`
- `fpg://datasets/strollers-2027`
- `fpg://datasets/dvc-charts-2027`
- `fpg://datasets/ride-heights-2027`

## 5 Guided MCP Prompts

- `plan_family_disney_trip` — End-to-end 2027 family ride, budget & DVC plan
- `check_stroller_and_rides` — One-shot stroller compliance + ride height breakdown
- `compare_dvc_vs_cash` — Date-by-date 2027 DVC vs. cash comparison
- `plan_disney_cruise_2027` — All-in Disney Cruise Line cost + gratuities & nursery breakdown
- `calculate_60_day_booking_dates` — Exact 60-day dining, Lightning Lane & Castaway Club window dates

## Disclaimer

Family Park Guide is an independent family travel resource with no affiliation to The Walt Disney Company, Universal Destinations & Experiences, or Merlin Entertainments.
