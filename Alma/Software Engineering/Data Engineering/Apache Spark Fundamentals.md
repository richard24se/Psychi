# Apache Spark Fundamentals ⚡

> Procesamiento de datos distribuido con Apache Spark.

---

## PySpark Básico

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F

spark = SparkSession.builder \
    .appName("MyApp") \
    .config("spark.sql.shuffle.partitions", "200") \
    .getOrCreate()

# Leer datos
df = spark.read.parquet("s3://bucket/data/")
df = spark.read.csv("data.csv", header=True, inferSchema=True)

# Transformaciones
result = (
    df.filter(F.col("age") > 18)
    .groupBy("country")
    .agg(
        F.count("*").alias("total"),
        F.avg("salary").alias("avg_salary"),
        F.max("salary").alias("max_salary"),
    )
    .orderBy(F.desc("total"))
)

result.show()
result.write.parquet("output/")
```

---

## Window Functions

```python
from pyspark.sql.window import Window

window = Window.partitionBy("department").orderBy(F.desc("salary"))

df_ranked = df.withColumn("rank", F.row_number().over(window))
top_earners = df_ranked.filter(F.col("rank") <= 3)
```

---

## Spark SQL

```python
df.createOrReplaceTempView("employees")
result = spark.sql("""
    SELECT department, AVG(salary) as avg_salary
    FROM employees
    WHERE hire_date >= '2024-01-01'
    GROUP BY department
    HAVING COUNT(*) > 10
""")
```

---

## Spark Streaming

```python
from pyspark.sql.streaming import StreamingQuery

stream = (
    spark.readStream
    .format("kafka")
    .option("kafka.bootstrap.servers", "localhost:9092")
    .option("subscribe", "events")
    .load()
    .selectExpr("CAST(value AS STRING)")
)

query = (
    stream.writeStream
    .outputMode("append")
    .format("parquet")
    .option("checkpointLocation", "/checkpoint")
    .start("output/")
)
```

---

## Conceptos Relacionados

- [[Apache Kafka Fundamentals]] - Kafka
- [[Apache Airflow]] - Orchestration
- [[GCP BigQuery]] - BigQuery
- [[Data Pipeline Patterns]] - Patterns

---

*"Spark: unified analytics engine for big data."*
