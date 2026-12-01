# How to Learn Data Engineering: The Complete 2027 Roadmap

**From SQL and Python to production data pipelines: data modeling, warehouses and lakehouses, dbt, Airflow, Spark, streaming with Kafka, cloud data platforms, data quality, free courses, books and portfolio projects.**

*Last reviewed: December 2026*

If you want to learn data engineering and are unsure where to begin, which tools actually matter, or how to become a data engineer without a computer science degree, this roadmap lays out the order that works: strong SQL and Python first, then data modeling, then the modern data stack, then distributed processing and streaming, with hands-on projects at every stage.

---

## Table of Contents

- [Who This Is For](#who-this-is-for)
- [What Data Engineers Actually Do](#what-data-engineers-actually-do)
- [The Roadmap at a Glance](#the-roadmap-at-a-glance)
- [Stage 1: SQL (4-8 Weeks)](#stage-1-sql-4-8-weeks)
- [Stage 2: Python for Data (4-6 Weeks)](#stage-2-python-for-data-4-6-weeks)
- [Stage 3: Linux, Git, Docker and the Command Line (2-3 Weeks)](#stage-3-linux-git-docker-and-the-command-line-2-3-weeks)
- [Stage 4: Data Modeling and Warehousing (4-6 Weeks)](#stage-4-data-modeling-and-warehousing-4-6-weeks)
- [Stage 5: The Modern Data Stack (6-8 Weeks)](#stage-5-the-modern-data-stack-6-8-weeks)
- [Stage 6: Distributed Processing with Spark (4-6 Weeks)](#stage-6-distributed-processing-with-spark-4-6-weeks)
- [Stage 7: Streaming (3-5 Weeks)](#stage-7-streaming-3-5-weeks)
- [Stage 8: Cloud Data Platforms (4-6 Weeks)](#stage-8-cloud-data-platforms-4-6-weeks)
- [Stage 9: Data Quality, Governance and DataOps (Ongoing)](#stage-9-data-quality-governance-and-dataops-ongoing)
- [Tools Compared](#tools-compared)
- [Best Free Courses](#best-free-courses)
- [Books: Free and Paid](#books-free-and-paid)
- [Free Datasets for Practice](#free-datasets-for-practice)
- [YouTube, Newsletters and Communities](#youtube-newsletters-and-communities)
- [20 Portfolio Projects](#20-portfolio-projects)
- [Certifications](#certifications)
- [Careers and Interviews](#careers-and-interviews)
- [Common Mistakes](#common-mistakes)
- [Sample 9-Month Plan](#sample-9-month-plan)
- [FAQ](#faq)
- [Where to Go Next](#where-to-go-next)
- [Contributing](#contributing)

---

## Who This Is For

- Data analysts who want to move into engineering.
- Software engineers who want to work with data platforms.
- Beginners targeting data roles who enjoy building systems more than making charts.
- Students choosing between data analysis, data science and data engineering.

Time at 8-12 hours a week: 6-9 months to job-ready if you already know some SQL or programming; 9-15 months from scratch.

---

## What Data Engineers Actually Do

Data engineers build and run the systems that move data from where it is produced (apps, databases, APIs, event streams, files) to where it is used (dashboards, analytics, machine learning, AI applications), reliably, on time and at reasonable cost.

**Typical responsibilities:**

- Ingest data from source systems (batch and streaming).
- Transform raw data into clean, modeled tables.
- Orchestrate and schedule pipelines; handle failures and backfills.
- Design data models for analytics.
- Ensure data quality, lineage, access control and privacy.
- Optimize performance and cost of warehouses and compute.
- Increasingly: prepare data for ML and LLM/RAG applications (feature pipelines, embeddings, document processing).

**Data engineer vs data analyst vs data scientist vs analytics engineer:**

| Role | Main output | Core tools |
|---|---|---|
| Data analyst | Reports, dashboards, answers | SQL, spreadsheets, BI tools |
| Analytics engineer | Clean, tested, documented data models | SQL, dbt, warehouse |
| Data engineer | Pipelines and data platforms | SQL, Python, orchestration, Spark, cloud |
| Data scientist / ML engineer | Models and experiments | Python, statistics, ML frameworks |

The most useful mental model of the field is the **data engineering lifecycle** described in *Fundamentals of Data Engineering* (Reis and Housley): generation, storage, ingestion, transformation and serving, with "undercurrents" of security, data management, DataOps, architecture, orchestration and software engineering.

---

## The Roadmap at a Glance

| Stage | Focus | Time | Outcome |
|---|---|---|---|
| 1 | SQL | 4-8 weeks | Joins, aggregations, window functions, CTEs, query plans |
| 2 | Python for data | 4-6 weeks | Scripts that call APIs, read/write files, use DataFrames |
| 3 | Linux, Git, Docker | 2-3 weeks | Reproducible local environments |
| 4 | Data modeling and warehousing | 4-6 weeks | Star schemas, slowly changing dimensions, OLTP vs OLAP |
| 5 | Modern data stack (ingestion, dbt, orchestration) | 6-8 weeks | An end-to-end batch pipeline |
| 6 | Spark and distributed processing | 4-6 weeks | Large-scale transformations, file formats, partitioning |
| 7 | Streaming | 3-5 weeks | Kafka basics and a real-time pipeline |
| 8 | Cloud data platforms | 4-6 weeks | Your pipeline on AWS/GCP/Azure, Snowflake or Databricks |
| 9 | Data quality, governance, DataOps | Ongoing | Tests, monitoring, CI/CD, documentation |

**Best pick if you are unsure:** master SQL first (it is the single most important skill and the most common interview topic), then follow the free [DataTalksClub Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp), which covers Docker, Terraform, orchestration, warehousing, dbt, Spark and Kafka with projects. It can be taken self-paced at any time; certificates require joining a live cohort (the 2026 cohort started in January 2026, and the course repository lists the next one for January 2027).

---

## Stage 1: SQL (4-8 Weeks)

SQL is the language of data engineering. Get very good at it.

**Learn, in order:** SELECT/WHERE/ORDER BY, aggregations and GROUP BY/HAVING, all join types, subqueries, CTEs, window functions (ROW_NUMBER, RANK, LAG/LEAD, running totals), CASE, date/time handling, NULL behavior, set operations, DDL and constraints, indexes, transactions, reading query plans (`EXPLAIN`), MERGE/upserts.

| Resource | Cost | Notes |
|---|---|---|
| [SQLBolt](https://sqlbolt.com/) | Free | Fast interactive start |
| [Select Star SQL](https://selectstarsql.com/) | Free | Interactive book with a real dataset |
| [Mode SQL Tutorial](https://mode.com/sql-tutorial/) | Free | Analytics-focused, includes window functions |
| [PostgreSQL Exercises](https://pgexercises.com/) | Free | Practice on a realistic schema |
| [PostgreSQL documentation tutorial](https://www.postgresql.org/docs/current/tutorial.html) | Free | Authoritative |
| [Use The Index, Luke](https://use-the-index-luke.com/) | Free | How indexes and query performance really work |
| [CMU 15-445 Database Systems](https://15445.courses.cs.cmu.edu/) | Free lectures | Deep database internals (later) |
| [LeetCode Database problems](https://leetcode.com/problemset/database/) and [DataLemur](https://datalemur.com/) | Free tiers | Interview-style SQL practice |

**Exercise:** load a public dataset (for example NYC taxi trips, see [datasets](#free-datasets-for-practice)) into PostgreSQL or [DuckDB](https://duckdb.org/) and answer ten business questions, including at least three with window functions.

**Best pick:** DuckDB for practice. It runs locally with no server, reads CSV and Parquet directly, and its SQL is close to modern warehouses.

---

## Stage 2: Python for Data (4-6 Weeks)

**Learn:** core Python (data types, functions, modules, error handling, virtual environments), reading and writing CSV/JSON/Parquet, calling REST APIs with pagination and retries, working with dates, logging, writing small CLI tools, unit tests with pytest, and DataFrames.

| Resource | Cost | Notes |
|---|---|---|
| [Python official tutorial](https://docs.python.org/3/tutorial/) | Free | |
| [Automate the Boring Stuff with Python](https://automatetheboringstuff.com/) | Free online | Practical scripting |
| [Python for Data Analysis, 3rd ed. (open access edition)](https://wesmckinney.com/book/) | Free online from the author | pandas from its creator |
| [Polars user guide](https://docs.pola.rs/) | Free | Fast modern DataFrame library |
| [pandas getting started](https://pandas.pydata.org/docs/getting_started/index.html) | Free | |
| [pytest docs](https://docs.pytest.org/) | Free | Testing |
| [uv documentation](https://docs.astral.sh/uv/) | Free | Fast Python package and environment manager |

**Exercise:** write a Python script that pulls data from a public API (for example [Open-Meteo](https://open-meteo.com/)) for 30 days, handles errors and retries, stores raw JSON, then writes a cleaned Parquet file. Add three pytest tests.

---

## Stage 3: Linux, Git, Docker and the Command Line (2-3 Weeks)

- [The Missing Semester (MIT)](https://missing.csail.mit.edu/) - shell, Git, data wrangling on the command line
- [The Linux Command Line (William Shotts)](https://linuxcommand.org/tlcl.php) - free PDF
- [Pro Git](https://git-scm.com/book/en/v2) - free
- [Docker get-started guide](https://docs.docker.com/get-started/) - free

**Exercise:** run PostgreSQL in Docker with Docker Compose, plus a container that runs your Stage 2 ingestion script and loads data into Postgres.

---

## Stage 4: Data Modeling and Warehousing (4-6 Weeks)

This separates data engineers who write scripts from those who design platforms.

**Learn:**

- OLTP vs OLAP; row vs columnar storage.
- Normalization (1NF-3NF) for transactional systems.
- Dimensional modeling: facts, dimensions, grain, star and snowflake schemas.
- Slowly changing dimensions (Type 1 and Type 2).
- Other approaches: Data Vault, one-big-table, activity schema; when each fits.
- Data warehouse vs data lake vs lakehouse.
- Medallion architecture (bronze/silver/gold or raw/staging/marts).
- Open table formats: [Apache Iceberg](https://iceberg.apache.org/), [Delta Lake](https://delta.io/), [Apache Hudi](https://hudi.apache.org/); and file formats: [Parquet](https://parquet.apache.org/), Avro, ORC.
- Partitioning and clustering.

| Resource | Cost | Notes |
|---|---|---|
| [Kimball Group dimensional modeling techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/) | Free | Concise reference to the classic techniques |
| *The Data Warehouse Toolkit* (3rd ed.) by Ralph Kimball and Margy Ross | Paid | The dimensional modeling book |
| [dbt guide: How we structure our dbt projects](https://docs.getdbt.com/best-practices/how-we-structure/1-guide-overview) | Free | Practical layered modeling |
| [Apache Iceberg docs](https://iceberg.apache.org/docs/latest/) | Free | Open table format |

**Exercise:** design a star schema for an online store (orders, customers, products, dates). Define the grain of the fact table, write the DDL, and implement a Type 2 customer dimension.

---

## Stage 5: The Modern Data Stack (6-8 Weeks)

Build a full batch pipeline: **ingest -> store -> transform -> orchestrate -> serve**.

### 5.1 Ingestion

| Tool | Type | Notes |
|---|---|---|
| [dlt (data load tool)](https://dlthub.com/docs/intro) | Open-source Python library | Write ingestion pipelines in plain Python; good for learning |
| [Airbyte](https://docs.airbyte.com/) | Open-source / cloud connectors | Hundreds of prebuilt connectors |
| [Fivetran](https://www.fivetran.com/) | Commercial managed connectors (paid, free tier) | Very common in industry; merged with dbt Labs in 2026 |
| Custom Python | Code | Always needed for some sources |
| Change data capture: [Debezium](https://debezium.io/) | Open source | Stream database changes |

### 5.2 Transformation with dbt

[dbt](https://docs.getdbt.com/) turns SQL SELECT statements into tested, documented, version-controlled data models. It is a core skill in most analytics and data engineering job listings.

- [dbt Learn free courses](https://learn.getdbt.com/) - "dbt Fundamentals" first
- [dbt documentation](https://docs.getdbt.com/docs/introduction)
- Learn: models, sources, refs, materializations (view, table, incremental), tests, documentation, seeds, snapshots, macros and Jinja, packages, environments.
- Alternative: [SQLMesh](https://sqlmesh.readthedocs.io/) offers a similar approach with different design choices.

### 5.3 Orchestration

| Tool | Notes |
|---|---|
| [Apache Airflow](https://airflow.apache.org/docs/) | The most widely used orchestrator; Airflow 3 (released 2025) modernized the UI and task execution model |
| [Dagster](https://docs.dagster.io/) | Asset-centric, strong local development experience |
| [Prefect](https://docs.prefect.io/) | Pythonic workflows |
| [Kestra](https://kestra.io/docs) | Declarative YAML workflows |
| Cloud-native schedulers | AWS Step Functions, Google Cloud Composer (managed Airflow), Azure Data Factory |

**Best pick:** learn Airflow concepts (DAGs, tasks, scheduling, retries, backfills, idempotency) because they appear most in job listings, and try Dagster on a personal project to see the asset-based model.

### 5.4 Serving

- BI tools: [Metabase](https://www.metabase.com/docs/latest/) and [Apache Superset](https://superset.apache.org/) (open source), Power BI, Looker, Tableau (paid).
- Reverse ETL and APIs for operational use.
- Data for ML/AI: feature tables, document pipelines and embeddings for retrieval-augmented generation.

### Stage 5 project

An end-to-end pipeline: Python/dlt ingestion from a public API into DuckDB or PostgreSQL (locally) or a cloud warehouse, dbt staging and mart models with tests, an Airflow or Dagster DAG that runs daily, and a Metabase dashboard. Put it in Docker Compose so anyone can run it.

---

## Stage 6: Distributed Processing with Spark (4-6 Weeks)

When data no longer fits on one machine, you need distributed compute.

**Learn:** how distributed processing works (driver, executors, partitions, shuffles), DataFrame API and Spark SQL, lazy evaluation, joins at scale (broadcast vs shuffle joins), skew, caching, reading/writing Parquet and table formats, partitioning strategies, the Spark UI for debugging.

| Resource | Cost | Notes |
|---|---|---|
| [Apache Spark documentation](https://spark.apache.org/docs/latest/) | Free | Start with the quick start and SQL/DataFrames guide |
| [PySpark documentation](https://spark.apache.org/docs/latest/api/python/index.html) | Free | Python API |
| [Databricks Free Edition](https://www.databricks.com/learn/free-edition) | Free | Hosted notebooks with Spark for learning |
| *Learning Spark* (2nd ed.) | Paid; Databricks has offered a free e-book download in exchange for registration | Good conceptual introduction |
| *Spark: The Definitive Guide* | Paid | Deeper reference |

Also know the alternatives: [DuckDB](https://duckdb.org/) and [Polars](https://pola.rs/) handle surprisingly large data on one machine, and many teams now avoid Spark for mid-sized workloads. Knowing when not to use Spark is a sign of seniority.

**Exercise:** process a year of NYC taxi data in PySpark: clean it, compute daily aggregates per zone, write partitioned Parquet. Then do the same in DuckDB and compare speed and complexity.

---

## Stage 7: Streaming (3-5 Weeks)

**Learn:** event streams vs batch, topics, partitions, offsets, consumer groups, delivery guarantees (at-least-once, exactly-once), schemas and schema registries, windowing and watermarks, change data capture.

| Tool | Notes |
|---|---|
| [Apache Kafka](https://kafka.apache.org/documentation/) | The standard event streaming platform |
| [Redpanda](https://docs.redpanda.com/) | Kafka-compatible, easy to run locally |
| [Apache Flink](https://nightlies.apache.org/flink/flink-docs-stable/) | Stateful stream processing |
| Spark Structured Streaming | Streaming with the Spark API |
| Managed services | Amazon Kinesis/MSK, Google Pub/Sub, Azure Event Hubs, Confluent Cloud |

| Resource | Cost |
|---|---|
| [Confluent Developer courses](https://developer.confluent.io/courses/) | Free |
| [Kafka quickstart](https://kafka.apache.org/quickstart) | Free |
| DataTalksClub Zoomcamp streaming module | Free |

**Exercise:** produce simulated click events to Kafka/Redpanda with Python, consume them, compute per-minute counts, and write results to a database.

---

## Stage 8: Cloud Data Platforms (4-6 Weeks)

Pick one cloud (see [How to Learn Cloud Computing](https://github.com/Ralpberry-Labs/how-to-learn-cloud-computing) for the basics) and learn its data services, plus one cloud warehouse.

| Need | AWS | Google Cloud | Azure |
|---|---|---|---|
| Object storage / data lake | S3 | Cloud Storage | ADLS Gen2 |
| Warehouse | Redshift | BigQuery | Synapse / Microsoft Fabric |
| Serverless query | Athena | BigQuery | Synapse serverless |
| ETL / Spark | Glue, EMR | Dataproc, Dataflow | Data Factory, Fabric, Databricks |
| Streaming | Kinesis, MSK | Pub/Sub, Dataflow | Event Hubs |
| Orchestration | MWAA (managed Airflow), Step Functions | Cloud Composer | Data Factory |
| Catalog / governance | Glue Data Catalog, Lake Formation | Dataplex | Purview |

**Cross-cloud platforms:** [Snowflake](https://docs.snowflake.com/) and [Databricks](https://docs.databricks.com/) are both very common in job listings. Snowflake offers a free trial; Databricks has a Free Edition for learning.

**Best pick:** BigQuery is often the easiest warehouse to start with (serverless, free sandbox and free monthly query quota, check [current limits](https://cloud.google.com/bigquery/pricing)). If job listings near you mention Snowflake or Databricks frequently, learn that one.

Use infrastructure as code ([Terraform](https://developer.hashicorp.com/terraform/tutorials)) to create your buckets, datasets and service accounts, and always set a billing budget.

---

## Stage 9: Data Quality, Governance and DataOps (Ongoing)

- **Testing:** dbt tests, [Great Expectations](https://docs.greatexpectations.io/docs/), [Soda](https://docs.soda.io/); test freshness, uniqueness, nulls, referential integrity and business rules.
- **Data contracts:** agreements between producers and consumers about schemas and quality.
- **Observability:** monitor freshness, volume, schema changes and distribution drift.
- **Lineage and catalogs:** [OpenLineage](https://openlineage.io/), [DataHub](https://datahubproject.io/), [OpenMetadata](https://open-metadata.org/).
- **CI/CD:** run dbt builds and tests on pull requests; use separate dev/staging/prod environments.
- **Idempotency and backfills:** design every job so it can be rerun safely.
- **Security and privacy:** least-privilege access, masking PII, retention policies, compliance basics (GDPR and similar).
- **Cost:** partition and cluster tables, avoid `SELECT *` on huge tables, monitor warehouse spend.

---

## Tools Compared

| Category | Popular choices | Best pick to learn first | Why |
|---|---|---|---|
| Local analytics DB | DuckDB, PostgreSQL, SQLite | DuckDB | Zero setup, fast, reads Parquet |
| DataFrames | pandas, Polars, PySpark | pandas then Polars | pandas is everywhere; Polars is fast |
| Ingestion | dlt, Airbyte, Fivetran, custom | dlt | Plain Python, easy to understand |
| Transformation | dbt, SQLMesh, Spark SQL | dbt | Most requested in job listings |
| Orchestration | Airflow, Dagster, Prefect, Kestra | Airflow | Most requested in job listings |
| Warehouse | BigQuery, Snowflake, Redshift, Databricks SQL | BigQuery or Snowflake | Easy start, very common |
| Big data compute | Spark, Flink, DuckDB, Polars | Spark | Industry standard at scale |
| Streaming | Kafka, Redpanda, Kinesis, Pub/Sub | Kafka (via Redpanda locally) | Standard concepts |
| Table formats | Iceberg, Delta Lake, Hudi | Iceberg or Delta | Widely adopted open formats |
| BI | Metabase, Superset, Power BI, Looker | Metabase | Simple, open source |
| Data quality | dbt tests, Great Expectations, Soda | dbt tests | Built into your models |

---

## Best Free Courses

| Course | Provider | Covers |
|---|---|---|
| [Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp) | DataTalksClub | Docker, Terraform, orchestration, BigQuery, dbt, Spark, Kafka, final project |
| [dbt Fundamentals and other dbt Learn courses](https://learn.getdbt.com/) | dbt Labs | dbt |
| [Confluent Developer courses](https://developer.confluent.io/courses/) | Confluent | Kafka and streaming |
| [Databricks Academy free courses](https://www.databricks.com/learn/training/home) | Databricks | Spark, lakehouse (many free self-paced courses) |
| [Google Cloud Skills Boost](https://www.cloudskillsboost.google/) | Google | BigQuery and data on GCP |
| [AWS Skill Builder](https://skillbuilder.aws/) | AWS | Data services on AWS |
| [Microsoft Learn data engineering paths](https://learn.microsoft.com/en-us/training/browse/?roles=data-engineer) | Microsoft | Fabric, Azure data services |
| [CMU 15-445/645 Database Systems](https://15445.courses.cs.cmu.edu/) | Carnegie Mellon | Database internals |
| [The Missing Semester](https://missing.csail.mit.edu/) | MIT | Tooling |
| [roadmap.sh Data Engineer roadmap](https://roadmap.sh/data-engineer) | roadmap.sh | Interactive topic map |

---

## Books: Free and Paid

### Legally free

| Book | Author | Link |
|---|---|---|
| Python for Data Analysis (3rd ed., open access) | Wes McKinney | [wesmckinney.com/book](https://wesmckinney.com/book/) |
| Select Star SQL | Zi Chong Kao | [selectstarsql.com](https://selectstarsql.com/) |
| Use The Index, Luke | Markus Winand | [use-the-index-luke.com](https://use-the-index-luke.com/) |
| The Linux Command Line | William Shotts | [linuxcommand.org/tlcl.php](https://linuxcommand.org/tlcl.php) |
| Pro Git | Scott Chacon and Ben Straub | [git-scm.com/book](https://git-scm.com/book/en/v2) |
| Site Reliability Engineering (useful for running data platforms) | Google | [sre.google/books](https://sre.google/books/) |

### Paid (worth buying)

| Book | Author | Best for |
|---|---|---|
| *Fundamentals of Data Engineering* (paid) | Joe Reis and Matt Housley | The big picture; the best first book |
| *Designing Data-Intensive Applications* (2nd ed., 2026) (paid) | Martin Kleppmann and Chris Riccomini | Distributed data systems; the most recommended deep book |
| *The Data Warehouse Toolkit* (3rd ed.) (paid) | Ralph Kimball and Margy Ross | Dimensional modeling |
| *Data Pipelines Pocket Reference* (paid) | James Densmore | Short practical guide |
| *Spark: The Definitive Guide* (paid) | Bill Chambers and Matei Zaharia | Spark |
| *Kafka: The Definitive Guide* (2nd ed.) (paid) | Gwen Shapira, Todd Palino, Rajini Sivaram, Krit Petty | Kafka |
| *Data Mesh* (paid) | Zhamak Dehghani | Organizational data architecture |
| *Streaming Systems* (paid) | Tyler Akidau, Slava Chernyak, Reuven Lax | Streaming theory |

---

## Free Datasets for Practice

| Dataset | Why it is good | Link |
|---|---|---|
| NYC Taxi and Limousine Commission trip records | Large, monthly Parquet files, realistic messiness | [nyc.gov TLC trip data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) |
| BigQuery public datasets | Query large datasets without loading anything | [cloud.google.com/bigquery/public-data](https://cloud.google.com/bigquery/public-data) |
| GitHub Archive | Event stream of public GitHub activity | [gharchive.org](https://www.gharchive.org/) |
| Open-Meteo | Weather API, no key needed | [open-meteo.com](https://open-meteo.com/) |
| Kaggle datasets | Huge variety | [kaggle.com/datasets](https://www.kaggle.com/datasets) |
| data.gov | US government open data | [data.gov](https://data.gov/) |
| Wikimedia event streams | Real-time edit events for streaming practice | [stream.wikimedia.org](https://stream.wikimedia.org/?doc) |
| TPC-H (via DuckDB extension) | Standard benchmark schema at any scale | [DuckDB TPC-H extension](https://duckdb.org/docs/stable/core_extensions/tpch) |

---

## YouTube, Newsletters and Communities

| Resource | Type | Focus |
|---|---|---|
| [DataTalksClub](https://www.youtube.com/@DataTalksClub) | YouTube | Zoomcamp lectures and talks |
| [Seattle Data Guy](https://www.youtube.com/@SeattleDataGuy) | YouTube | Career advice and industry trends |
| [Data with Zach](https://www.youtube.com/@EcZachly_) | YouTube | Data engineering concepts and boot camp content |
| [Databricks](https://www.youtube.com/@Databricks) | YouTube | Data + AI Summit talks |
| [Data Engineering Weekly](https://www.dataengineeringweekly.com/) | Newsletter | Curated weekly articles |
| [Start Data Engineering](https://www.startdataengineering.com/) | Blog | Practical tutorials and project templates |
| [r/dataengineering](https://www.reddit.com/r/dataengineering/) | Community | Large, active discussion |
| [dbt Community Slack](https://www.getdbt.com/community/join-the-community) | Community | Analytics engineering |
| [DataTalksClub Slack](https://datatalks.club/slack.html) | Community | Zoomcamp support |

---

## 20 Portfolio Projects

**Beginner**

1. API to Parquet: scheduled Python script that ingests a public API and writes partitioned Parquet.
2. SQL analytics on NYC taxi data in DuckDB with a written report of ten findings.
3. PostgreSQL in Docker loaded by an idempotent Python loader (rerunning does not duplicate data).
4. Star schema for an e-commerce dataset with a Type 2 dimension.
5. A dbt project on a public dataset with staging, marts, tests and generated docs.

**Intermediate**

6. End-to-end batch pipeline: dlt + dbt + Airflow/Dagster + Metabase, all in Docker Compose.
7. Cloud version of the same pipeline on BigQuery or Snowflake, with Terraform.
8. Incremental models and backfills: process late-arriving data correctly.
9. Change data capture from PostgreSQL to a warehouse using Debezium and Kafka.
10. Data quality monitoring: tests plus alerts to Slack/email when freshness or volume checks fail.
11. Web scraping pipeline (respecting robots.txt and terms) with deduplication and history.
12. Spark job processing a year of data into partitioned Iceberg or Delta tables.

**Advanced**

13. Real-time dashboard: Kafka/Redpanda -> Flink or Spark Structured Streaming -> database -> live dashboard.
14. Lakehouse on object storage with Iceberg tables queried by DuckDB, Trino or Spark.
15. Data platform with CI/CD: dbt slim CI on pull requests, dev/prod environments.
16. Cost-optimization case study: measure and reduce warehouse cost for a workload, with before/after numbers.
17. Lineage and catalog with OpenLineage and DataHub or OpenMetadata.
18. Document pipeline for an LLM app: ingest PDFs/web pages, chunk, embed and load into a vector store with refresh logic.
19. Data contract enforcement between a producer service and your pipeline.
20. Contribute a fix or feature to an open-source data tool (dlt, dbt packages, Airflow providers, DuckDB extensions).

For each: README with an architecture diagram, how to run it, design decisions, trade-offs and what you would do differently at larger scale.

---

## Certifications

Certifications are less important than projects in data engineering, but can help with cloud-heavy employers. All exams are **paid**.

| Certification | Vendor | Notes |
|---|---|---|
| [AWS Certified Data Engineer - Associate](https://aws.amazon.com/certification/certified-data-engineer-associate/) | AWS | AWS data services |
| [Google Cloud Professional Data Engineer](https://cloud.google.com/learn/certification/data-engineer) | Google | BigQuery, Dataflow, design |
| [Microsoft Fabric Data Engineer Associate (DP-700)](https://learn.microsoft.com/en-us/credentials/certifications/fabric-data-engineer-associate/) | Microsoft | Fabric-based data engineering |
| [Databricks Certified Data Engineer Associate](https://www.databricks.com/learn/certification/data-engineer-associate) | Databricks | Spark and lakehouse |
| [SnowPro Core](https://learn.snowflake.com/en/certifications/) | Snowflake | Snowflake fundamentals |
| [dbt Certification](https://www.getdbt.com/dbt-certification) | dbt Labs | Analytics engineering with dbt |

---

## Careers and Interviews

**Entry routes:** data analyst -> analytics engineer -> data engineer is the most common path. Software engineers often move directly into data engineering. Junior data engineer roles exist but are fewer than mid-level ones, so an adjacent role first is normal.

**Interview topics:**

- **SQL** (almost always): joins, window functions, deduplication, gaps and islands, top-N per group.
- **Python:** data manipulation, parsing, simple algorithms, API handling.
- **Data modeling:** design a schema for a business scenario; explain grain and SCDs.
- **Pipeline/system design:** design an ingestion and transformation system for a given volume and freshness; discuss idempotency, backfills, failures, cost.
- **Tool knowledge:** Spark internals (shuffles, partitions, skew), Airflow concepts, warehouse optimization.
- **Behavioral:** incidents you handled, trade-offs you made, working with stakeholders.

---

## Common Mistakes

1. **Learning tools before SQL and modeling.** Tools change; fundamentals do not.
2. **Starting with Spark and Kafka for small data.** Most companies' data fits in a warehouse or even DuckDB.
3. **Non-idempotent pipelines.** Every job should be safe to rerun.
4. **No tests or monitoring.** Silent bad data is worse than a failed job.
5. **Ignoring cost.** Unbounded queries and always-on clusters are expensive.
6. **Tutorial-only portfolios.** Change the dataset, add features, and explain your decisions.
7. **Poor documentation.** Data platforms live or die by whether others can understand them.

---

## Sample 9-Month Plan

About 10 hours a week, starting with basic computer skills.

| Month | Goals |
|---|---|
| 1 | SQLBolt, Select Star SQL, Mode tutorial; DuckDB on taxi data |
| 2 | Window functions, PostgreSQL Exercises, 30 interview SQL problems; Python basics |
| 3 | Python for data (APIs, files, pandas/Polars, pytest); Linux, Git, Docker |
| 4 | Data modeling (Kimball techniques), star schema project; start DE Zoomcamp self-paced |
| 5 | Ingestion (dlt), dbt Fundamentals, dbt project |
| 6 | Orchestration (Airflow or Dagster), end-to-end Docker Compose pipeline |
| 7 | Cloud warehouse (BigQuery or Snowflake) with Terraform; move pipeline to cloud |
| 8 | Spark basics and Kafka basics; one streaming mini-project |
| 9 | Data quality, CI/CD, portfolio polish, interview practice, applications |

---

## FAQ

**Can I become a data engineer without a degree?**
Yes. Many data engineers are self-taught or moved from analyst, IT or software roles. A strong portfolio and solid SQL, Python and modeling skills matter most.

**How long does it take to learn data engineering?**
Roughly 6-9 months to job-ready if you already know some SQL or programming, and 9-15 months from scratch, at about 10 hours a week.

**What should I learn first for data engineering?**
SQL. Then Python, then data modeling, then the tools (dbt, Airflow, a warehouse), then Spark and streaming.

**Is data engineering hard?**
It is broad rather than mathematically hard. The challenge is combining SQL, programming, systems thinking and attention to data quality.

**Do data engineers need to know machine learning?**
Not deeply. Understanding how ML and AI applications consume data (features, training sets, embeddings, retrieval) is increasingly valuable.

**Data engineering vs data science: which is better?**
Neither; they suit different people. Data engineering is closer to software engineering and infrastructure; data science is closer to statistics and experimentation. Entry-level data engineering roles are often less crowded than data science roles.

**Do I need Spark?**
For many roles, yes, at least the concepts. But many companies run everything in a cloud warehouse with dbt. Learn SQL and warehouse skills first.

**Which cloud should I learn for data engineering?**
Pick the one most common in job listings near you. AWS is the most common overall; BigQuery on Google Cloud is easiest to start with; Azure/Fabric is common in Microsoft-centric enterprises. Snowflake and Databricks span all three.

**What is an analytics engineer?**
A role between data analyst and data engineer focused on transforming raw data into clean, tested, documented models, usually with SQL and dbt. It is a common stepping stone into data engineering.

**Will AI replace data engineers?**
AI assistants already help write SQL, dbt models and pipeline code. The demand for people who design reliable data platforms, understand business context, and own data quality and cost remains, and AI applications themselves need well-engineered data.

**What is the Data Engineering Zoomcamp?**
A free course by DataTalksClub covering the modern data engineering toolset with homework and a final project. Materials are on GitHub and can be followed self-paced at any time; certificates require joining a live cohort.

---

## Where to Go Next

- Specialize: streaming, platform engineering, analytics engineering, ML/AI data infrastructure, or data governance.
- Read the engineering blogs of companies with large data platforms (Netflix, Uber, Airbnb, Spotify, LinkedIn).
- Contribute to open-source data tools.
- Related Ralpberry Labs guides:
  - [How to Master SQL](https://github.com/Ralpberry-Labs/how-to-master-sql)
  - [How to Learn Cloud Computing](https://github.com/Ralpberry-Labs/how-to-learn-cloud-computing)
  - [SQL Interview Questions](https://github.com/Ralpberry-Labs/sql-interview-questions)
  - [uv Python Tooling](https://github.com/Ralpberry-Labs/uv-python-tooling)

---

## Contributing

Pull requests are welcome.

- Update tool versions, course dates and broken links (cite the official source).
- Suggest free resources or datasets with a short reason they are useful.
- Mark paid resources as paid; only link legally free books.
- Keep explanations practical and beginner-friendly.

## License

Content is licensed under [CC BY 4.0](LICENSE).

If this helped you, a star helps others find it.

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
