# <img src="assets/portfolio/monogram.svg" width="44" height="44" align="absmiddle" alt=""> Aditya Chichghare

**Data Engineer** &nbsp; · &nbsp; Lakehouses &nbsp; / &nbsp; Streaming &nbsp; / &nbsp; Analytics

I build data pipelines, dashboards, and business apps. My projects range from processing healthcare claims in **Delta Lake** to streaming live crypto prices with **Microsoft Fabric**.

![Azure](assets/portfolio/azure.svg) ![Databricks](assets/portfolio/databricks.svg) ![Snowflake](assets/portfolio/snowflake.svg) ![dbt](assets/portfolio/dbt.svg) ![Fabric](assets/portfolio/fabric.svg) ![Python](assets/portfolio/python.svg) ![SQL](assets/portfolio/sql.svg) ![Power BI](assets/portfolio/powerbi.svg) ![Power Platform](assets/portfolio/powerplatform.svg)

## Featured projects

<p align="center">
<a href="https://github.com/AdityaC19/fabric-crypto-streaming"><img src="assets/portfolio/crypto.svg" width="260" alt="Real-time crypto prices — Follow Binance.US prices from API snapshots to a live dashboard. Open repository."></a> &nbsp; 
<a href="https://github.com/AdityaC19/Tokyo-Olympics-Azure"><img src="assets/portfolio/tokyo.svg" width="260" alt="Tokyo Olympics — Compare participation by discipline and medal rankings by country. Open repository."></a> &nbsp; 
<a href="https://github.com/AdityaC19/spotify-listening-power-bi"><img src="assets/portfolio/spotify.svg" width="260" alt="Spotify listening patterns — Explore repeat plays, favorite artists and listening habits by hour. Open repository."></a>
</p>

📓 [Crypto notebook](https://github.com/AdityaC19/fabric-crypto-streaming/blob/main/notebooks/Real-Time-Crypto-Stream.ipynb) &nbsp; · &nbsp; [Olympics notebook](https://github.com/AdityaC19/Tokyo-Olympics-Azure/blob/main/Tokyo%20Olympic%20Transformation.ipynb) &nbsp; · &nbsp; [Spotify heatmap](https://github.com/AdityaC19/spotify-listening-power-bi/blob/main/screenshots/listening-patterns.webp)

## Project directory

**20 projects** across **7 technology areas**. Expand a section to see the repositories and tools.

<details>
<summary><img src="assets/portfolio/databricks-icon.svg" width="24" height="24" align="absmiddle" alt=""> &nbsp;<strong>Databricks — Lakehouse Engineering</strong> &nbsp; <code>8 projects</code></summary>

| Project | What it does | Tools |
|---|---|---|
| [Netflix Catalog Lakehouse](https://github.com/AdityaC19/netflix-databricks-lakehouse) | Tracks catalog growth, genres, and production countries through incremental file ingestion. | Azure Data Factory, Auto Loader, PySpark, Delta Lake |
| [Retail Sales Ingestion](https://github.com/AdityaC19/azure-databricks-retail-ingestion) | Loads new sales files into Delta Lake and tracks sales by item and store. | ADLS Gen2, Auto Loader, PySpark, Delta Lake |
| [Governed Data Access](https://github.com/AdityaC19/azure-databricks-unity-catalog) | Controls access to sales files and tables through Azure managed identities and catalog grants. | Unity Catalog, ADLS Gen2, Azure RBAC |
| [Delta Lake Under the Hood](https://github.com/AdityaC19/databricks-delta-lake) | Traces a merge through the transaction log to show full table snapshots and individual row changes. | Delta Lake, PySpark, Change Data Feed |
| [Streaming Sales](https://github.com/AdityaC19/databricks-sales-declarative-pipelines) | Combines regional sales streams while preserving customer and product history. | Lakeflow Declarative Pipelines, PySpark, AUTO CDC |
| [Order Processing](https://github.com/AdityaC19/databricks-lakeflow-order-jobs) | Coordinates order, product, and region loads and skips the refresh when no orders arrive. | Lakeflow Jobs, PySpark, Parquet |
| [Flight Booking Analytics](https://github.com/AdityaC19/databricks-flight-bookings-genie) | Compares booking value by airport and passenger nationality through SQL reports and natural-language queries. | Databricks SQL, Genie |
| [Databricks CI/CD](https://github.com/AdityaC19/databricks-asset-bundles-cicd) | Deploys versioned jobs and pipelines to development and production workspaces. | Databricks Asset Bundles, Git, YAML, Databricks CLI |

</details>

<details>
<summary><img src="assets/portfolio/azure-icon.svg" width="24" height="24" align="absmiddle" alt=""> &nbsp;<strong>Azure — Data Engineering</strong> &nbsp; <code>2 projects</code></summary>

| Project | What it does | Tools |
|---|---|---|
| [Healthcare Claims Lakehouse](https://github.com/AdityaC19/azure-healthcare-lakehouse) | Converts claims and encounters to Parquet and merges updated claims into Silver Delta tables. | Azure Data Factory, ADLS Gen2, Databricks, Delta Lake |
| [Tokyo Olympics Analytics](https://github.com/AdityaC19/Tokyo-Olympics-Azure) | Compares medal rankings and participation across 46 disciplines at the Tokyo Games. | Azure Databricks, PySpark, ADLS Gen2 |

</details>

<details>
<summary><img src="assets/portfolio/fabric-icon.svg" width="24" height="24" align="absmiddle" alt=""> &nbsp;<strong>Microsoft Fabric — Real-Time Intelligence</strong> &nbsp; <code>1 project</code></summary>

| Project | What it does | Tools |
|---|---|---|
| [Real-Time Crypto Price Tracking](https://github.com/AdityaC19/fabric-crypto-streaming) | Streams Binance.US price snapshots into Eventhouse and charts price changes by trading pair on a live dashboard. | Python, Fabric Eventstream, Eventhouse, KQL, Real-Time Dashboard |

</details>

<details>
<summary><img src="assets/portfolio/snowflake-icon.svg" width="24" height="24" align="absmiddle" alt=""> &nbsp;<strong>Snowflake — Data Engineering</strong> &nbsp; <code>2 projects</code></summary>

| Project | What it does | Tools |
|---|---|---|
| [ODI Cricket Analytics](https://github.com/AdityaC19/snowflake-cricket-analytics) | Transforms nested match files into ball-by-ball data for team and player analysis. | Snowflake, SnowSQL, SQL, Snowsight |
| [Swiggy Food Delivery Analytics](https://github.com/AdityaC19/snowflake-swiggy-pipeline) | Models orders, menu items, and deliveries for restaurant and delivery reporting. | Snowflake, SQL, Streamlit |

</details>

<details>
<summary><img src="assets/portfolio/dbt-icon.svg" width="24" height="24" align="absmiddle" alt=""> &nbsp;<strong>dbt — Analytics Engineering</strong> &nbsp; <code>2 projects</code></summary>

| Project | What it does | Tools |
|---|---|---|
| [Netflix-Style Movie Analytics](https://github.com/AdityaC19/netflix-dbt-snowflake) | Combines MovieLens ratings and movie metadata to compare scores and audience size by title. | dbt, Snowflake, ADLS, SQL |
| [MediFlow](https://github.com/AdityaC19/mediflow-dbt-snowflake) | Models Medicare claims and admissions for cost, readmission, and provider utilization reports. | Airflow, Snowflake, dbt |

</details>

<details>
<summary><img src="assets/portfolio/powerbi-icon.svg" width="24" height="24" align="absmiddle" alt=""> &nbsp;<strong>Power BI — Dashboards &amp; Analytics</strong> &nbsp; <code>2 projects</code></summary>

| Project | What it does | Tools |
|---|---|---|
| [Spotify Listening Analytics](https://github.com/AdityaC19/spotify-listening-power-bi) | Explores listening activity through annual trends, rankings, and an hourly heatmap. | Power BI |
| [Global Airbnb Performance Dashboard](https://github.com/AdityaC19/airbnb-performance-power-bi) | Compares listing supply, Superhost activity, pricing, and guest reviews across cities. | Power BI |

</details>

<details>
<summary><img src="assets/portfolio/powerplatform-icon.svg" width="24" height="24" align="absmiddle" alt=""> &nbsp;<strong>Microsoft Power Platform</strong> &nbsp; <code>3 projects</code></summary>

| Project | What it does | Tools |
|---|---|---|
| [Tasky](https://github.com/AdityaC19/tasky-power-apps) | Organizes projects and their related tasks in a responsive app. | Power Apps, SharePoint |
| [Employee Leave Approval](https://github.com/AdityaC19/employee-leave-approval-power-automate) | Routes leave requests to managers and notifies employees of the decision. | Power Automate |
| [Student Registration](https://github.com/AdityaC19/student-registration-power-platform) | Lets staff review registrations, save them to SharePoint, and refresh a Power BI report from the app. | Power Apps, SharePoint, Power Automate, Power BI |

</details>
