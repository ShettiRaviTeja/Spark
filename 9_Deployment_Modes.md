# Deployment Modes
- Deployment mode determines where the Spark Driver process runs when we submit a Spark application.
- Spark provides two main deployment modes:
  1. Client Mode
  2. Cluster Mode
- The main difference between client and cluster mode is the location of the Driver.

## 1. Client Mode
- In Client Mode, the Driver runs on the machine from which you submit the Spark application.
- For example, suppose:
  - Your laptop is running the Spark application.
  - You have a remote Spark cluster containing three worker nodes.
  - You submit the application from your laptop.
- The Driver runs on your laptop, while Executors run on the worker nodes.
```
             Your Laptop
          (Client Machine)
        ┌───────────────────┐
        │   Driver Process  │
        │                   │
        │  Spark Application│
        └─────────┬─────────┘
                  |
                  | Requests resources
                  ▼
           Cluster Manager
                  |
          ┌───────┼────────┐
          ▼       ▼        ▼
       Worker 1 Worker 2 Worker 3
          |       |        |
       Executor Executor Executor
          |       |        |
          └───────┼────────┘
                  |
             Execute Tasks
```

### How does it work?
1. You submit your Spark application from your laptop.
2. The Driver starts on your laptop.
3. The Driver requests resources from the Cluster Manager.
4. The Cluster Manager allocates resources on worker nodes.
5. Executors start on worker nodes.
6. The Driver schedules tasks.
7. Executors process the data and communicate results to the Driver.

### Advantages
- Easy to debug because the Driver runs on your local machine.
- Driver logs are directly available in the submitting terminal.
- Useful for interactive applications.
- 
### Disadvantages
- Suppose your laptop gets disconnected or shuts down.
  - The Driver process may terminate, causing the Spark application to fail.
  - Also, the client machine must have sufficient resources to run the Driver.


## Cluster Mode
- In Cluster Mode, the Driver runs inside the cluster rather than on the machine from which you submit the application.
- For example:
  - You submit a Spark application from your laptop.
  - The Cluster Manager starts the Driver on one of the cluster's worker nodes.
  - Executors run on worker nodes as well.
```
             Your Laptop
          (Client Machine)
                  |
                  | Submit Application
                  ▼
           Cluster Manager
                  |
          ┌───────┼────────┐
          ▼       ▼        ▼
       Worker 1 Worker 2 Worker 3
          |       |        |
        Driver Executor Executor
          |       |        |
          └───────┼────────┘
                  |
             Execute Tasks
```

### How does it work?
1. You submit your Spark application from your laptop.
2. The Cluster Manager receives the application submission.
3. It allocates resources for the Driver.
4. The Driver starts inside the cluster.
5. The Driver requests resources for Executors.
6. Executors are launched on worker nodes.
7. The Driver schedules tasks.
8. Executors process the data.

### Advantages
- Your laptop does not need to remain connected for the application to continue running.
- The cluster manages the Driver's resources.
- Suitable for production batch processing.

### Disadvantages
- Debugging can be less convenient because the Driver runs remotely.
- You need to access cluster logs to investigate failures.

### How to configure the deployment mode
```
spark-submit \
  --master spark://master-host:7077 \
  --deploy-mode cluster \
  employee_processing.py
```
