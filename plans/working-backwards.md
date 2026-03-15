# SalmonFinder 2.0 — Working Backwards Document

**Document Type:** Working Backwards (Press Release + FAQ)  
**Author:** Principal Engineer / Product Manager  
**Date:** March 2026  
**Status:** Draft — For Internal Review  

---

## PRESS RELEASE

**FOR IMMEDIATE RELEASE**

---

### SalmonFinder 2.0: The Real-Time Intelligence Platform That Puts Pacific Salmon Conservation in Every Hand

*New platform delivers live fisheries data, immersive maps, and at-a-glance insights so anglers, conservationists, tribal leaders, and regulators can act with confidence — before the season is lost.*

**SEATTLE, WA** — Today, the SalmonFinder team announces **SalmonFinder 2.0**, a complete reimagination of the Pacific salmon data experience. Where the original prototype offered static CSV snapshots of four Alaskan rivers, SalmonFinder 2.0 is a living, breathing intelligence platform that ingests real-time and near-real-time fisheries data, surfaces it through stunning map and chart interfaces, and equips every user — from a first-time sport angler to a federal biologist — to make informed, conservation-conscious decisions.

"Our salmon populations are a bellwether for the entire North Pacific ecosystem," said the SalmonFinder team. "Right now, the data that could save a run exists — it's locked in state agency databases, NOAA servers, and tribal monitoring networks. We built SalmonFinder 2.0 to unlock it, make it beautiful, and put it in front of the people who need it most."

#### Who It's For

SalmonFinder 2.0 serves five distinct customer groups:

- **Sport anglers** planning fishing trips who want to know which rivers are running strong and which regulations apply this week
- **Commercial fishing operations** balancing yield targets with sustainable harvest
- **Tribal subsistence fishers** protecting treaty rights and multi-generational food sovereignty
- **Conservation biologists and researchers** tracking escapement, mortality, and long-term population trends
- **State and federal regulators** who set in-season emergency orders and need a shared situational-awareness tool

#### What It Does

At launch, SalmonFinder 2.0 provides:

1. **Live Data Dashboard** — A real-time feed of salmon counts, escapement status, and run forecasts for rivers across Alaska, the Pacific Northwest, and British Columbia, refreshed every 15 minutes from authoritative sources including ADFG (Alaska Department of Fish & Game) sonar stations, NOAA Fisheries stock assessments, and Fish Passage Center weir counts.

2. **Interactive Map Explorer** — A richly layered geographic interface where users can zoom from the entire North Pacific arc down to a single creek. Each river segment shows live run strength, species breakdown (Chinook, Sockeye, Coho, Pink, Chum), hatchery vs. wild ratios, and current fishing regulations — all in one glance. Color-coded overlays shift dynamically as data refreshes.

3. **Deep-Dive Chart Views** — For each river or region, users can pull up time-series charts comparing current-year counts to historical baselines, view species-by-species breakdowns, overlay water temperature and flow data, and export data for research use. Charts respond to brush-and-zoom interaction, making it effortless to find the signal in decades of data.

4. **Alerts & Personalized Watchlists** — Users save their favorite rivers and receive push or email notifications when escapement crosses critical thresholds, emergency closures are issued, or forecasts change materially.

5. **Conservation Context** — Every river page surfaces a plain-language conservation status summary — not just raw numbers. Users see whether a population is recovering, stable, or at risk, with links to the underlying science. The UI design language uses natural textures, earthy palettes, and fluid water-inspired animations to constantly remind users that this data represents living ecosystems, not abstract metrics.

#### Why Now

Pacific salmon are in a generational crisis. Multiple Chinook and Coho populations are listed under the Endangered Species Act. Climate change is altering river temperatures and ocean productivity simultaneously. Regulatory decisions that once happened on monthly timescales must now happen in days or hours during a season. The data to make those decisions exists, but it is scattered across dozens of agencies, delivered in PDF reports and FTP dumps, and inaccessible to most stakeholders. SalmonFinder 2.0 changes that.

#### The Experience

Opening SalmonFinder 2.0 on any device, users are greeted by a full-screen animated map of the Pacific coast rendered in deep ocean blues and forest greens. Glowing river threads pulse gently — more intensely where runs are strong — giving an immediate intuitive sense of where life is flowing. No login required to explore. Data is free and open. Premium features — personalized watchlists, CSV/GeoJSON exports, API access — are available through a freemium subscription.

#### Technology Foundation

SalmonFinder 2.0 is built on a modern, cloud-native architecture:

- **Backend:** Containerized microservices running on Azure Kubernetes Service (AKS), with dedicated data ingestion workers for each agency feed, a PostGIS spatial database for river geometry and population data, and a Redis cache layer ensuring sub-200ms API response times even at peak recreational season load
- **Real-Time Layer:** Azure Event Hubs ingests sonar station telemetry; stream processing normalizes and enriches events before writing to the time-series store
- **Frontend:** A progressive web app (PWA) built with modern React and TypeScript, using Mapbox GL JS for the map layer and Recharts/D3.js for data visualization, optimized for both desktop research sessions and mobile field use
- **Accessibility:** WCAG 2.1 AA compliant; color-blind-safe palettes; screen-reader-compatible charts

#### Availability

SalmonFinder 2.0 will be available at [salmonfinder.app](https://salmonfinder.app) beginning in **Summer 2026**, ahead of peak Sockeye season. A public beta will open in **April 2026** for registered early-access users. The free tier includes full map exploration and chart access for all public rivers. Premium subscriptions start at $9.99/month.

---

## CUSTOMER FAQs

**Q: I'm planning a fishing trip to the Kenai River next month. How does SalmonFinder 2.0 actually help me?**

A: Open the app, search "Kenai River," and you'll immediately see today's Sockeye escapement count from the sonar station, the 10-year average for the same week, the current ADFG harvest regulations (updated daily), and a 7-day run forecast. A traffic-light indicator — green/yellow/red — gives you an at-a-glance read on whether conditions favor a great trip. You can tap a bell icon to get notified if conditions change before you leave.

**Q: Where does the data come from? Can I trust it?**

A: All data comes from authoritative government and tribal monitoring sources: Alaska Department of Fish & Game sonar and weir counts, NOAA Fisheries stock assessments, Fish Passage Center counts, Pacific Salmon Commission escapement reports, and select tribal monitoring programs that have agreed to share data. Every data point on the platform is timestamped, attributed to its source agency, and linked back to the original record. We do not modify source data — we normalize and display it. When a source feed has a delay or outage, we surface that clearly rather than showing stale data silently.

**Q: I'm a tribal member with treaty fishing rights on the Columbia River. Is my river covered?**

A: At launch, SalmonFinder 2.0 covers the major salmon-producing rivers of Alaska, the Pacific Northwest (Washington, Oregon, Idaho), and coastal British Columbia. We are actively partnering with Columbia River tribal nations, the Columbia River Inter-Tribal Fish Commission (CRITFC), and Canadian First Nations to ensure their monitoring data is accurately represented and that tribal perspectives on conservation status — which often differ from state agency assessments — are included in the app. Tribal subsistence data that nations choose to share will appear as a distinct, clearly labeled data layer.

**Q: I'm a biologist. Can I export the underlying data for research?**

A: Yes. Every chart view has a "Download" button that exports the visible data as CSV or JSON. For larger bulk exports and programmatic access, SalmonFinder 2.0 exposes a documented REST API (available to premium subscribers and free for verified researchers). We also publish an open data dump weekly to the SalmonFinder public S3 bucket for archival research use.

**Q: The current SalmonFinder only covers four Alaskan rivers. How many rivers will 2.0 cover at launch?**

A: We are targeting **200+ named river segments** at launch, covering every river with a public ADFG sonar or weir station, all NOAA Fisheries monitored streams in the Pacific Northwest, and Fish Passage Center-tracked rivers on the Columbia system. We will add rivers continuously post-launch as we integrate additional agency feeds. Users can nominate rivers through the app.

**Q: Does it work on my phone?**

A: Yes. SalmonFinder 2.0 is a Progressive Web App (PWA) optimized for mobile. The map explorer and chart views are fully touch-friendly. You can "install" it to your phone's home screen for an app-like experience with offline map tile caching — useful when you're on the river with spotty signal. Native iOS and Android apps are on the roadmap for late 2026.

**Q: How do you handle privacy? Do you track where I am?**

A: Location access is optional and never stored server-side. If you allow location, the map simply centers on your position — nothing is transmitted. User accounts store only your email, watchlist preferences, and notification settings. We do not sell user data. Analytics are aggregate-only and privacy-preserving. See our full privacy policy at [salmonfinder.app/privacy](https://salmonfinder.app/privacy).

**Q: What does the conservation status label mean on each river page?**

A: Each river displays one of five conservation status tiers derived from the best available science: **Thriving**, **Stable**, **Watch**, **Concern**, and **Crisis**. These are calculated from a composite of escapement relative to spawner-recruit models, ESA listing status, recent trend direction, and habitat condition assessments. We show the methodology behind each classification and link to the peer-reviewed sources. We do not make regulatory or legal determinations — we synthesize and communicate the scientific consensus.

**Q: Is SalmonFinder 2.0 affiliated with any government agency or fishing lobby?**

A: No. SalmonFinder is an independent platform. We consume public data from government agencies but are not affiliated with, funded by, or directed by any agency, commercial fishing industry group, or conservation NGO. We have advisory relationships with scientists and tribal representatives to ensure data accuracy and cultural competency, but editorial decisions are made independently.

---

## INTERNAL FAQs

**Q: Why rewrite rather than iterate on the existing Blazor prototype?**

A: The existing prototype was explicitly built as a throwaway to test the core idea. It uses static CSV data that is updated manually, has no real-time integration, relies on a single Google Maps API key embedded in source code, and is architecturally a client-side Blazor app that scales poorly for the data volumes and real-time requirements of SalmonFinder 2.0. The technology choices (Blazor WebAssembly, Azure Functions template) were chosen for velocity, not for the scale or experience goals we now have. A targeted rewrite allows us to choose the right architecture from the start rather than fighting the existing one.

**Q: What is the hardest technical problem we need to solve?**

A: Data normalization. Fourteen-plus government agencies publish salmon monitoring data in different formats (PDF, FTP CSV, REST API, XML), on different schedules (daily sonar counts, weekly weir counts, annual escapement reports), with different taxonomic and geographic naming conventions. Building a resilient ingestion pipeline that handles feed outages, schema changes, and conflicting data gracefully — while maintaining clear data provenance — is the hardest problem. We will solve it by building a dedicated Data Quality layer with per-source adapters, automated anomaly detection, and a human review queue for flagged records.

**Q: How do we ensure the data is always current, even when agency feeds are delayed?**

A: Each data feed has a declared freshness SLA in our ingestion configuration. If a feed misses its window, the platform immediately marks affected data as "delayed" in the UI with a timestamp of last known good data. We do not interpolate or estimate — we surface uncertainty honestly. For the highest-stakes feeds (ADFG main sonar stations), we maintain a redundant scraping path as a fallback to the primary API. For feeds with inherently infrequent updates (annual escapement reports), the UI contextualizes the update cadence so users are not confused.

**Q: Why Mapbox GL JS instead of Google Maps?**

A: Google Maps API pricing is prohibitive at scale and the advanced marker API used in the prototype is limited in customization. Mapbox GL JS provides vector tile rendering (critical for showing 200+ rivers with real-time overlays at high frame rates), far more flexible style customization to achieve our nature-inspired design language, and a pricing model that scales more favorably. We will use Mapbox Satellite + Streets as a base style and apply a custom style layer with earthy greens, muted blues, and salmon-pink accents.

**Q: What is the monetization strategy? Why freemium instead of fully free?**

A: Conservation data should be free to access. The free tier gives every user full read access to all public river data, maps, and charts — no login required. Freemium captures value from power users (anglers planning multiple trips, commercial operators, researchers needing API access) who extract significant value and have demonstrated willingness to pay. We explicitly avoid advertising because ads on a conservation-oriented platform create perverse incentives and undermine trust with our core audience. At projected scale, premium subscriptions and research API licensing cover infrastructure costs with margin.

**Q: How will we handle the political sensitivity of salmon data? Conservation groups vs. fishing industry?**

A: We are a data platform, not an advocacy organization. Our editorial policy is: show the data accurately, attribute sources clearly, present multiple scientific perspectives where they exist, and never editorialize. We will build a Scientific Advisory Council with members from academia, state agencies, tribal nations, conservation NGOs, and — critically — commercial and recreational fishing industry representatives. Any disputes about data interpretation are resolved by referring to peer-reviewed methodology, not by internal editorial decision. This neutrality is a core product principle, not a nice-to-have.

**Q: What's the staffing model to build this?**

A: The MVP (200 rivers, real-time dashboard, map explorer, chart views) requires: 2 backend engineers (data ingestion pipeline, API), 2 frontend engineers (map, charts, PWA), 1 data engineer (pipeline ops, quality), 1 UX designer, 1 PM, 0.5 DevOps. This is a 9-12 month roadmap to public launch with this team. Post-launch, a 2-person sustaining team handles feed maintenance and iteration. Tribal partnership coordination and scientific advisory engagement require dedicated relationship effort from PM and leadership.

**Q: What are the top three risks?**

A: 
1. **Data feed instability** — Government agency APIs are not built for consumer SLAs. Feeds go down, schemas change without notice, data contains errors. Mitigation: invest heavily in feed resilience, anomaly detection, and graceful degradation before launch.
2. **Political backlash** — Any platform surfacing fish population data will be interpreted through political lenses. A data point that shows a run is below forecast will be used by conservation advocates to push closures and by industry advocates to dispute the methodology. Mitigation: radical transparency in methodology, scientific advisory council, zero editorial opinion.
3. **Regulatory complexity** — Fishing regulations vary by species, river reach, day of week, and user type (tribal/commercial/sport). Displaying regulations accurately and keeping them current is as hard as the fish count data itself. Mitigation: partner with ADFG and state agencies for direct regulatory data feeds; add prominent legal disclaimer that users must verify regulations with issuing authority.

**Q: How does SalmonFinder 2.0 reflect Amazon's leadership principles?**

A: 
- **Customer Obsession**: We identified five distinct customer types and designed distinct value propositions for each, grounded in actual customer research, not assumptions.
- **Dive Deep**: We went below the obvious "show fish counts on a map" solution to understand the data provenance problem, the regulatory complexity, and the political sensitivity — and we are solving those hard problems, not hand-waving them.
- **Invent and Simplify**: The live data + map + chart combination is not new, but synthesizing 14+ agency feeds into a single normalized experience with honest uncertainty communication is genuinely novel.
- **Have Backbone; Disagree and Commit**: The decision to not monetize with advertising, despite pressure to maximize near-term revenue, reflects our conviction that trust is the product's most valuable asset.
- **Think Big**: We are not building a fishing trip planner. We are building the authoritative public intelligence layer for Pacific salmon — the data infrastructure that should have existed for 20 years.

---

## CUSTOMER EXPERIENCE VISION

### Opening Experience

Users arrive at salmonfinder.app. The entire viewport is a living map of the Pacific coast — rendered in Mapbox's satellite imagery style, softened with a semi-transparent forest-green overlay that fades to deep ocean blue at the coastline. River threads glow in warm amber-to-white gradients where runs are active; rivers with no current data appear as quiet silver lines. The effect is like looking at a bioluminescent ocean at night. Gentle, slow animation gives the impression of water moving.

A minimal search bar floats at the top: *"Find a river, species, or region..."* Nothing else obstructs the map.

### River Detail View

Tapping or clicking a river thread zooms the map to that river. A bottom drawer (mobile) or side panel (desktop) slides in with:

- River name and geographic region
- Species running now (species icons in salmon-pink and silver)
- Current escapement count vs. 10-year average for this week — shown as a large, legible number with an up/down trend arrow
- Conservation status badge (Thriving / Stable / Watch / Concern / Crisis) in a color that matches the river's glow on the map
- A sparkline of the last 30 days of counts
- Current regulation summary with a link to the full ADFG/WDFW/etc. page

One tap on "Explore Data" expands to the full chart view.

### Chart View

The chart view is a full-page data exploration interface with:

- **Primary Chart**: Time-series line chart of daily escapement counts. Current year in salmon-pink; prior year in muted gray; 10-year average as a dotted baseline. Users can brush to zoom into any date range.
- **Species Toggle**: Checkboxes to show/hide individual species (Chinook, Sockeye, Coho, Pink, Chum). Each species has a distinct, accessible color drawn from the nature palette.
- **Environmental Overlay**: Optional overlay of water temperature and river flow from USGS gauges, shown as a semi-transparent area chart behind the fish count line.
- **Historical Archive**: A decade-selector that lets users compare any year to any other year side by side.
- **Export Controls**: Download as CSV, JSON, or PNG image of the chart.

Typography uses a clean, natural sans-serif (e.g., Inter or Source Sans). Background is an off-white with a subtle paper texture. Chart lines have a slight hand-drawn wobble applied via SVG filter to soften the "data dashboard" feel and reinforce the organic, natural theme.

### Design Language

- **Palette**: Deep ocean blue (#1B4965), forest green (#4A7C59), warm sand (#C9A87C), salmon pink (#E07A5F), white water (#F8F5F0)
- **Motion**: Water-inspired easing curves (ease-in-out with slight overshoot on zoom); no jarring cuts
- **Iconography**: Custom fish silhouettes for species; topographic line patterns as decorative elements
- **Photography**: High-quality river photography in loading states and empty states; not stock photos — commissioned or licensed from conservation photographers
- **Voice and Tone**: Precise but not clinical; respectful of both the science and the culture around salmon; never sensationalist even when data is alarming

---

*"Salmon are the connective tissue of the Pacific ecosystem — linking ocean, river, forest, and community. SalmonFinder 2.0 makes their story visible, in real time, to everyone who depends on them."*

---

**Next Steps**

1. [ ] Share this document with scientific advisors and tribal liaison for feedback
2. [ ] Conduct 1:1 user research sessions with 3 anglers, 2 biologists, 2 tribal representatives, 1 commercial operator
3. [ ] Validate data source feasibility with ADFG and NOAA API teams
4. [ ] Commission UX design sprint for map and chart interaction patterns
5. [ ] Define data ingestion architecture (engineering spike, 2 weeks)
6. [ ] Finalize technology stack decisions and create engineering roadmap
7. [ ] Identify and engage Scientific Advisory Council founding members
