# Awesome-Enterprise-Data-Analytics

## Top Enterprise Data Analytics Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Business Intelligence (BI) & Dashboards, Semantic Layers & Metrics Stores, High-Speed OLAP & MPP SQL Engines, Spreadsheet-Style Cloud Analytics & Self-Service Data Exploration*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Data Analytics**. These tools empower organizations to model governed business metrics, execute sub-second interactive SQL and OLAP queries across petabyte-scale warehouses and lakehouses, build executive dashboards, explore data via spreadsheet-like interfaces or natural language, and embed white-label analytics into customer-facing products.



**Examples** include Palantir Foundry Analytics & Reporting (Contour/Quiver), Databricks SQL, Snowflake, Tableau, Microsoft Power BI, Google Looker, Sigma Computing, ThoughtSpot, Domo, and Qlik Cloud (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, enterprise Business Intelligence & visualization platforms (Apache Superset, Metabase, Lightdash, Redash, Evidence), open-source semantic layers (Cube, MetricFlow/dbt), sub-second OLAP & MPP SQL engines (ClickHouse, StarRocks, Apache Doris, DuckDB, Trino), and reactive analytical notebooks — ideal for analytics engineers, BI architects, data analysts, and CDOs.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Palantir Foundry Analytics & Reporting (Contour & Quiver)](https://palantir.com)** | Point-and-click no-code analytical exploration, time-series modeling, and operational reporting suite built atop Palantir's Ontology with full data lineage and row-level security. | Enterprise contracts typically start at hundreds of thousands of dollars/year (G-Cloud PoCs historically listed at nominal £1). | **Free Forever (Developer / AIP Developer Tier):** $0 with hard pre-baked resource and capacity caps for prototyping; no overage charges. |
| **[Databricks SQL (with AI/BI Dashboards & Genie)](https://databricks.com)** | Serverless lakehouse data warehouse powered by the C++ vectorized Photon engine delivering high-concurrency BI dashboards, Unity Catalog governance, and natural-language analytics. | Starts at **$0.22 per DBU** (4 DBUs/hr for 2X-Small SQL warehouse). | **Free Trial:** **14-day** free trial with free Premium DBUs (underlying cloud VM/storage/networking costs still apply). |
| **[Snowflake AI Data Cloud](https://snowflake.com)** | Cloud data platform providing independent multi-cluster virtual warehouses for zero-contention BI concurrency, Snowsight dashboards, and Cortex analytical functions. | Starts at **$2.00 per credit** (Standard Edition, AWS US East). | **Free Trial:** **30-day** free trial with up to **$400** in free usage credits (whichever expires first; no credit card required). |
| **[Tableau (Salesforce)](https://tableau.com)** | Industry-benchmark visual analytics and Business Intelligence platform renowned for its VizQL drag-and-drop exploration canvas, Tableau Server/Cloud, and enterprise governance. | Starts at **$15/user/month** (Viewer Standard) or **$75/user/month** (Creator Standard, billed annually; at least 1 Creator required). | **Free Trial:** **14-day** fully functional free trial for Tableau Cloud (Creator capabilities). |
| **[Microsoft Power BI (Microsoft Fabric)](https://microsoft.com)** | Ubiquitous enterprise BI and reporting suite featuring Power Query ETL, DAX semantic modeling, interactive paginated reports, and deep Microsoft 365 / Copilot integration. | Starts at **$14.00/user/month** (Power BI Pro, billed annually) and **$24.00/user/month** (PPU). | **Free Forever (Power BI Free):** $0 for local Power BI Desktop & personal "My workspace"; no report sharing or team collaboration. |
| **[Google Looker & Looker Studio](https://google.com)** | Enterprise BI and embedded analytics platform centered around LookML—a Git-versioned semantic modeling layer ensuring consistent KPI definitions across teams. | **Looker Studio Pro:** **$9/user/project/month**.<br>**Looker (Standard):** **~$5,000/month** (~$60,000/year, includes ~10 standard + 2 developer seats). | **Free Forever (Looker Studio):** $0 for unlimited dashboards, standard Google connectors, and viewer access.<br>**Looker:** **90-day** trial instances available via Google Cloud request. |
| **[Sigma Computing](https://sigmacomputing.com)** | Cloud-native analytics platform offering a familiar spreadsheet interface that compiles formulas directly into live SQL queries against billions of rows in Snowflake, Databricks, and BigQuery. | Estimated entry configurations start around **$300/month** (role-based *View/Act/Analyze/Build* tiers + usage credits). | **Free Trial:** **7-day** hands-on free trial connecting to your own cloud data platform or built-in sample data. |
| **[ThoughtSpot](https://thoughtspot.com)** | AI-powered search and self-service analytics platform enabling business users to ask natural-language questions over cloud data warehouses and generate live drill-down visualizations. | Starts at **$25/user/month** (Essentials, billed annually, up to 25M rows) or **$50/user/month** (Pro, up to 250M rows). | **Free Trial:** **14-day** free trial (Pro plan) with AI-powered dashboards and natural language search (no credit card required). |
| **[Domo](https://domo.com)** | Cloud-native Business Intelligence and data experience platform uniting 1,000+ pre-built connectors, Magic ETL pipelines, real-time executive cards, and embedded apps. | Entry-level enterprise contracts start around **$30,000/year** (credit-based consumption with unlimited user seats). | **Free Trial:** **30-day** enterprise-grade free trial (no credit card required; legacy Freemium tier is closed to new sign-ups). |
| **[Qlik Cloud Analytics](https://qlik.com)** | Associative analytics and BI platform enabling users to explore relationships across all data dimensions simultaneously without linear SQL query limitations. | Starts at **$300/month** ($3,600/year, Starter Plan: 10 users, 10 GB Data for Analysis); Standard starts at **$825/month** (unlimited users, 25 GB). | **Free Trial:** **30-day** full-feature free trial (no credit card required; work carries over to paid plans). |



## Open-Source GitHub Projects



- **[Apache Superset (`apache/superset`)](https://github.com)**  

  Flagship enterprise-ready open-source Business Intelligence and data visualization platform featuring SQL Lab, a lightweight semantic layer, granular RBAC, row-level security, and 40+ chart types.



- **[Metabase (`metabase/metabase`)](https://github.com)**  

  User-friendly open-source BI and self-service analytics platform allowing non-technical teams to build visual queries, drill-through dashboards, alerts, and embedded charts effortlessly.



- **[Lightdash (`lightdash/lightdash`)](https://github.com)**  

  Modern open-source Looker alternative built natively for `dbt`—automatically turning `dbt` models, metrics, and YAML definitions into governed self-serve BI dashboards.



- **[Cube (`cube-js/cube`)](https://github.com)**  

  Leading open-source universal semantic layer and headless BI engine providing centralized metric definitions, pre-aggregations, caching, and REST/GraphQL/SQL APIs for any frontend.



- **[Evidence (`evidence-dev/evidence`)](https://github.com)**  

  Code-first open-source Business Intelligence framework allowing analysts to build fast, reactive data reports and executive dashboards using Markdown and SQL in Git.



- **[Redash (`getredash/redash`)](https://github.com)**  

  Lightweight, developer-loved open-source SQL query editor and dashboarding tool supporting 40+ data sources, scheduled query refreshes, parameterized dashboards, and Slack alerts.



- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com)**  

  Blazing-fast open-source column-oriented OLAP database utilizing vectorized SIMD execution to power sub-second interactive analytics and real-time dashboards over billions of rows.



- **[StarRocks (`StarRocks/starrocks`)](https://github.com)**  

  Next-generation open-source MPP analytical database with a native vectorized engine and cost-based optimizer delivering sub-second multi-table joins directly over Iceberg/Delta lakes.



- **[Apache Doris (`apache/doris`)](https://github.com)**  

  High-concurrency, easy-to-operate open-source MPP real-time data warehouse supporting vectorized execution, inverted full-text indexes, and federated lakehouse queries.



- **[Trino (`trinodb/trino`)](https://github.com)**  

  High-concurrency distributed MPP SQL query engine engineered for fast interactive federated analytics across petabyte-scale data lakes and operational databases.



- **[DuckDB (`duckdb/duckdb`)](https://github.com)**  

  Zero-dependency, vectorized in-process OLAP SQL engine capable of querying Parquet, CSV, JSON, and Iceberg tables at astonishing speed on single nodes or inside browser WebAssembly.



- **[dbt Core (`dbt-labs/dbt-core`) & MetricFlow (`dbt-labs/metricflow`)](https://github.com)**  

  Industry-standard open-source analytics engineering transformation framework and semantic metric engine enabling version-controlled, tested SQL data models.



- **[Grafana (`grafana/grafana`)](https://github.com)**  

  Ubiquitous open-source visualization and operational analytics suite supporting 150+ SQL, time-series, and observability data sources with real-time alerting.



- **[Rill (`rilldata/rill`)](https://github.com)**  

  Fast, operational open-source BI tool powered by DuckDB and ClickHouse that pairs SQL data modeling with instant, sub-second slice-and-dice dimensional dashboards.



- **[Perspective (FINOS / Morgan Stanley)](https://github.com)**  

  High-performance open-source streaming data visualization and WebAssembly pivot-table engine built in C++ and Rust for interactive financial and enterprise grid analytics.



- **[Graphic Walker (`Kanaries/graphic-walker`)](https://github.com)**  

  Open-source embeddable visual analytics component providing a Tableau-like drag-and-drop shelf interface for exploratory data visualization inside web apps and notebooks.



- **[Marimo (`marimo-team/marimo`)](https://github.com)**  

  Modern, reactive open-source Python notebook that eliminates hidden state, runs as pure Git-friendly `.py` scripts, and deploys directly as interactive data web apps.



- **[JupyterLab (`jupyterlab/jupyterlab`)](https://github.com)**  

  Extensible open-source interactive computing environment widely used for ad-hoc exploratory data analysis, statistical modeling, and collaborative notebooks.



- **[Wren AI (`Canner/WrenAI`)](https://github.com)**  

  Open-source Generative BI (Text-to-SQL) agent empowering business teams to ask natural-language questions over governed semantic models and generate charts automatically.



- **[NocoDB (`nocodb/nocodb`) & Grist (`gristlabs/grist-core`)](https://github.com)**  

  Open-source relational spreadsheet-database hybrids combining Python/SQL formulas, pivot tables, granular ACLs, and visual reporting for Sigma/Airtable-style workflows.



### Additional Strong Open-Source Options



- **[Apache Pinot (`apache/pinot`)](https://github.com)** — Realtime distributed OLAP datastore engineered for ultra-low-latency user-facing analytics and high-concurrency dashboarding.

- **[Apache Druid (`apache/druid`)](https://github.com)** — High-performance real-time analytics database designed for fast slice-and-dice OLAP queries over streaming event data.
