# Spark Core Concepts

## What is Apache Spark?
- Apache Spark is an open-source, distributed data processing engine used to process large volumes of data across multiple computers in a cluster.
- It is designed to process data faster by distributing the workload across multiple machines and executing operations in parallel.
- Instead of processing the entire dataset on one machine, Spark distributes the data across multiple machines and processes different portions simultaneously.
- This is called distributed data processing.

## Distributed Computing
- Distributed computing means dividing a large computational task into smaller tasks and executing those tasks across multiple computers.

## Important concepts
1. Parallel Processing
- Multiple tasks execute simultaneously across different CPU cores or machines.
2. Distributed Storage
- Data can be stored across multiple machines or in external distributed storage systems.
- For example:
  - HDFS
  - Azure Data Lake Storage (ADLS)
  - Amazon S3
  - Google Cloud Storage
3. Fault Tolerance
- If a machine fails during processing, Spark can recover lost intermediate computation results by recomputing them when possible.
4. Scalability
- You can increase the processing capacity by adding more machines or resources.

## What is Spark Cluster?
- A Spark cluster is a group of computers working together to execute Spark applications.
- A typical Spark cluster contains:
  1. Driver
  2. Executors
  3. Cluster Manager
  4. Worker Nodes
 
### Driver
- The Driver is the central coordinator of a Spark application.
- It is responsible for:
  - Creating the Spark application.
  - Maintaining the SparkSession and SparkContext.
  - Building the execution plan.
  - Converting operations into stages and tasks.
  - Scheduling tasks on executors.
  - Coordinating execution.
  - Collecting results when requested.
- Consider this PySpark code:
  - df = spark.read.csv("sales.csv", header=True)
  - result = df.groupBy("country").sum("amount")
  - result.show()
- The Driver:
  1. Receives the instructions.
  2. Builds the logical execution plan.
  3. Optimizes the plan.
  4. Creates the physical execution plan.
  5. Divides the work into stages and tasks.
  6. Schedules tasks on executors.
  7. Coordinates the execution and displays the result.
 
### Executors
- Executors are processes launched for a Spark application on worker nodes.
- They are responsible for executing tasks assigned by the Driver.
- Their responsibilities include:
  - Executing tasks.
  - Processing data partitions.
  - Storing cached data.
  - Performing shuffle operations.
  - Returning task results and status information to the Driver.
- Suppose Spark has four executors.
- The Driver distributes tasks among the executors.
- Each executor processes its assigned tasks.
- Important: Executors belong to a particular Spark application. Different applications generally have their own executors.

### Worker Nodes
- Worker nodes are the machines in the cluster that provide computing resources.
- They provide:
  - CPU
  - Memory
  - Storage resources
- Executors run on worker nodes.
- A worker node is a machine, whereas an executor is a process running on that machine.

### Cluster Manager
- The Cluster Manager manages cluster resources and allocates them to Spark applications.
- It decides where and how application resources are allocated.
- Common cluster managers include:
  - Standalone Cluster Manager
  - YARN
  - Kubernetes
- In managed environments such as Databricks, much of the cluster infrastructure management is handled by the platform.

### Spark Application
- A Spark Application is a program developed using Spark APIs to process data.
- A Spark application generally consists of:
  - One Driver.
  - One or more Executors.
  - One SparkSession.
  - One SparkContext.
- An application can execute multiple jobs during its lifetime.

### SparkSession
- SparkSession is the main entry point for working with Spark DataFrames and SQL.
- In PySpark, we generally interact with Spark through SparkSession.
- SparkSession.builder
  - Used to configure and create a SparkSession.
- appName()
  - Specifies the name of the Spark application.
- getOrCreate()
  - Returns an existing SparkSession if one is available; otherwise, it creates a new one.
- What can we do using SparkSession?
  1. Read CSV, JSON, Parquet, and other formats.
  2. Create DataFrames.
  3. Execute Spark SQL queries.
  4. Register temporary views.
  5. Access catalog information.
  6. Configure Spark settings.

 ### SparkContext
 - SparkContext is the entry point to Apache Spark's core functionality.
 - In simple words, SparkContext acts as a connection between your application and the Spark cluster.

### What is RDD?
- RDD stands for Resilient Distributed Dataset.
- It is one of the fundamental data abstractions in Apache Spark.
- An RDD is:
  - Distributed.
  - Immutable.
  - Partitioned.
  - Fault-tolerant.
  - Processed in parallel.
1. Resilient
  - Resilient means capable of recovering from failures.
  - If a partition is lost, Spark can recompute it using its lineage information, provided the          required source data and dependencies are available.
2. Distributed
  - Data is distributed across multiple partitions, which can be processed across multiple              executors.
3. Dataset
  - It represents a collection of records.

#### RDD Operations
- RDD operations are divided into two categories:
  1. Transformations
  - Transformations create a new RDD from an existing RDD.
  - Examples:
    - map()
    - filter()
    - flatMap()
    - distinct()
    - union()
    - reduceByKey()
  2. Actions
  - Actions trigger execution and return results or write output.
  - Examples:
    - collect()
    - count()
    - first()
    - take()
    - reduce()
    - saveAsTextFile()
   
### What is a Partition in Spark?
- It is a logical division of a dataset.
- Spark divides large datasets into smaller partitions so they can be processed in parallel.
- Why are partitions important?
  1. They enable parallel processing.
  2. They help distribute workload.
  3. They influence the number of tasks.
  4. They affect performance.
  5. They influence shuffle operations.
#### How to increase or decrease the partitions?
- repartition(): We can use this to decrease or increase the partitions and generally involves a shuffle. Can redistribute the data across partitions. More expensive.
- coalesce(): Normally decrease the partitions. Usually avoids a full shuffle. Usually combines existing partitions. Generally less expensive.

## Jobs, Stages and Tasks
- Whenever you execute an action, Spark may create a job.
- A job is divided into stages, and stages are divided into tasks.
### Job
- A job is a unit of execution triggered by an action.
- Examples:
  - df.show()
  - df.count()
  - df.collect()
  - df.write.parquet("/output/sales")
- Each action can trigger a spark job.
### Stage
- A Stage is a group of tasks that can execute without requiring an intermediate shuffle boundary between them.
- Spark divides jobs into stages based mainly on shuffle dependencies.
- There are two commonly discussed types:
  1. ShuffleMapStage
    - This stage performs processing and produces intermediate shuffle data for downstream stages.
  2. ResultStage
    - This is generally the final stage that computes the result requested by an action.
 
#### What is a Shuffle?
- A shuffle is the process of redistributing data across partitions, often across executors, based on a requirement such as grouping or joining.

### Task
- A Task is the smallest unit of execution scheduled by Spark.
- A task generally processes one partition of data for a particular stage.

## Lazy Evaluation
- It means Spark does not immediately execute transformations when you define them.
- Instead, Spark records the transformations and waits until an action is called.
- Spark generally builds a logical execution plan.
- Spark can optimize the query to read only the required columns and filter the data efficiently, depending on the source and execution plan.


## What are Transformations and Actions
- Spark operations are broadly classified into two categories.
#### Transformations
- Transformations create a new DataFrame or RDD based on an existing one.
- They are generally lazily evaluated.
- Examples: filter(), select(), withColumn(), drop(), groupBy(), join(), distinct(), orderBy().
#### Actions
- Actions trigger execution and produce results or write data.
- Examples: show(), collect(), count(), first(), take(), write(), foreach()

### Narrow Transformations
- A narrow transformation is one in which each output partition depends on a limited number of input partitions, typically one.
- Examples: filter(), select(), map(), flatMap()
- No shuffle is normally required.
### Wide Transformations
- A wide transformation is one where an output partition depends on data from multiple input partitions.
- Examples: groupBy(), distinct(), repartition(), orderBy(), reduceByKey()
- This generally requires a shuffle.

### Why is a wide transformation expensive?
- Because Spark needs to redistribute data across partitions. This can involve network transfer, disk I/O, serialization, and sorting.
