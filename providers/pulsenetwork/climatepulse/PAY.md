---
name: climatepulse
title: "ClimatePulse"
description: "Global weather intelligence: hyperlocal conditions and 7-day forecasts (MET Norway, 195 countries), severe-weather threat levels, real-time air quality and wildfire smoke, frost dates, and historical event-date odds from NASA POWER reanalysis."
use_case: "Use for mission or flight weather windows for drones and robot fleets, go/no-go calls for outdoor operations, severe-weather alerts, air-quality and smoke checks, frost and planting windows, and ranking event dates by historical rain/heat odds."
category: data
service_url: https://climatepulse.theaslangroupllc.com
openapi:
  path: openapi.json
---

ClimatePulse turns raw weather into operational decisions — is this window
flyable, is Saturday workable, should this event move. 11 endpoints, 1 km
resolution, 195 countries. Highlights:

- `GET /api/climate/forecast?location=&days=` — 7-day hyperlocal forecast with
  a per-day outdoor score and best/worst-day identification. The core input
  for planning a mission, delivery, or work window. ~$0.08.
- `GET /api/climate/now?location=` — real-time conditions (temperature,
  feels-like, UV, wind) with an outdoor score. ~$0.05.
- `GET /api/climate/severe?location=` — severe-weather threat level, active
  alerts, and a safety timeline. ~$0.08.
- `GET /api/climate/air` and `/api/climate/smoke` — real-time AQI with
  pollutant breakdown, and wildfire-smoke tracking with nearby active fires.
  ~$0.05 each.
- `GET /api/climate/event?location=&date=` — historical rain/heat/frost odds
  for a date (computed from NASA POWER reanalysis, not a forecast). ~$0.08.
  `/api/climate/date-pick` ranks 2-6 candidate dates (~$0.25) and
  `/api/climate/event-brief` adds the live 10-day forecast and a decision
  timeline (~$0.50).
- Plus `activity` (go/no-go rating for hiking, cycling, camping, etc.),
  `compare` (2-4 locations side by side), and `grow` (frost dates and
  planting calendar).

Every endpoint is x402-gated and the 402 advertises USDC on **both Solana
mainnet and Base** — pay with either.

## Spend-aware usage

- Start with `now` or `forecast`; call `severe` only when the forecast or an
  alert suggests risk. Most tasks need one call, not the whole chain.
- Weather changes on hour scale, not minute scale — cache results for the
  session and do not re-poll the same location within the hour.
- The historical-odds endpoints (`event`, `date-pick`, `event-brief`) return
  climatology that is stable for months — one call per venue+date is enough.
- Pass `lat,lon` when you have coordinates; it skips geocoding ambiguity and
  returns the same price.
