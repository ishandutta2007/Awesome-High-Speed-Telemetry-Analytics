# Awesome-High-Speed-Telemetry-Analytics

# Awesome-High-Speed-Telemetry-Analytics

# Top High-Speed Telemetry Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Real-Time Event Analytics, Columnar OLAP & Self-Hosted Query Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **High-Speed Telemetry Analytics**. These tools ingest high-volume event streams—application logs, traces, network flows, product interactions—and make them queryable in real time, trading transactional guarantees for sub-second aggregation over billions of rows.

**Examples** include Datadog (Scuba lineage), ClickHouse Cloud, Imply (Apache Druid), StarTree (Apache Pinot), Axiom, Honeycomb, Tinybird, Firebolt, Snowflake, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source foundation at the engine layer**. **ClickHouse**, **Apache Druid**, and **Apache Pinot** are the established open-source columnar OLAP engines—all Apache 2.0, all designed for real-time ingestion and low-latency aggregation . **Wadjet** is a newer Go-based distributed SQL engine specifically built for network telemetry—no JVM, PostgreSQL wire protocol, and first-class IP/CIDR/MAC types . The gap versus SaaS is **managed operations and proprietary query layers**—Imply adds a SQL layer on top of Druid , StarTree provides fully managed Pinot , and Scuba's lineage (now Behavure AI) offers a behavioral query engine with self-service exploration .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog (Scuba lineage)](https://www.datadoghq.com/)**  
  **High-cardinality observability** built on event analytics—Datadog's platform traces its lineage to Scuba Analytics (formerly Interana), the real-time behavioral analytics engine founded by former Facebook engineers . Scuba's query engine was designed for self-service exploration of large-scale event data at full resolution . **Best for**: teams wanting high-cardinality observability with a mature event-analytics engine—accepting Datadog's per-host and metered pricing model.

- **[Imply (Apache Druid)](https://imply.io/)**  
  **Commercial platform built on Apache Druid**—adds a **SQL layer** (proprietary) that translates SQL to Druid's native query API, plus a visualization module and pre-computation for query acceleration . **Critical caveat**: **Druid does not support JOINs**—it is single-table only—and the open-source version does not support SQL . Imply's SQL layer bridges this gap but still does not enable JOINs . **Best for**: organizations wanting Druid's real-time ingestion with SQL access—accepting single-table limitations.

- **[StarTree (Apache Pinot)](https://startree.ai/)**  
  **Fully managed Apache Pinot**—Pinot is a real-time distributed OLAP datastore purpose-built for low-latency, high-throughput, user-facing analytics . **Best for**: teams wanting Pinot's user-facing analytics capabilities without operating the cluster—accepting managed-service pricing.

- **[Axiom](https://axiom.co/)**  
  **Observability platform accepting OpenTelemetry traces, logs, and metrics**—requires dedicated datasets per signal (Events for traces/logs, Metrics for metrics) and API tokens with ingest access . **Best for**: teams wanting OTel-native observability with dataset-based organization—accepting per-dataset configuration.

- **[Honeycomb](https://www.honeycomb.io/)**  
  **High-cardinality observability**—event-based pricing with BubbleUp root-cause analysis and SLOs. **Best for**: teams wanting event-based investigation without per-host licensing.

- **[Tinybird](https://www.tinybird.co/)**  
  **Real-time analytics API platform** built on ClickHouse—ingest streams, write SQL, publish endpoints. **Best for**: teams wanting analytical APIs over event data without operating ClickHouse.

- **[Firebolt](https://www.firebolt.io/)**  
  **Cloud data warehouse with per-second compute billing**—storage at $27.07/TiB-month, compute from $0.23/FBU/hr. **Best for**: teams wanting low-latency analytics with per-second billing.

- **[Snowflake](https://www.snowflake.com/)**  
  **Cloud data warehouse**—Standard $2.00/credit, Enterprise $3.00/credit, Business Critical $4.00/credit. **Best for**: enterprises wanting a mature warehouse—not purpose-built for high-speed telemetry.

## Open-Source GitHub Projects

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)**  
  **Real-time analytics database management system**—**Apache 2.0**, C++, **21M+ repo size** . **Columnar storage** with vectorized query execution, LSM-tree MergeTree engines, and aggressive data pruning. **Best for**: teams wanting high-performance columnar analytics for event data—accepting operational ownership of the cluster.

- **[Apache Druid](https://github.com/apache/druid)**  
  **High-performance real-time analytics database**—**Apache 2.0**, Java . **Ingests from Kafka and batch sources**; data is immediately queryable upon ingestion . **Critical limitations**: **does not support JOINs** (single-table only) and **does not support SQL** in the open-source version—uses a BigTable-like API . **Best for**: teams needing real-time ingestion and fast single-table aggregation—accepting no JOINs and no native SQL.

- **[Apache Pinot](https://github.com/apache/pinot)**  
  **Real-time distributed OLAP datastore**—**Apache 2.0**, Java, **6,183 GitHub stars** . **Ingests from batch (HDFS, S3, ADLS, GCS) and stream (Kafka) sources**; purpose-built for low-latency, high-throughput user-facing analytics . **Best for**: teams needing user-facing real-time analytics—accepting Pinot's segment-based architecture and operational complexity.

- **[Wadjet](https://pkg.go.dev/module/wadjet)**  
  **Distributed SQL analytics engine in Go**—**no JVM, no CGo**, PostgreSQL wire protocol, vectorized columnar OLAP over Parquet and Apache Iceberg . **Network-telemetry-native**: first-class IPv4/IPv6/CIDR/MAC/Port/Protocol types with **100+ network functions** . **Performance**: standalone process answers on PostgreSQL wire protocol **43 ms after exec**, idles at **~46 MiB RSS** . **Benchmark**: on SF100 TPC-H on S3, Wadjet **beat Trino 470**—steady suite **198.5s vs 221.2s (−10%)**, per-query geomean −19%, 12 of 22 queries won . **Best for**: network telemetry analytics with SQL and PostgreSQL wire compatibility—accepting a newer, smaller project.

- **[ScubaDuck](https://github.com/ezyang/scubaduck)**  
  **Reimplementation of Scuba's frontend query interface with DuckDB**—Scuba is Meta's internal real-time database; ScubaDuck brings its **exploration-oriented UI** (time series by default, always-visible filters/groupings, URL-as-query-history, custom columns with SQL functions) to DuckDB . **Critical caveat**: misses Scuba's main value—**distributed, real-time database with fast queries**—but the UI is valuable for "small" databases . **Best for**: developers wanting Scuba-style exploratory query UX on local DuckDB data.

### Additional Strong Open-Source Options

- **duckparq** — Lightweight observability and analytics tool for individual developers (2–3 side projects)—OTLP/Datadog HTTP ingest, DuckDB with DuckLake catalog, Parquet partitions on disk or S3, React dashboard, read-only MCP for AI agents . **Best for**: solo developers wanting a minimal observability stack without ClickHouse/Kafka/ZooKeeper operational sprawl.
- **LF Edge eKuiper** — Lightweight IoT data analytics and stream processing engine for resource-constrained edge devices—SQL-based or graph-based rules, ~4.5MB core, ~10MB memory footprint . **Best for**: edge telemetry analytics where cloud round-trips are too slow or expensive.

**Frameworks for building custom systems**: For **high-performance columnar analytics on event data**, **ClickHouse** provides vectorized execution and MergeTree engines . For **real-time ingestion with single-table aggregation**, **Apache Druid** delivers immediate queryability—accepting no JOINs and no native SQL . For **user-facing low-latency analytics**, **Apache Pinot** is purpose-built for high-throughput serving . For **network telemetry with SQL and PostgreSQL wire protocol**, **Wadjet** provides network-native types and measured Trino-beating performance . For **Scuba-style exploratory UX on local data**, **ScubaDuck** brings time-series-first query exploration to DuckDB . **No open-source project matches Datadog's managed high-cardinality observability** or **Imply's SQL layer on Druid**—those are commercial platform capabilities .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Druid does not support JOINs or native SQL**: Apache Druid is **single-table only** and the open-source version **does not support SQL**—it uses a BigTable-like API . Imply's commercial SQL layer translates SQL to Druid's API but **still does not enable JOINs** . If you need JOINs or SQL, consider ClickHouse or Pinot instead.
- **ScubaDuck is not a Scuba replacement**: It reimplements Scuba's **frontend query interface** on DuckDB—missing Scuba's core value as a **distributed, real-time database with fast queries** . It is best for exploratory UX on small/local datasets, not high-speed telemetry at scale.
- **Wadjet benchmarks are self-reported with linked methodology**: The Trino 470 comparison (198.5s vs 221.2s, −10%) and subsequent improvement to 125.3s are measured on specific hardware (c7g.2xlarge coordinator + 3× c7gd.4xlarge workers) and linked to memo documents—not independently verified .
- **Scuba Analytics is rebranding to Behavure AI**: The company formerly known as Scuba Analytics (and before that, Interana) is extending its behavioral query engine to AI agent governance—it does not currently expose a public developer REST API reference or SDKs . Interana shut down after its team was acquired by Twitter in 2020 .
- **Pinot requires multi-stage query engine and null handling for some integrations**: Cube's Pinot integration requires Apache Pinot 1.4.0+ with the multi-stage query engine and advanced null value support enabled .

---

**Made for data engineers, platform teams, and architects evaluating high-speed telemetry analytics and columnar OLAP infrastructure.**  
Let's make telemetry analytics choices more open, query-aware, and honestly scoped.
