# Salting in PySpark
- Salting is a technique used to handle data skewness in Spark by distributing records with the same key across multiple partitions instead of allowing them to concentrate in a single partition.

## What is the problem?
- Partition 1 receives significantly more data.
- It requires more memory and processing time.
- Other tasks may finish much earlier.
- The large partition may cause an Out Of Memory (OOM) error.
- Overall query execution becomes slower.
- This is called Data Skewness.

## What is Salting?
- Salting solves this problem by adding an additional column called a salt column to the original data.
- The salt column contains randomly generated or deterministically assigned values.
- For example, we can generate salt values between 0 and 4.
```
from pyspark.sql.functions import floor, rand

df = df.withColumn(
    "salt",
    floor(rand() * 5)
)
```
- Now each record receives a salt value between 0 and 4.
- When Spark partitions data using both department_id and salt, these combinations can be distributed across different partitions.
- This helps distribute the workload.
