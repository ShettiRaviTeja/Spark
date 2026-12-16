# Coalesce():
- coalesce() is used to reduce the number of partitions without performing a full shuffle in the normal case.
- Syntax: df.coalesce(number_of_partitions)
- Important points about coalesce()
  1. It is generally used to decrease partitions.
  2. It avoids a full shuffle.
  3. It can result in uneven partition sizes.
  4. It cannot increase the number of partitions.
  5. It may reduce parallelism.
 
# Repartition()
- repartition() changes the number of partitions by redistributing data across partitions using a shuffle.
- Unlike coalesce, repartition can both increase and decrease the number of partitions.
- Syntax: df.repartition(number_of_partitions)
- Spark needs to redistribute records from the existing partitions to the new partitions.
- During this process:
  - Data may move between executors.
  - Network communication takes place.
  - Serialization and deserialization may occur.
  - Intermediate data may be written to disk.
- This is called a shuffle.

## Repartition by a column
- You can also repartition using a column.
```
- df1 = df.repartition(8, col("country"))
```
- Here, Spark creates eight partitions.
- Records with the same country value are assigned to the same partitions.
- Important: This is hash-based partitioning. It does not guarantee that every distinct country gets its own partition or that all eight partitions contain equal amounts of data.

### Important points about repartition()
1. Can increase or decrease partitions.
2. Performs a shuffle.
3. Redistributes data across partitions.
4. Can improve parallelism.
5. Can help distribute skewed data, depending on the partitioning strategy.
6. Shuffle introduces additional execution cost.

# PartitionBy()
- partitionBy() is used to physically organize output files into separate directory structures based on column values when writing data.
- Unlike coalesce() and repartition(), its primary purpose is not to change the number of Spark partitions.
- Syntax: df.write.partitionBy("column_name").parquet(path)

## What is the advantage of partitionBy()?
- Suppose we want to retrieve only IT department employees. Spark can use partition pruning.
