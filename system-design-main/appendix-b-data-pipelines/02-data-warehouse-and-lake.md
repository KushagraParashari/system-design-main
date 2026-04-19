# 🏢 Data Warehouse & Data Lake

---

## 1. Simple Explanation

A **data warehouse** stores structured, processed data optimized for analytical queries. A **data lake** stores raw data in any format (structured, semi-structured, unstructured) for flexible future processing.

```
Data Warehouse:                  Data Lake:
  Structured (tables, schemas)    Any format (JSON, CSV, Parquet, images)
  Schema-on-write (define first)  Schema-on-read (define when querying)
  Processed/clean data            Raw data (transform later)
  Fast queries (columnar)         Cheap storage (object store)
  SQL-native                      SQL + code (Spark, Python)
```

---

## 2. Real-World Analogy

**Warehouse** = organized library. Books are cataloged, shelved by category, and indexed. Finding a specific book is fast. **Data Lake** = a storage unit. Everything is dumped in boxes. It's cheap to store, but finding something specific requires digging through boxes. A well-organized lake with a catalog is called a **lakehouse**.

---

## 3. Technical Deep Dive

### Data Warehouse Architecture

```
STAR SCHEMA:
  ┌────────────┐
  │ dim_product│
  └─────┬──────┘
        │
  ┌─────▼──────────┐     ┌────────────┐
  │  fact_sales     │────→│ dim_date   │
  │  (measurements) │     └────────────┘
  └─────┬──────────┘
        │
  ┌─────▼──────┐
  │ dim_store  │
  └────────────┘

  fact table: order_id, product_id, store_id, date_id, amount, quantity
  dimension tables: product details, store details, date attributes

COLUMNAR STORAGE:
  Row storage:    [id,name,age] [id,name,age] [id,name,age]
  Column storage: [id,id,id] [name,name,name] [age,age,age]
  
  Query: SELECT AVG(age) FROM users
  Row: must read ALL columns to get age → wasteful I/O
  Column: reads only the age column → 10-100x faster for analytics
```

### Data Lake Architecture

```
┌────────────────────────────────────────────┐
│  Raw Zone        │  Processed Zone         │
│  (landing area)  │  (cleaned, validated)   │
│  S3://lake/raw/  │  S3://lake/processed/   │
├──────────────────┼────────────────────────│
│  Conformed Zone  │  Serving Zone           │
│  (business model)│  (analytics-ready)      │
│  S3://lake/model/│  S3://lake/serve/       │
└────────────────────────────────────────────┘

STORAGE FORMAT:
  CSV/JSON: human-readable, slow for analytics
  Parquet: columnar, compressed, fast for analytics
  ORC: similar to Parquet (Hive ecosystem)
  Delta/Iceberg: add ACID transactions to Parquet
```

### Lakehouse (Modern Convergence)

```
Lakehouse = Data Lake + Data Warehouse benefits

  ✓ Raw data stored cheaply (object store like S3)
  ✓ ACID transactions (Delta Lake, Apache Iceberg)
  ✓ Schema enforcement + evolution
  ✓ SQL query performance (via Parquet + metadata layer)
  ✓ Time travel (query data as of yesterday)

Tools: Databricks (Delta Lake), Apache Iceberg, Apache Hudi
```

---

## 4. Real Systems

| Company | Approach |
|---------|----------|
| **Netflix** | S3 data lake + Apache Iceberg for query performance |
| **Uber** | Apache Hudi on S3 for streaming data lake |
| **Airbnb** | Presto/Trino queries on S3 data lake |
| **Snowflake** | Cloud warehouse, separation of storage and compute |
| **Databricks** | Lakehouse architecture with Delta Lake |

---

## 5. Practical Code

```sql
-- Star schema query (data warehouse)
SELECT p.category, d.month, s.region,
       SUM(f.amount) as revenue,
       COUNT(DISTINCT f.customer_id) as unique_customers
FROM fact_sales f
JOIN dim_product p ON f.product_id = p.id
JOIN dim_date d ON f.date_id = d.id
JOIN dim_store s ON f.store_id = s.id
WHERE d.year = 2024 AND p.category = 'Electronics'
GROUP BY p.category, d.month, s.region
ORDER BY revenue DESC;

-- Delta Lake time travel (lakehouse)
-- Read data as it was yesterday
SELECT * FROM sales_data TIMESTAMP AS OF '2024-01-14'

-- Read a specific version
SELECT * FROM sales_data VERSION AS OF 42
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Dumping data into lake with no organization | Data swamp — nobody can find or trust anything | Zone the lake: raw → processed → serving |
| Using row storage for analytics | Full table scans read every column → extremely slow | Use columnar (Parquet/ORC) for analytical workloads |
| No data catalog | "What tables exist? What does column X mean?" | Use tools like AWS Glue Catalog, Apache Atlas |
| One giant fact table | Queries become impossibly slow | Partition by date, cluster by frequently filtered columns |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  Warehouse: structured, fast queries, schema-on-write   │
│  Lake: any format, cheap storage, schema-on-read        │
│  Lakehouse: lake storage + warehouse features (ACID)    │
│  Columnar storage (Parquet): 10-100x faster for analytics│
│  Star schema: fact tables + dimension tables             │
│  Zone your lake: raw → processed → serving              │
│  Delta/Iceberg: ACID + time travel on data lake         │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. When would you choose a data lake over a data warehouse?
2. Why is Parquet format 10-100x faster than CSV for analytical queries?
3. What is a data lakehouse and why is the industry converging on it?

---

## 9. Answer Key

1. **Data lake when**: (a) Data is unstructured or semi-structured (logs, images, JSON). (b) Schema is unknown or evolving (explore data first, define schema later). (c) Storage cost is primary concern (S3 is 10x cheaper than warehouse storage). (d) You need to process with code, not just SQL (ML training, complex transforms). **Warehouse when**: schema is known, fast SQL queries needed, business users query directly.

2. **Parquet speed**: (a) Columnar — `SELECT AVG(age)` reads only the age column (1/50th of data vs reading all 50 columns in CSV). (b) Compressed — similar values in a column compress extremely well. (c) Predicate pushdown — `WHERE year = 2024` skips entire row groups without reading them. (d) Min/max statistics per chunk — query engine knows "this chunk has years 2020-2022, skip it."

3. **Lakehouse convergence**: Warehouses (Snowflake) are expensive for storage. Lakes (S3) are cheap but lack ACID, schema enforcement, and fast queries. Lakehouse gives both: cheap object storage (S3) + ACID transactions + schema enforcement + SQL performance via metadata layers (Delta Lake, Iceberg). Companies avoid maintaining two separate systems (lake + warehouse) — one lakehouse serves both raw storage and fast analytics.
