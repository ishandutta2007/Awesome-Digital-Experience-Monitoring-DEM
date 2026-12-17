# Awesome-Digital-Experience-Monitoring-DEM

## Top Digital Experience Monitoring (DEM) Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Real User Monitoring (RUM), Synthetic Browser & API Monitoring, Network Path Visibility, Session Replay & Core Web Vitals Telemetry*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Digital Experience Monitoring (DEM)**. These tools proactively measure, trace, and optimize application availability, page load responsiveness, Core Web Vitals, end-user interaction flows, and hop-by-hop internet network paths—combining Real User Monitoring (RUM), scripted synthetic checks, session replay, and mobile crash diagnostics across web and mobile ecosystems.



**Examples** include Dynatrace Digital Experience Monitoring (DEM), Catchpoint, ThousandEyes, Datadog DEM, New Relic DEM, Contentsquare, FullStory, Quantum Metric, Glassbox, and Raygun (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, OpenTelemetry RUM instrumentation, synthetic browser runners, privacy-first session replay, uptime/API checkers, and network path tracers — ideal for SREs, frontend performance engineers, DevOps teams, and product builders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Dynatrace Digital Experience Monitoring (DEM)](https://dynatrace.com)** | Enterprise DEM suite integrating Real User Monitoring (RUM), 4K session replay, mobile app monitoring, and global synthetic tests directly with backend distributed traces and AI root-cause analysis. | $0.00225/session ($2.25 per 1,000 RUM sessions); $0.0045/session replay; $0.0045/synthetic action | 15-day free trial with full platform access (hosted SaaS or sandbox) |
| **[Catchpoint](https://catchpoint.com)** | Internet Performance Monitoring (IPM) and synthetic DEM platform executing active tests from thousands of global backbone, ISP, cloud, and wireless nodes to detect DNS, BGP, CDN, and web slowdowns. | ~$25,000/year (baseline enterprise contract) | Guided free trial via sales demo; scoped by test run limits, point allocations, and node restrictions |
| **[Cisco ThousandEyes](https://thousandeyes.com)** | Network and digital experience intelligence platform providing hop-by-hop internet path visualization, BGP route monitoring, synthetic web transaction checks, and endpoint user experience metrics. | $0.82/unit/month (typically 1,500-unit annual min); Endpoint Experience from $6.00/user/month | 15-day free trial (no credit card); includes 20+ Cloud Agents, Enterprise Agents, and limited test units |
| **[Datadog Digital Experience Monitoring (DEM)](https://datadoghq.com)** | Full-stack cloud DEM platform uniting Real User Monitoring (RUM), session replay, Core Web Vitals, mobile crash reporting, and synthetic browser/API tests correlated with APM traces. | RUM Measure from $0.15 per 1,000 sessions/month; RUM Investigate from $3.00 per 1,000 sessions/month; Synthetics from $5.00 per 10,000 API runs / $12.00 per 1,000 browser runs | 14-day free trial with full platform access (sandbox ingestion/test run limits) |
| **[New Relic DEM (Browser & Synthetics)](https://newrelic.com)** | Frontend and synthetic observability solution tracking page load timing, AJAX/Fetch latency, JavaScript exceptions, Core Web Vitals, and globally distributed scripted browser monitors. | Standard Edition from $10/month (first full user, $99/month additional); $0.40/GB data ingest beyond 100 GB | Free forever tier: 100 GB/month data ingest, 1 full platform user, unlimited basic users, 500 synthetic checks/month, 8-day retention |
| **[Contentsquare (including Hotjar & Heap)](https://contentsquare.com)** | Digital experience analytics platform visualizing customer journeys, zone-based engagement heatmaps, page-speed conversion impact, and technical struggle scores. | Growth Plan from $39/month (annual) or $49/month (monthly) | Free forever tier: up to 200,000 monthly sessions and 10,000 session replay captures/month |
| **[FullStory](https://fullstory.com)** | Behavioral data and DEM platform offering pixel-accurate session replay, heatmaps, frustration signal detection (rage clicks, dead clicks, error clicks), and funnel diagnostics. | Custom annual quote (Business, Advanced, Enterprise tiers) | Free forever tier (FullstoryFree): 30,000 sessions/month, 10 user seats, 12-month retention, 5,000 server-side events/month |
| **[Quantum Metric](https://quantummetric.com)** | Continuous product design and DEM solution quantifying frontend errors, API latency, and UX friction into real-time business impact with automated session replay. | ~$25,000/year (modular entry packages) | No self-serve free tier or trial; personalized demo and sales-led POC available |
| **[Glassbox](https://glassbox.com)** | Enterprise digital experience intelligence platform capturing web and native mobile user interactions, struggle patterns, and technical anomalies for financial and retail enterprises. | ~$200,000+/year (median enterprise contract) | No self-serve free tier; personalized demo and sales-led POC available upon qualification |
| **[Raygun](https://raygun.com)** | Developer-centric crash reporting, APM, and Real User Monitoring platform pinpointing slow page loads, frontend JavaScript errors, and individual user session performance metrics. | $40/feature/month (modular RUM, Crash Reporting, APM) | 14-day free trial (no credit card) with unlimited monitoring capabilities |



## Open-Source GitHub Projects



- **[Grafana Faro](https://github.com)**  

  Open-source frontend observability SDK built by Grafana Labs for collecting Real User Monitoring (RUM) telemetry, Core Web Vitals, console logs, and JS errors into Grafana Loki and Tempo.



- **[OpenReplay](https://github.com)**  

  Flagship self-hosted, open-source session replay and developer debugging suite featuring DOM playback, DevTools network/console inspection, performance telemetry, and strict PII masking.



- **[PostHog](https://github.com)**  

  All-in-one open-source product and digital experience analytics platform combining session recording, heatmaps, Core Web Vitals, funnels, feature flags, and A/B testing.



- **[Highlight.io](https://github.com)**  

  Open-source, full-stack monitoring platform unifying pixel-perfect session replay, frontend/backend error monitoring, structured logging, and OpenTelemetry tracing.



- **[HyperDX](https://github.com)**  

  Open-source observability platform built on ClickHouse and OpenTelemetry that correlates browser session replays directly with frontend console logs and backend microservice spans.



- **[Sentry (Self-Hosted RUM & Session Replay)](https://github.com)**  

  Industry-standard open-source error monitoring and frontend performance suite capturing Web Vitals, slow UI renders, network spans, and privacy-scrubbed session replays.



- **[web-vitals (GoogleChrome)](https://github.com)**  

  Official, lightweight (~2KB) open-source modular library for accurately measuring all Google Core Web Vitals (LCP, INP, CLS, FCP, TTFB) in real users' browsers.



- **[OpenTelemetry Browser Instrumentation (`opentelemetry-js-contrib`)](https://github.com)**  

  Vendor-neutral open-source browser instrumentation packages capturing document load timings, user interactions, XHR/Fetch spans, and W3C Trace Context propagation.



- **[rrweb (Record and Replay the Web)](https://github.com)**  

  Foundational open-source JavaScript library for recording and replaying DOM mutations and user interactions with high fidelity, powering many modern DEM platforms.



- **[Microsoft Clarity Core SDK (`clarity-js`)](https://github.com)**  

  Open-source client-side behavioral analytics and session recording engine capturing DOM changes, pointer/scroll heatmaps, and rage-click signals with minimal overhead.



- **[Sitespeed.io](https://github.com)**  

  Comprehensive open-source synthetic web performance testing suite automating real browsers (Chrome, Firefox) to monitor Core Web Vitals, visual speed index, and Lighthouse metrics.



- **[Google Lighthouse](https://github.com)**  

  Industry-standard open-source automated auditing tool for measuring frontend performance, accessibility, progressive web app quality, and SEO metrics in CI/CD or scheduled runs.



- **[Playwright](https://github.com)**  

  Modern open-source cross-browser automation framework widely used to build synthetic user-journey checks, multi-step transaction monitors, and visual regression assertions.



- **[Uptime Kuma](https://github.com)**  

  Popular self-hosted open-source monitoring tool supporting HTTP(s), TCP, Ping, DNS, Docker container checks, keyword assertions, and 90+ notification integrations.



- **[Gatus](https://github.com)**  

  Developer-oriented open-source health dashboard and synthetic monitoring service configured via YAML to assert endpoint latency, HTTP status codes, JSON responses, and TLS certificates.



- **[OpenStatus](https://github.com)**  

  Open-source synthetic monitoring platform and status page builder enabling multi-region HTTP latency checks, response assertions, and incident alerting.



- **[Trippy](https://github.com)**  

  Modern open-source network diagnostic and traceroute tool written in Rust combining ping and traceroute with interactive TUI/JSON output to visualize hop-by-hop packet loss, jitter, and ASN paths.



- **[Smokeping](https://github.com)**  

  Battle-tested open-source network latency and packet-loss monitoring tool visualizing round-trip time (RTT) jitter and multi-hop network degradation across global endpoints.



- **[Matomo](https://github.com)**  

  Leading self-hosted, privacy-compliant open-source web analytics platform supporting page generation timing, user flow funnels, event tracking, and heatmap/session extensions.



- **[Countly (Community Edition)](https://github.com)**  

  Open-source web, mobile, and desktop analytics platform offering mobile crash reporting, user journeys, retention cohorts, and custom performance events.



### Additional Strong Open-Source Options



- **[Boomerang (Akamai / SOASTA)](https://github.com)** — Pioneering open-source JavaScript library for Real User Monitoring (RUM) measuring perceived page load speed and network timing from end-user browsers.

- **[k6 Browser (Grafana k6)](https://github.com)** — Open-source hybrid load and synthetic browser performance testing tool enabling teams to measure real frontend Core Web Vitals under simulated load.

- **[Plausible Analytics](https://github.com)** — Lightweight (<1KB script), cookie-free open-source web analytics platform built with Elixir and ClickHouse for privacy-first page performance and funnel tracking.
