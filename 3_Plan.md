# Plan
- It is the representation of how Spark intends to execute a query.
- When you write a PySpark or Spark SQL query, Spark doesn't immediately execute every operation.
- Instead, Spark first analyzes your query and prepares an execution strategy.
- We can investigate the execution strategy using Explain Plan.
  - result_df.explain()
  - result_df.explain(True) : More detailed explanation
  - result_df.explain("formatted")
- Other useful modes include: extended, cost, codegen
- The modes provide different levels of information.
- When we execute: df.explain(True), we will get some output.

## Parsed Logical Plan
- Spark parses the query and creates an initial logical representation.
- At this stage, Spark understands the operations you requested, but it may not have resolved every column or table reference.

## Analyzed Logical Plan
- Spark resolves:
  - Table names.
  - Column names.
  - Data types.
  - Functions.
  - References between DataFrames.
- For example, Spark checks whether dept_name actually exists in the joined DataFrame.

## Optimized Logical Plan
- Spark applies optimizations to improve query execution.
- For example, if you filter employees by department name, Spark may push the filter closer to the data source when it is safe and supported.
- This reduces unnecessary processing.

## Physical Plan
- Spark decides how to execute the operations.
- For example:
  - Broadcast Hash Join
  - Sort Merge Join
  - Filter
  - Project
  - File Scan
- The physical plan describes the execution operators Spark selects.

# -----------------------------------------

# DAG (Directed Acyclic Graph)
- It represents a sequence of operations and the dependencies between those operations.
## 1. Directed
- Directed means the operations have a specific direction or flow.
- For example, Read Date -> Filter Data -> Group Data -> Write Data
- The operation flow in a particular direction.
## Acyclic
- Acyclic means there are no cycles or loops in the graph.
- For example: A -> B -> C -> D : This is a valid DAG.
## Graph
- A Graph consists of:
  - Nodes: Represent operations or stages.
  - Edges: Represent dependencies between them.
- In Spark, the DAG represents the dependencies between computations.

### Why does Spark use DAG?
- Imagine you have an employee dataset containing 10 million records.
- You want to perform these operations:
  1. Read employee data.
  2. Filter employees whose salary is greater than 50,000.
  3. Group employees by department.
  4. Calculate the average salary.
  5. Save the result.
 
### How does Spark create a DAG?
- Step 1: You write transformations. It doesn't immediately execute them because of the lazy evaluation.
- Step 2: You call an action.
- Step 3: Spark creates an execution plan.
- Step 4: Spark divides the computation into stages.
    - Spark's DAG Scheduler divides the computation into stages based on shuffle dependencies.
- Step 5: Tasks are created.

### Narrow Dependency vs Wide dependency
#### A. Narrow Dependency
- A narrow dependency occurs when a child partition depends on a limited number of parent partitions, typically one.
- Example: Filtering is a narrow transformation.
- Other Examples: filter(), select(), withColumn(), map()

#### B. Wide Dependency
- A wide dependency occurs when a child partition depends on data from multiple parent partitions.
- Example: Grouping is a wide dependency.
- This data redistribution is called a shuffle.
- Other Examples: groupBy(), distinct(), orderBy(), repartition(), Many joins

#### How does Spark divide DAG into stages?
- Spark divides a job into stages based on shuffle boundaries.
- The exact physical operators and stage boundaries depend on the optimized physical plan.
- Important: A shuffle boundary generally separates stages. Narrow transformations can usually be pipelined within the same stage.

# ----------------------------------------

# Logical Plan in Spark
- A Logical Plan is a representation of the operations that Spark needs to perform to produce the requested result.
- It describes what needs to be done, rather than exactly how it will be executed.
- What do you want Spark to do?
  1. Read employee data.
  2. Filter employees whose salary is greater than 50,000.
  3. Group employees by department.
  4. Count employees in each department.
- This sequence of requested operations is represented in the Logical Plan.
- Notice that we haven't specified exactly how Spark should perform the grouping or whether it should use a particular join or aggregation algorithm.

## Why does Spark create a Logical Plan?
- Suppose two developers write different queries that produce the same result.
- Both queries request the same final output.
- Spark can analyze their logical operations and potentially optimize them into equivalent plans.

## Types of Logical Plans
1. Parsed Logical Plan:
- This is the initial logical representation created after Spark parses your query.
- At this stage, it has parsed the requested operations, but it may not have resolved all references.

2. Analyzed Logical Plan:
- Now Spark resolves the references used in the query.
- Spark checks:
  - Does the column exist?
  - What is its data type?
  - Is the comparison valid?
  - Does the referenced table or DataFrame exist?
- This resolution is performed using Spark SQL's analysis mechanisms.

3. Optimized Logical Plan
- After analysis, Spark optimizes the logical plan.
- Spark may apply optimizations such as:
  - Predicate pushdown.
  - Projection pruning.
  - Constant folding.
  - Boolean expression simplification.
  - Combining compatible operations.
 
# ---------------------------------

# Physical Plan in Spark
- A Physical Plan describes how Spark will actually execute the operations specified in the Logical Plan.
- Remember this distinction:
  - Logical Plan → What operations need to be performed?
  - Physical Plan → How will Spark perform those operations?
 
- The Logical Plan describes:
    1. Join employees and departments.
    2. Filter employees based on salary.
    3. Select the required columns.
- But the Physical Plan needs to decide:
    - Which join algorithm should be used?
    - Should Spark use Broadcast Hash Join?
    - Should Spark use Sort Merge Join?
    - Where is a shuffle required?
    - How should data be scanned and processed?
- These decisions are part of physical planning.

### Some Physical Operators such as:
- FileScan : Reads data from files
- Filter : Filters records
- Project : Selects or computes columns
- HashAggregate : Performs hash-based aggregation
- Sort : Sorts records
- Exchange : Redistributes data, commonly through shuffle
- BroadcastExchange : Prepares data for broadcasting
- BroadcastHashJoin : Performs a broadcast hash join
- SortMergeJoin : Performs a sort-merge join.

## Can Spark change the Physical Plan?
- Yes!
- This is important.
- Suppose Spark initially selects a Sort Merge Join because it estimates that both datasets are large.
- But during execution, Spark discovers that one side is much smaller than expected.
- With Adaptive Query Execution (AQE) enabled, Spark may change the join strategy to Broadcast Hash Join if the conditions allow it.

# -------------------------------

# Catalyst Optimizer
- The Catalyst Optimizer is Spark SQL's query optimization framework.
- Its responsibility is to optimize the Logical Plan before Spark selects the Physical Plan.
- You write a query, and Spark tries to find a more efficient way to produce the same result.
- The Catalyst Optimizer helps Spark identify opportunities to reduce that work.
- For example:
  - Read only required columns.
  - Apply filters as early as possible.
  - Remove unnecessary operations.
  - Simplify expressions.
  - Combine compatible operations.
- Catalyst's logical optimization rules operate on the logical plan.
- It also provides mechanisms for physical planning, including strategies that generate candidate physical plans.

## Important Catalyst Optimizations
### A. Predicate Pushdown
- Predicate means a filter condition.
- Pushdown means moving that filter closer to the data source.
- Benefit: Reduces unnecessary data reading and processing.
### B. Projection Pruning
- Projection means selecting columns.
- Projection pruning means removing columns that are not required by the query.
- Benefit: Reduces I/O and memory consumption.
### C. Constant Folding
- Constant folding means calculating constant expressions during optimization rather than repeatedly calculating them during execution.
- For example: df.filter("salary > 10000 + 40000")
- Spark can simplify the condition to: df.filter("salary > 50000")
- Benefit: Avoids unnecessary runtime calculations.
### D. Boolean Expression Simplification
- Simplifies the query by removing the unnecessary conditions.
- Benefit: Removes unnecessary conditions.
### E. Predicate Pushdown and Projection Pruning Together
- Combination of both filtering and selecting.
- Spark can optimize the query so that:
    - Only the required columns are scanned.
    - The filter is pushed closer to the source when supported.
- This can significantly reduce data processing.

# ----------------------------

# Cost-Based Optimizer (CBO)
- It is an optimization mechanism in Spark SQL that uses available statistical information about tables and columns to estimate the cost of different query plans.
- CBO tries to select a more efficient query plan by comparing estimated costs of different alternatives.
- It depends on factors such as:
    - Number of records.
    - Table sizes.
    - Number of distinct values.
    - Data distribution.
    - Estimated intermediate result sizes.
- CBO uses available statistics to estimate the costs of alternative plans.

## What statistics does CBO use?
- Row count : Number of records in a table
- Table size : Approximate size of the table
- Column statistics : Information about individual columns
- Distinct count : Number of unique values
- Minimum value : Smallest value in a column
- Maximum value : Largest value in a column
- Null count : Number of NULL values

## How to collect statistics in Spark?
- Spark SQL provides the ANALYZE TABLE command.
- Example: ANALYZE TABLE tab_name COMPUTE STATISTICS;
- To collect column statistics: ANALYZE TABLE tab_name COMPUTE STATISTICS FOR COLUMN col1, col2;
- You can inspect table statistics using: DESCRIBE EXTENDED tab_name;

# -------------------------------

# Adaptive Query Execution (AQE)
- AQE is a Spark SQL optimization feature that can modify the physical execution plan while the query is running, using actual runtime statistics.
- The important difference:
  - CBO makes decisions using available statistics and estimates.
  - AQE can adjust the physical plan using statistics collected during execution.

## Three important AQE optimizations
### A. Dynamic Partition Coalescing
- Suppose you have 1,000 shuffle partitions.
- After a groupBy() operation, Spark discovers that most of these partitions contain very little data.
- Having too many tiny partitions can introduce unnecessary task scheduling overhead.
- AQE can combine smaller shuffle partitions into fewer, larger partitions.
- Benefit: Reduces the number of small tasks and scheduling overhead.

### B. Dynamic Join Strategy Switching
- Suppose Spark initially selects Sort Merge Join.
- During execution, it discovers that one side of the join is small enough to broadcast.
- AQE may convert the join to Broadcast Hash Join.
- Benefit: Avoids unnecessary shuffle and sorting when broadcasting is suitable.

### C. Skew Join Optimization
- One partition contains significantly more data than the other partitions.
- This is called data skew.
- Most tasks finish quickly, but the task processing P4 takes much longer.
- This delays the entire stage.
- AQE can detect skewed shuffle partitions and split them into smaller pieces for processing.
