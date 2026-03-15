# SalmonFinder v2 — Working Backwards Document

**Author:** SalmonFinder Team
**Date:** March 15, 2026
**Status:** Draft — Review 1
**Reviewers:** [TBD]

---

## 1. Introduction

Alaska's salmon runs are one of the most important ecological and economic systems in North America, supporting a $1.5B commercial fishing industry, subsistence communities, and a fragile ecosystem under increasing pressure from climate change and habitat loss. Despite decades of data collection by state and federal agencies, this data remains fragmented across dozens of portals, buried in CSV downloads, and inaccessible to the people who need it most: fisheries managers making real-time harvest decisions, conservation advocates building cases for habitat protection, and researchers studying long-term population trends.

SalmonFinder v2 is a free, public web application that unifies real-time and historical salmon data from authoritative sources into a single, map-driven, visually rich experience. It answers the question every stakeholder asks: *"What is happening with salmon, where, and how does it compare to what we've seen before?"*

This document describes the customer experience we will work backwards from to build SalmonFinder v2.

---

## 2. Press Release

### SalmonFinder Launches Free Interactive Platform for Exploring Alaska's Salmon Data in Real Time

*New web application unifies decades of escapement, harvest, and fish count data into a single map-driven experience for anglers, researchers, fisheries managers, and conservation advocates.*

**ANCHORAGE, AK — July 1, 2027** — Today, the SalmonFinder team announced the general availability of SalmonFinder v2, a free web application that brings together real-time fish counts, historical escapement data, and commercial harvest statistics for Alaska's salmon populations into a single interactive experience. For the first time, anyone with a web browser can explore salmon data across species, rivers, and decades — using maps, charts, and comparison tools — without downloading spreadsheets or navigating multiple government portals.

**The problem is fragmentation.** Alaska's salmon data is collected by multiple programs — ADF&G fish counting stations, the SASAP research initiative, NOAA fisheries monitoring, and regional management authorities — each publishing data in different formats, on different schedules, through different websites. An angler planning a trip to the Kenai River has to check one site for current sonar counts, another for historical run timing, and a third for regulation updates. A conservation researcher comparing escapement trends across Bristol Bay rivers must manually download and merge CSV files from multiple sources spanning decades. A fisheries manager trying to assess whether a run is tracking above or below historical averages must do mental math across fragmented dashboards.

"We built SalmonFinder because we believe the best decisions — whether you're managing a fishery, advocating for habitat protection, or planning a fishing trip — start with clear, accessible data," said [Team Lead]. "Alaska has some of the best salmon monitoring programs in the world. SalmonFinder makes that data useful to everyone, not just data scientists."

**SalmonFinder v2 provides three core experiences:**

- **Live Map** — An interactive map of Alaska showing all monitored rivers and counting stations, color-coded by current run status relative to escapement goals. Users tap any station to see today's counts, species breakdown, and how the current run compares to the 5-year and 20-year average. During the summer run season, data refreshes daily.

- **River Explorer** — A deep-dive view for any river system, showing historical escapement trends by species as interactive charts, run timing curves, and data tables. Users can overlay multiple years, compare rivers side-by-side, and filter by species (Chinook, Sockeye, Coho, Pink, Chum). Every chart links directly to its underlying data source for full transparency.

- **Conservation Dashboard** — A purpose-built view that tracks long-term population health, showing which rivers are consistently meeting escapement goals and which are in decline. This view is designed for conservation organizations, journalists, and policymakers who need to communicate trends clearly.

"I used to spend hours pulling data from ADF&G's site and building my own spreadsheets to compare Sockeye runs across Bristol Bay rivers," said Maria Chen, a fisheries biologist at the University of Alaska Fairbanks. "SalmonFinder gives me that comparison in seconds, and the charts are publication-ready."

**SalmonFinder v2 is available now at salmonfinder.org.** The application is free, requires no account, and works on desktop and mobile browsers. The project is open-source and welcomes contributions from the conservation and data science communities.

---

## 3. Frequently Asked Questions

### External FAQs (Customer)

**Q1: What data sources does SalmonFinder use?**

SalmonFinder aggregates data from three primary sources:
- **ADF&G Fish Counts** — Real-time and historical sonar/weir counts from 50+ monitoring stations across Alaska, sourced from ADF&G's Sport Fish and Commercial Fisheries divisions.
- **SASAP / KNB** — The State of Alaska's Salmon and People project, hosted on the Knowledge Network for Biocomplexity (KNB), provides curated historical escapement datasets spanning 1921–2017+ with ongoing updates. Data is accessible via the DataONE REST API.
- **NOAA Fisheries** — Federal catch and bycatch data from the West Coast Groundfish Observer Program's In-Season Salmon Reporting REST API, providing commercial fisheries context.

All data is attributed with direct links to source datasets. SalmonFinder does not generate or modify source data.

**Q2: How current is the data?**

During Alaska's salmon run season (roughly May through October), fish count data refreshes daily. Historical escapement and harvest data updates annually when source agencies publish new datasets. The data pipeline runs on an automated schedule; each data point displays its "last updated" timestamp and source attribution.

**Q3: What species are covered?**

All five species of Pacific salmon found in Alaska: Chinook (King), Sockeye (Red), Coho (Silver), Pink (Humpy), and Chum (Dog). Where source data includes steelhead/rainbow trout or Dolly Varden counts, those are included as well.

**Q4: Does SalmonFinder cost anything?**

No. SalmonFinder is free and requires no account. The project is open-source under the MIT license.

**Q5: Can I use SalmonFinder data in my research or publications?**

Yes. SalmonFinder provides citation-ready data exports. Every chart and data view includes a "Cite this data" link that generates a proper citation pointing to the original source dataset (ADF&G, KNB, or NOAA). SalmonFinder is an aggregation and visualization layer — all citations should reference the original data providers.

**Q6: Does it work on my phone?**

Yes. SalmonFinder is designed mobile-first. The map, charts, and data tables are fully responsive. Offline access for previously viewed rivers is a planned future feature.

**Q7: How do I report a data discrepancy?**

Each data view includes a "Report Issue" link. Because SalmonFinder sources data from official agencies, discrepancies are typically due to source data revisions or pipeline timing. Reports are triaged and, when appropriate, forwarded to the relevant agency.

**Q8: Can I compare rivers side-by-side?**

Yes. The River Explorer supports multi-river comparison. Select up to four rivers and a species to see their escapement trends overlaid on a single chart. This is one of the most-requested features from researchers.

---

### Internal FAQs (Technical & Business)

**Q9: What solutions exist today, and why would users switch?**

| Current Solution | Limitation |
|---|---|
| ADF&G Fish Counts portal | Single-station view only, no historical comparison, no charting |
| AlaskaFishCounts.com | Good charts but limited to sport fish counts, no escapement goal overlays, no multi-river comparison |
| KNB/SASAP data portal | Research-oriented, requires downloading CSVs and using R/Python, no visualization |
| NOAA fisheries portals | Federal scope, not Alaska-focused, limited to commercial bycatch data |
| Manual spreadsheets | Time-consuming, error-prone, not shareable |

SalmonFinder is compelling because it unifies these sources into a single experience optimized for visual exploration. Users switch because the alternative is spending hours assembling data manually.

**Q10: What is the technical architecture?**

- **Frontend:** React (TypeScript) with MapLibre GL JS for mapping, Recharts or Observable Plot for charting, and TanStack Query for data fetching/caching. MapLibre is chosen over Mapbox for its open-source license and equivalent WebGL performance. The app is a static SPA deployed to a CDN.

- **Backend:** A lightweight API service (Python/FastAPI or Node.js) responsible for:
  - Scheduled data ingestion from ADF&G, KNB (DataONE API), and NOAA endpoints
  - Data normalization into a unified schema (river, station, species, date, count, source)
  - Serving pre-aggregated queries (daily counts, annual summaries, trend calculations)
  - Caching layer to minimize load on upstream sources

- **Data Store:** PostgreSQL with PostGIS for geospatial queries. TimescaleDB extension for efficient time-series aggregation. The full historical dataset (1921–present, ~500K rows) fits comfortably in a single database.

- **Infrastructure:** Containerized on a managed cloud platform (e.g., Azure Container Apps, AWS Fargate, or Railway). Static frontend assets served via CDN. Total infrastructure cost target: under $50/month at launch scale.

**Q11: How do we handle upstream data availability and reliability?**

This is the highest-risk technical dependency. Mitigation strategy:

1. **Defensive ingestion** — The data pipeline treats all upstream sources as unreliable. Each ingestion run is idempotent. If a source is down, the pipeline retries with exponential backoff and serves the most recent cached data. The frontend displays "last updated" timestamps so users know data freshness.

2. **Multiple source paths** — For critical rivers (Kenai, Copper, Naknek, Nushagak), we ingest from both ADF&G's web portal and the KNB/SASAP dataset to provide redundancy.

3. **Schema versioning** — Upstream agencies occasionally change data formats. The ingestion layer uses schema validation and alerts on format changes, allowing manual remediation before stale data ages out.

4. **No scraping without permission** — Where a formal API exists (KNB DataONE, NOAA REST), we use it. For ADF&G data available only as web downloads, we will pursue a data-sharing agreement with the agency. Fallback is periodic manual CSV import.

**Q12: What does the data ingestion pipeline look like?**

```
 ADF&G Fish Counts ──┐
                      │
 KNB/DataONE API ─────┼──▶ Ingestion Worker (scheduled) ──▶ Normalize ──▶ PostgreSQL/PostGIS
                      │         - Validates schema                           │
 NOAA REST API ───────┘         - Deduplicates                              │
                                - Logs source attribution                    ▼
                                                                      API Service
                                                                           │
                                                                      CDN / SPA
                                                                           │
                                                                        Users
```

The ingestion worker runs on a cron schedule: hourly during run season (May–Oct), daily off-season. Each run is logged with row counts, source timestamps, and any anomalies. A simple admin dashboard shows pipeline health.

**Q13: What is the estimated cost to build and operate?**

| Phase | Duration | Effort | Notes |
|---|---|---|---|
| Data pipeline + API | 4 weeks | 1 engineer | Highest risk; start here |
| Map experience | 3 weeks | 1 engineer | MapLibre + GeoJSON layers |
| River Explorer (charts) | 3 weeks | 1 engineer | Can parallelize with map |
| Conservation Dashboard | 2 weeks | 1 engineer | Builds on chart components |
| Design + polish | 2 weeks | 1 designer | Nature-inspired design system |
| Testing + launch | 2 weeks | Team | End-to-end QA, accessibility |

**Total: ~10 weeks with a 2-person engineering team + design support.**

Infrastructure cost: $30–80/month (managed database + container hosting + CDN). No per-user costs since there are no accounts or user-generated data.

**Q14: What are the top three ways this could fail?**

1. **Upstream data access is blocked or unreliable.** ADF&G does not offer a formal public API for fish counts. If we cannot establish a reliable data pipeline (via data-sharing agreement, public downloads, or partner API), the real-time value proposition collapses. *Mitigation:* Start with KNB historical data (which has a stable API) and add real-time sources incrementally. Engage ADF&G early as a partner, not a scraping target.

2. **The data is too noisy or inconsistent to present cleanly.** Decades of data from dozens of stations, collected by different methods (sonar, weir, aerial survey, tower), with different coverage and accuracy. Users may misinterpret data or lose trust if inconsistencies aren't surfaced clearly. *Mitigation:* Every data point carries metadata about collection method and source. The UI surfaces confidence levels and known gaps rather than hiding them.

3. **Nobody comes.** A beautiful tool is useless without users. *Mitigation:* Partner with existing communities — the Alaska Outdoor Council, Trout Unlimited Alaska, university fisheries programs, and ADF&G itself — before launch. Design for embeddability so partners can embed SalmonFinder charts on their own sites. Prioritize the "angler planning a trip" use case for organic search traffic.

**Q15: What is the visual design direction?**

The design system draws from the natural environment of Alaska's salmon rivers:

- **Color palette:** Deep river blues, forest greens, and warm salmon/copper accent tones. Dark mode default with a light option. Backgrounds use subtle topographic contour textures.
- **Typography:** Clean sans-serif (Inter or similar) for data; a slightly organic display font for headings.
- **Map style:** Custom MapLibre basemap with muted terrain, prominent waterways, and minimal road/urban clutter. Rivers rendered with animated flow direction during active runs.
- **Charts:** Minimal chrome, generous whitespace, accessible color scales (colorblind-safe). Area charts with gradient fills for escapement trends. Sparklines in summary cards.
- **Photography:** Hero imagery of Alaska rivers and salmon (properly licensed). Used sparingly — data is the hero, not stock photos.
- **Tone:** Authoritative but approachable. No jargon without explanation. Conservation-forward without being preachy.

**Q16: What is the launch plan?**

- **Alpha (internal):** Data pipeline running, map and one river explorer view functional. Team and trusted testers only.
- **Beta (limited public):** All three experiences functional. Shared with partner organizations for feedback. Open GitHub repo for community contributions.
- **GA (general availability):** Polished UI, full data coverage, mobile-optimized, accessibility audit complete. Press outreach to Alaska media, fishing publications, and conservation outlets.

**Q17: What are we explicitly NOT building in v1?**

- User accounts or personalization
- Predictive models or forecasting (tempting, but out of scope — we present observed data)
- Harvest regulation lookups (ADF&G's jurisdiction; we link to theirs)
- Community features (forums, trip reports, fish photos)
- Native mobile apps (responsive web is sufficient for v1)
- Data from outside Alaska (future expansion only)

**Q18: What are the accessibility requirements?**

SalmonFinder must meet WCAG 2.1 AA. Specifically:
- All charts must have tabular data alternatives
- Map interactions must have keyboard equivalents
- Color is never the sole means of conveying information (patterns/labels supplement color)
- Screen reader support for all navigation and data views

**Q19: How do we measure success?**

| Metric | Target (6 months post-launch) |
|---|---|
| Monthly active users | 5,000 |
| Rivers with real-time data | 30+ |
| Data freshness (during season) | < 24 hours from source update |
| Page load (P50, mobile) | < 3 seconds |
| Partner embeds | 5+ organizations |
| GitHub stars | 200+ |

**Q20: What principles guide technical decisions?**

1. **Data integrity above all.** We never interpolate, smooth, or "fix" source data. If a data point is missing, we show the gap. Trust is earned by transparency.
2. **Simplicity over cleverness.** A boring, reliable stack beats a cutting-edge fragile one. PostgreSQL over a bespoke time-series database. Server-rendered aggregations over client-side computation.
3. **Progressive disclosure.** The first screen a user sees should be immediately useful (the live map). Complexity is available on demand (filters, comparisons, raw data), never forced.
4. **Open by default.** Open-source code, open data, open methodology. Anyone can verify what we show and how we calculate it.

---

## 4. Appendices

### Appendix A: Data Source Details

| Source | Coverage | Format | Access Method | Refresh |
|---|---|---|---|---|
| ADF&G Sport Fish Counts | 50+ stations, real-time | HTML/CSV | Web download | Daily (in season) |
| KNB/SASAP Escapement | Statewide, 1921–2017+ | CSV | DataONE REST API | Annual |
| KNB Escapement Goals | Statewide management goals | CSV | DataONE REST API | Annual |
| NOAA WCGOP Salmon | West Coast bycatch | CSV/JSON | REST API | In-season |
| ADF&G Commercial Harvest | Statewide by area | CSV | Web download | Annual |
| ADF&G GIS Boundaries | Statistical areas, districts | Shapefile/GeoJSON | Open Data portal | Static |

### Appendix B: Key API Endpoints (Existing Sources)

- **KNB DataONE:** `https://knb.ecoinformatics.org/knb/d1/mn/v2/object/{identifier}`
- **NOAA Salmon:** `https://www.webapps.nwfsc.noaa.gov/observersalmon/api/v1/data/observer/selection.json`
- **ADF&G Fish Counts:** `https://www.adfg.alaska.gov/sf/FishCounts/` (no formal API; structured HTML)

### Appendix C: Competitive Landscape

- **AlaskaFishCounts.com** — Closest existing product. Provides charting for ADF&G sport fish count data with historical comparison. Strengths: clean charts, daily updates. Gaps: no multi-river comparison, no escapement goals overlay, no conservation/trend view, sport fish only.
- **ADF&G portals** — Authoritative but fragmented across Sport Fish, Commercial Fisheries, and Habitat divisions. No unified visualization.
- **SASAP/KNB** — Excellent research archive but requires technical skill (R/Python) to use. Not designed for general public.

### Appendix D: Proposed Unified Data Schema

```
stations
  - id (uuid)
  - name (text)
  - river_name (text)
  - region (text: Southcentral, Southwest, Southeast, Interior, AYK)
  - latitude (decimal)
  - longitude (decimal)
  - source (text: adfg, knb, noaa)
  - counting_method (text: sonar, weir, tower, aerial)

counts
  - id (uuid)
  - station_id (fk)
  - species (text: chinook, sockeye, coho, pink, chum)
  - date (date)
  - count (integer)
  - count_type (text: daily, cumulative, expanded)
  - source_url (text)
  - ingested_at (timestamp)

escapement_goals
  - id (uuid)
  - station_id (fk)
  - species (text)
  - goal_type (text: BEG, SEG, OEG)
  - lower_bound (integer)
  - upper_bound (integer)
  - year_established (integer)
  - source_doi (text)
```

---

*This is a living document. It will be iterated based on review feedback until the team has clarity of thought on what to build and, equally importantly, what not to build.*
