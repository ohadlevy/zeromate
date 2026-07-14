# 05 — Data Backend

> **WIP / DRAFT** — Unvalidated design under review. Expect corrections after hardware bring-up.

## Option A: HA-Only

```
ESP32 ──ESPHome native API──▶ Home Assistant ──Recorder──▶ MariaDB/PostgreSQL
                                                │
                                                └──▶ HA dashboards + history graphs
```

**Pros:**
- Simple — no extra infrastructure
- Native HA entities work immediately with automations
- HA history graphs for basic trends

**Cons:**
- Default recorder purge: 10 days (configurable via `purge_keep_days`)
- Limited graphing capabilities vs Grafana
- No ride-level aggregation (individual rides, charge sessions)
- No cell voltage heatmaps or battery degradation curves

**When to use**: Phase 1 — automations only, no historical analysis needed.

## Option B: TeslaMate-Style Dedicated Stack

```
ESP32 ──MQTT──▶ Mosquitto ──▶ Telegraf ──▶ TimescaleDB ──▶ Grafana
                    │
                    └──▶ Home Assistant (MQTT discovery → sensors → automations)
```

**Pros:**
- Unlimited data retention with TimescaleDB compression (10-100x)
- Grafana dashboards: battery degradation, ride heatmaps, efficiency trends
- Ride-level and charge-session aggregation
- Export/backup capabilities
- Continuous aggregates for fast dashboard queries

**Cons:**
- Docker compose stack: Mosquitto + Telegraf + TimescaleDB + Grafana
- More complexity to set up and maintain
- ~1 GB RAM minimum for the stack

**When to use**: Phase 3+ — when you want long-term analysis.

## Option C: Hybrid (Recommended)

```
Phase 1:  ESP32 ──ESPHome API──▶ HA (automations work immediately)

Phase 2:  ESP32 ──ESPHome API──▶ HA (home)
               └──MQTT──▶ Cloud broker ──▶ HA (riding + remote)

Phase 3:  ESP32 ──ESPHome API──▶ HA (home)
               └──MQTT──▶ Cloud broker ──▶ HA (riding + remote)
                                       └──▶ Telegraf ──▶ TimescaleDB ──▶ Grafana
```

Start simple, add complexity only when needed. Adding MQTT output to the ESPHome device is a YAML change, no firmware rewrite.

Note: The MQTT broker must be reachable from the internet (cloud-hosted or port-forwarded) to serve as the riding connectivity path. The same broker can later feed the analytics pipeline (Telegraf → TimescaleDB → Grafana).

## TeslaMate Reference Architecture

TeslaMate uses: **Elixir/Phoenix + PostgreSQL + Mosquitto + Grafana** (4 Docker containers).

Key patterns worth adopting:
- MQTT topics with retain flag for current state
- PostgreSQL for relational data (rides, charges) + time-series (positions)
- Grafana with direct SQL to the database
- Pre-built dashboards shipped with the project

Key patterns NOT applicable:
- TeslaMate polls a cloud API — we read directly from hardware
- TeslaMate **cannot backfill missed data** — our ESP32 + SD card can (this is a major advantage)

## Storage Sizing

At 1 Hz aggregated data from CAN + serial:

| Rider Profile | Raw Data/Year | With TimescaleDB Compression |
|---|---|---|
| Light (5,000 km, ~150 hr riding) | ~100 MB | ~10 MB |
| Average (10,000 km, ~300 hr) | ~200 MB | ~20 MB |
| Heavy (15,000 km, ~450 hr) | ~300 MB | ~30 MB |

With 90-day raw retention + hourly aggregates forever: **5 years fits under 1 GB compressed**.

## Grafana Dashboard Ideas

Modeled after TeslaMate dashboards:

| Dashboard | Content |
|---|---|
| **Overview** | Current SOC, range, odometer, temps, firmware version |
| **Battery Health** | Capacity trend over time, cell voltage heatmap (28 cells × time), isolation resistance trend |
| **Rides** | All rides: date, distance, duration, energy, efficiency, max speed |
| **Ride Detail** | Single ride: speed/power/SOC over time |
| **Charges** | All charge sessions: duration, energy added, start/end SOC |
| **Charge Curves** | Power/voltage/current over time during charge |
| **Efficiency** | Wh/km trends by temperature, speed, ride mode |
| **Statistics** | Aggregated by day/week/month: distance, energy, max temps |
| **Cell Balance** | Per-cell voltage spread over time, balance mV trend |
| **Projected Range** | Rated range at given SOC over lifetime (degradation tracking) |

## Database Choice

| | TimescaleDB | InfluxDB | Plain PostgreSQL |
|---|---|---|---|
| Time-series compression | 10-100x | Strong (Parquet) | Poor for floats |
| Relational queries | Full SQL | Limited (Flux) | Full SQL |
| HA ecosystem | PostgreSQL native | Separate integration | Native |
| Grafana support | Native (PostgreSQL datasource) | Native | Native |
| Continuous aggregates | Built-in | Continuous queries | Manual | 
| **Recommendation** | **Best fit** | Good alternative | Too limited at scale |

## Docker Compose (Phase 3)

```yaml
services:
  mosquitto:
    image: eclipse-mosquitto:2
    ports: ["1883:1883"]
    volumes:
      - mosquitto-data:/mosquitto/data
      - ./mosquitto.conf:/mosquitto/config/mosquitto.conf

  timescaledb:
    image: timescale/timescaledb:latest-pg16
    environment:
      POSTGRES_DB: zeromate
      POSTGRES_USER: zeromate
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - timescale-data:/var/lib/postgresql/data

  telegraf:
    image: telegraf:latest
    volumes:
      - ./telegraf.conf:/etc/telegraf/telegraf.conf
    depends_on: [mosquitto, timescaledb]

  grafana:
    image: grafana/grafana:latest
    ports: ["3000:3000"]
    volumes:
      - grafana-data:/var/lib/grafana
      - ./dashboards:/etc/grafana/provisioning/dashboards
    depends_on: [timescaledb]

volumes:
  mosquitto-data:
  timescale-data:
  grafana-data:
```
