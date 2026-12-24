<p align="center">
  <img src="assets/banner.svg" alt="Awesome Enterprise Data Analytics — Curated SaaS Platforms & Open-Source BI, OLAP, and Semantic Layer Projects" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Data-Analytics/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Enterprise-Data-Analytics?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Data-Analytics/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Enterprise Data Analytics

> **Curated Directory of Enterprise Business Intelligence (BI), Semantic Layers, High-Speed OLAP Engines, Cloud Data Warehouses, and Self-Service Analytics Platforms**  
> *Last updated: December 2026*

This repository tracks notable **SaaS/commercial platforms** and **open-source GitHub projects** for **Enterprise Data Analytics**. These tools empower organizations, analytics engineers, BI architects, and Chief Data Officers (CDOs) to model governed business metrics, execute sub-second interactive SQL and OLAP queries across petabyte-scale data warehouses and lakehouses, build executive dashboards, explore data via spreadsheet-like interfaces or natural language (Generative BI), and embed white-label analytics into customer-facing products.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [💖 Support](#-support)
- [⭐ Star History](#-star-history)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

- **Estimated Market Size:** The global **Business Intelligence (BI) software market** is valued at approximately **$30.2B–$43.7B in 2026** (up from $27.5B–$40.1B in 2025, ~7.5%–9.8% CAGR), while the broader **Enterprise Data Analytics & Big Data** ecosystem is estimated at **$76.8B–$107B in 2026** (15%–31% CAGR) driven by cloud lakehouse migration, semantic-layer standardization, and AI-native analytics.
- **Market Structure (Concentrated at Top, Fragmented Below):** The sector is **moderately concentrated at the platform/macro level**—where hyperscalers and enterprise suites (Microsoft Power BI, Salesforce Tableau, Google Looker, Databricks, Snowflake) capture the lion's share of enterprise IT budgets—while remaining **heavily fragmented at the tool, data-estate, and niche levels** across hundreds of specialized point solutions, open-source OLAP engines, and Generative BI tools.

---

## ☁️ SaaS/Hosted Platforms

*Sorted descending by company size (market capitalization / valuation / annual revenue).*

| Platform | Description | Company Size (Valuation / Revenue) | Starting Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Power BI (Microsoft Fabric)](https://microsoft.com)** | Ubiquitous enterprise BI and reporting suite featuring Power Query ETL, DAX semantic modeling, interactive paginated reports, and deep Microsoft 365 / Copilot integration. | **~$3T+ Market Cap** *(Parent: Microsoft)* | Starts at **$14.00/user/month** (Power BI Pro, billed annually) and **$24.00/user/month** (PPU). | **Free Forever (Power BI Free):** $0 for local Power BI Desktop & personal "My workspace"; no report sharing or team collaboration. |
| **[Google Looker & Looker Studio](https://google.com)** | Enterprise BI and embedded analytics platform centered around LookML—a Git-versioned semantic modeling layer ensuring consistent KPI definitions across teams. | **~$2T+ Market Cap** *(Parent: Alphabet)* | **Looker Studio Pro:** **$9/user/project/month**.<br>**Looker (Standard):** **~$5,000/month** (~$60,000/year, includes ~10 standard + 2 developer seats). | **Free Forever (Looker Studio):** $0 for unlimited dashboards, standard Google connectors, and viewer access.<br>**Looker:** **90-day** trial instances available via Google Cloud request. |
| **[Palantir Foundry Analytics & Reporting (Contour & Quiver)](https://palantir.com)** | Point-and-click no-code analytical exploration, time-series modeling, and operational reporting suite built atop Palantir's Ontology with full data lineage and row-level security. | **~$290B Market Cap** *(NYSE: PLTR)* | Enterprise contracts typically start at hundreds of thousands of dollars/year (G-Cloud PoCs historically listed at nominal £1). | **Free Forever (Developer / AIP Developer Tier):** $0 with hard pre-baked resource and capacity caps for prototyping; no overage charges. |
| **[Tableau (Salesforce)](https://tableau.com)** | Industry-benchmark visual analytics and Business Intelligence platform renowned for its VizQL drag-and-drop exploration canvas, Tableau Server/Cloud, and enterprise governance. | **~$250B+ Market Cap** *(Parent: Salesforce; acquired for $15.7B)* | Starts at **$15/user/month** (Viewer Standard) or **$75/user/month** (Creator Standard, billed annually; at least 1 Creator required). | **Free Trial:** **14-day** fully functional free trial for Tableau Cloud (Creator capabilities). |
| **[Databricks SQL (with AI/BI Dashboards & Genie)](https://databricks.com)** | Serverless lakehouse data warehouse powered by the C++ vectorized Photon engine delivering high-concurrency BI dashboards, Unity Catalog governance, and natural-language analytics. | **~$236B Valuation** *($8B+ ARR)* | Starts at **$0.22 per DBU** (4 DBUs/hr for 2X-Small SQL warehouse). | **Free Trial:** **14-day** free trial with free Premium DBUs (underlying cloud VM/storage/networking costs still apply). |
| **[Snowflake AI Data Cloud](https://snowflake.com)** | Cloud data platform providing independent multi-cluster virtual warehouses for zero-contention BI concurrency, Snowsight dashboards, and Cortex analytical functions. | **~$50B Market Cap** *($4.5B+ annual revenue)* | Starts at **$2.00 per credit** (Standard Edition, AWS US East). | **Free Trial:** **30-day** free trial with up to **$400** in free usage credits (whichever expires first; no credit card required). |
| **[Qlik Cloud Analytics](https://qlik.com)** | Associative analytics and BI platform enabling users to explore relationships across all data dimensions simultaneously without linear SQL query limitations. | **~$10B Est. Valuation** *($650M–$750M annual revenue)* | Starts at **$300/month** ($3,600/year, Starter Plan: 10 users, 10 GB Data for Analysis); Standard starts at **$825/month** (unlimited users, 25 GB). | **Free Trial:** **30-day** full-feature free trial (no credit card required; work carries over to paid plans). |
| **[Sigma Computing](https://sigmacomputing.com)** | Cloud-native analytics platform offering a familiar spreadsheet interface that compiles formulas directly into live SQL queries against billions of rows in Snowflake, Databricks, and BigQuery. | **$3B Valuation** *($200M ARR)* | Estimated entry configurations start around **$300/month** (role-based *View/Act/Analyze/Build* tiers + usage credits). | **Free Trial:** **7-day** hands-on free trial connecting to your own cloud data platform or built-in sample data. |
| **[ThoughtSpot](https://thoughtspot.com)** | AI-powered search and self-service analytics platform enabling business users to ask natural-language questions over cloud data warehouses and generate live drill-down visualizations. | **~$1.3B–$4.2B Valuation** *(~$150M–$194M ARR)* | Starts at **$25/user/month** (Essentials, billed annually, up to 25M rows) or **$50/user/month** (Pro, up to 250M rows). | **Free Trial:** **14-day** free trial (Pro plan) with AI-powered dashboards and natural language search (no credit card required). |
| **[Domo](https://domo.com)** | Cloud-native Business Intelligence and data experience platform uniting 1,000+ pre-built connectors, Magic ETL pipelines, real-time executive cards, and embedded apps. | **~$318.9M Annual Revenue** *(Nasdaq: DOMO)* | Entry-level enterprise contracts start around **$30,000/year** (credit-based consumption with unlimited user seats). | **Free Trial:** **30-day** enterprise-grade free trial (no credit card required; legacy Freemium tier is closed to new sign-ups). |

---

## 🛠️ Open-Source GitHub Projects

*Sorted descending by GitHub Stars_Count. Click any Stars_Badge to view the repository's stargazers.*

- **[Grafana (`grafana/grafana`)](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  Ubiquitous open-source visualization and operational analytics suite supporting 150+ SQL, time-series, and observability data sources with real-time alerting.

- **[Apache Superset (`apache/superset`)](https://github.com/apache/superset)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Flagship enterprise-ready open-source Business Intelligence and data visualization platform featuring SQL Lab, a lightweight semantic layer, granular RBAC, row-level security, and 40+ chart types.

- **[Apache ECharts (`apache/echarts`)](https://github.com/apache/echarts)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/echarts?style=social&color=white)](https://github.com/apache/echarts/stargazers)  
  Powerful, enterprise-grade open-source charting and data visualization library supporting interactive dashboards, WebGL rendering, and massive datasets in the browser.

- **[NocoDB (`nocodb/nocodb`)](https://github.com/nocodb/nocodb)** [![GitHub_Stars](https://img.shields.io/github/stars/nocodb/nocodb?style=social&color=white)](https://github.com/nocodb/nocodb/stargazers)  
  Open-source Airtable alternative that turns any relational database (MySQL, PostgreSQL, SQL Server, SQLite) into a smart spreadsheet and collaborative BI workspace.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Blazing-fast open-source column-oriented OLAP database utilizing vectorized SIMD execution to power sub-second interactive analytics and real-time dashboards over billions of rows.

- **[Metabase (`metabase/metabase`)](https://github.com/metabase/metabase)** [![GitHub_Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  User-friendly open-source BI and self-service analytics platform allowing non-technical teams to build visual queries, drill-through dashboards, alerts, and embedded charts effortlessly.

- **[Streamlit (`streamlit/streamlit`)](https://github.com/streamlit/streamlit)** [![GitHub_Stars](https://img.shields.io/github/stars/streamlit/streamlit?style=social&color=white)](https://github.com/streamlit/streamlit/stargazers)  
  Popular open-source Python framework for rapidly building and sharing interactive data apps, analytical dashboards, and ML/BI tools.

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  Zero-dependency, vectorized in-process OLAP SQL engine capable of querying Parquet, CSV, JSON, and Iceberg tables at astonishing speed on single nodes or inside browser WebAssembly.

- **[Polars (`pola-rs/polars`)](https://github.com/pola-rs/polars)** [![GitHub_Stars](https://img.shields.io/github/stars/pola-rs/polars?style=social&color=white)](https://github.com/pola-rs/polars/stargazers)  
  Lightning-fast multi-threaded DataFrame and analytical query engine written in Rust with Python, R, and SQL bindings for high-performance data processing.

- **[Redash (`getredash/redash`)](https://github.com/getredash/redash)** [![GitHub_Stars](https://img.shields.io/github/stars/getredash/redash?style=social&color=white)](https://github.com/getredash/redash/stargazers)  
  Lightweight, developer-loved open-source SQL query editor and dashboarding tool supporting 40+ data sources, scheduled query refreshes, parameterized dashboards, and Slack alerts.

- **[Marimo (`marimo-team/marimo`)](https://github.com/marimo-team/marimo)** [![GitHub_Stars](https://img.shields.io/github/stars/marimo-team/marimo?style=social&color=white)](https://github.com/marimo-team/marimo/stargazers)  
  Modern, reactive open-source Python notebook that eliminates hidden state, runs as pure Git-friendly `.py` scripts, and deploys directly as interactive data web apps.

- **[Cube (`cube-js/cube`)](https://github.com/cube-js/cube)** [![GitHub_Stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers)  
  Leading open-source universal semantic layer and headless BI engine providing centralized metric definitions, pre-aggregations, caching, and REST/GraphQL/SQL APIs for any frontend.

- **[Wren AI (`Canner/WrenAI`)](https://github.com/Canner/WrenAI)** [![GitHub_Stars](https://img.shields.io/github/stars/Canner/WrenAI?style=social&color=white)](https://github.com/Canner/WrenAI/stargazers)  
  Open-source Generative BI (Text-to-SQL) agent empowering business teams to ask natural-language questions over governed semantic models and generate charts automatically.

- **[Presto (`prestodb/presto`)](https://github.com/prestodb/presto)** [![GitHub_Stars](https://img.shields.io/github/stars/prestodb/presto?style=social&color=white)](https://github.com/prestodb/presto/stargazers)  
  Distributed SQL query engine engineered for running fast, interactive analytical queries against data sources of all sizes, from gigabytes to petabytes.

- **[Apache Doris (`apache/doris`)](https://github.com/apache/doris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  High-concurrency, easy-to-operate open-source MPP real-time data warehouse supporting vectorized execution, inverted full-text indexes, and federated lakehouse queries.

- **[JupyterLab (`jupyterlab/jupyterlab`)](https://github.com/jupyterlab/jupyterlab)** [![GitHub_Stars](https://img.shields.io/github/stars/jupyterlab/jupyterlab?style=social&color=white)](https://github.com/jupyterlab/jupyterlab/stargazers)  
  Extensible open-source interactive computing environment widely used for ad-hoc exploratory data analysis, statistical modeling, and collaborative notebooks.

- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Industry-standard open-source analytics engineering transformation framework enabling version-controlled, tested, and documented SQL data models.

- **[Apache Druid (`apache/druid`)](https://github.com/apache/druid)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/druid?style=social&color=white)](https://github.com/apache/druid/stargazers)  
  High-performance real-time analytics database designed for fast slice-and-dice OLAP queries over streaming event data.

- **[Trino (`trinodb/trino`)](https://github.com/trinodb/trino)** [![GitHub_Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  High-concurrency distributed MPP SQL query engine engineered for fast interactive federated analytics across petabyte-scale data lakes and operational databases.

- **[StarRocks (`StarRocks/starrocks`)](https://github.com/StarRocks/starrocks)** [![GitHub_Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  Next-generation open-source MPP analytical database with a native vectorized engine and cost-based optimizer delivering sub-second multi-table joins directly over Iceberg/Delta lakes.

- **[Grist (`gristlabs/grist-core`)](https://github.com/gristlabs/grist-core)** [![GitHub_Stars](https://img.shields.io/github/stars/gristlabs/grist-core?style=social&color=white)](https://github.com/gristlabs/grist-core/stargazers)  
  Open-source relational spreadsheet-database hybrid combining Python formulas, pivot tables, granular ACLs, and visual reporting for Sigma/Airtable-style workflows.

- **[Perspective (`finos/perspective`)](https://github.com/finos/perspective)** [![GitHub_Stars](https://img.shields.io/github/stars/finos/perspective?style=social&color=white)](https://github.com/finos/perspective/stargazers)  
  High-performance open-source streaming data visualization and WebAssembly pivot-table engine built in C++ and Rust for interactive financial and enterprise grid analytics.

- **[Evidence (`evidence-dev/evidence`)](https://github.com/evidence-dev/evidence)** [![GitHub_Stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=social&color=white)](https://github.com/evidence-dev/evidence/stargazers)  
  Code-first open-source Business Intelligence framework allowing analysts to build fast, reactive data reports and executive dashboards using Markdown and SQL in Git.

- **[Lightdash (`lightdash/lightdash`)](https://github.com/lightdash/lightdash)** [![GitHub_Stars](https://img.shields.io/github/stars/lightdash/lightdash?style=social&color=white)](https://github.com/lightdash/lightdash/stargazers)  
  Modern open-source Looker alternative built natively for `dbt`—automatically turning `dbt` models, metrics, and YAML definitions into governed self-serve BI dashboards.

- **[Apache Pinot (`apache/pinot`)](https://github.com/apache/pinot)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/pinot?style=social&color=white)](https://github.com/apache/pinot/stargazers)  
  Realtime distributed OLAP datastore engineered for ultra-low-latency user-facing analytics and high-concurrency dashboarding.

- **[Graphic Walker (`Kanaries/graphic-walker`)](https://github.com/Kanaries/graphic-walker)** [![GitHub_Stars](https://img.shields.io/github/stars/Kanaries/graphic-walker?style=social&color=white)](https://github.com/Kanaries/graphic-walker/stargazers)  
  Open-source embeddable visual analytics component providing a Tableau-like drag-and-drop shelf interface for exploratory data visualization inside web apps and notebooks.

- **[Rill (`rilldata/rill`)](https://github.com/rilldata/rill)** [![GitHub_Stars](https://img.shields.io/github/stars/rilldata/rill?style=social&color=white)](https://github.com/rilldata/rill/stargazers)  
  Fast, operational open-source BI tool powered by DuckDB and ClickHouse that pairs SQL data modeling with instant, sub-second slice-and-dice dimensional dashboards.

- **[MetricFlow (`dbt-labs/metricflow`)](https://github.com/dbt-labs/metricflow)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/metricflow?style=social&color=white)](https://github.com/dbt-labs/metricflow/stargazers)  
  Open-source semantic layer and metric engine powering `dbt`—enabling centralized, consistent metric definitions and SQL generation across BI tools.

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add or update entries. Keep descriptions factual, include official links, and follow the existing table/list formatting.

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Data Analytics**! If you find this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize your own analytics stack
- 📢 **Share** it with your data engineering and BI teams
- ☕ **Buy me a coffee / Sponsor** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Data-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Data-Analytics&type=date&legend=top-left)

---

## ⚠️ Disclaimer

All trademarks, product names, and company logos are the property of their respective owners. Pricing, valuation, and free-tier details are provided for informational purposes and may change over time—always verify with the official vendor documentation.

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Enterprise-Data-Analytics&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Enterprise-Data-Analytics_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Enterprise-Data-Analytics_growth.svg">
  </picture>
</a>
