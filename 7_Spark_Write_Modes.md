# Spark Write Modes
- Write modes define what Spark should do when we write data to a destination that may already contain data.
- For example, suppose we have an employee DataFrame:
```
data = [
    (1, "Ravi", 50000),
    (2, "Rahul", 60000),
    (3, "Priya", 70000)
]

columns = ["id", "name", "salary"]

df = spark.createDataFrame(data, columns)
```
- We want to write this DataFrame into a storage location or table.
- Spark provides four commonly used write modes:
1. Append
2. Overwrite
3. Ignore
4. Error (ErrorIfExists)

## 1. Append Mode
- Append mode adds new data to the existing data without deleting the previously stored data.
```
df.write \
    .mode("append") \
    .format("delta") \
    .save("/mnt/employees")
```
- Important: Append does not automatically remove duplicates. If you append the same records multiple times, duplicates may occur.

## 2. Overwrite Mode
- Overwrite mode replaces the existing data with the new data being written.
```
df.write \
    .mode("overwrite") \
    .format("delta") \
    .save("/mnt/employees")
```
#### Important: Overwrite in Delta Lake
- When working with Delta tables, overwrite does not simply delete the old Parquet files immediately.
Instead:
- Spark writes the new data files.
- Delta Lake records the changes in the transaction log (_delta_log).
- The previous files become logically removed from the current table version.
- Old files may remain physically present until they are eligible for cleanup using VACUUM.
- This is why Delta Lake supports time travel to previous table versions, subject to retention and file availability.

## 3. Ignore Mode
- Ignore mode skips the write operation if the destination already exists.
```
df.write \
    .mode("ignore") \
    .format("delta") \
    .save("/mnt/employees")
```
- Spark checks whether the destination already exists.
- If it exists, Spark skips the write.
- If it doesn't exist, Spark creates the destination and writes the data.
- Existing data remains unchanged.

## 4. Error / ErrorIfExists Mode
- Error mode throws an exception if the destination already exists.
- This is the default write mode in Spark.
```
df.write \
    .mode("error") \
    .format("delta") \
    .save("/mnt/employees")
```
- Suppose /mnt/employees already exists.
- Spark throws an exception instead of writing the data.
- If the destination doesn't exist, Spark creates it and writes the data.
