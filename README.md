# GeoFence Ops

Real-time geofence monitoring and alert management for operationally complex environments.

Tracked assets stream their positions over MQTT. The platform evaluates each position against geospatial zones, raises alerts on zone breaches, and lets operators acknowledge and resolve them — with a full audit trail.

> **Status:** work in progress

---

## Why

In airports, ports and industrial sites, knowing *where things are* is a safety problem. A fuel truck crossing an active runway, a vehicle stalling in a restricted apron, a contractor entering a live construction zone — these are events someone needs to see immediately, not in a report the next morning.

This project explores the engineering behind that: spatial evaluation under noisy input, alert lifecycle management, and multi-tenant data isolation.

---

## Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.12, FastAPI |
| Database | PostgreSQL 16 + PostGIS |
| Messaging | MQTT (Mosquitto) |
| Frontend | React, Leaflet |
| Simulator | Python, paho-mqtt |
| Infrastructure | Docker Compose |

---

## Features

**Zone management**
- Polygon zones with severity levels: info, caution, restricted
- Drawn directly on the map, stored as PostGIS geometry
- Activated and deactivated without deletion

**Position ingestion**
- MQTT topic per asset: `sites/{site}/assets/{id}/position`
- Spatial containment evaluation on every message
- Debounce logic to suppress false positives from GPS jitter

**Alert lifecycle**
- `RAISED → ACKNOWLEDGED → RESOLVED`
- Acknowledgement records operator identity and timestamp
- Auto-resolve on zone exit; alerts closed without acknowledgement are flagged separately

**Access control**
- Multi-tenant: users are scoped to sites, isolation enforced at the database layer
- Roles per site: `VIEWER`, `OPERATOR`, `SITE_ADMIN`

**Simulator**
- Autonomous agents with destination-based pathfinding — no scripted loops
- Probabilistic zone violations produce unpredictable, realistic incidents
- Scenario injection: runway incursion, stalled vehicle, GPS degradation, sensor dropout
- Fully removable — the platform runs without it

---

## Getting started

```bash
cp .env.example .env
docker compose up -d
```

The dashboard is available at `http://localhost:5173`, the API at `http://localhost:8000/docs`.

---

## Design notes

**Why debounce matters.** GPS positions fluctuate by several metres even when stationary. Raising an alert on the first containment hit would flood the operator with false positives — and an operator who learns to ignore alerts is worse than no alerting at all. Zone entry requires consecutive confirmations; exit requires consecutive misses.

**Why isolation lives in the database.** Filtering by tenant in application code works until one query is written without the filter. Moving the constraint into PostgreSQL row-level security makes the failure mode "no rows" instead of "another customer's rows".

**Why the simulator is a separate service.** It publishes to MQTT like any other source and communicates with the platform through no other channel. This keeps demo scaffolding out of the product and proves the ingestion path is genuinely source-agnostic.

---

## Current state

Infrastructure and data model are in place. Ingestion pipeline,
alert engine and dashboard are in active development.
