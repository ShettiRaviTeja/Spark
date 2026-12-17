# Adaptive Query Execution
- Adaptive Query Execution (AQE) is a Spark SQL optimization feature that improves query execution by using actual runtime statistics to optimize the execution plan while the query is running.

## Why do we need AQE?
- Before executing a query, Spark creates an execution plan using the statistics available at planning time.
- However, sometimes the estimated statistics are different from the actual data.
- AQE allows Spark to reconsider and optimize the execution plan using actual runtime statistics.
- Without AQE, Spark generally follows the original physical plan, apart from other runtime mechanisms.

## Important Features of AQE
### A. Dynamically Coalesce Shuffle Partitions
- Suppose we have:
```
df.groupBy("department").count()
```
- A groupBy() operation causes a shuffle.
- Assume we configure:
```
spark.conf.get("spark.sql.shuffle.partitions", 200)
```
- Spark initially creates 200 shuffle partitions.
- Now imagine the actual shuffle output is only 100 MB.
- If Spark distributes that data across 200 partitions:
    - Average partition size = 0.5 MB.
    - There are 200 small partitions.
    - Spark has to schedule many small tasks.
    - Task scheduling overhead can become unnecessary.
 
#### How does AQE solve this?
- AQE examines the actual sizes of shuffle partitions at runtime.
- If it finds many small partitions, it can combine them into fewer, larger partitions.
- Important: AQE coalesces small shuffle partitions. It does not simply combine every type of partition in Spark.
### Configuration
```
spark.conf.set(
    "spark.sql.adaptive.coalescePartitions.enabled",
    "true"
)
```

### Optimizing Join Strategy During Runtime
Imagine we have two DataFrames:
    - Employees: 10 GB
    - Departments: initially estimated to be 500 MB.
- Spark initially decides to use Sort Merge Join because both sides appear relatively large.
- During execution, Spark discovers that the actual Departments data is only 5 MB.
- A Broadcast Hash Join would be more efficient.
#### How does AQE optimize it?
1. Spark initially creates a Sort Merge Join plan.
2. Spark executes the stages that produce the join inputs.
3. Spark collects actual runtime statistics.
4. Spark discovers that Departments is small enough to broadcast.
5. Spark can change the join strategy to Broadcast Hash Join.
6. The remaining execution uses the optimized strategy.
- This is called runtime join strategy optimization.

### Configuration:
```
spark.conf.set(
    "spark.sql.adaptive.autoBroadcastJoinThreshold",
    "10MB"
)
```
- Important: AQE cannot guarantee that every Sort Merge Join will become a Broadcast Hash Join. The conversion depends on runtime statistics, join type, available memory, hints and other conditions.


### Optimizing Data Skewness
- If one partition is relatively higher than the other partitions and total execution will become slow because of that large partition.
- This is called Data Skew problem.
#### How does AQE solve it?
- AQE has a feature called Skew Join Optimization.
- It identifies unusually large shuffle partitions and can split them into smaller partitions for parallel processing.
- Important: AQE's built-in skew optimization primarily applies to sort-merge joins and certain shuffled hash joins. It does not automatically solve every skew problem, such as all skewed aggregations.
### Configuration
```
spark.conf.set(
    "spark.sql.adaptive.skewJoin.enabled",
    "true"
)
```

## How to enable AQE
- The main configuration is:
```
spark.conf.set(
    "spark.sql.adaptive.enabled",
    "true"
)
```
