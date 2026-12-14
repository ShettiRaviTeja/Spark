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
