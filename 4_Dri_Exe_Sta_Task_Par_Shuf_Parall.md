<img width="638" height="427" alt="image" src="https://github.com/user-attachments/assets/66c46c44-087b-449d-a5ac-6bf8833fc1d8" />

# Driver in Apache Spark
- The Driver is the central coordinating process of a Spark application.
- It is responsible for:
  - Understanding the Spark application.
  - Creating the execution plan.
  - Coordinating execution.
  - Requesting resources from the cluster manager.
  - Scheduling jobs, stages and tasks.
  - Tracking the progress of tasks.
  - Collecting results when required.
 
## Where does the Driver run?
- The Driver runs in a process called the Driver Process.
- Depending on the deployment mode, it can run:
    - On the machine where you submit the Spark application (client mode).
    - Inside the cluster (cluster mode).

# -----------------------------

# Executor
- An Executor is a process launched for a Spark application on a worker node to execute tasks and store application data.

## Where do Executors run?
- Executors run on worker nodes.

# ----------------------------

# Stages
- A stage is a group of tasks that can execute without requiring another shuffle boundary between them.
- Stage contains one or more tasks.

# ---------------------------

# Shuffle
- A shuffle is the process of redistributing data across partitions, usually across executors, based on certain conditions or keys.
## How can we reduce shuffle?
- Some common techniques:
    1. Use broadcast joins when one dataset is sufficiently small.
    2. Avoid unnecessary repartition().
    3. Filter unnecessary records before expensive operations.
    4. Select only the required columns before joins.
    5. Use appropriate partitioning.
    6. Avoid unnecessary distinct() and orderBy().
    7. Leverage Adaptive Query Execution (AQE).
 
# -----------------------------

# Parallelism
- Parallelism refers to the ability of Spark to execute multiple tasks simultaneously using available computing resources.
