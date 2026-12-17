# Resource Allocation
- In Spark, Dynamic Resource Allocation (DRA) is a mechanism that automatically increases or decreases the number of executors based on the application's workload.

## 1. Static Allocation vs Dynamic Allocation
### Static Allocation
- In static allocation, we configure a fixed number of executors for the entire Spark application.
```
spark.executor.instances=5
```
- This means Spark requests 5 executors and keeps them allocated throughout the application (subject to failures and cluster management).
- With static allocation, Spark continues to have 5 executors allocated, even when only 2 or 0 are needed.
- Problem: Resources can be wasted when executors remain idle.

### Dynamic Allocation
- With dynamic allocation, Spark automatically adjusts the number of executors depending on workload.
- When Spark needs more processing capacity, it requests additional executors.
- When executors remain idle for a specified period, Spark can remove them.
- Main advantage: Better utilization of cluster resources.


## How to Enable Dynamic Allocation
- The important configurations are:
```
spark.dynamicAllocation.enabled=true
spark.shuffle.service.enabled=true
```
### A. spark.dynamicAllocation.enabled
- Enables dynamic allocation.
- When enabled, Spark can automatically request and release executors according to workload.
### B. spark.shuffle.service.enabled
- This enables the external shuffle service in cluster managers that support it.
- Why it is needed?
- Imagine:
  1. Executor 1 processes some data.
  2. It generates intermediate shuffle files.
  3. Another stage needs those shuffle files.
  4. Executor 1 becomes idle.
  5. Dynamic allocation wants to remove Executor 1.
- The problem is that removing the executor could also remove its local shuffle files, which another stage may still need.
- The external shuffle service allows shuffle files to remain accessible after the executor process is removed.
- Important: The external shuffle service is one supported way to preserve shuffle files. It is not universally required for every dynamic allocation setup; Spark can also use shuffle tracking or other supported mechanisms depending on the cluster manager and Spark configuration.


## Important Dynamic Allocation Configurations
- There are four important configurations you should understand.
### A. Minimum Executors
```
spark.dynamicAllocation.minExecutors=2
```
- This specifies the minimum number of executors Spark should maintain.
- For example, if the minimum is 2, Spark should not reduce the executor count below 2 while the application is running.
### B. Maximum Executors
```
spark.dynamicAllocation.maxExecutors=10
```
- This specifies the maximum number of executors Spark can request.
- For example, if the maximum is 10, Spark cannot request more than 10 executors through dynamic allocation.
### C. Initial Executors
```
spark.dynamicAllocation.initialExecutors=3
```
- This specifies the initial number of executors requested when the application starts.
### D. Executor Idle Timeout
```
spark.dynamicAllocation.executorIdleTimeout=60s
```
- This specifies how long an executor can remain idle before Spark considers it eligible for removal.

## Complete Configuration Example
```
spark.dynamicAllocation.enabled=true
spark.shuffle.service.enabled=true

spark.dynamicAllocation.minExecutors=2
spark.dynamicAllocation.initialExecutors=3
spark.dynamicAllocation.maxExecutors=10

spark.dynamicAllocation.executorIdleTimeout=60s
```
