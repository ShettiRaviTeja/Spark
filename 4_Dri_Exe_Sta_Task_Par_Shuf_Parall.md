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

