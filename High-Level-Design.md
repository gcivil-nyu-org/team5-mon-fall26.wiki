# High Level Design: Explore Zone Demand & Fares (Epic 1)

**Project:** TaxiScope NYC | **Team:** Team 5 (Monday) | **Epic covered:** Explore Zone Demand & Fares

This page is the High Level Design for the epic at the center of the system. Everything else in TaxiScope NYC (saved routes, comparisons, ride-sharing, admin tools) reads the data and screens this epic produces. The earlier use-case diagram and epic breakdown are on the **High Level Analysis** page.

## 1. Scope

**In scope (MVP, no account required):**
- Interactive map of NYC taxi zones, colored by demand
- Zone selection with an hour-by-day-of-week heatmap of trip volume and trip duration
- Fare range for the selected zone and time window
- Day and time filters
- Best and worst travel windows
- Trip summary panel for a pickup and destination zone

**Personas served:** Alex (daily commuter), Priya (budget-conscious visitor), Marcus (taxi-vs-rideshare decider)

**Out of scope for this epic:** sign-in, saved routes, "leave by" planning, walk-to-cheaper-zone suggestions, fare reports, comparisons, ride-sharing, moderation.

## 2. Why we used UML (and where we did not)

We used the diagrams that explain how the pieces talk to each other:
- **Sequence diagrams** show how a rider's click moves through the browser, API, and database. This epic is mostly request and response flows across components, which is what sequence diagrams are for.
- **A deployment diagram** shows where each component runs, because the system includes an offline data pipeline as well as a live web app.
- **Activity diagrams** are used on individual ZenHub stories where a rider flow needs explaining, rather than in this document.

We did not draw detailed class diagrams. The epic is read-heavy: it moves pre-aggregated statistics from a database to a screen, with very few objects that carry behavior. A short data model table (Section 6) shows the same information with less overhead.

## 3. System overview

![System overview](https://github.com/gcivil-nyu-org/team5-mon-fall26/wiki/images/01-system-overview.png)

| Component | Responsibility |
|---|---|
| **Frontend** (React + Leaflet) | Renders the zone map, heatmap, fare range, filters, and trip summary. Holds the selected zone, day, and time in client state. |
| **Backend** (Flask REST API) | Serves zone geometry and aggregated statistics as JSON. Validates query parameters. Contains no heavy computation. |
| **Database** (PostgreSQL + PostGIS) | Stores zone geometry and precomputed zone-by-hour statistics. |
| **Data pipeline** (Python / PySpark) | Downloads monthly TLC trip files, cleans them, aggregates by zone, day of week, and hour, and loads the results into the database. |
| **NYC TLC Trip Record Data** (external) | Public source of historical trips and the taxi zone shapes. |

Riders only ever talk to the frontend. The frontend only talks to the backend. The backend only reads from the database. The pipeline is the only thing that writes trip statistics, and it runs offline.

## 4. How the pieces connect

Each screen element calls one backend service, and each service reads one table:

| Frontend piece | Backend service | Table read |
|---|---|---|
| Zone map | Zone service (`GET /api/zones`) | `zone` |
| Heatmap, fare range, duration panels | Stats service (`/heatmap`, `/fares`) | `zone_hour_stats` |
| Day and hour filters | Stats service (`/fares` with day and hour) | `zone_hour_stats` |
| Trip summary and best/worst windows | Route service (`/api/routes`) and Stats service (`/windows`) | `route_hour_stats`, `zone_hour_stats` |

## 5. Key design decision: precompute, don't query raw trips

Raw TLC files hold millions of trips per month. Querying them on every click would make the map lag. Instead, the pipeline aggregates once per data import, and the API only reads small summary tables. Each aggregate row is keyed by zone, day of week, and hour. The same approach works for pickup-to-destination pairs.

Fare ranges are computed after cleaning outliers (zero or negative fares, impossible distances and durations). We recommend showing a typical range (for example, 10th to 90th percentile) alongside the average, so a handful of extreme trips does not distort what riders see. Trip duration is derived from pickup and dropoff timestamps. The data does not contain wait time, so the app reports duration only.

## 6. Data model (simplified)

| Table | Key columns |
|---|---|
| `zone` | `zone_id`, `name`, `borough`, `geometry` (PostGIS polygon) |
| `zone_hour_stats` | `zone_id`, `day_of_week`, `hour`, `trip_count`, `avg_duration_min`, `fare_min`, `fare_avg`, `fare_max`, plus percentile columns |
| `route_hour_stats` | `pickup_zone_id`, `dropoff_zone_id`, `day_of_week`, `hour`, `trip_count`, `avg_duration_min`, fare columns |

## 7. API surface (Epic 1)

| Endpoint | Returns |
|---|---|
| `GET /api/zones` | All zones as GeoJSON, with an overall demand score for the choropleth |
| `GET /api/zones/:id/heatmap` | Trip volume and average duration for each hour and day of week |
| `GET /api/zones/:id/fares?day=&hour=` | Fare range for the zone and time window |
| `GET /api/zones/:id/windows` | Best and worst travel windows for the zone |
| `GET /api/routes?from=&to=&day=&hour=` | Trip summary (fare range, duration, pattern) for a pickup and destination pair |

## 8. Sequence diagrams

### 8.1 Select a pickup zone and view its heatmap and fare range

![Select a pickup zone](https://github.com/gcivil-nyu-org/team5-mon-fall26/wiki/images/03-seq-select-zone.png)

The map loads once from `/api/zones`. When the rider clicks a zone, the heatmap and the fare range are requested in parallel, so the panels fill in without waiting on each other.

### 8.2 Change the day or hour filter

![Change the day or hour filter](https://github.com/gcivil-nyu-org/team5-mon-fall26/wiki/images/04-seq-filter.png)

Changing a filter re-requests only the fare and duration numbers for the selected zone. If a window has too few trips, the rider sees a clear message instead of a misleading number.

### 8.3 View the trip summary and best/worst windows for a pickup and destination pair

![Trip summary](https://github.com/gcivil-nyu-org/team5-mon-fall26/wiki/images/05-seq-trip-summary.png)

### 8.4 Data import (offline pipeline)

![Data import](https://github.com/gcivil-nyu-org/team5-mon-fall26/wiki/images/06-seq-data-import.png)

The pipeline runs only when a new monthly TLC file is published. It cleans and aggregates the raw trips and bulk-loads the results, so no rider request ever touches raw trip data.

## 9. Deployment diagram

![Deployment diagram](https://github.com/gcivil-nyu-org/team5-mon-fall26/wiki/images/07-deployment.png)

The web app and API run continuously. The pipeline runs in a separate batch environment only when new monthly data is published, so it does not need to be always on.

## 10. Risks specific to this epic

| Risk | Mitigation |
|---|---|
| Schema changes across months of TLC files | Standardize column names in the pipeline before aggregating |
| Outlier fares and durations skew results | Cleaning rules in the pipeline and percentile-based fare ranges |
| Map feels slow | Precomputed aggregates, indexed by zone, day, and hour |
| Sparse data in some zones and hours | Show a clear "not enough trips" message instead of a misleading number |

## 11. How this design maps to the user stories

| Story | Components involved |
|---|---|
| US1: View Taxi Demand Map | Zone map, Zone service, `zone` |
| US2: Select Trip Zones | Zone map, Route service, `zone` |
| US3: View Demand Heatmap | Heatmap panel, Stats service `/heatmap`, `zone_hour_stats` |
| US4: Filter by Time | Day and hour filters, Stats service `/fares`, `zone_hour_stats` |
| US5: View Fare Range | Fare panel, Stats service `/fares`, `zone_hour_stats` |
| US6: View Trip Duration | Heatmap and duration panel, Stats service `/heatmap`, `zone_hour_stats` |
| US7: Find Best and Worst Travel Times | Trip summary, Stats service `/windows`, `zone_hour_stats` |
| US8: View Trip Summary | Trip summary, Route service `/api/routes`, `route_hour_stats` |
| US9: Use Without an Account | No sign-in anywhere in this epic: every endpoint above is public and read-only |
