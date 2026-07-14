---
name: riskpulse
title: "RiskPulse"
description: "Geopolitical and hazard risk intelligence: country risk profiles from World Bank governance indicators, travel safety, live security alerts, sanctions screening (OFAC/EU/UN), supply chain risk, evacuation plans, and a deterministic USGS earthquake check."
use_case: "Use for pre-dispatch risk checks before sending agents or assets into a region: recent earthquakes near a point, live security alerts, travel advisories, country and supply-chain risk profiles, sanctions exposure screening, and evacuation planning."
category: data
service_url: https://riskpulse.theaslangroupllc.com
openapi:
  path: openapi.json
---

RiskPulse answers "is it safe to operate there?" — for a country, a city, a
counterparty, or a point on the map. 11 endpoints. Highlights:

- `GET /api/risk/quake-check?lat=&lon=&radius_km=` — deterministic seismic
  tick straight from the USGS FDSN event catalog: every event near a point
  (magnitude, depth, distance, time) over the last N days, or the global M5+
  feed with no point given. Identical inputs return identical output — built
  for automated pre-dispatch checks. ~$0.01.
- `GET /api/risk/alerts?location=` — live situational security alerts for a
  specific location with actionable guidance. ~$0.10.
- `GET /api/risk/travel?country=` — advisory level (1-4), crime and health
  risks, entry requirements, and safe/avoid areas. ~$0.08.
- `GET /api/risk/country?country=` — six-dimension risk profile (political,
  economic, security, health, natural disaster, legal) grounded in World Bank
  governance indicators. ~$0.10.
- `GET /api/risk/sanctions?entity=` — OFAC, EU, and UN sanctions exposure
  with official screening resources. ~$0.15.
- Plus `business` (market-entry risk), `compare` (2-4 countries), `supply`
  (concentration risk and disruption scenarios, ~$0.15), `evac` (48-hour
  evacuation plan), `expat`, and `nomad`.

Every endpoint is x402-gated and the 402 advertises USDC on **both Solana
mainnet and Base** — pay with either.

## Spend-aware usage

- For "anything shaking near X?" use `quake-check` ($0.01) — do not buy a
  full `country` profile for a seismic question.
- Country-level profiles (`country`, `travel`, `business`) change slowly —
  cache per country for the session; only `alerts` and `quake-check` are
  worth re-calling on the same day.
- `sanctions` output is a screening aid with official resources, not a legal
  determination — treat a hit as "escalate to a human", not "act".
- Pass the narrowest scope: a specific `city` for nomad, an `industry` for
  business — broad queries cost the same but return more to filter.
