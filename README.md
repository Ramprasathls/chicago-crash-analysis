# Chicago Traffic Crash Analysis: AWS Data Pipeline + Tableau BI

An end-to-end analytics project that turns **~1.6 million records** of Chicago Police Department crash data into dashboards public-safety teams can act on. Raw CSVs land in **Amazon S3**, are cleaned and typed with **AWS Glue (PySpark)**, stored as **Parquet**, queried through **Amazon Athena**, and visualized in **Tableau**.

> Built for **IS525: Data Warehousing & Business Intelligence**, University of Illinois Urbana-Champaign (Fall 2024)
> Team: **Ramprasath Loganda Sureshbabu** · Hariprasad Yuvaraj

![AWS](https://img.shields.io/badge/AWS-S3%20%7C%20Glue%20%7C%20Athena%20%7C%20IAM-FF9900?logo=amazonaws&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-ETL-E25A1C?logo=apachespark&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Athena-4479A1)
![Tableau](https://img.shields.io/badge/Tableau-Dashboards-E97627?logo=tableau&logoColor=white)

📄 **Full write-up:** [DWBI_Project_Report.pdf](DWBI_Project_Report.pdf). It covers methodology, data dictionary, every visualization and the appendix code.

---

## The Problem

Traffic crashes in Chicago are a persistent public-safety and cost problem. The project set out to answer:

1. **Severity:** which factors (weather, vehicle type, driver behavior) drive injuries and fatalities?
2. **Causes:** what are the most common contributing factors?
3. **Patterns:** how do time, location, road conditions and traffic controls relate to crash volume?

The intended audience: city transportation authorities, policymakers, urban planners, and analysts who need a clean, query-ready dataset for further modeling.

## Data

Source: Chicago Police Department E-Crash reports from the [Chicago Data Portal](https://data.cityofchicago.org/), obtained via Kaggle. Covers **Jan 2022 to Oct 2024**.

| Dataset | Rows | Columns | Key |
|---|---:|---:|---|
| Crashes | 304,907 | 25 | `crash_record_id` |
| Vehicles | 622,751 | 17 | `vehicle_id` → `crash_record_id` |
| People | 667,725 | 19 | `person_id` → `crash_record_id`, `vehicle_id` |

> The raw and cleaned CSVs (120–200 MB each) are not stored in this repo because of GitHub's file-size limits. Download the three *Traffic Crashes* datasets (Crashes, Vehicles, People) from the Chicago Data Portal to reproduce the pipeline.

## Architecture

```mermaid
flowchart LR
    A[Kaggle / Chicago Data Portal<br/>3 CSVs] --> B[(Amazon S3<br/>chicago-crash-rawdata)]
    B --> C[AWS Glue Crawler<br/>Data Catalog: chicago-crash-db]
    C --> D[AWS Glue ETL Job<br/>PySpark]
    D --> E[(Amazon S3<br/>Parquet: chicago-crash-cleaneddata)]
    E --> F[Amazon Athena<br/>External tables + SQL validation]
    F -->|JDBC connector| G[Tableau<br/>Extract + 3 dashboards]
```

## What We Built

**1. Cloud storage and cataloging**
- Raw CSVs uploaded to an S3 bucket; a **Glue Crawler** inferred schemas and registered `crashes_csv`, `vehicles_csv`, `people_csv` in the Glue Data Catalog.
- IAM role scoped for Glue, S3 and Athena access.

**2. ETL with AWS Glue (PySpark)**: [`glue script for datapreprocessing.txt`](glue%20script%20for%20datapreprocessing.txt)
- Enforced a consistent schema with `ApplyMapping` (e.g., `crash_date` string → `date`, IDs bigint → string, counts bigint → int) and dropped sparse columns.
- Dropped crashes missing latitude/longitude, which the geospatial analysis needs.
- Imputed missing values with domain-appropriate placeholders (`UNKNOWN`, `USAGE UNKNOWN`, `0`).
- Wrote all three datasets back to S3 as **Parquet** (columnar, faster and cheaper to query in Athena).

**3. Querying with Amazon Athena**: [`athena sql query.txt`](athena%20sql%20query.txt)
- Created external tables over the Parquet output and ran validation queries before visualization.

**4. Tableau dashboards**: [`Project_chicago_crash_analysis.twbx`](Project_chicago_crash_analysis.twbx)
- Connected to Athena through the JDBC connector, joined the three tables on `crash_record_id`, and used a Hyper extract for performance.
- Calculated fields: crash count, plus a **Crash KPI indicator** (Good 0–50 / Caution 50–100 / Bad >100) that drives the map coloring.
- Three dashboards with 12 visualizations:
  - **Crash Analysis:** location heat map, year/month trend, weather vs. damage cost, weekday × hour heatmap
  - **Human Factors:** age/sex demographics, driver action vs. fatal injuries, primary contributory causes, driver physical condition
  - **Vehicle Factors:** vehicle maneuver and unit type, traffic-device condition, road surface, traffic control and trafficway type

## Dashboards

<!-- Export each dashboard from Tableau (Dashboard → Export Image) into /Images with these names -->
![Dashboard 1: Crash Analysis](Images/dashboard_1_crash_analysis.png)
![Dashboard 2: Human Factors](Images/dashboard_2_human_factors.png)
![Dashboard 3: Vehicle Factors](Images/dashboard_3_vehicle_factors.png)

*Note: the Oct 2024 drop in the trend charts reflects partial-month data (dataset ends Oct 6, 2024).*

## Key Findings

| Area | Finding | Recommended action |
|---|---|---|
| **When** | Crashes peak during weekday rush hours (8 AM, 3 PM), highest on **Fridays**. **May** was the peak month in every year, with a March–June rise. | Concentrate enforcement and speed monitoring in peak windows and in summer. |
| **Where** | The densest cluster (≈41.976, −87.905) has an average posted limit of ~25 mph and **no traffic-control device**. Undivided trafficways, intersections and curves are high-risk. | Prioritize signals and controls in uncontrolled high-volume zones. |
| **Who** | Drivers aged **25–30** are involved most often. Males are over-represented, especially in severe crashes. | Target awareness programs at younger drivers. |
| **Why** | Top causes: **failing to yield**, improper overtaking, following too closely. Fatal crashes are tied to disregarding control devices. Distracted driving features heavily in severe-injury crashes. | Stricter distracted-driving penalties and driver education. |
| **Conditions** | Most crashes happen in clear weather and on dry roads, which points to driver inattention. Rain, snow and icy surfaces drive **higher damage costs**. | Pre-winter road maintenance and adverse-weather speed guidance. |
| **Vehicles** | Passenger vehicles dominate crash volume, but trucks and buses are over-represented in fatal outcomes. | Targeted rules for large-vehicle maneuvering. |

## Challenges and How They Were Solved

- **Data volume:** about 1.6M rows across three tables slowed querying, so the data was converted to Parquet for Athena and a Tableau extract was used.
- **Inconsistent schemas:** types were enforced explicitly with Glue `ApplyMapping`.
- **Missing values:** rows were dropped where a field was critical (coordinates) and placeholders used elsewhere.
- **Athena ↔ Tableau connectivity:** JDBC driver v3 failed, so the connection was rolled back to **v2** and IAM permissions and the S3 staging directory were configured correctly. This also drove the change from CSV to Parquet output.

<details>
<summary><b>AWS pipeline screenshots</b></summary>

**S3 buckets: raw, cleaned and Athena results**
![S3 buckets](Images/Amazon%20S3%20buckets.png)

**Glue ETL job runs**
![Glue job run](Images/ETL_Job_Run.png)

**Cleaned Parquet output in S3**
![Parquet output](Images/AWS%20S3%20cleaned%20after%20glue%20parquet.png)

**Athena table creation**
![Athena tables](Images/AWS%20athena%20table%20creation.png)

**Athena query result**
![Athena result](Images/aws%20query%20result.png)

**Tableau ↔ Athena connection**
![Tableau Athena connection](Images/athena_connection_tableau.png)

</details>

## Repository Structure

```
├── DWBI_Project_Report.pdf                 # Full project report (start here for details)
├── Project_chicago_crash_analysis.twbx     # Tableau packaged workbook (3 dashboards)
├── glue script for datapreprocessing.txt   # AWS Glue PySpark ETL job
├── athena sql query.txt                    # Athena DDL + validation queries
├── Images/                                 # AWS console and pipeline screenshots
├── Raw_datasets/                           # (git-ignored) raw CSVs
└── athena_output_cleaned_dataset/          # (git-ignored) cleaned CSV exports
```

## How to Explore

- **Dashboards:** open the `.twbx` in [Tableau Desktop](https://www.tableau.com/products/desktop) or the free [Tableau Reader](https://www.tableau.com/products/reader). The data extract is packaged inside, so no AWS connection is needed.
- **Reproduce the pipeline:** upload the three CSVs to S3 → run a Glue crawler → run the PySpark job → run the Athena DDL → connect Tableau through the Athena JDBC driver (v2).

---

For the detailed methodology, data dictionary and full discussion of each visualization, see the **[project report](DWBI_Project_Report.pdf)**.
