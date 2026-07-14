---
name: waterpulse
title: "WaterPulse"
description: "Water intelligence from official US sources: USGS streamflow and groundwater, a deterministic single-gauge tick, US Drought Monitor status, EPA water quality, flood risk with FEMA context, aquifer sustainability, and global water stress by basin."
use_case: "Use for flood-risk checks before routing vehicles or siting assets, river-gauge ticks for navigation and irrigation control, drought and streamflow monitoring, water-quality lookups, aquifer sustainability, and global water stress by country or basin."
category: data
service_url: https://waterpulse.theaslangroupllc.com
openapi:
  path: openapi.json
---

WaterPulse reads America's water instruments — USGS gauges, the US Drought
Monitor, EPA's Water Quality Portal — and adds global stress intelligence.
10 endpoints. Highlights:

- `GET /api/water/gauge?site=` — deterministic single-gauge tick: latest
  discharge (cfs) and gage height (ft) for one USGS site plus the 7-day
  min/max range, straight from the instrument. Built for control loops and
  monitoring agents. ~$0.01.
- `GET /api/water/flood-risk?location=` — live flood risk combining USGS
  stream gauges, upstream conditions, and FEMA flood-zone context, with a
  72-hour outlook. ~$0.15.
- `GET /api/water/streamflow?state=&site=` — river discharge across USGS
  gauge stations with flood-stage and low-flow context. ~$0.05.
- `GET /api/water/drought?state=` — US Drought Monitor D0-D4 breakdown with
  a 12-week trend and impact assessment. ~$0.08.
- `GET /api/water/quality?state=&parameter=` — contaminant levels versus EPA
  MCLs with recommended action. ~$0.08.
- Plus `groundwater` (USGS well levels), `aquifer` (depletion and
  sustainability, ~$0.15), `global-stress` (country/basin water stress,
  ~$0.15), `agriculture-use` (irrigation demand and curtailments, ~$0.15),
  and `supply-brief` (municipal supply deep-dive, ~$0.50).

Every endpoint is x402-gated and the 402 advertises USDC on **both Solana
mainnet and Base** — pay with either.

## Spend-aware usage

- Monitoring a river? `gauge` ($0.01) with the exact USGS site ID is the
  cheapest repeatable read — use `streamflow` only for state-wide discovery,
  then pin the site ID.
- Gauges report on 15-60 min cadence; polling more often than every 15
  minutes buys the same reading.
- `drought`, `aquifer`, and `global-stress` move on weekly-to-quarterly
  scales — one call per region per session.
- Bad site IDs still settle payment — validate the USGS site number before
  calling `gauge`.
