<p align="center">
  <img src="assets/banner.svg" alt="Awesome Collaborative Data Science Workbooks Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Collaborative-Data-Science-Workbooks/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Collaborative Data Science Workbooks

> **Curated Directory of Collaborative Data Science Workbooks, DAG-Based Analytics Canvases, Reactive Notebooks & Reproducible ML/BI Platforms (SaaS & Open-Source)**  
> *Last updated: December 2026*

This repository tracks the leading **SaaS platforms** and **open-source GitHub projects** for **Collaborative Data Science Workbooks**. Unlike linear single-file scripts, modern data science workbooks combine interactive **SQL, Python, R, Julia, and Spark** cells into visual **Directed Acyclic Graphs (DAGs)**, reactive dependency canvases, and multiplayer analytical workspaces with data lineage tracking and scheduled materialization.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

- **Market Size:** The dedicated **collaborative data science notebook platforms** segment is valued at approximately **$2.8B+**, growing at a double-digit CAGR (~13%–16%) within the broader **$132B–$220B+ global data science & AI platform market** (2025–2026).
- **Market Structure:** The sector is **moderately concentrated at the top**—where cloud hyperscalers (Google Cloud, AWS, Azure) and unified data/AI giants (Databricks, Palantir) capture the majority of enterprise budgets—while remaining **highly fragmented** across specialized collaborative notebook startups, BI canvases, and ubiquitous open-source ecosystems.

---

## ☁️ SaaS / Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Apache Airflow](https://github.com/apache/airflow)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/airflow?style=social&color=white)](https://github.com/apache/airflow/stargazers)  
  Workflow orchestration platform for authoring, scheduling, and monitoring DAG-based data pipelines and automated notebook runs.

- **[Streamlit](https://github.com/streamlit/streamlit)** [![GitHub_Stars](https://img.shields.io/github/stars/streamlit/streamlit?style=social&color=white)](https://github.com/streamlit/streamlit/stargazers)  
  Open-source Python framework for turning exploratory data scripts and workbooks into shareable interactive web applications.

- **[DuckDB](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  High-performance in-process analytical SQL database engine widely embedded inside local and cloud data science workbooks.

- **[Polars](https://github.com/pola-rs/polars)** [![GitHub_Stars](https://img.shields.io/github/stars/pola-rs/polars?style=social&color=white)](https://github.com/pola-rs/polars/stargazers)  
  Lightning-fast DataFrame library powered by Rust and Apache Arrow for multi-threaded data manipulation in notebooks.

- **[marimo](https://github.com/marimo-team/marimo)** [![GitHub_Stars](https://img.shields.io/github/stars/marimo-team/marimo?style=social&color=white)](https://github.com/marimo-team/marimo/stargazers)  
  Reactive Python workbook stored as pure `.py` files that automatically tracks cell dependencies as a DAG—eliminating hidden state and enabling Git-friendly collaboration.

- **[Dagster](https://github.com/dagster-io/dagster)** [![GitHub_Stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social&color=white)](https://github.com/dagster-io/dagster/stargazers)  
  Cloud-native data orchestrator with software-defined assets, data lineage, and native integration for materializing notebook outputs.

- **[DVC (Data Version Control)](https://github.com/iterative/dvc)** [![GitHub_Stars](https://img.shields.io/github/stars/iterative/dvc?style=social&color=white)](https://github.com/iterative/dvc/stargazers)  
  Git-native data and ML model versioning system enabling reproducible experiments and pipeline tracking alongside workbooks.

- **[Kubeflow](https://github.com/kubeflow/kubeflow)** [![GitHub_Stars](https://img.shields.io/github/stars/kubeflow/kubeflow?style=social&color=white)](https://github.com/kubeflow/kubeflow/stargazers)  
  Cloud-native ML platform for Kubernetes featuring Kubeflow Notebooks to launch isolated JupyterLab, RStudio, and VS Code containers with shared volumes and GPUs.

- **[JupyterLab](https://github.com/jupyterlab/jupyterlab)** [![GitHub_Stars](https://img.shields.io/github/stars/jupyterlab/jupyterlab?style=social&color=white)](https://github.com/jupyterlab/jupyterlab/stargazers)  
  Extensible web-based interactive development environment for computational notebooks, code, and data featuring built-in Yjs real-time collaboration (RTC).

- **[Kedro](https://github.com/kedro-org/kedro)** [![GitHub_Stars](https://img.shields.io/github/stars/kedro-org/kedro?style=social&color=white)](https://github.com/kedro-org/kedro/stargazers)  
  Open-source Python framework bringing software engineering modularity and visual DAG lineage (via Kedro-Viz) to data science workbooks.

- **[JupyterHub](https://github.com/jupyterhub/jupyterhub)** [![GitHub_Stars](https://img.shields.io/github/stars/jupyterhub/jupyterhub?style=social&color=white)](https://github.com/jupyterhub/jupyterhub/stargazers)  
  Multi-user server that spawns, manages, and proxies isolated single-user data science workbook servers for enterprise teams, research labs, and classrooms.

- **[Jupytext](https://github.com/mwouts/jupytext)** [![GitHub_Stars](https://img.shields.io/github/stars/mwouts/jupytext?style=social&color=white)](https://github.com/mwouts/jupytext/stargazers)  
  Essential synchronization plugin pairing `.ipynb` workbooks with clean Markdown, MyST, or Python/R scripts for effortless Git pull-request reviews.

- **[Evidence](https://github.com/evidence-dev/evidence)** [![GitHub_Stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=social&color=white)](https://github.com/evidence-dev/evidence/stargazers)  
  Code-driven analytical workbook framework combining SQL queries and Markdown templates to build reactive, Git-versioned business intelligence apps.

- **[Apache Zeppelin](https://github.com/apache/zeppelin)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/zeppelin?style=social&color=white)](https://github.com/apache/zeppelin/stargazers)  
  Web-based polyglot workbook enabling interactive data ingestion, analytics, and collaborative visualization across Apache Spark, Flink, JDBC/SQL, Python, and R.

- **[Papermill](https://github.com/nteract/papermill)** [![GitHub_Stars](https://img.shields.io/github/stars/nteract/papermill?style=social&color=white)](https://github.com/nteract/papermill/stargazers)  
  Open-source tool for parameterizing, executing, and scheduling data science workbooks as automated production pipeline steps.

- **[Quarto](https://github.com/quarto-dev/quarto-cli)** [![GitHub_Stars](https://img.shields.io/github/stars/quarto-dev/quarto-cli?style=social&color=white)](https://github.com/quarto-dev/quarto-cli/stargazers)  
  Open-source scientific and technical publishing system converting Jupyter, R Markdown, and Observable workbooks into reproducible reports, dashboards, and books.

- **[Livebook](https://github.com/livebook-dev/livebook)** [![GitHub_Stars](https://img.shields.io/github/stars/livebook-dev/livebook?style=social&color=white)](https://github.com/livebook-dev/livebook/stargazers)  
  Interactive and collaborative code workbook for Elixir featuring real-time multiplayer editing, smart cells for ML/SQL, and reproducible Live Markdown persistence.

- **[Panel (HoloViz)](https://github.com/holoviz/panel)** [![GitHub_Stars](https://img.shields.io/github/stars/holoviz/panel?style=social&color=white)](https://github.com/holoviz/panel/stargazers)  
  High-level app and dashboarding solution for Python that turns Jupyter notebooks and exploratory scripts into interactive web apps.

- **[lakeFS](https://github.com/treeverse/lakeFS)** [![GitHub_Stars](https://img.shields.io/github/stars/treeverse/lakeFS?style=social&color=white)](https://github.com/treeverse/lakeFS/stargazers)  
  Open-source data version control for data lakes providing Git-like branching, committing, and merging alongside collaborative workbooks.

- **[Pluto.jl](https://github.com/fonsp/Pluto.jl)** [![GitHub_Stars](https://img.shields.io/github/stars/fonsp/Pluto.jl?style=social&color=white)](https://github.com/fonsp/Pluto.jl/stargazers)  
  Lightweight, reactive workbook for Julia where cells automatically re-execute in topological DAG order and persist as clean, reproducible Julia files.

- **[JupyterLite](https://github.com/jupyterlite/jupyterlite)** [![GitHub_Stars](https://img.shields.io/github/stars/jupyterlite/jupyterlite?style=social&color=white)](https://github.com/jupyterlite/jupyterlite/stargazers)  
  WebAssembly-powered Jupyter distribution running completely inside the web browser without requiring a central server or Python backend.

- **[Polynote](https://github.com/polynote/polynote)** [![GitHub_Stars](https://img.shields.io/github/stars/polynote/polynote?style=social&color=white)](https://github.com/polynote/polynote/stargazers)  
  Polyglot workbook environment created by Netflix supporting reproducible Scala, Python, and SQL execution with first-class Apache Spark integration and isolated scopes.

- **[Jupyter AI](https://github.com/jupyterlab/jupyter-ai)** [![GitHub_Stars](https://img.shields.io/github/stars/jupyterlab/jupyter-ai?style=social&color=white)](https://github.com/jupyterlab/jupyter-ai/stargazers)  
  Official generative AI extension for JupyterLab integrating local and cloud LLMs directly into collaborative workbook cells.

- **[Positron](https://github.com/posit-dev/positron)** [![GitHub_Stars](https://img.shields.io/github/stars/posit-dev/positron?style=social&color=white)](https://github.com/posit-dev/positron/stargazers)  
  Next-generation extensible data science IDE built by Posit for polyglot Python and R exploratory workflows.

- **[Observable Framework](https://github.com/observablehq/framework)** [![GitHub_Stars](https://img.shields.io/github/stars/observablehq/framework?style=social&color=white)](https://github.com/observablehq/framework/stargazers)  
  Open-source static-site generator for reactive data apps, dashboards, and reports using Markdown, JavaScript, SQL, and Python data loaders.

- **[nbdime](https://github.com/jupyter/nbdime)** [![GitHub_Stars](https://img.shields.io/github/stars/jupyter/nbdime?style=social&color=white)](https://github.com/jupyter/nbdime/stargazers)  
  Content-aware diffing and three-way merging tools built specifically for resolving Git branch conflicts in `.ipynb` workbooks.

- **[Hamilton (DAGWorks)](https://github.com/DAGWorks-Inc/hamilton)** [![GitHub_Stars](https://img.shields.io/github/stars/DAGWorks-Inc/hamilton?style=social&color=white)](https://github.com/DAGWorks-Inc/hamilton/stargazers)  
  Declarative Python micro-framework transforming standard functions into self-documenting, visual dataflow DAGs with built-in lineage and caching.

- **[Databricks CLI](https://github.com/databricks/cli)** [![GitHub_Stars](https://img.shields.io/github/stars/databricks/cli?style=social&color=white)](https://github.com/databricks/cli/stargazers)  
  Open-source CLI and Databricks Asset Bundles tooling for packaging, testing, and deploying multi-notebook data workflows across cloud environments.

- **[Nebari](https://github.com/nebari-dev/nebari)** [![GitHub_Stars](https://img.shields.io/github/stars/nebari-dev/nebari?style=social&color=white)](https://github.com/nebari-dev/nebari/stargazers)  
  Opinionated, open-source cloud data science platform deploying collaborative JupyterHub, Dask, Argo Workflows, and conda-store environments on Kubernetes.

> 💡 **Sovereign Stack Tip:** Combine **Nebari / JupyterHub** or **marimo**, **Kedro / Hamilton** (DAG lineage), **lakeFS** (versioned datasets), and **Dagster** for a fully open-source alternative to enterprise Code Workbooks.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Collaborative-Data-Science-Workbooks&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Collaborative-Data-Science-Workbooks&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Collaborative Data Science Workbooks**! 🙏  
If you find this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your data science & engineering team

☕ **Buy me a coffee / Sponsor:** [GitHub Sponsors — @ishandutta2007](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Multi-tenant data science workbooks execute arbitrary user code and require strict container isolation, RBAC governance, and secret management.
