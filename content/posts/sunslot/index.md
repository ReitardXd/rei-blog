---
title: "SunSlot: where will your clothes actually dry?"
date: 2026-12-20T20:00:00+05:30
draft: false
summary: "A shadow-aware sunlight map and rooftop drying-slot scheduler for dense Indian neighbourhoods, built for WeMakeDevs x AWS WinterHacks 2026."
description: "SunSlot maps building shadows hour by hour, combines them with the live weather forecast, and uses an OR-Tools CP-SAT scheduler to fairly assign households to shared rooftop drying slots."
tags: ["hackathon", "aws", "serverless", "optimization", "or-tools", "maplibre"]
categories: ["Projects"]
---

SunSlot is a shadow-aware sunlight map and rooftop drying-slot scheduler for dense Indian neighbourhoods. It shows where building shadows fall through the day, combines them with the live weather forecast to score every shared rooftop, and then fairly assigns households to drying slots.

We built it for WeMakeDevs x AWS WinterHacks 2026 (17–20 December). **[Try the live demo](https://main.d9qrnp4d15uvm.amplifyapp.com)** · **[Source on GitHub](https://github.com/ReitardXd/Sunslot_winterhacks)**

## The problem

In dense neighbourhoods like Perungudi and Palavakkam in Chennai, neighbouring buildings cast long winter shadows, and cloud cover changes hour by hour. Residents can't tell which rooftop will dry clothes best, or when.

Shared rooftop drying space is also limited, so deciding who gets the good midday slots is a fairness problem as much as a weather problem. SunSlot tackles both. We demoed it with 200 synthetic households and 12 rooftops.

## What it does

1. **A 3D shadow map.** An interactive MapLibre GL map of 363 OpenStreetMap buildings, with ground shadows that sweep across the day through a time slider and playback.
2. **Hourly rooftop scores.** Each rooftop gets an hourly drying score that combines its shadow exposure with the live Open-Meteo forecast, plus its best three-hour drying windows.
3. **A fair scheduler.** An OR-Tools CP-SAT model assigns households to shared (rooftop, two-hour) slots, and the app compares it on screen with first-come-first-served and greedy baselines.
4. **Cancellation handling.** When bookings are cancelled, SunSlot re-solves with and without a penalty for moving existing bookings, and shows exactly who moved and what it cost.

## How it works

### Shadows from sun position

Sun position comes from hand-written NOAA formulas (no external library), sampled every 15 minutes in Asia/Kolkata. The shading rule is simple: a rooftop at height *z* is shaded if a building at horizontal distance *d* along the sun's azimuth is taller than *z + d·tan(altitude)*. Sweeping each building footprint along the resulting shadow vector draws the ground shadows on the map.

Building heights come from OSM tags where present, a few hand-verified overrides, and footprint-area estimates for the rest. A toggle on the map shows which is which. Shadow polygons are precomputed for 18 December, so playback is instant, and the sun's path varies negligibly across the week.

### Weather-aware scoring

For each rooftop and hour:

```
effective = sunlit_fraction × direct + diffuse
```

Shadows block only the direct beam, not diffuse sky light, so on overcast hours shade barely matters. Rain of 0.2 mm or more vetoes the hour, and humidity, wind and rain probability adjust the score. These weights are defensible heuristics, not a calibrated drying model.

### The scheduler

Each decision is "household → (rooftop, start hour)". The hard constraints are rooftop capacity per hour, one slot per household, each household's availability window, and no slots in rain. The objective maximises slot quality, rewards serving everyone, penalises the worst-off household's regret, and rewards keeping an existing booking.

The solver is warm-started from the greedy plan. If it hits its time limit, it returns that plan with status `FALLBACK` instead of erroring.

### Rescheduling without chaos

After cancellations, two solves run in parallel under the same time limit, one with the move penalty and one without, so the comparison is fair and takes about one solve. Plans are versioned in DynamoDB with lineage (household set, parent version, note, timestamp), and a stale base version is rejected with HTTP 409 instead of silently overwriting.

## Architecture

![SunSlot architecture diagram](architecture.png)

The frontend (React, TypeScript, Vite, Tailwind, MapLibre GL) is a static build on AWS Amplify Hosting in ap-south-1. The browser calls one API Gateway HTTP API over HTTPS, throttled at 5 requests per second with a burst of 10 (HTTP 429 above that).

Behind it sits a single Lambda function, `SunSlotApi`, running a container image from Amazon ECR: FastAPI with Mangum, the Shapely shadow and availability engine, the Open-Meteo client, and the OR-Tools scheduler, with 3008 MB of memory and a 29-second timeout. The building, rooftop, household and forecast-snapshot data are baked into the image, and forecast and availability results are cached in Lambda memory.

Plan versions live in one pay-per-request DynamoDB table, written with conditional writes to catch version conflicts. Live forecasts come from Open-Meteo, with the baked snapshot as fallback. Logs go to CloudWatch with 14-day retention. Everything except the Amplify app is defined in AWS SAM.

**AWS services used:** Lambda (container image), API Gateway (HTTP API), ECR, DynamoDB, Amplify Hosting, CloudWatch Logs, IAM, and AWS SAM, plus boto3 and the AWS Lambda Python 3.12 base image.

## Results

Measured with the scheduler demo: 200 synthetic households, 12 rooftops, a 21 December forecast and an 8-second solver limit.

| Plan | Served | Worst-off slot quality | Total quality |
|---|---|---|---|
| First-come, first-served | 194 / 200 | 0.48 | 194.4 |
| Greedy best slot | 194 / 200 | 0.77 | 199.1 |
| **SunSlot (CP-SAT)** | **200 / 200** | **0.77** | **208.3** |

SunSlot serves every household and delivers 4.6% more total sunlight than greedy and 7.2% more than first-come. The worst-off household gets 0.77, against 0.48 under first-come. On this forecast greedy ties that figure, so the gains come from serving everyone and from total sunlight, not from a higher floor than greedy. The solver stopped at its time limit, so the plan is near-optimal rather than proven optimal.

After cancelling 8 bookings, **2 households move** with the move penalty versus **77** without it, at nearly the same total quality (200.8 versus 202.0). Numbers vary with the forecast day and the solve time. 67 automated tests pass.

## What we hardened

- **The solver:** a warm start, a parallel reschedule comparison, and an explicit `FALLBACK` instead of server errors on timeout.
- **Plan history:** stored household sets, parent versions, optimistic concurrency, and storage failures surfaced to the client as visible warnings.
- **Forecasts and dates:** the live forecast is merged with the saved snapshot, date tabs come from `/api/dates` instead of being hard-coded, and failed fetches retry sooner.
- **Correctness:** direct sun hours are computed from 15-minute steps, MultiPolygon buildings keep their courtyards, and cancellations are sampled fairly.
- **Hygiene:** request validation, pinned Lambda requirements, and a redesigned UI with playback, a forecast card, a rooftop card and a cancellation diff.

## Limitations

- One Chennai neighbourhood, 12 demo rooftops and synthetic households.
- Most building heights are estimated from footprint area.
- Scoring weights are heuristics, not a calibrated drying model.
- There is no login or real booking flow yet; plans are demo versions.
- CP-SAT stops at its time limit, so results are near-optimal, not proven optimal.

## Try it

Open the [live demo](https://main.d9qrnp4d15uvm.amplifyapp.com), press Play to watch the shadows move, click a rooftop to see its best windows, then run the scheduler (about 15 seconds) and cancel 8 bookings to see who moves. The API is rate-limited, so wait for each result before the next click. The code, setup steps and API reference are in the [GitHub repository](https://github.com/ReitardXd/Sunslot_winterhacks).

## Team

Built during WinterHacks 2026 by [ReitardXd](https://github.com/ReitardXd) and [kinglo2005](https://github.com/kinglo2005). Weather data from [Open-Meteo](https://open-meteo.com); building data from OpenStreetMap contributors.
