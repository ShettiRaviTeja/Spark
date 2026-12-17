# Data Caching
- Data caching is an optimization technique in Spark that helps us avoid recomputing the same DataFrame multiple times.
- Suppose we perform some expensive transformations on a DataFrame and need to use the transformed result multiple times.
- Instead of executing all transformations repeatedly, we can cache or persist the DataFrame.

## What is Cache?
- cache() tells Spark to retain the DataFrame's computed partitions for reuse.
```
filtered_df = sales_df.filter(
    col("year") == 2026
)
filtered_df.cache()
```
- Notice that we used .cache().
- However, there is something important to understand.
- Cache is lazy.
- Calling .cache() does not immediately execute the DataFrame transformations.
- The cached data is populated when an action triggers execution.

```
filtered_df.cache()
filtered_df.count()
```
- What happens?
  1. cache() marks the DataFrame for caching.
  2. count() triggers execution.
  3. Spark reads the source data.
  4. Spark applies the filter.
  5. Spark stores the resulting partitions in the cache.
  6. Future operations can reuse those cached partitions.

### Where is the cached data stored?
- The cached partitions are stored by executors using their BlockManager storage.
- By default, DataFrame caching uses a memory-and-disk storage level.

## What is Persist?
- persist() also stores computed DataFrame partitions for reuse.
- The difference is that persist allows us to specify the storage level.
```
filtered_df.persist()
```
- This uses the default storage level.
```
from pyspark import StorageLevel
filtered_df.persist(
    StorageLevel.MEMORY_ONLY
)
```
- Here, we are telling Spark to store the DataFrame partitions in memory only.


## DataFrame Storage Levels
- There are three important storage configurations you should understand.
### A. MEMORY_ONLY
```
from pyspark import StorageLevel
df.persist(StorageLevel.MEMORY_ONLY)
```
- Spark stores the DataFrame partitions in executor memory.
- Suppose:
  - Total DataFrame size = 10 GB
  - Available cache memory = 6 GB
- What happens?
  - 6 GB can be cached in memory.
  - The remaining partitions cannot be retained in memory.
  - If those partitions are needed again, Spark recomputes them from the original lineage.
- Remember: MEMORY_ONLY does not spill the remaining cached partitions to disk.

### B. MEMORY_AND_DISK
```
df.persist(StorageLevel.MEMORY_AND_DISK)
```
- Spark first attempts to store the partitions in memory.
- If there isn't enough memory, the remaining partitions are stored on disk.
- When Spark needs a partition stored on disk, it can retrieve it instead of recomputing it.

### C. DISK_ONLY
```
df.persist(StorageLevel.DISK_ONLY)
```
- Spark stores the cached DataFrame partitions on executor disks instead of memory.
- Example:
  - DataFrame size = 10 GB
  - Memory used for caching = 0 GB
  - Disk used for caching = approximately 10 GB
- This avoids using executor memory for caching, but accessing disk is generally slower than accessing memory.

## What is unpersist?
- When we no longer need a cached or persisted DataFrame, we should release its cached data.
```
df.unpersist()
```
- This removes the cached or persisted blocks associated with that DataFrame.
- Example:
```
sales_df = spark.read.parquet("/data/sales")
filtered_df = sales_df.filter(
    col("year") == 2026
)
filtered_df.persist()
filtered_df.count()
# Perform multiple operations using filtered_df
# Release cached data
filtered_df.unpersist()
```
### Why should we use unpersist()?
- Suppose we cache five large DataFrames and never release them.
- They may consume significant executor memory and cause memory pressure.
- This can affect other Spark operations.
- Therefore, release cached data when you no longer need it.
- By default, unpersist() is non-blocking. You can use:
```
df.unpersist(blocking=True)
```
- This waits for the cached blocks to be removed.
- Important: unpersist() removes cached data, not the original source files or the DataFrame variable itself.
