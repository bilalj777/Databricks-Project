# Databricks Movies Project

An end-to-end project on Databricks Free Edition. It starts with one CSV file of 37 Bollywood and Hollywood films and uses SQL, a Genie agent and PySpark to answer questions a business analyst or finance team might ask about movies and studios. Part 4 adds a second file of 100 shop orders, and Part 20 a third one of 20 company stocks.

From Part 22 on, it becomes a full data engineering project: an **online shop** with 183,378 sales, from raw files to tables that are ready for reports, in a pipeline that runs with one click.

The project is built in sections, and this page is updated as each one is added.

## How to read this project

| You want to | Start with |
|---|---|
| Practise SQL for interviews | [Part 1](docs/01_sql_queries.md) |
| Learn PySpark | [Part 3](docs/03_pyspark.md) |
| Understand how Spark works | [Part 9](docs/09_explain.md) to [Part 14](docs/14_coalesce.md) |
| See the online shop project | [The next section](#the-online-shop-project-at-a-glance), then [Part 22](docs/22_tech_architecture.md) |

Each page starts with its goal and its main question. Each step has a question, the code, an explanation and an answer.

## The online shop project at a glance

**Goal:** turn 97 raw CSV files into tables that the business team can use for reports.

```mermaid
flowchart LR
    R["97 raw CSV files"] --> B["Bronze<br/>as it arrived"] --> S["Silver<br/>cleaned"] --> G["Gold<br/>ready for reports"]
```

| Question | Answer | Part |
|---|---|---|
| How would a company build this? | In AWS with many services, or in Databricks in one place | [22](docs/22_tech_architecture.md) |
| Where do the code and tables go? | A Git folder, and a catalog with three schemas | [23](docs/23_setup.md) |
| What is in the files? | Sales, products, brands, categories, customers and dates | [24](docs/24_data_upload.md) |
| How do we load them? | One Bronze table for each kind of file | [25](docs/25_dimensions.md), [29](docs/29_fact.md) |
| How do we fix the mistakes? | One small change for each problem, in Silver | [27](docs/27_dim_silver.md), [29](docs/29_fact.md) |
| How do we make it ready for reports? | One fact table and three dimension tables, in Gold | [28](docs/28_dim_gold.md), [29](docs/29_fact.md) |
| How does it all run together? | A job with six tasks | [30](docs/30_jobs.md) |

**Does it work?** Yes. This is the job in Databricks, and its first run:

![Six tasks in the job ecommerce_pipeline](images/job_01_tasks.png)

![The run succeeded in 1 minute and 51 seconds](images/job_03_succeeded.png)

## Section 1: DataFrame basics

The foundations: asking questions of a table in SQL, then doing the same kind of work with DataFrames in PySpark, and reading and writing files.

| Part | What it covers | Status |
|---|---|---|
| 1. [SQL queries](docs/01_sql_queries.md) | 10 questions answered in SQL, from basic to advanced | Written |
| 2. [Genie agents](docs/02_genie_agent.md) | Asking questions in plain English, and checking the SQL behind the answers | Written |
| 3. [PySpark](docs/03_pyspark.md) | Working with the same data in a Python notebook | Written |
| 4. [Reading and writing CSV files](docs/04_read_write_csv.md) | Loading a second file, `orders.csv`, with PySpark and saving it as Parquet | Written |

## Section 2: Distributed computing, Spark, Databricks

How Spark spreads work across many computers, and what Databricks adds.

| Part | What it covers | Status |
|---|---|---|
| 5. [Self-hosted or managed Spark](docs/05_self_hosted_vs_managed_spark.md) | Running Spark yourself compared with using a service like Databricks | Written |

## Section 3: SQL and joins in Spark

Using SQL and PySpark together in a notebook, handling missing values, and joining tables.

| Part | What it covers | Status |
|---|---|---|
| 6. [SQL inside a notebook](docs/06_sql_in_notebooks.md) | Running the same query with `spark.sql` and with `%sql` | Written |
| 7. [A small dataset with missing values](docs/07_missing_values.md) | Building a DataFrame by hand, with some values missing, and querying it with SQL | Written |
| 8. [Joins](docs/08_joins.md) | Combining a customers table with an orders table: inner, left, full, semi and anti joins | Written |

## Section 4: Reading Spark plans with explain

Seeing how Spark plans to run a query before it runs it.

| Part | What it covers | Status |
|---|---|---|
| 9. [Reading a query plan](docs/09_explain.md) | How Spark turns a query into a plan, and what `explain()` prints for a simple filter, line by line | Written |

## Section 5: Spark Architecture

How Spark organises and runs the work behind a query.

| Part | What it covers | Status |
|---|---|---|
| 10. [How a Spark cluster is organised](docs/10_spark_cluster.md) | The driver, cluster manager and workers, and the full flow from code to result | Written |

## Section 6: Transformations vs actions and lazy evaluation

Which lines of code make Spark work, and which ones it only remembers.

| Part | What it covers | Status |
|---|---|---|
| 11. [What makes Spark start working](docs/11_transformations_actions.md) | Transformations, actions, and why lazy evaluation helps, including when a worker node fails | Written |

## Section 7: Narrow vs wide transformations

Which transformations make data move between machines, and why that matters for speed.

| Part | What it covers | Status |
|---|---|---|
| 12. [Narrow and wide transformations](docs/12_narrow_wide.md) | What the nodes do, how to spot a shuffle in a plan, and when to use `repartition` | Written |

## Section 8: Partitions and parallelism

How Spark splits data into pieces so that many workers can help at once.

| Part | What it covers | Status |
|---|---|---|
| 13. [Partitions and parallelism](docs/13_partitions.md) | What partitions are, what happens to them in a `groupBy`, organising them by studio, window functions, choosing partitions by hash or round robin, and writing them to files | Written |

## Section 9: Coalesce

Joining small partitions together, so that Spark writes fewer and larger files.

| Part | What it covers | Status |
|---|---|---|
| 14. [Coalesce](docs/14_coalesce.md) | What `coalesce` does, and when to use it instead of `repartition` | Written |

## Section 10: Managed vs external tables

Who looks after the data in a table, and what happens to it when the table is deleted.

| Part | What it covers | Status |
|---|---|---|
| 15. [Managed and external tables](docs/15_managed_external.md) | The difference between the two, and how to check a table with `DESCRIBE EXTENDED` | Written |

## Section 11: Medallion architecture

Improving raw data step by step until it is ready for reports.

| Part | What it covers | Status |
|---|---|---|
| 16. [Medallion architecture](docs/16_medallion.md) | What a lakehouse is, and the Bronze, Silver and Gold layers | Written |

## Section 12: Unity Catalog

How Databricks names, protects and keeps track of all the data.

| Part | What it covers | Status |
|---|---|---|
| 17. [Unity Catalog](docs/17_unity_catalog.md) | The three-level name, what Unity Catalog looks after, and its main benefits | Written |

## Section 13: ACID

How changes to a table stay safe.

| Part | What it covers | Status |
|---|---|---|
| 18. [ACID transactions](docs/18_acid.md) | The four ACID promises, shown with a money transfer between two accounts | Written |

## Section 14: Time travel

How to read an earlier version of a table, or go back to it.

| Part | What it covers | Status |
|---|---|---|
| 19. [Time travel](docs/19_time_travel.md) | How Delta keeps old versions, reading them by number or by time, and restoring one | Written |

## Section 15: S3 bucket

Working with a file stored outside Databricks, in AWS.

| Part | What it covers | Status |
|---|---|---|
| 20. [A CSV file in an S3 bucket](docs/20_s3_bucket.md) | What an S3 bucket is, connecting it to Databricks, turning a CSV file into a Bronze Delta table, changing a row, reading the old value with time travel, and the files behind it | Written |

## Section 16: Delta Lake

The storage layer behind the tables in this project.

| Part | What it covers | Status |
|---|---|---|
| 21. [Delta Lake](docs/21_delta_lake.md) | What Delta Lake is, what it is made of, and the three problems it solves | Written |

## Section 17: Intro and tech architecture

The start of an end-to-end project for an online shop: how it was built with AWS services, and how to do the same in Databricks.

| Part | What it covers | Status |
|---|---|---|
| 22. [Intro and tech architecture](docs/22_tech_architecture.md) | The old AWS setup, its problems, the new setup with Databricks, and reading the first file from a volume | Written |
| 23. [Project setup](docs/23_setup.md) | A Git folder for the code, and a catalog with Bronze, Silver and Gold schemas for the shop's tables | Written |

## Section 18: Data understanding and upload

Getting the shop's raw files into Databricks, and finding out what is in them.

| Part | What it covers | Status |
|---|---|---|
| 24. [Data understanding and upload](docs/24_data_upload.md) | Uploading 97 files to a volume, the six tables, how they connect, and the problems in the data | Written |

## Section 19: Dimension data processing

Turning the raw files that describe the sales into clean tables.

| Part | What it covers | Status |
|---|---|---|
| 25. [Dimension data processing](docs/25_dimensions.md) | Bronze: brands, categories, products, customers and dates, from raw files to Delta tables | Written |
| 27. [Dimension tables, Silver](docs/27_dim_silver.md) | Cleaning the Bronze tables: brands, categories, products, customers and dates | Written |
| 28. [Silver to Gold, building BI ready tables](docs/28_dim_gold.md) | Three tables ready for reports: products with names, customers with regions, and a calendar | Written |

## Section 20: DevOps, Git and GitHub

Saving every version of the code, and keeping a copy online.

| Part | What it covers | Status |
|---|---|---|
| 26. [DevOps with Git and GitHub](docs/26_devops_git.md) | Why to use Git, commit and push from Databricks, and reading what a commit changed | Written |

## Section 21: Fact data processing

Bringing the sales through Bronze, Silver and Gold, and converting them to one currency.

| Part | What it covers | Status |
|---|---|---|
| 29. [Fact data processing](docs/29_fact.md) | 92 daily files of sales, cleaned, with amounts in rupees, and joined to the dimension tables | Written |

## Section 22: Jobs and pipelines

Running all the notebooks of the shop project with one click.

| Part | What it covers | Status |
|---|---|---|
| 30. [The pipeline as a job](docs/30_jobs.md) | Six notebooks in the right order, the first run, and ways to start it automatically | In progress |

## What the data shows so far

- **Highest-rated studio:** Universal Pictures averages 8.57 across 3 films, the best of any studio with at least 2 films.
- **Hit rate:** 75% of rated Bollywood films score 8 or more on IMDb, against 60% of Hollywood films.
- **Biggest earners:** K.G.F: Chapter 2 brings in 15.4% of all INR revenue in the data, and Avatar 15.3% of all USD revenue.
- **Marvel's peak:** revenue rises with each film from Thor: The Dark World (2013) to Avengers: Endgame (2019), then drops by $1,843 million with the next film in the data.

These describe the 37 films in the file, not the film industry as a whole.

For the online shop, from 1 August to 31 October 2025:

- **Total sales:** about 3.41 billion rupees, including tax, from 104,756 orders.
- **Biggest category:** Electronics brings in about 76% of the sales. Home & Kitchen has more orders, but cheaper products.

These numbers come from [Part 29](docs/29_fact.md), with fixed exchange rates.

## The data

This section covers the movies file. The orders file, [`data/orders.csv`](data/orders.csv), is described in [Part 4](docs/04_read_write_csv.md#the-data), and the stocks file, [`data/company_stocks.csv`](data/company_stocks.csv), in [Part 20](docs/20_s3_bucket.md#the-data).

[`data/movies.csv`](data/movies.csv) has one row per film: 17 Bollywood and 20 Hollywood, released between 1946 and 2022.

| Column | Meaning |
|---|---|
| `title` | Film name |
| `industry` | Bollywood or Hollywood |
| `release_year` | Year of release |
| `imdb_rating` | IMDb score out of 10 |
| `studio` | Studio that made the film |
| `budget`, `revenue` | Amounts, in the row's own `unit` and `currency` |
| `unit` | Thousands, Millions or Billions |
| `currency` | INR or USD |
| `language` | Main language of the film |

### Problems found in the data

| Problem | Where | What was done |
|---|---|---|
| Amounts use different units | 29 rows in Millions, 7 in Billions, 1 in Thousands | Converted to millions in the `movies_clean` view |
| Extra spaces in text | 4 titles, and the studio for Gladiator | Removed with `TRIM` |
| Missing studio | Parasite, Bajirao Mastani, Taare Zameen Par | Left empty, and filtered out where it matters |
| Missing rating | Sanju | Left empty. `AVG` and `COUNT(imdb_rating)` skip it |
| Two currencies | 17 films in INR, 20 in USD | Kept separate, because the file has no exchange rate |

## How it fits together

| Name in Databricks | Type | Purpose |
|---|---|---|
| `movies` | Table | The uploaded CSV, never edited |
| `movies_practice` | Table | A copy that is safe to edit |
| `movies_clean` | View | Reads `movies_practice`, with spaces trimmed and money in millions |
| `raw_data` | Volume | Holds `orders.csv` and its Parquet copy, `orders`, for Part 4 |
| `repartition_demo` | Volume | Holds the folders `repartition_6` from Part 13 and `coalesce_2` from Part 14 |
| `company_stocks` | Volume | Holds `company_stocks.csv` for Part 22 |

All of these are in `workspace.default`. The online shop project has its own catalog, `ecommerce` (see [Part 23](docs/23_setup.md)). Because `movies_clean` is a view, any change to `movies_practice` shows up in it automatically.

The tables of the online shop, in `ecommerce`:

| Data | Bronze | Silver | Gold |
|---|---|---|---|
| Sales | `brz_order_items` | `slv_order_items` | `gld_fact_order_items` |
| Products | `brz_product` | `slv_products` | `gld_dim_products` |
| Brands | `brz_brands` | `slv_brands` | In `gld_dim_products` |
| Categories | `brz_category` | `slv_category` | In `gld_dim_products` |
| Customers | `brz_customers` | `slv_customers` | `gld_dim_customers` |
| Dates | `brz_date` | `slv_calendar` | `gld_dim_date` |

## Run it yourself

1. Sign in to Databricks Free Edition.
2. Upload `data/movies.csv` as a table named `movies` in `workspace.default`.
3. In the SQL Editor, run [`sql/00_setup.sql`](sql/00_setup.sql).
4. Open one of the query files. Highlight a query and press Ctrl + Enter to run only that one.
5. Rerun the setup after queries 3, 9 and 10, which change the data.
6. For Part 2, follow the steps in [the Genie page](docs/02_genie_agent.md).
7. For Part 3, import [`notebooks/03_pyspark.py`](notebooks/03_pyspark.py) into your Databricks workspace. It opens as a notebook.
8. For Part 4, create a volume named `raw_data` in `workspace.default` and upload `data/orders.csv` to it. Then import [`notebooks/04_read_write_csv.py`](notebooks/04_read_write_csv.py).
9. For Parts 6 to 8, import [`notebooks/06_sql_in_notebooks.py`](notebooks/06_sql_in_notebooks.py), [`notebooks/07_missing_values.py`](notebooks/07_missing_values.py) and [`notebooks/08_joins.py`](notebooks/08_joins.py). Part 6 needs the `movies` table. Parts 7 and 8 need no files.
10. For Parts 9 and 11 to 15, import [`notebooks/09_explain.py`](notebooks/09_explain.py), [`notebooks/11_transformations_actions.py`](notebooks/11_transformations_actions.py), [`notebooks/12_narrow_wide.py`](notebooks/12_narrow_wide.py), [`notebooks/13_partitions.py`](notebooks/13_partitions.py), [`notebooks/14_coalesce.py`](notebooks/14_coalesce.py) and [`notebooks/15_managed_external.py`](notebooks/15_managed_external.py). They all need the `movies` table. For step 6 of Part 13, and for Part 14, also create a volume named `repartition_demo` in `workspace.default`.
11. For Part 18, open [`sql/04_acid.sql`](sql/04_acid.sql) in the SQL Editor and run it step by step. It creates its own table, `accounts`.
12. For Part 19, open [`sql/05_time_travel.sql`](sql/05_time_travel.sql) and run it step by step. It creates its own table, `customers_history`.
13. For Part 20, upload `data/company_stocks.csv` to your own S3 bucket and connect the bucket as an external location. Then put your bucket name in [`sql/06_s3_bronze.sql`](sql/06_s3_bronze.sql) and run it.
14. For Part 22, create a volume named `company_stocks` in `workspace.default` and upload `data/company_stocks.csv` to it. Then import [`notebooks/22_tech_architecture.py`](notebooks/22_tech_architecture.py).
15. For Part 23, import [`notebooks/23_setup.py`](notebooks/23_setup.py). It creates the catalog `ecommerce` and its schemas `bronze`, `silver` and `gold`.
16. For Part 24, create the schema `source_data` and the volume `raw` in `ecommerce`, and upload the raw files. They are not in this repository.
17. For Part 25, import [`notebooks/25_dim_bronze.py`](notebooks/25_dim_bronze.py). It needs the files from Part 24.
18. For Part 27, import [`notebooks/27_dim_silver.py`](notebooks/27_dim_silver.py) and run it after the notebook of Part 25.
19. For Part 28, import [`notebooks/28_dim_gold.py`](notebooks/28_dim_gold.py) and run it after the notebook of Part 27.
20. For Part 29, import [`notebooks/29_fact_bronze.py`](notebooks/29_fact_bronze.py), [`notebooks/29_fact_silver.py`](notebooks/29_fact_silver.py) and [`notebooks/29_fact_gold.py`](notebooks/29_fact_gold.py), and run them in this order.
21. For Part 30, create a job in **Jobs & Pipelines** with these notebooks as tasks.

## Files

```
├── README.md
├── data/
│   ├── company_stocks.csv     used in Parts 20 and 22
│   ├── movies.csv
│   └── orders.csv             used in Part 4
├── docs/
│   ├── 01_sql_queries.md      Part 1: explanations and results
│   ├── 02_genie_agent.md      Part 2
│   ├── 03_pyspark.md          Part 3
│   ├── 04_read_write_csv.md   Part 4
│   ├── 05_self_hosted_vs_managed_spark.md   Part 5
│   ├── 06_sql_in_notebooks.md   Part 6
│   ├── 07_missing_values.md   Part 7
│   ├── 08_joins.md            Part 8
│   ├── 09_explain.md          Part 9
│   ├── 10_spark_cluster.md    Part 10
│   ├── 11_transformations_actions.md   Part 11
│   ├── 12_narrow_wide.md      Part 12
│   ├── 13_partitions.md       Part 13
│   ├── 14_coalesce.md         Part 14
│   ├── 15_managed_external.md   Part 15
│   ├── 16_medallion.md        Part 16
│   ├── 17_unity_catalog.md    Part 17
│   ├── 18_acid.md             Part 18
│   ├── 19_time_travel.md      Part 19
│   ├── 20_s3_bucket.md        Part 20
│   ├── 21_delta_lake.md       Part 21
│   ├── 22_tech_architecture.md   Part 22
│   ├── 23_setup.md            Part 23
│   ├── 24_data_upload.md      Part 24
│   ├── 25_dimensions.md       Part 25
│   ├── 26_devops_git.md       Part 26
│   ├── 27_dim_silver.md       Part 27
│   ├── 28_dim_gold.md         Part 28
│   ├── 29_fact.md             Part 29
│   └── 30_jobs.md             Part 30
├── images/                    screenshots from Databricks
│   ├── query_02_result.png ... query_10_result.png
│   ├── pyspark_01_load.png, pyspark_09_profit.png
│   ├── csv_01_read.png, csv_04_schema.png
│   ├── missing_01_create.png
│   ├── joins_01_customers.png, joins_01_orders.png
│   ├── tables_01_describe.png
│   ├── devops_01_github.png, devops_02_diff.png
│   ├── dim_01_brz_brands.png, dim_02_brz_category.png
│   ├── silver_01_extra_columns.png, silver_02_category.png, silver_03_product_columns.png, silver_04_date.png, silver_05_labels_twice.png
│   ├── gold_01_products_view.png, gold_02_date.png
│   ├── fact_01_silver.png, fact_02_gold.png
│   ├── job_01_tasks.png, job_02_runs.png, job_03_succeeded.png
│   ├── upload_01_volume.png
│   └── partitions_01_avg_revenue.png, partitions_03_ranked.png, partitions_04_hash.png, partitions_06_files.png
├── notebooks/
│   ├── 03_pyspark.py          Databricks notebook for Part 3
│   ├── 04_read_write_csv.py   Databricks notebook for Part 4
│   ├── 06_sql_in_notebooks.py   Databricks notebook for Part 6
│   ├── 07_missing_values.py   Databricks notebook for Part 7
│   ├── 08_joins.py            Databricks notebook for Part 8
│   ├── 09_explain.py          Databricks notebook for Part 9
│   ├── 11_transformations_actions.py   Databricks notebook for Part 11
│   ├── 12_narrow_wide.py      Databricks notebook for Part 12
│   ├── 13_partitions.py       Databricks notebook for Part 13
│   ├── 14_coalesce.py         Databricks notebook for Part 14
│   ├── 15_managed_external.py   Databricks notebook for Part 15
│   ├── 22_tech_architecture.py   Databricks notebook for Part 22
│   ├── 23_setup.py            Databricks notebook for Part 23
│   ├── 25_dim_bronze.py       Databricks notebook for Part 25
│   ├── 27_dim_silver.py       Databricks notebook for Part 27
│   ├── 28_dim_gold.py         Databricks notebook for Part 28
│   └── 29_fact_bronze.py, 29_fact_silver.py, 29_fact_gold.py   Databricks notebooks for Part 29
└── sql/
    ├── 00_setup.sql
    ├── 01_basic.sql           queries 1-3
    ├── 02_intermediate.sql    queries 4-6
    ├── 03_advanced.sql        queries 7-10
    ├── 04_acid.sql            Part 18
    ├── 05_time_travel.sql     Part 19
    └── 06_s3_bronze.sql       Part 20
```

## Testing status

| What | Run in Databricks |
|---|---|
| Part 1: queries 2, 3, 5, 6 and 7 | Yes, matches the expected result |
| Part 1: queries 4, 8, 9 and 10 | Yes, but on changed data, so the numbers differ |
| Part 1: query 1 | Not yet |
| Part 1: time travel commands in query 10 | Not yet |
| Part 2: Genie | Yes, its SQL matched Part 1 |
| Part 3: steps 1 and 9 | Yes, 37 rows each |
| Part 3: steps 2 to 8, and 10 | Yes, results shown as tables or text |
| Part 4: step 1 | Yes, 101 rows, because the header line is counted |
| Part 4: step 4 | Yes, all columns are text because the schema is not applied yet |
| Part 4: steps 2, 3 and 5 | Yes, results shown as tables or text |
| Part 6: steps 1 and 2 | Yes, results shown as tables or text |
| Part 7: step 1 | Yes, 9 rows |
| Part 7: steps 2 and 3 | Yes, results shown as tables or text |
| Part 8: step 1 | Yes, 5 customers and 8 orders |
| Part 8: steps 2 to 8 | Yes, results shown as tables or text |
| Part 9: step 1 | Yes, with the plan Databricks printed |
| Part 9: step 2 | Yes, with a plan from open-source Spark shown |
| Part 11: step 1 | Yes, results shown as tables or text |
| Part 12: step 1 | Yes, with the plan Databricks printed |
| Part 13: step 1 | Yes, the 13 rows in the screenshot match |
| Part 13: step 2 | Not yet |
| Part 13: step 3 | `ranked`: yes, the 14 rows in the screenshot match. `cache()`: not yet |
| Part 13: step 4 | Yes, the 15 rows in the screenshot match |
| Part 13: step 5 | Yes, with the plans Databricks printed |
| Part 13: step 6 | Yes, 6 data files, as expected |
| Part 14: step 1 | Not yet |
| Part 15: step 1 | Yes, `movies` is a managed table with 37 rows |
| Part 18: steps 1 to 3 | Not yet |
| Part 19: steps 1 to 3 | Not yet |
| Part 20: steps 2 to 6 | Not confirmed yet, the steps follow a video course |
| Part 22: steps 1 and 2 | Not confirmed yet |
| Part 23: steps 1, 2, 3 and 5 | Yes |
| Part 23: steps 4 and 6 | Not confirmed yet |
| Part 24: steps 1 and 2 | Yes, 97 files uploaded |
| Part 25: steps 1 to 4, 6 and 8 | Yes, `brz_brands` and `brz_category` are in the `bronze` schema |
| Part 25: step 5, and the row count in step 7 | Not confirmed yet |
| Part 25: steps 10 and 11 | Yes |
| Part 25: step 9 | Yes, 50,000 rows, but with five extra columns |
| Part 26: steps 1 to 3 | Yes |
| Part 27: steps 1 to 5 | Yes, but the saved table has extra empty columns |
| Part 27: steps 6 to 24 | Yes |
| Part 28: steps 1 to 3 | Yes |
| Part 28: step 4 | Yes, the job ran this notebook without an error. The row count is not shown yet |
| Part 28: steps 5 to 11 | Yes, but 9,143 customers in the United States get the region "Other" |
| Part 29: steps 1 to 13 | Yes, the row counts and totals are from our own run |
| Part 30: steps 1 and 2 | Yes, the job succeeded on 2 January 2027 |
| Part 30: step 3 | Not shown yet |

"Changed data" means the setup was not rerun after query 3, so the table had 35 films instead of 37. Race 3 and Sanju had been deleted. [Part 1](docs/01_sql_queries.md) explains the difference under each query.

The full result tables in Part 1 come from running the queries on this CSV in DuckDB, a database with similar SQL. Query 5b uses Databricks-only functions, so its result comes from Databricks. The outputs for steps 2 to 8 and step 10 in Part 3, steps 2, 3 and 5 in Part 4, Part 6, steps 2 and 3 in Part 7, steps 2 to 8 in Part 8, the film tables and the step 2 plan in Part 9, the count in Part 11, the averages in Part 12, and the full tables, step 2, the shuffle counts, the partition sizes and the films per file in Part 13, the numbers in Part 14, the example table in Part 16, the result of step 3 in Part 20, the result of step 2 in Part 22 and the results in Parts 25, 27, 28 and 29 come from running the same code in open-source Spark. The results in Part 18 and the counts in Part 24 come from DuckDB, and those in Part 19, steps 4 and 5 of Part 20, and Part 21 from small Delta tables outside Databricks.
