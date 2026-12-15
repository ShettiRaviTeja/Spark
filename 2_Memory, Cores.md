# Memory and Cores in Apache Spark
- Memory and CPU cores are two of the most important resources in a Spark cluster.
- When Spark processes large datasets, it needs:
  1. Memory (RAM) - To store and process data.
  2. CPU Cores - To execute tasks in parallel.
- To understand Spark performance, you need to understand how memory and CPU cores are allocated among the Driver, Executors, and Worker Nodes.

## 1. What is Memory in Spark?
- Memory refers to the RAM available to Spark processes for storing and processing data.
- Consider that you have a Spark cluster containing three worker nodes.
- Each worker node has:
  - 16 GB RAM.
  - 8 CPU cores.
- Total physical resources:
  - Memory = 48 GB.
  - CPU cores = 24.
- However, Spark cannot necessarily use all these resources for executors because some resources are reserved for the operating system, cluster services, and other processes.

### Where is memory used in Spark?
- In Spark, memory is primarily used by the following components:
  1. Driver.
  2. Executors.
#### 1. Driver Memory
- The Driver is responsible for coordinating the Spark application.
- It requires memory for:
  - Maintaining application information.
  - Creating execution plans.
  - Maintaining job and stage information.
  - Storing metadata.
  - Collecting results returned by executors.
  - Managing SparkSession and SparkContext.
- Important: The Driver generally does not store the entire distributed dataset in its memory.
- However, operations such as collect() can bring large amounts of data to the Driver and cause an out-of-memory error.
#### 2. Executor Memory
- Executor memory is the memory allocated to an executor process.
- It is used for:
  - Processing data partitions.
  - Storing intermediate results.
  - Shuffle operations.
  - Caching and persistence.
  - Aggregations.
  - Joins.
  - Sorting.
- The memory is used for different processing requirements like Execution Memory and Storage Memory.

## What are CPU Cores in Spark?
- A CPU core is a processing unit that can execute instructions.
- In Spark, CPU cores determine how many tasks an executor can execute concurrently, subject to available resources and scheduling constraints.
- Suppose you have one executor with 8GB Memory and 4 Cores.
- The executor can execute up to four CPU-core-consuming tasks simultaneously if each task requires one core and sufficient resources are available.
- One CPU core generally allows one standard Spark task to execute at a time.

## Relationship Between Memory and Cores
- Memory and cores work together.
- Cores determine how many tasks can execute simultaneously.
- Memory determines how much working data and intermediate information can be handled by the executor.

## What is Executor Memory?
- When configuring a Spark cluster, we can specify how much memory should be allocated to each executor.
- For example: spark.executor.memory = 8g
- This means each executor is allocated an 8 GB JVM heap.

## Spark Executor Memory Management
- Spark divides executor heap memory into different regions.
- The main categories are:
  1. Reserved Memory.
  2. User Memory.
  3. Spark Memory.
### 1. Reserved Memory
- Reserved memory is memory set aside for Spark's internal purposes.
- In the traditional Spark Unified Memory Manager model, this is 300 MB.
- This amount is a fixed internal reservation in that model, not an executor configuration that you normally change.
### 2. User Memory
- User memory is used for application-level data structures and internal metadata that are not managed by Spark's execution and storage memory pools.
- Examples include:
  - User-defined data structures.
  - Some metadata.
  - Objects created by application code.
### 3. Spark Memory
- Spark Memory is divided into:
1. Execution Memory
2. Storage Memory
#### 1. Execution Memory
- Execution memory is used while Spark performs computations.
- Examples:
  - Joins.
  - Aggregations.
  - Sorting.
  - Shuffle processing.
  - Hash-based operations.
- During aggregation, Spark needs memory to maintain intermediate aggregation information.
- This is where execution memory is important.
#### 2. Storage Memory
- Storage memory is used to store cached or persisted data.
- After an action computes the DataFrame, Spark can store its partitions in memory for reuse. This uses storage memory.

## Unified Memory Management
- Spark uses a Unified Memory Manager.
- This means execution and storage memory can share a common memory region.
- Borrowing will be happened if necessary.
