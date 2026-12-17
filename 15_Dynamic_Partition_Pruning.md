# Dynamic Partition Pruning
## Definition
- Dynamic Partition Pruning is a Spark SQL optimization technique.
- It dynamically identifies unnecessary partitions of a partitioned table during a join operation and skips reading those partitions.
- It reduces unnecessary data scanning and improves query performance.

## Why do we need DPP?
- Consider a large Sales (fact) table partitioned by year.
- We join it with a smaller Year Details (dimension) table.
- We apply a filter on the dimension table.
- Spark identifies the matching partition values from the filtered dimension table and uses them to skip unnecessary partitions in the Sales table.

## How DPP works?
1. Spark identifies a filter condition on the dimension table.
2. It filters the dimension table.
3. It identifies the matching join-key values.
4. It dynamically passes those values to the partitioned fact table.
5. Spark reads only the matching partitions and skips the remaining partitions.

```
Sales table (partitioned by year)
sale_id	year	amount
1	2024	500
2	2025	700
3	2026	900

Year Details table
year	financial_period
2024	Historical
2025	Historical
2026	Current
```

## Configuration
- Enable Dynamic Partition Pruning:
```
spark.conf.set(
    "spark.sql.optimizer.dynamicPartitionPruning.enabled",
    "true"
)
```

## Important Points
- DPP is particularly useful when joining a large partitioned fact table with a filtered dimension table.
- It reduces unnecessary partition reads.
- It improves query performance by reducing I/O.
- It is a Spark SQL optimization.
- DPP is not guaranteed for every join; Spark applies it when the query structure and conditions support it.
- DPP complements Static Partition Pruning; it does not replace it.
