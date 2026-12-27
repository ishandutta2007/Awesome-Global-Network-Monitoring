# Awesome-Global-Network-Monitoring

## Top Global Network Monitoring Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Flow Analysis, Synthetic Testing & Self-Hosted Network Observability*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Global Network Monitoring**. These tools provide visibility into network performance across internet paths, cloud regions, and enterprise sites—combining flow analysis, synthetic probing, and packet inspection so operators can detect latency spikes, routing anomalies, and outages before users report them.

**Examples** include Datadog, Kentik, ThousandEyes, Catchpoint, Cloudflare Radar, ExtraHop, NetScout, SolarWinds NPM, LogicMonitor, Auvik, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the flow-analysis and synthetic-probing layers**, though global probe networks remain commercial. **Akvorado** provides self-hosted NetFlow/IPFIX/sFlow collection with ASN and GeoIP enrichment, ClickHouse storage, and a Sankey diagram web UI. **GoFlow2** is the high-performance collector foundation for custom pipelines. **network-pinger** delivers real-time latency, packet loss, and route-change detection with Prometheus integration. The gap versus SaaS is **global probe distribution**—ThousandEyes and Catchpoint run agents in hundreds of locations worldwide, while open-source tools probe from infrastructure you provision.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog](https://www.datadoghq.com/)**  
  **Cloud-native network monitoring with NPM, NDM, and NetFlow**—Network Performance Monitoring from **$5/host/month** (annual), Network Device Monitoring from **$8.75/device/month**, NetFlow Monitoring from **$11.25/infra host/month**. **Strengths**: 850+ integrations, unified with APM and infrastructure metrics, drill-down to individual connections. **Best for**: cloud-native teams wanting network visibility within a unified observability platform—accepting per-host and per-device pricing that scales with estate size.

- **[Kentik](https://www.kentik.com/)**  
  **Network intelligence platform with flow analysis, synthetic monitoring, and DDoS protection**—Pro/Premier editions from **$2,000/month billed annually** ($24,000/year). **Retention**: 120 days traffic visibility, 45 days forensic data. **Modules**: Kentik Core (traffic analysis), NMS (interface statistics), Synthetics (performance), Cloud (hybrid visibility), Protect (DDoS). **Best for**: network teams wanting flow analysis with synthetic monitoring and cloud visibility in one platform—accepting annual contracts and no monthly option.

- **[ThousandEyes (Cisco)](https://www.thousandeyes.com/)**  
  **Global synthetic monitoring and network intelligence**—agents deployed across Cloud, Enterprise, and Device categories. **Traffic Insights**: correlates synthetic and traffic data for root cause at enterprise locations. **Pricing**: annual subscription based on test units and FPS (flows per second). **Best for**: enterprises needing global synthetic monitoring with traffic visibility at enterprise locations—accepting unit-based pricing that requires modeling test cadence and region mix.

- **[Catchpoint](https://www.catchpoint.com/)**  
  **Synthetic monitoring and digital experience observability**—global probe network for enterprise reporting. **Best for**: organizations needing global synthetic monitoring with enterprise-grade reporting.

- **[Cloudflare Radar](https://radar.cloudflare.com/)**  
  **Public internet traffic insights and trends**—free access to global internet traffic patterns, attack data, and routing anomalies based on Cloudflare's network. **Best for**: researchers and network analysts wanting free visibility into global internet trends—not a per-site monitoring tool.

- **[ExtraHop](https://www.extrahop.com/)**  
  **Network detection and response with packet-level forensics**—packet sensors capture, store, and analyze metric data. **Data depths**: metrics, records (structured transaction metadata), and packets (raw data). **Smart Sensor**: browser-based interface with top-down and bottom-up investigation workflows. **Best for**: security and network teams needing packet-level forensics with deep transaction metadata—not flow-record analysis.

- **[NetScout](https://www.netscout.com/)**  
  **Adaptive Service Intelligence (ASI) with Smart Data from deep packet inspection**—four-layer data pyramid: Packets, Sessions, Conversations, Smart Data. **Real-time processing**: data processed at instrumentation layer; only key metrics passed to server layer. **Best for**: large enterprises and federal agencies needing packet-derived Smart Data for performance and security.

- **[SolarWinds NPM](https://www.solarwinds.com/network-performance-monitor)**  
  **SNMP-based network monitoring with topology mapping**—real-time views, dashboards, auto-updating topology maps, and automated discovery. **Best for**: organizations wanting SNMP-based device monitoring with topology mapping—accepting that flow analysis and packet forensics are separate modules.

- **[LogicMonitor](https://www.logicmonitor.com/)**  
  **Hybrid observability with automated discovery and AIOps**—flow protocols: SNMP, jFlow, NetFlow, sFlow, WMI, NBAR2, IPFIX. **Features**: auto-generated topology mapping, dynamic thresholds, root cause analysis, anomaly detection, forecasting. **Best for**: hybrid infrastructure teams wanting automated discovery and AIOps-driven network monitoring.

- **[Auvik](https://www.auvik.com/)**  
  **Cloud-based network management with per-device pricing**—two tiers: Basic and Core (adds flow monitoring, ML-powered application visibility, centralized syslog). **Device categories**: network devices (priced highest), infrastructure devices, edge devices. **Example**: small business Core tier with 5 network devices + 5 servers + 100 workstations = **~$315/month**. **Best for**: MSPs and IT teams wanting per-device network monitoring with automatic server/endpoint inclusion.

## Open-Source GitHub Projects

- **[Akvorado](https://github.com/akvorado/akvorado)**  
  **Open-source NetFlow/IPFIX/sFlow collector, enricher, and visualizer**—receives flow data from routers, enriches with **ASN and geolocation lookups**, stores in **ClickHouse**, and presents a **Sankey diagram web UI** showing traffic by source ASN, destination ASN, IP version, port, and more. **Deployment**: Docker Compose quickstart handles ClickHouse, Kafka, and Akvorado service; runs on SOHO-scale hardware. **Prerequisites**: SNMP enabled on router (for interface names), NetFlow v9/IPFIX export configured. **Best for**: network engineers wanting self-hosted flow analysis with real-time visualization—accepting ClickHouse operational ownership.

- **[GoFlow2](https://github.com/netsampler/goflow2)**  
  **NetFlow/IPFIX/sFlow collector in Go**—gathers network information from flow protocols and serializes in a common format. **Protocols**: NetFlow v5, IPFIX/NetFlow v9, sFlow v5. **Modularity**: decoder converts payload into structure; out-of-box protobuf and raw producers. **Critical limitation**: **storage, transport, enrichment, graphing, and alerting are not provided**—you build the pipeline. **Best for**: teams needing a high-performance flow collector as the foundation for custom analytics pipelines—accepting that aggregation and visualization must be built separately.

- **[network-pinger](https://pypi.org/project/network-pinger/)**  
  **Asynchronous network monitoring with Rich-based terminal interface**—real-time latency, packet loss, jitter, and p95 metrics. **Smart alerts**: adaptive thresholds that learn normal behavior, automatic problem classification (ISP/local/DNS/MTU), recurring incident detection. **Route analysis**: route change detection, automatic traceroute snapshots on problems. **Prometheus integration**; Docker/Kubernetes Helm chart ready. **Best for**: sysadmins and DevOps engineers wanting real-time connection monitoring with automatic diagnostics and Prometheus export.

- **[ntopng](https://github.com/ntop/ntopng)**  
  **AI-powered network monitoring with flow collection and deep packet inspection**—traffic analysis, NetFlow collection, nDPI protocol detection (**450+ protocols**), and an on-prem AI analyst. **Flow collection**: NetFlow, sFlow, IPFIX into ClickHouse for historical charts. **Community edition**: free and open source with real-time visibility, L7 detection, and alerts. **Best for**: teams wanting flow collection + DPI + on-prem AI analysis in one self-hosted tool.

### Additional Strong Open-Source Options

- **vFlow** — High-performance, scalable IPFIX/sFlow/NetFlow collector in Go—outputs to Kafka, NSQ, or NATS. **Best for**: teams wanting a scalable collector with message queue output for downstream processing.
- **nProbe** — NetFlow/sFlow/IPFIX collector and probe—forwards flows to ntopng or other collectors. **Best for**: high-speed flow collection with PF_RING acceleration.
- **n2disk** — Packet capture to disk at high speeds—pulls exact packets for forensic analysis. **Best for**: packet-level forensics alongside flow analysis.

**Frameworks for building custom systems**: For **flow analysis with real-time Sankey visualization**, **Akvorado** provides NetFlow/IPFIX/sFlow collection, ASN/GeoIP enrichment, ClickHouse storage, and web UI. For **a high-performance collector foundation**, **GoFlow2** handles NetFlow v5/v9, IPFIX, and sFlow—leaving storage and graphing to you. For **real-time connection monitoring with automatic diagnostics**, **network-pinger** offers adaptive thresholds, problem classification, and Prometheus integration. For **flow collection plus deep packet inspection with on-prem AI**, **ntopng** combines nDPI protocol detection, ClickHouse flow storage, and an AI analyst. **No open-source project matches ThousandEyes' global probe network** or **Catchpoint's enterprise synthetic monitoring**—those require commercial agent infrastructure.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Flow analysis vs. synthetic monitoring vs. packet forensics are distinct**: Akvorado, GoFlow2, and vFlow analyze **flow records** (NetFlow/IPFIX/sFlow)—metadata about traffic, not raw packets. network-pinger is a **synthetic probing tool**—it actively measures latency, loss, and path changes. ExtraHop and NetScout are **packet forensics platforms**—they capture and inspect actual packets. These solve different problems and are often combined.
- **GoFlow2 is a collector only**: It explicitly states **storage, transport, enrichment, graphing, and alerting are not provided**—you must build the analytics pipeline around it. Akvorado is the complete stack.
- **Akvorado requires SNMP for interface names**: Without SNMP enabled on the router, you see interface indices rather than meaningful labels. Configure SNMPv2c read-only community on your exporter before deploying.
- **Kentik requires annual contracts**: The $2,000/month Pro edition is **billed annually** ($24,000/year)—no monthly option. Retention is **120 days traffic visibility and 45 days forensic data**.
- **Datadog NPM costs scale with hosts and devices**: Network Performance starts at **$5/host/month** (annual), Network Device Monitoring at **$8.75/device/month**, and NetFlow at **$11.25/infra host/month**. Model total cost against your estate size.
- **Auvik and LogicMonitor use device-based pricing that rewards scale**: Auvik's per-device pricing decreases with volume (small business ~$315/month; mid-size ~$1,250/month). LogicMonitor's Hybrid Unit bundles on-prem, cloud IaaS, PaaS, and wireless APs—seven cloud PaaS or five APs count as one unit.

---

**Made for network engineers, SREs, and infrastructure teams evaluating global network monitoring and traffic analytics infrastructure.**  
Let's make network monitoring choices more open, flow-aware, and honestly scoped.
