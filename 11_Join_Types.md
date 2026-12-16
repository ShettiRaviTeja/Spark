# Spark Optimization - Join Types

## Sort Merge Join (SMJ)
- Sort Merge Join is one of the most commonly used join strategies in Apache Spark, especially when joining large datasets.
### What is Sort Merge Join?
- Sort Merge Join is a join strategy in which Spark:
  1. Shuffles data from both DataFrames based on the join key.
  2. Sorts the records in both DataFrames using the join key.
  3. Merges the sorted records by comparing their join keys.
  4. Produces matching records.
### Example:
- Consider two DataFrames: Employees and Departments
- We want to join these DataFrames:
```
result = employees.join(
    departments,
    employees.dept_id == departments.dept_id,
    "inner"
)
```
- Step 1:
  - Spark redistributes records from both DataFrames based on dept_id.
  - Because records with the same join key must be brought together so Spark can compare and match them.
  - For Example:
    
  ```
  Employees:
  dept_id = 10 → Ravi, Teja
  dept_id = 20 → Kiran
  dept_id = 30 → Arun
  ```
  ```
  Departments:
  dept_id = 10 → IT
  dept_id = 20 → HR
  dept_id = 30 → Finance
  ```
- Step 2: Sort
  - Spark sorts both datasets based on dept_id.
  - Employees:
    
    ```
    10 → Ravi
    10 → Teja
    20 → Kiran
    30 → Arun
    ```
  - Departments:
    ```
    10 → IT
    20 → HR
    30 → Finance
    ```

- Step 3: Merge
  - Spark compares the sorted keys.
    - Employees with dept_id = 10 match Departments with dept_id = 10.
    - Employees with dept_id = 20 match Departments with dept_id = 20.
    - Employees with dept_id = 30 match Departments with dept_id = 30.

### When does Spark use Sort Merge Join?
- Sort Merge Join is commonly selected when:
  - Both DataFrames are relatively large.
  - Neither side is suitable for a broadcast join.
  - The join keys have sortable data types.
  - Spark's cost-based and physical planning decisions favor this strategy.
- Important correction: Both DataFrames do not need to be approximately the same size. They can have different sizes. Sort Merge Join can still be selected.


## Broadcast Hash Join(BHJ)
- Broadcast Hash Join is a join strategy in Spark where the smaller DataFrame is sent to all executors, so each executor can join it with its portion of the larger DataFrame.
- It is commonly used when:
    - One DataFrame is small.
    - The other DataFrame is large.
    - The smaller DataFrame can fit comfortably in executor memory.

### How does it work?
- Step 1: Broadcast the smaller DataFrame
  - Spark sends the 5 MB Departments DataFrame to all executors.
- Step 2: Build a hash table
  - Each executor creates a hash table using the join key (dept_id).
- Step 3: Process the larger DataFrame
  - Each executor processes its assigned partitions of the Employees DataFrame.
- Step 4: Find matching records
  - For each employee record, Spark looks up the corresponding department in the local hash table.
 

## Shuffle Hash Join (SHJ)
- Shuffle Hash Join redistributes both DataFrames based on the join key and builds a hash table from the smaller side of each shuffled partition.
- It will create the hash table by taking the smaller corresponding partitions.
