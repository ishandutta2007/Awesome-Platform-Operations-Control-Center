# Awesome-Platform-Operations-Control-Center

# Top Platform Operations Control Center Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Multi-Account Governance, AIOps & Self-Hosted Operations Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Platform Operations Control Centers**. These tools give platform and SRE teams a single pane of glass to govern cloud accounts, monitor service health, correlate alerts, and automate remediation—replacing fragmented consoles and manual runbooks with unified operational control.

**Examples** include AWS Control Tower, ServiceNow ITOM, Okta Admin Console, LogicMonitor, Datadog, Dynatrace, Grafana Cloud, Splunk, New Relic, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence**, though the tools span different control-center jobs. **ManageIQ** is the most complete open-source management platform for hybrid IT—discovery, monitoring, policy-based control, and orchestration across containers, VMs, networks, and storage . **SigNoz** provides OpenTelemetry-native observability with logs, metrics, traces, alerts, and dashboards in one self-hosted platform . **Grafana** remains the default visualization layer for metrics and logs, with **Metabase** and **Apache Superset** covering business-facing dashboards . The gap versus SaaS is multi-account cloud governance: **no open-source project matches AWS Control Tower's landing zone orchestration**—Account Factory, preventive/detective controls, and drift detection are AWS-native capabilities .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[AWS Control Tower](https://aws.amazon.com/controltower/)**  
  Multi-account AWS governance with a **landing zone** built in under an hour, **Account Factory** for standardized account provisioning, and **controls** (guardrails) in preventive, detective, and proactive categories. The dashboard shows provisioned accounts and noncompliant resources organized by accounts and OUs . **Best for**: AWS organizations needing prescriptive multi-account governance.

- **[ServiceNow ITOM](https://www.servicenow.com/)**  
  AIOps platform that federates signals from systems, services, and applications for **service mapping** and event correlation. **Event Management** aggregates and deduplicates alerts across monitoring tools; **Agentic Workflows** trigger automated remediation. Integrates natively with ITSM for incident creation and resolution . **Best for**: enterprises wanting AIOps and ITSM on one platform.

- **[Okta Admin Console](https://www.okta.com/)**  
  Central control hub for identity and access management—manage users, control apps, and set policies through a single pane of glass. **Delegated administration** with predefined or custom admin roles; **HealthInsight** monitors org configuration against best practices; system log captures all activity in real time . **Best for**: organizations standardizing identity operations on Okta.

- **[LogicMonitor](https://www.logicmonitor.com/)**  
  SaaS infrastructure monitoring with **agentless collectors** that auto-discover resources within minutes. **2000+ built-in integrations**; AIOps features include dynamic thresholds, root cause analysis, anomaly detection, and topology mapping. Supports metrics, logs, and traces with tiered retention . **Best for**: hybrid infrastructure monitoring with minimal configuration.

- **[Datadog](https://www.datadoghq.com/)**  
  Unified observability platform with dashboards, APM, logs, and infrastructure monitoring. Benchmark for correlated operational visibility across the stack.

- **[Dynatrace](https://www.dynatrace.com/)**  
  AI-driven observability with automatic topology discovery and real-time dashboards tied to the Smartscape dependency graph.

- **[Grafana Cloud](https://grafana.com/)**  
  Managed observability with dashboards for metrics, logs, and traces via Grafana Alloy integrations. Combines Prometheus, Loki, and Tempo in a unified interface with alerting.

- **[Splunk](https://www.splunk.com/)**  
  Enterprise log management and operational intelligence with real-time dashboards, alerting, and extensive search capabilities.

- **[New Relic](https://newrelic.com/)**  
  Full-stack observability with real-time dashboards, APM, and infrastructure monitoring. NRQL query language enables custom operational views.

## Open-Source GitHub Projects

- **[ManageIQ](https://github.com/ManageIQ/manageiq)**  
  Open-source management platform for **hybrid IT**—containers, virtual machines, networks, and storage from a single platform . **Four feature sets**: **Insight** (discovery, monitoring, utilization, performance, reporting, analytics, chargeback, trending), **Control** (security, compliance, alerting, policy-based resource and configuration management), **Automate** (IT process, task and event, provisioning, workload management, orchestration), and **Integrate** (systems management, tools, event consoles, CMDB, web services). **Best for**: enterprises managing heterogeneous virtualized and containerized infrastructure needing policy-driven control and orchestration.

- **[SigNoz](https://github.com/SigNoz/signoz)**  
  Open-source, **OpenTelemetry-native observability platform** providing a unified interface for logs, metrics, traces, alerts, and dashboards . Built on a high-performance columnar database (ClickHouse), positioned as a self-hosted alternative to Datadog and New Relic. **Key capabilities**: APM (latency, error rates, throughput, Apdex), log management with trace correlation, metrics dashboards via Query Builder/PromQL/ClickHouse SQL, Kubernetes and host infrastructure monitoring, LLM/AI observability (tokens, latency, costs), distributed tracing with flamegraphs, and trace funnels . **MCP server** available for agent-native observability. **Self-hosting caveat**: requires ClickHouse cluster with Keeper coordination, schema migrations before startup, and a collector for OTLP ingest—losing coordination state brings replicated tables back read-only while the UI still loads and ingest silently stops . **Best for**: teams wanting a self-hosted Datadog/New Relic alternative with native OpenTelemetry support.

- **[Grafana](https://github.com/grafana/grafana)**  
  The de facto open-source dashboarding platform (AGPL-3.0). Connects to Prometheus, Loki, Elasticsearch, PostgreSQL, and dozens of other sources. Rich panel types, templating, alerting, and a massive community dashboard library . **Trade-off**: operational complexity at scale—dashboard sprawl, inconsistent access controls, and plugin governance challenges . **Best for**: engineering teams building full-stack observability when already using Prometheus or similar backends.

- **[Metabase](https://github.com/metabase/metabase)**  
  Open-source BI tool (AGPL-3.0) with a **visual query builder for non-technical users** . Dashboard capabilities include number/trend cards, nested collections, group permissions, auto-refresh, alerts on questions, and CSV/XLSX/JSON export per card . **Trade-off**: SQL decides granularity; drill-through only for GUI questions; no built-in history/revisions . **Best for**: business-facing operational dashboards where non-SQL users need self-service.

- **[Apache Superset](https://github.com/apache/superset)**  
  Open-source BI platform (Apache-2.0) designed for **highly customizable dashboards on large analytical datasets** . Rich visualization library, dashboard filters, cross-filters, drill-to-detail, and embedded SDK. **Trade-off**: setup and administration can be heavier for small teams without data engineering support . **Best for**: data teams running warehouse-centric BI workflows needing more control than lightweight tools.

- **[Exordos Core](https://pypi.org/project/exordos-core/)**  
  Open-source **NoOps platform** for managing corporate infrastructure and software ecosystems—from bare metal and VMs to applications and services . **Declarative management** (describe desired state, platform reconciles automatically), **image-based provisioning**, **AI-ready architecture** with MCP server for agent control, **sovereign deployment** (fully on-prem/private cloud), and an **element ecosystem** marketplace for ready-to-use software . **Best for**: teams wanting a unified declarative control plane operated by humans and AI agents.

### Additional Strong Open-Source Options

- **Kibana** — Dashboard and analysis layer for Elasticsearch, optimized for log exploration and search-driven analysis . **Best for**: Elastic-centric environments where logs are central to troubleshooting.
- **Prometheus** — Metrics collection and alerting toolkit, often paired with Grafana for visualization. Not a control center itself—a data source and alerting engine.
- **Redash** — SQL-first query and visualization tool with scheduled refreshes and alerts. Lighter than Superset for teams comfortable writing SQL.

**Frameworks for building custom systems**: For **multi-account cloud governance**, **AWS Control Tower** is the only option—no open-source equivalent matches its landing zone orchestration . For **hybrid IT management with policy-based control**, **ManageIQ** provides discovery, monitoring, compliance, and orchestration across containers, VMs, and networks . For **OpenTelemetry-native observability**, **SigNoz** combines logs, metrics, traces, and alerts in one self-hosted platform . For **engineering-facing dashboards**, **Grafana** is the default visualization layer . For **business-facing operational dashboards**, **Metabase** (non-SQL users) or **Superset** (data teams) cover the BI use case . For **declarative infrastructure control with AI agent support**, **Exordos Core** provides a NoOps platform layer . None of these match ServiceNow's AIOps event correlation or Okta's identity governance out of the box.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **"Control center" spans distinct operational layers**: AWS Control Tower is **cloud account governance** (landing zones, guardrails, Account Factory) . ServiceNow ITOM is **AIOps and service mapping** . Okta Admin is **identity operations** . LogicMonitor and SigNoz are **infrastructure/application observability** . ManageIQ is **hybrid IT management with policy control** . These solve different problems and are not interchangeable.
- **No open-source equivalent to AWS Control Tower**: Account Factory provisioning, preventive/detective controls, and drift detection are AWS-native capabilities with no self-hosted alternative .
- **SigNoz self-hosting has operational traps**: ClickHouse Keeper coordination state loss brings replicated tables back **read-only** while the UI still loads and ingest silently stops . Without a volume on the SQLite database, every redeploy loses dashboards even though telemetry survives . Ingest authentication is not built into SigNoz Core—public OTLP endpoints let anyone write into your ClickHouse .
- **Grafana's trade-off is governance at scale**: Small teams launch quickly, but larger companies hit dashboard sprawl, inconsistent access controls, and plugin governance challenges .
- **Exordos Core is a newer platform**: Version 0.6.2—evaluate maturity and community support before committing production workloads .

---

**Made for platform engineers, SREs, and IT operations leaders evaluating control center and observability infrastructure.**  
Let's make platform operations more open, layer-aware, and honestly scoped.
