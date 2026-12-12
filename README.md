# Awesome-Collaborative-Data-Science-Workbooks

## Top Collaborative Data Science Workbooks Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on DAG-Based Data Workbooks, Multi-Language Analytics Canvases, Reactive Compute Graphs & Reproducible Data Science*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Collaborative Data Science Workbooks**. Unlike linear single-file scripts, data science workbooks combine interactive SQL, Python, R, and Spark nodes into visual Directed Acyclic Graphs (DAGs), reactive dependency canvases, and multiplayer analytical workspaces with lineage tracking and scheduled materialization.



**Examples** include Palantir Foundry Code Workbooks, Databricks Notebooks, Hex, Deepnote, Google Colab Enterprise, Posit Workbench, JupyterHub, Observable, Noteable, and Count (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for DAG-driven reactive notebooks (`marimo`, `Pluto.jl`), multi-user JupyterHub orchestration, polyglot Spark/SQL workbooks (`Apache Zeppelin`, `Polynote`), visual node-based dataflow pipelines (`Kedro`, `Hamilton`, `KNIME`), and Git-native analytical workbooks — ideal for data engineering, ML platform teams, and analytics organizations building transparent data science workflows.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Colab Enterprise](https://google.com)** | Managed collaborative notebook workspace on Google Cloud combining interactive execution with IAM security, BigQuery integration, and dedicated GPUs/TPUs. | $0.03–$0.05/hr+ (pay-as-you-go GCP machine types + GPU/TPU rates; consumer Colab Pro starts at $9.99/mo) | $300 GCP free trial credits for 90 days (no dedicated Colab Enterprise free tier; consumer Colab has $0 free tier with dynamic GPU/CPU session limits) | ~$3.25T–$3.3T market cap; ~$402.8B FY2025 revenue (Alphabet) |
| **[Palantir Foundry Code Workbooks](https://palantir.com)** | Visual, graph-based analytical workbook environment inside Palantir Foundry enabling teams to chain Python, R, and SQL transformations with full data lineage, branching, and dataset materialization. | ~$500,000+/yr (initial mid-market/enterprise multi-year platform subscriptions) | Free forever Developer Tier (Build with AIP/Foundry) with fixed compute-seconds and storage caps | ~$350B–$450B market cap; ~$4.48B FY2025 revenue |
| **[Databricks Notebooks](https://databricks.com)** | Enterprise collaborative multi-language (Python, SQL, Scala, R) workbook environment featuring real-time co-authoring, Unity Catalog lineage, and serverless Spark/GPU compute. | $0.07/DBU+ (consumption-based DBU pricing, varies by workload and cloud) | Free forever Databricks Free Edition (serverless-only, daily usage caps, non-commercial); or 14-day Free Trial with up to $400 in usage credits | ~$190B–$225B valuation; $7B+ ARR |
| **[Hex](https://hex.tech)** | Collaborative analytics workbook uniting chained SQL and Python cells, reactive DAG execution, AI assistance, and interactive published data apps. | $36/editor/mo (Professional); $75/editor/mo (Team) | Free forever Community tier: 1 editor seat, unlimited viewers, max 5 projects, small shared compute, no scheduled runs, capped Hex AI actions | ~$1.2B valuation (~$271M+ funding) |
| **[Posit Workbench](https://posit.co)** | Enterprise data science platform providing centralized, collaborative access to RStudio Pro, JupyterLab, Jupyter Notebook, and VS Code with scalable cluster compute. | ~$1,500+/user/yr (enterprise self-hosted license, quote-based by concurrent users) | 30-day full-feature enterprise free trial (self-hosted; user pays underlying cloud infrastructure costs) | ~$700M–$800M est. valuation; ~$50M–$100M est. annual revenue |
| **[Observable](https://observablehq.com)** | Reactive JavaScript and SQL data visualization workbook and canvas built for collaborative exploration, D3/Plot charting, and live analytical apps. | $22–$25/mo (Pro); $40–$45/editor/mo (Team) | Free forever Individual tier: public notebooks, 1 GB/mo file attachments, 50 min/mo compute, restricted daily AI tokens, watermarked embeds | ~$142M valuation (Series B); ~$5M–$25M est. revenue |
| **[Deepnote](https://deepnote.com)** | Cloud-native collaborative data science workbook featuring multiplayer editing, native SQL blocks, warehouse integrations, and instant dashboard publishing. | $39/editor/mo billed annually ($49/mo monthly) for Team plan | Free forever tier: up to 3 editors, unlimited viewers, max 5 projects, 5 GB RAM / 2 vCPU basic machines, 7-day revision history, ~10 AI completions/mo | ~$96M est. valuation (~$23.8M funding) |
| **[Count](https://count.co)** | Collaborative visual data canvas combining SQL/Python workbook cells, live warehouse querying, and infinite-whiteboard DAG modeling for analytics teams. | ~$30–$50/editor/mo (Pro tier, up to 75 workspace users) | Free forever tier: up to 5 workspace users, 1 project, max 3 canvases, no scheduled reports or agent automations | ~$14M total funding (private, valuation undisclosed) |
| **[JupyterHub (Managed Cloud Distributions)](https://jupyter.org)** | Multi-tenant cloud notebook infrastructure (such as Saturn Cloud and Nebari Cloud) providing hosted collaborative JupyterLab workspaces and elastic compute. | ~$0.05/hr+ pay-as-you-go compute + ~$0.10/GB/mo storage (Saturn Cloud Hosted Pro); Enterprise from $1,000/mo | Free forever Hosted Free tier (Saturn Cloud): up to 150 free compute hours/month (CPU/GPU) with persistent storage limits and idle timeouts | ~$9.5M total funding; ~$4.6M+ est. ARR (Saturn Cloud) |
| **[Noteable (Legacy / Open-Source Lineage)](https://noteable.io)** | Collaborative cloud notebook pioneer known for no-code data visualization, real-time commenting, and LLM plugin integrations (whose core architecture inspired open-source notebook extensions). | $0 (Discontinued; service shut down Dec 2023) | Discontinued (shut down Dec 2023; previously offered a free forever tier for individual cloud notebooks) | $0 (Shut down Dec 2023) |



## Open-Source GitHub Projects



- **[JupyterLab](https://github.com)**  

  Extensible web-based interactive development environment for computational notebooks, code, and data featuring built-in Yjs real-time collaboration (RTC) and visual extensions.



- **[JupyterHub](https://github.com)**  

  Multi-user server that spawns, manages, and proxies isolated single-user data science workbook servers for enterprise teams, research labs, and classrooms.



- **[marimo](https://github.com)**  

  Reactive Python workbook stored as pure `.py` files that automatically tracks cell dependencies as a DAG—eliminating hidden state and enabling Git-friendly collaboration.



- **[Apache Zeppelin](https://github.com)**  

  Web-based polyglot workbook enabling interactive data ingestion, analytics, and collaborative visualization across Apache Spark, Flink, JDBC/SQL, Python, and R.



- **[KNIME Analytics Platform](https://github.com)**  

  Visual, node-based data science and ETL workbook environment allowing teams to construct repeatable, self-documenting data pipelines without boilerplate code.



- **[Pluto.jl](https://github.com)**  

  Lightweight, reactive workbook for Julia where cells automatically re-execute in topological DAG order and persist as clean, reproducible Julia files.



- **[Livebook](https://github.com)**  

  Interactive and collaborative code workbook for Elixir featuring real-time multiplayer editing, smart cells for ML/SQL, and reproducible Live Markdown persistence.



- **[Polynote](https://github.com)**  

  Polyglot workbook environment created by Netflix supporting reproducible Scala, Python, and SQL execution with first-class Apache Spark integration and isolated scopes.



- **[Kedro & Kedro-Viz](https://github.com)**  

  Open-source Python framework and interactive pipeline visualizer bringing software engineering modularity and visual DAG lineage to data science workbooks.



- **[Hamilton (DAGWorks)](https://github.com)**  

  Declarative Python micro-framework transforming standard functions into self-documenting, visual dataflow DAGs with built-in lineage and caching.



- **[Nebari](https://github.com)**  

  Opinionated, open-source cloud data science platform deploying collaborative JupyterHub, Dask, Argo Workflows, and conda-store environments on Kubernetes.



- **[Kubeflow Notebooks](https://github.com)**  

  Cloud-native workbook controller for Kubernetes enabling teams to launch isolated JupyterLab, RStudio, and VS Code containers with shared volumes and GPUs.



- **[Papermill](https://github.com)**  

  Open-source tool for parameterizing, executing, and scheduling data science workbooks as automated production pipeline steps.



- **[Jupytext](https://github.com)**  

  Essential synchronization plugin pairing `.ipynb` workbooks with clean Markdown, MyST, or Python/R scripts for effortless Git pull-request reviews.



- **[Quarto](https://github.com)**  

  Open-source scientific and technical publishing system converting Jupyter, R Markdown, and Observable workbooks into reproducible reports, dashboards, and books.



- **[Evidence](https://github.com)**  

  Code-driven analytical workbook framework combining SQL queries and Markdown templates to build reactive, Git-versioned business intelligence apps.



- **[JupyterLite](https://github.com)**  

  WebAssembly-powered Jupyter distribution running completely inside the web browser without requiring a central server or Python backend.



- **[nbdime](https://github.com)**  

  Content-aware diffing and three-way merging tools built specifically for resolving Git branch conflicts in `.ipynb` workbooks.



- **[Databricks Asset Bundles / Lakeflow Open Tooling](https://github.com)**  

  Open-source developer SDKs and CLI tooling for packaging, testing, and deploying multi-notebook data workflows across cloud environments.



### Additional Strong Open-Source Options



- **[Apache Airflow](https://github.com)** and **[Dagster](https://github.com)** for orchestrating and materializing scheduled workbook outputs with asset lineage.

- **[DVC (Data Version Control)](https://github.com)** and **[LakeFS](https://github.com)** for Git-like data branching and dataset versioning alongside workbooks.

- **[Streamlit](https://github.com)** and **[Panel (HoloViz)](https://github.com)** for turning exploratory workbooks into shareable interactive web applications.

- **[DuckDB](https://github.com)** and **[Polars](https://github.com)** for ultra-fast in-process SQL and DataFrame analytics inside local or cloud workbooks.

- Many community **Jupyter AI** extensions integrating local LLMs via **Ollama** directly into collaborative workbook cells.



**Frameworks for building custom systems**: Combine **Nebari / JupyterHub** or **marimo**, **Kedro / Hamilton** (DAG lineage), **LakeFS + MinIO** (versioned datasets), and **Dagster** for a sovereign alternative to enterprise Code Workbooks.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Multi-tenant data science workbooks execute arbitrary user code and require strict container isolation, RBAC governance, and secret management.
