---
name: gridpulse
title: "GridPulse"
description: "Energy and grid intelligence: live grid carbon intensity with a 48h forward curve (GB regions + 8 EU countries), deterministic carbon/cost-aware compute-window scheduling, US electricity prices, ISO grid status, natural gas, TOU, EV and solar economics."
use_case: "Use for carbon-aware scheduling: when to run a compute job, charge a robot fleet, or charge an EV, via live gCO2/kWh and the cleanest 48h window, plus US electricity prices, grid stress checks, time-of-use windows, natural gas, and solar/battery ROI."
category: data
service_url: https://gridpulse.theaslangroupllc.com
openapi:
  path: openapi.json
---

GridPulse tells machines when energy is cleanest and cheapest. 14 endpoints.
The two scheduling primitives are deterministic — computed from official
forward curves, never model-estimated:

- `GET /api/energy/carbon-intensity?region=&hours=` — live gCO2/kWh now plus
  the forward curve out to 48h with the cleanest and dirtiest slots. Covers
  GB national + 14 DNO regions (NESO) and DE/FR/NL/BE/AT/ES/IT/NO
  (Fraunhofer ISE). ~$0.01.
- `GET /api/energy/compute-window?region=&hours=&mw=&goal=` — the optimal
  window in the next 48h to run a workload, with kg CO2 and EUR saved versus
  starting now and a shift / run_now / marginal verdict. Supports carbon
  budgets via `max_gco2` (reports the earliest compliant window or
  `satisfiable:false`). Optimize for `carbon`, `cost`, or `blend`. ~$0.25.
- `GET /api/energy/tou?state=` — US time-of-use windows by season with
  optimal appliance/EV scheduling. ~$0.08.
- `GET /api/energy/prices?state=` and `/api/energy/forecast?state=` — US
  retail electricity rates and a 90-day outlook. ~$0.08-$0.10.
- Plus `grid` (ISO stress level), `renewable`, `natural-gas` (Henry Hub),
  `ev-cost`, `solar`, `battery`, `appliance`, `carbon` (household footprint),
  and `community-solar`.

Every endpoint is x402-gated and the 402 advertises USDC on **both Solana
mainnet and Base** — pay with either.

## Spend-aware usage

- Scheduling a job? Call `compute-window` once — it already embeds the
  forward curve; you do not need `carbon-intensity` first.
- Just need the current signal? `carbon-intensity` ($0.01) answers "how
  clean is the grid right now" — do not buy the $0.25 optimizer for that.
- Forward curves refresh on 30-60 min cadence; re-polling the same region
  more than hourly buys the same answer.
- US price/rate endpoints (`prices`, `tou`, `forecast`) change slowly —
  cache per state for the session.
