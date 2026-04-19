# 🔄 ETL & Data Pipelines

---

## 1. Simple Explanation

ETL (Extract, Transform, Load) is the process of **moving data** from source systems to a destination, transforming it along the way. Data pipelines are the automated workflows that orchestrate this movement.

```
EXTRACT:    Pull data from sources (databases, APIs, files, streams)
TRANSFORM:  Clean, validate, enrich, aggregate, reshape
LOAD:       Write to destination (warehouse, lake, search index)
```

---

## 2. Real-World Analogy

**Oil refinery**: Crude oil (raw data) is extracted from wells (databases, APIs), refined through multiple stages (transformation — cleaning, separating), and the final products (gasoline, jet fuel) are loaded into storage tanks (data warehouse). The pipeline connecting everything runs 24/7 with monitoring.

---

## 3. Technical Deep Dive

### ETL vs ELT

```
ETL (Traditional):
  Extract → Transform (compute cluster) → Load (warehouse)
  Transform happens BEFORE loading
  Used when: warehouse compute is expensive (on-prem)

ELT (Modern):
  Extract → Load (warehouse) → Transform (in warehouse SQL)
  Transform happens AFTER loading
  Used when: warehouse is elastic (BigQuery, Snowflake, Redshift)
  ✅ Simpler pipeline, raw data preserved
  ✅ Re-transform without re-extracting
```

### Pipeline Patterns

```
BATCH PROCESSING:
  Process data in scheduled intervals (hourly, daily)
  ✅ Simple, efficient for large volumes
  ❌ Latency = batch interval (up to hours)
  Tools: Apache Spark, dbt, Airflow

MICRO-BATCH:
  Small batches every 1-5 minutes
  Balance between batch efficiency and near-real-time
  Tools: Spark Structured Streaming

STREAMING:
  Process each event as it arrives
  ✅ Real-time (sub-second latency)
  ❌ Complex error handling, exactly-once is hard
  Tools: Apache Kafka Streams, Apache Flink

PIPELINE ORCHESTRATION:
  DAG (Directed Acyclic Graph) of tasks
  Each task: extract/transform/load step
  Handles: dependencies, retries, backfills
  Tools: Apache Airflow, Dagster, Prefect
```

### Data Quality Checks

```
Every pipeline should validate data:
  Schema: does the data match expected types/columns?
  Completeness: any missing required fields?
  Freshness: is the data from the expected time window?
  Volume: did we get roughly the expected row count?
  Uniqueness: any duplicate records?
  Range: are values within expected bounds?

If checks fail → alert + quarantine bad data
NEVER load unvalidated data into production warehouse
```

---

## 4. Real Systems

| Company | Pipeline Stack |
|---------|---------------|
| **Netflix** | Spark + Airflow, processing petabytes of viewing data daily |
| **Uber** | Apache Hudi for incremental processing, Spark for batch |
| **Airbnb** | Created Apache Airflow for pipeline orchestration |
| **Spotify** | Luigi (custom orchestrator) → migrated to Cloud Dataflow |
| **dbt Labs** | dbt — transform in the warehouse with SQL, widely adopted |

---

## 5. Practical Code

```python
# Apache Airflow DAG example
from airflow import DAG
from airflow.operators.python import PythonOperator
from datetime import datetime

def extract():
    # Pull data from source
    data = db.query("SELECT * FROM orders WHERE date = '{{ ds }}'")
    save_to_staging(data)

def transform():
    # Clean and aggregate
    data = read_staging()
    data = data.dropna(subset=['order_id', 'amount'])
    data['amount'] = data['amount'].clip(lower=0)
    aggregated = data.groupby('product_id').agg({'amount': 'sum', 'order_id': 'count'})
    save_transformed(aggregated)

def validate():
    row_count = get_row_count('transformed_orders')
    if row_count < 1000:
        raise ValueError(f"Too few rows: {row_count}. Expected > 1000")

def load():
    copy_to_warehouse('transformed_orders', 'analytics.daily_sales')

with DAG('daily_sales_pipeline', schedule_interval='@daily',
         start_date=datetime(2024, 1, 1), catchup=False) as dag:

    extract_task = PythonOperator(task_id='extract', python_callable=extract)
    transform_task = PythonOperator(task_id='transform', python_callable=transform)
    validate_task = PythonOperator(task_id='validate', python_callable=validate)
    load_task = PythonOperator(task_id='load', python_callable=load)

    extract_task >> transform_task >> validate_task >> load_task
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| No data validation in pipeline | Bad data pollutes warehouse → wrong business decisions | Add quality checks after every transform stage |
| Not handling late-arriving data | Events arrive after batch window closes → data loss | Use watermarking or reprocess late data in next batch |
| No idempotency | Re-run after failure → duplicate data | Use UPSERT or partition overwrite (idempotent loads) |
| Monolithic pipeline | One failure breaks everything | Break into small, independent tasks with clear dependencies |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  ETL: transform before load (traditional)               │
│  ELT: load then transform in warehouse (modern)         │
│  Batch: hourly/daily, simple, latent                    │
│  Streaming: real-time, complex, sub-second              │
│  Orchestration: Airflow DAGs for task dependencies      │
│  Data quality: validate schema, completeness, volume    │
│  Idempotency: re-runs must be safe (no duplicates)      │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. When would you choose ETL over ELT? Give a concrete scenario.
2. Your daily pipeline produces 10% fewer rows than yesterday. How do you detect and handle this?
3. Why must data pipelines be idempotent? What happens with a non-idempotent pipeline during a retry?

---

## 9. Answer Key

1. **ETL over ELT**: when the source data contains PII that must be redacted BEFORE loading to the warehouse (compliance). Example: healthcare data — SSN, patient names must be masked/hashed during the Transform step, never stored raw in the warehouse. Also when the warehouse has limited compute (legacy on-prem systems).

2. **Detection**: automated volume check — compare today's row count vs rolling 7-day average. If deviation > 20% → alert. **Handling**: (a) Check source system — did upstream reduce output? (b) Check for pipeline errors — did extraction fail partway? (c) Quarantine today's data, use yesterday's until resolved. (d) If legitimate drop, update volume threshold.

3. **Idempotency**: A pipeline step that appends rows is NOT idempotent — if the step fails after writing 50% and retries, you get 150% of the data (duplicates). **Fix**: use partition overwrite (delete partition, rewrite entirely) or UPSERT (insert or update by primary key). Re-running an idempotent pipeline produces the same result as running it once.
