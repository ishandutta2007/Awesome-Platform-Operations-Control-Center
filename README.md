# Awesome-Platform-Operations-Control-Center

<div align="center">

![Banner](./assets/banner.svg)

</div>

<div align="center">

<!-- Left badges -->
<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>

<!-- Center badges -->
<img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Platform-Operations-Control-Center?style=flat-square&color=gold" alt="Stars"/>
<img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Platform-Operations-Control-Center?style=flat-square&color=blue" alt="Forks"/>
<img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Platform-Operations-Control-Center?style=flat-square&color=orange" alt="Issues"/>
<img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Platform-Operations-Control-Center?style=flat-square&color=green" alt="Last Commit"/>
<img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Platform-Operations-Control-Center?style=flat-square&color=informational" alt="License"/>

<!-- Right badge -->
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>

</div>

---

## 📋 Table of Contents

- [🏢 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 🏢 Sector Overview & Market Dynamics

The **Platform Operations Control Center** market (spanning multi-account cloud governance, AIOps, observability, and SRE tooling) is estimated at **$18–22B in 2025**, growing at ~18–22% CAGR. The sector is **moderately concentrated** at the top: AWS Control Tower, ServiceNow, Datadog, and Dynatrace command outsized mindshare in their respective layers, but no single vendor owns the full stack—cloud governance, AIOps event correlation, identity operations, and observability remain distinct categories with different buying centers, creating a "best-of-breed" dynamic rather than winner-take-all.

---

## ☁️ SaaS/Hosted Platforms

| # | Product | Category | Pricing (Starting Tier) | Free Tier / Trial | Company Size (Revenue / Valuation) | Best For |
|---|---------|----------|------------------------|-------------------|-----------------------------------|----------|
| 1 | **[AWS Control Tower](https://aws.amazon.com/controltower/)** | Multi-Account Cloud Governance | **Included with AWS Organizations** — no separate charge; you pay for underlying AWS resources (accounts, Config rules, CloudTrail, SNS). Typical starter landing zone: ~$15–50/mo for Config + CloudTrail + SNS across 10–20 accounts. | **AWS Free Tier**: 12 months free for Config (first 100K config items/mo), CloudTrail (first trail free), SNS (1M requests/mo). After 12 months, pay per resource. | **Amazon AWS: ~$108B revenue (2024)** | AWS organizations needing prescriptive multi-account governance with landing zones, Account Factory, and preventive/detective guardrails. |
| 2 | **[ServiceNow ITOM](https://www.servicenow.com/products/it-operations-management.html)** | AIOps & Service Mapping | **~$100,000–$150,000/year** for Event Management + Service Mapping (min 5-node cluster); typical enterprise deals $300K–$1M+. Pricing is per-node/per-module. | **30-day free trial** (full-feature POC instance). No perpetual free tier. | **ServiceNow: ~$10.9B revenue (FY2024), ~$180B market cap** | Enterprises wanting unified AIOps, event correlation, service mapping, and ITSM on one platform. |
| 3 | **[Datadog](https://www.datadoghq.com/)** | Full-Stack Observability | **$15/host/mo** (Infrastructure); **$31/host/mo** (APM); **$0.10/GB/mo** (Logs ingestion) + $2.50/GB/mo (retention). Min 1 host. ~$46/host/mo for full stack. | **14-day free trial** (full features). **Free tier**: 5 hosts, 1M custom metrics, 1GB logs/day, 100K traces/mo — forever. | **Datadog: ~$2.6B revenue (FY2024), ~$45B market cap** | Teams needing unified metrics, logs, traces, APM, and security in one SaaS platform with 600+ integrations. |
| 4 | **[Dynatrace](https://www.dynatrace.com/)** | AI-Driven Observability | **~$0.08–$0.12/host/hour** (~$58–88/host/mo) for Full-Stack Monitoring; **$0.0025/GB** for Logs; **$0.002/span** for Traces. Annual commit typical. | **15-day free trial** (full platform). **Free tier**: 8GB logs/mo, 100K traces/mo, 1 host unit — forever (via Dynatrace Free). | **Dynatrace: ~$1.6B revenue (FY2024), ~$14B market cap** | Enterprises wanting AI-powered root-cause analysis, automatic topology discovery (Smartscape), and low-overhead agents. |
| 5 | **[Splunk](https://www.splunk.com/)** | Log Management & Operational Intelligence | **$65/GB/day** (Cloud Enterprise, 100GB/day min = ~$195K/mo); **$2,500/GB/yr** (Enterprise on-prem term license). | **14-day free trial** (Cloud). **Free tier**: Splunk Free = 500MB/day indexing, 1 user, no alerts/clustering — forever. | **Splunk (Cisco): ~$4.2B revenue (FY2024), acquired by Cisco for $28B** | Security & IT teams needing massive-scale log search, SIEM, and operational intelligence with SPL query language. |
| 6 | **[New Relic](https://newrelic.com/)** | Full-Stack Observability | **$0.25/GB** (Data ingest); **$49/user/mo** (Full-platform users); **$99/mo** per 100K browser sessions. | **Forever free tier**: 100GB data ingest/mo, 1 full-platform user, unlimited basic users, 1M browser sessions — no trial expiry. | **New Relic: ~$1.1B revenue (FY2024), ~$7B market cap** | Teams wanting usage-based pricing, NRQL querying, and a generous perpetual free tier for full-stack observability. |
| 7 | **[Grafana Cloud](https://grafana.com/products/cloud/)** | Managed Observability | **Free**: 10K series, 50GB logs, 50GB traces. **Pro**: **$49/mo** (100K series, 200GB logs, 200GB traces). **Advanced**: **$199/mo** + usage. | **Generous forever free tier**: 10K Prometheus series, 50GB logs, 50GB traces, 10K k6 VUh, 500 VUh synthetic — no card required. | **Grafana Labs: ~$200–300M ARR (est. 2024), ~$6B valuation (2024 Series E)** | Teams already using Prometheus/Loki/Tempo wanting managed Grafana with alerting, IRM, and k6 load testing. |
| 8 | **[LogicMonitor](https://www.logicmonitor.com/)** | Hybrid Infrastructure Monitoring | **~$15–25/device/mo** (min ~50 devices); typical starter ~$1,000–2,000/mo. Collector-based, agentless. | **14-day free trial** (full features, up to 100 devices). No perpetual free tier. | **LogicMonitor: ~$200–300M ARR (est.), ~$1.5B valuation (2021 Series D)** | Hybrid infrastructure monitoring with 2,000+ integrations, auto-discovery, and AIOps (dynamic thresholds, root cause). |
| 9 | **[Okta Admin Console](https://www.okta.com/)** | Identity & Access Operations | **Workforce Identity**: $2–5/user/mo (SSO), $4–8/user/mo (Adaptive MFA), $8–15/user/mo (Lifecycle). **Customer Identity (Auth0)**: $23/mo (B2C Essentials), $240/mo (B2B). | **30-day free trial**. **Free tier**: Okta Developer Edition — unlimited apps, 10K MAU, 100 orgs, API access — forever for dev/test. | **Okta: ~$2.6B revenue (FY2025), ~$18B market cap** | Organizations standardizing identity operations: SSO, MFA, lifecycle management, delegated admin, HealthInsight. |
| 10 | **[PagerDuty](https://www.pagerduty.com/)** | Incident Response & On-Call | **Standard**: **$25/user/mo**; **Enterprise**: **$49/user/mo**; **Ops**: **$69/user/mo** (incl. AIOps). Min 5 users. | **14-day free trial**. **Free tier**: 5 users, 100 events/mo, 1 schedule, 1 escalation policy — forever (Starter plan). | **PagerDuty: ~$480M revenue (FY2024), ~$4.5B market cap** | SRE/ops teams needing reliable on-call scheduling, escalation, incident response, and AIOps event correlation. |

> 💡 **Sorting**: Table is sorted by **Company Size (Revenue/Valuation) descending** — largest vendors first.

---

## 🔓 Open-Source GitHub Projects

| GitHub_Stars | Project | Category | Description | License | Language |
|-------|---------|----------|-------------|---------|----------|
| [![Netdata Stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers) | **[Netdata](https://github.com/netdata/netdata)** | Real-Time Infrastructure Monitoring | Per-second metrics collection, auto-discovery, zero-config dashboards, anomaly detection, and streaming to cloud/TSDBs. 1M+ metrics/sec per node. | GPL-3.0 | C, Python |
| [![Grafana Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers) | **[Grafana](https://github.com/grafana/grafana)** | Dashboarding & Visualization | De facto open-source dashboarding (AGPL-3.0). Connects to Prometheus, Loki, Elasticsearch, Postgres, 100+ sources. Rich panels, templating, alerting, massive community library. | AGPL-3.0 | Go, TypeScript |
| [![Apache Superset Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers) | **[Apache Superset](https://github.com/apache/superset)** | Business Intelligence & Dashboards | Apache-2.0 BI platform for highly customizable dashboards on large analytical datasets. Rich viz library, cross-filters, drill-to-detail, embedded SDK. | Apache-2.0 | Python, TypeScript |
| [![Prometheus Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers) | **[Prometheus](https://github.com/prometheus/prometheus)** | Metrics Collection & Alerting | Cloud-native metrics toolkit with PromQL, service discovery, and Alertmanager. Not a control center itself — a data source and alerting engine. | Apache-2.0 | Go |
| [![Uptime Kuma Stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=social&color=white)](https://github.com/louislam/uptime-kuma/stargazers) | **[Uptime Kuma](https://github.com/louislam/uptime-kuma)** | Uptime & Status Page Monitoring | Self-hosted monitoring (HTTP, TCP, DNS, keywords, Steam, etc.) with beautiful status pages, notifications (Telegram, Slack, Discord, 90+), and multi-language UI. | MIT | TypeScript, Vue |
| [![Metabase Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers) | **[Metabase](https://github.com/metabase/metabase)** | Business Intelligence for Non-SQL Users | AGPL-3.0 visual query builder for non-technical users. Dashboards: cards, collections, permissions, auto-refresh, alerts, CSV/JSON export. | AGPL-3.0 | Clojure, TypeScript |
| [![SigNoz Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers) | **[SigNoz](https://github.com/SigNoz/signoz)** | OpenTelemetry-Native Observability | Unified logs, metrics, traces, alerts, dashboards on ClickHouse. APM, log management, K8s infra monitoring, LLM/AI observability, MCP server for agents. | Apache-2.0 | Go, TypeScript |
| [![Redash Stars](https://img.shields.io/github/stars/getredash/redash?style=social&color=white)](https://github.com/getredash/redash/stargazers) | **[Redash](https://github.com/getredash/redash)** | SQL-First Query & Visualization | SQL-first query editor, scheduled refreshes, alerts, dashboards. Lighter than Superset for teams comfortable writing SQL. | BSD-2-Clause | Python, TypeScript |
| [![VictoriaMetrics Stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers) | **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** | High-Performance Time-Series DB | Prometheus-compatible TSDB with long-term storage, downsampling, clustering, and single-node simplicity. Cost-efficient alternative to Thanos/Cortex. | Apache-2.0 | Go |
| [![Kibana Stars](https://img.shields.io/github/stars/elastic/kibana?style=social&color=white)](https://github.com/elastic/kibana/stargazers) | **[Kibana](https://github.com/elastic/kibana)** | Elasticsearch Dashboard & Analysis | Dashboard and analysis layer for Elasticsearch. Optimized for log exploration, search-driven analysis, Lens, Canvas, Maps, Machine Learning jobs. | AGPL-3.0 / ELv2 | TypeScript |
| [![Cloud Custodian Stars](https://img.shields.io/github/stars/cloud-custodian/cloud-custodian?style=social&color=white)](https://github.com/cloud-custodian/cloud-custodian/stargazers) | **[Cloud Custodian](https://github.com/cloud-custodian/cloud-custodian)** | Cloud Governance & Policy-as-Code | Rules engine for cloud security, compliance, and cost optimization across AWS, Azure, GCP. YAML policies, 500+ resource types, auto-remediation. | Apache-2.0 | Python |
| [![ManageIQ Stars](https://img.shields.io/github/stars/ManageIQ/manageiq?style=social&color=white)](https://github.com/ManageIQ/manageiq/stargazers) | **[ManageIQ](https://github.com/ManageIQ/manageiq)** | Hybrid IT Management Platform | Complete management for containers, VMs, networks, storage. Four pillars: Insight (discovery, monitoring, chargeback), Control (compliance, policy), Automate (orchestration), Integrate (CMDB, web services). | MIT / Apache-2.0 | Ruby, JavaScript |
| [![Robusta Stars](https://img.shields.io/github/stars/robusta-dev/robusta?style=social&color=white)](https://github.com/robusta-dev/robusta/stargazers) | **[Robusta](https://github.com/robusta-dev/robusta)** | Kubernetes Troubleshooting & Automation | K8s-native observability: auto-investigates alerts, enriches with context, runs playbooks, sends to Slack/Teams/PagerDuty. 200+ built-in playbooks. | Apache-2.0 | Python, Go |
| [![Exordos Core Stars](https://img.shields.io/github/stars/exordos/exordos_core?style=social&color=white)](https://github.com/exordos/exordos_core/stargazers) | **[Exordos Core](https://github.com/exordos/exordos_core)** | NoOps Declarative Platform | Declarative infrastructure management (bare metal → apps), image-based provisioning, AI-ready with MCP server, sovereign on-prem deployment, element ecosystem marketplace. | Apache-2.0 | Python, Go |

> 💡 **Sorting**: Table is sorted by **GitHub_Stars (descending)** — most popular first.  
> 🏷️ **Badges**: Each Stars_Badge links directly to the project's stargazers page (`style=social`, `color=white`).

### Additional Strong Open-Source Options

- **Thanos** — High-availability Prometheus setup with long-term storage, downsampling, and global query view. [![Thanos Stars](https://img.shields.io/github/stars/thanos-io/thanos?style=social&color=white)](https://github.com/thanos-io/thanos/stargazers)
- **Cortex** — Horizontally scalable, multi-tenant Prometheus for long-term storage and global query. [![Cortex Stars](https://img.shields.io/github/stars/cortexproject/cortex?style=social&color=white)](https://github.com/cortexproject/cortex/stargazers)
- **Loki** — Log aggregation system inspired by Prometheus, designed for cost-effective log storage and querying via LogQL. [![Loki Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)
- **Tempo** — Distributed tracing backend, object-storage native, integrates with Grafana, Loki, Prometheus. [![Tempo Stars](https://img.shields.io/github/stars/grafana/tempo?style=social&color=white)](https://github.com/grafana/tempo/stargazers)
- **OpenTelemetry Collector** — Vendor-neutral telemetry collection pipeline (receivers, processors, exporters). [![OTel Collector Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers)
- **Jaeger** — End-to-end distributed tracing system (UI, collector, agent, query, storage). [![Jaeger Stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white)](https://github.com/jaegertracing/jaeger/stargazers)
- **Alertmanager** — Alert deduplication, grouping, routing, silencing, and inhibition for Prometheus. [![Alertmanager Stars](https://img.shields.io/github/stars/prometheus/alertmanager?style=social&color=white)](https://github.com/prometheus/alertmanager/stargazers)
- **KEDA** — Kubernetes event-driven autoscaling for any container (Prometheus, Kafka, RabbitMQ, Azure, AWS, 60+ scalers). [![KEDA Stars](https://img.shields.io/github/stars/kedacore/keda?style=social&color=white)](https://github.com/kedacore/keda/stargazers)
- **Kube-Prometheus Stack** — Opinionated Prometheus + Grafana + Alertmanager + Exporters + Rules for K8s monitoring. [![Kube-Prometheus Stars](https://img.shields.io/github/stars/prometheus-community/kube-prometheus-stack?style=social&color=white)](https://github.com/prometheus-community/kube-prometheus-stack/stargazers)
- **Pixie** — Auto-instrumentation for K8s apps (eBPF-based), no code changes, full-body request traces, latency/throughput/errors. [![Pixie Stars](https://img.shields.io/github/stars/pixie-io/pixie?style=social&color=white)](https://github.com/pixie-io/pixie/stargazers)

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, category, pricing/free tier (SaaS), or stars/badge (OSS).
4. Submit **PR** with a short explanation.

⭐ **Star the repo** if you find it useful!

---

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Platform-Operations-Control-Center&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Platform-Operations-Control-Center&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Platform-Operations-Control-Center&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Platform-Operations-Control-Center&type=date&legend=topleft)

---

## 💖 Support

Thank you for exploring **Awesome Platform Operations Control Center**! 🙏

If this curated list helps you discover tools, evaluate vendors, or build better platform operations — please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** to create your own curated list
- 🔗 **Sharing** with your team, peers, or on social media
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) — every contribution fuels more research and updates!

Your support keeps this list fresh, accurate, and growing. 🚀

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **🛑 "Control center" spans distinct operational layers**: AWS Control Tower is **cloud account governance** (landing zones, guardrails, Account Factory). ServiceNow ITOM is **AIOps and service mapping**. Okta Admin is **identity operations**. LogicMonitor and SigNoz are **infrastructure/application observability**. ManageIQ is **hybrid IT management with policy control**. These solve different problems and are **not interchangeable**.
- **🚫 No open-source equivalent to AWS Control Tower**: Account Factory provisioning, preventive/detective controls, and drift detection are AWS-native capabilities with no self-hosted alternative.
- **⚠️ SigNoz self-hosting has operational traps**: ClickHouse Keeper coordination state loss brings replicated tables back **read-only** while the UI still loads and ingest silently stops. Without a volume on the SQLite database, every redeploy loses dashboards even though telemetry survives. Ingest authentication is not built into SigNoz Core — public OTLP endpoints let anyone write into your ClickHouse.
- **📊 Grafana's trade-off is governance at scale**: Small teams launch quickly, but larger companies hit dashboard sprawl, inconsistent access controls, and plugin governance challenges.
- **🆕 Exordos Core is a newer platform**: Version 0.6.2 — evaluate maturity and community support before committing production workloads.

---

<div align="center">

**Made for platform engineers, SREs, and IT operations leaders evaluating control center and observability infrastructure.**  

Let's make platform operations more open, layer-aware, and honestly scoped. 🌟

</div>
