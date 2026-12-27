<p align="center">
  <img src="assets/banner.svg" alt="Awesome High-Speed Telemetry Analytics Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-High-Speed-Telemetry-Analytics/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-High-Speed-Telemetry-Analytics?style=flat-square" alt="Stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⚡ Awesome High-Speed Telemetry Analytics

## 🚀 Top High-Speed Telemetry Analytics Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Real-Time Event Analytics, Columnar OLAP & Self-Hosted Query Engines*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **High-Speed Telemetry Analytics**. These tools ingest high-volume event streams—application logs, traces, network flows, product interactions—and make them queryable in real time, trading transactional guarantees for sub-second aggregation over billions of rows.



**Examples** include Datadog (Scuba lineage), ClickHouse Cloud, Imply (Apache Druid), StarTree (Apache Pinot), Axiom, Honeycomb, Tinybird, Firebolt, Snowflake, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This category has a **strong open-source foundation at the engine layer**. **ClickHouse**, **Apache Druid**, and **Apache Pinot** are the established open-source columnar OLAP engines—all Apache 2.0, all designed for real-time ingestion and low-latency aggregation . **Wadjet** is a newer Go-based distributed SQL engine specifically built for network telemetry—no JVM, PostgreSQL wire protocol, and first-class IP/CIDR/MAC types . The gap versus SaaS is **managed operations and proprietary query layers**—Imply adds a SQL layer on top of Druid , StarTree provides fully managed Pinot , and Scuba's lineage (now Behavure AI) offers a behavioral query engine with self-service exploration .



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global **OLAP database and real-time analytics** market is valued at roughly **$12B–$13.5B+** (2025–2026), with broader **observability platforms** adding **$10B+** as enterprises ingest massive volumes of OpenTelemetry logs, metrics, and traces. The sector is **concentrated at the top** among cloud giants and observability leaders (e.g., Snowflake, Datadog), yet **moderately fragmented at the specialized engine layer**, where open-source columnar and time-series engines compete fiercely with no single winner-take-all standard.

## ☁️ SaaS/Hosted Platforms

| Platform | Description & Best For | Company Size (Valuation / Revenue) | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Snowflake](https://www.snowflake.com/)** | **Cloud data warehouse**—per-second compute billing (60s minimum) with separate storage. **Best for**: enterprises wanting a mature warehouse, though not purpose-built for high-speed telemetry. | **~$100B–$106B** market cap (~$4.68B FY26 rev) | **$2.00/credit** (Standard), **$3.00/credit** (Enterprise), **$4.00/credit** (Business Critical); storage **$23/TB-mo** | **30-day free trial** with **$400 credit** (whichever comes first). No permanent free tier. |
| **[Datadog (Scuba lineage)](https://www.datadoghq.com/)** | **High-cardinality observability** built on event analytics—traces lineage to Scuba Analytics (formerly Interana) for self-service exploration of large-scale event data at full resolution. **Best for**: teams wanting high-cardinality observability with a mature event-analytics engine. | **~$71B–$98B** market cap (~$4.28B TTM rev) | **$15/host/mo** (Infrastructure Pro, annual; $18/mo on-demand); APM from **$31/host/mo**; Logs **$0.10/GB** ingested + **$1.70/1M events** | **Free forever**: up to **5 hosts**, **1-day** metric retention (APM/Logs excluded). **14-day free trial** with full platform access. |
| **[Imply (Apache Druid)](https://imply.io/)** | **Commercial platform built on Apache Druid**—adds a proprietary **SQL layer** (no JOINs; single-table only), visualization module, and pre-computation. **Best for**: organizations wanting Druid's real-time ingestion with SQL access, accepting single-table limitations. | **$1.1B** valuation (Series D, $215M funding) | **$100/mo** (Starter tier, ~25 GB storage); Production Standard tiers from **~$600/mo** | **30-day free trial** with **$500 credit** (whichever comes first); ingestion & file storage fees waived; 1 project/region (Starter, A.01, or D.04). No permanent free tier. |
| **[Honeycomb](https://www.honeycomb.io/)** | **High-cardinality observability**—event-based pricing with BubbleUp root-cause analysis, distributed tracing, and SLOs. **Best for**: teams wanting event-based investigation without per-host licensing. | **$480M** Series C valuation (~$27M–$44M ARR) | **$150/mo** (Pro plan, scales up to 750M events) | **Free forever**: **20M events/mo**, **100M** metrics data points/mo, **2 triggers**, unlimited seats/queries (no SLOs). |
| **[StarTree (Apache Pinot)](https://startree.ai/)** | **Fully managed Apache Pinot**—real-time distributed OLAP datastore for low-latency, high-throughput, user-facing analytics. **Best for**: teams wanting Pinot's user-facing analytics without operating the cluster. | **~$425M+** valuation (~$20M–$27M+ ARR) | **$0.21/hr per vCPU** (Public SaaS) or **$0.11/hr per vCPU** (BYOC) | **10-day free benchmark / trial** (request-based POC). No permanent free tier. |
| **[Firebolt](https://www.firebolt.io/)** | **Cloud data warehouse with per-second compute billing**—decoupled storage and compute with aggressive columnar compression. **Best for**: teams wanting low-latency analytics with per-second billing. | **~$164M** acquisition by MongoDB (peak $1.4B, ~$25M–$40M ARR) | **$0.23/FBU/hr** (or **~$0.92/hr** for small S node); storage **$27.07/TiB-mo** | **Free trial**: **$200 credit** (auto-stop after 20 min idle). No permanent SaaS free tier (Firebolt Core is free self-hosted). |
| **[Tinybird](https://www.tinybird.co/)** | **Real-time analytics API platform** built on ClickHouse—ingest streams, write SQL, publish endpoints. **Best for**: teams wanting analytical APIs over event data without operating ClickHouse. | **~$135M–$190M** est. valuation (~$13M–$27M ARR) | **$25/mo** (Developer plan, 25 GB+ storage, up to 8 vCPUs) | **Free forever**: **0.5 vCPU** (300 vCPU-hrs/mo), **10 GB** storage, **1,000 requests/day**, **10 QPS**, **0.5 GB** query memory. |
| **[Axiom](https://axiom.co/)** | **Observability platform for OpenTelemetry traces, logs, and metrics**—uses dedicated datasets per signal and API tokens with ingest access. **Best for**: teams wanting OTel-native observability with dataset-based organization. | **~$10M–$20M+** est. valuation (~$3M–$4M+ ARR) | **$25/mo** (Axiom Cloud Team base fee, includes 1 TB ingest, 100 GB-hrs query, 100 GB storage) | **Free forever** (Personal): **500 GB/mo** data loading, **10 GB-hrs/mo** query compute, **25 GB** storage (30-day retention). |



## 🔓 Open-Source GitHub Projects

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  **Real-time analytics database management system**—**Apache 2.0**, C++, **51.8k+ stars**. **Columnar storage** with vectorized query execution, LSM-tree MergeTree engines, and aggressive data pruning. **Best for**: teams wanting high-performance columnar analytics for event data—accepting operational ownership of the cluster.

- **[OpenObserve](https://github.com/openobserve/openobserve)** [![GitHub_Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers)  
  **Cloud-native observability platform**—**Apache 2.0**, Rust, **23.5k+ stars**. Built for logs, metrics, traces, and RUM with SQL/PromQL support and S3-backed Parquet storage. **Best for**: teams wanting an all-in-one, low-cost Elasticsearch/Datadog alternative.

- **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![GitHub_Stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers)  
  **Fast, cost-effective monitoring solution and time-series database**—**Apache 2.0**, Go, **18.4k+ stars**. Drop-in Prometheus replacement with high compression and horizontal scalability. **Best for**: high-cardinality metrics and time-series telemetry at scale.

- **[QuestDB](https://github.com/questdb/questdb)** [![GitHub_Stars](https://img.shields.io/github/stars/questdb/questdb?style=social&color=white)](https://github.com/questdb/questdb/stargazers)  
  **High-performance time-series SQL database**—**Apache 2.0**, Java/C++, **17.6k+ stars**. Columnar storage with SIMD-accelerated execution and InfluxDB line protocol support. **Best for**: ultra-low-latency ingestion and time-series SQL analytics.

- **[Apache Doris](https://github.com/apache/doris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  **MPP-based real-time analytical database**—**Apache 2.0**, C++/Java, **16.4k+ stars**. Supports both high-concurrency point queries and high-throughput ad-hoc OLAP with full MySQL protocol compatibility. **Best for**: unified real-time reporting, logs, and lakehouse analytics.

- **[Apache Druid](https://github.com/apache/druid)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/druid?style=social&color=white)](https://github.com/apache/druid/stargazers)  
  **High-performance real-time analytics database**—**Apache 2.0**, Java, **14.1k+ stars**. **Ingests from Kafka and batch sources**; data is immediately queryable upon ingestion. **Critical limitations**: **does not support JOINs** (single-table only) and **does not support SQL** in the open-source version—uses a BigTable-like API. **Best for**: teams needing real-time ingestion and fast single-table aggregation.

- **[StarRocks](https://github.com/StarRocks/starrocks)** [![GitHub_Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  **Next-gen sub-second MPP OLAP database**—**Apache 2.0**, C++/Java, **12.4k+ stars**. Vectorized engine with CBO optimizer, excelling at multi-table JOINs and real-time mutable data. **Best for**: real-time analytics requiring complex JOINs without denormalization.

- **[GreptimeDB](https://github.com/GreptimeTeam/greptimedb)** [![GitHub_Stars](https://img.shields.io/github/stars/GreptimeTeam/greptimedb?style=social&color=white)](https://github.com/GreptimeTeam/greptimedb/stargazers)  
  **Cloud-native unified observability database**—**Apache 2.0**, Rust, **6.9k+ stars**. Combines metrics, logs, and traces in a single distributed engine with SQL and PromQL. **Best for**: unified cloud-native telemetry on object storage.

- **[Apache Pinot](https://github.com/apache/pinot)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/pinot?style=social&color=white)](https://github.com/apache/pinot/stargazers)  
  **Real-time distributed OLAP datastore**—**Apache 2.0**, Java, **6.2k+ stars**. **Ingests from batch (HDFS, S3, ADLS, GCS) and stream (Kafka) sources**; purpose-built for low-latency, high-throughput user-facing analytics. **Best for**: teams needing user-facing real-time analytics—accepting Pinot's segment-based architecture.

- **[ScubaDuck](https://github.com/ezyang/scubaduck)** [![GitHub_Stars](https://img.shields.io/github/stars/ezyang/scubaduck?style=social&color=white)](https://github.com/ezyang/scubaduck/stargazers)  
  **Reimplementation of Scuba's frontend query interface with DuckDB**—**63 stars**. Brings Scuba's **exploration-oriented UI** (time series by default, always-visible filters/groupings, URL-as-query-history) to DuckDB. **Best for**: developers wanting Scuba-style exploratory query UX on local DuckDB data.

- **[Wadjet](https://pkg.go.dev/module/wadjet)**  
  **Distributed SQL analytics engine in Go**—**no JVM, no CGo**, PostgreSQL wire protocol, vectorized columnar OLAP over Parquet and Apache Iceberg. **Network-telemetry-native**: first-class IPv4/IPv6/CIDR/MAC/Port/Protocol types with **100+ network functions**. **Best for**: network telemetry analytics with SQL and PostgreSQL wire compatibility.



### Additional Strong Open-Source Options



- **duckparq** — Lightweight observability and analytics tool for individual developers (2–3 side projects)—OTLP/Datadog HTTP ingest, DuckDB with DuckLake catalog, Parquet partitions on disk or S3, React dashboard, read-only MCP for AI agents . **Best for**: solo developers wanting a minimal observability stack without ClickHouse/Kafka/ZooKeeper operational sprawl.

- **LF Edge eKuiper** — Lightweight IoT data analytics and stream processing engine for resource-constrained edge devices—SQL-based or graph-based rules, ~4.5MB core, ~10MB memory footprint . **Best for**: edge telemetry analytics where cloud round-trips are too slow or expensive.



**Frameworks for building custom systems**: For **high-performance columnar analytics on event data**, **ClickHouse** provides vectorized execution and MergeTree engines . For **real-time ingestion with single-table aggregation**, **Apache Druid** delivers immediate queryability—accepting no JOINs and no native SQL . For **user-facing low-latency analytics**, **Apache Pinot** is purpose-built for high-throughput serving . For **network telemetry with SQL and PostgreSQL wire protocol**, **Wadjet** provides network-native types and measured Trino-beating performance . For **Scuba-style exploratory UX on local data**, **ScubaDuck** brings time-series-first query exploration to DuckDB . **No open-source project matches Datadog's managed high-cardinality observability** or **Imply's SQL layer on Druid**—those are commercial platform capabilities .



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-High-Speed-Telemetry-Analytics&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-High-Speed-Telemetry-Analytics&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-High-Speed-Telemetry-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-High-Speed-Telemetry-Analytics&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-High-Speed-Telemetry-Analytics**! 🙏 If you find this list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new projects
- 📢 **Sharing** it with your team and community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Druid does not support JOINs or native SQL**: Apache Druid is **single-table only** and the open-source version **does not support SQL**—it uses a BigTable-like API . Imply's commercial SQL layer translates SQL to Druid's API but **still does not enable JOINs** . If you need JOINs or SQL, consider ClickHouse or Pinot instead.

- **ScubaDuck is not a Scuba replacement**: It reimplements Scuba's **frontend query interface** on DuckDB—missing Scuba's core value as a **distributed, real-time database with fast queries** . It is best for exploratory UX on small/local datasets, not high-speed telemetry at scale.

- **Wadjet benchmarks are self-reported with linked methodology**: The Trino 470 comparison (198.5s vs 221.2s, −10%) and subsequent improvement to 125.3s are measured on specific hardware (c7g.2xlarge coordinator + 3× c7gd.4xlarge workers) and linked to memo documents—not independently verified .

- **Scuba Analytics is rebranding to Behavure AI**: The company formerly known as Scuba Analytics (and before that, Interana) is extending its behavioral query engine to AI agent governance—it does not currently expose a public developer REST API reference or SDKs . Interana shut down after its team was acquired by Twitter in 2020 .

- **Pinot requires multi-stage query engine and null handling for some integrations**: Cube's Pinot integration requires Apache Pinot 1.4.0+ with the multi-stage query engine and advanced null value support enabled .



---



**Made for data engineers, platform teams, and architects evaluating high-speed telemetry analytics and columnar OLAP infrastructure.**  

Let's make telemetry analytics choices more open, query-aware, and honestly scoped.
