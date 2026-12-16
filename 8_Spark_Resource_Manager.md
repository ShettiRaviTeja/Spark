# Spark Resource Manager / Cluster Manager
- A Cluster Manager is responsible for managing and allocating computational resources (CPU and memory) across a cluster so that Spark applications can execute.
- Your Spark application needs executors to process the data.
- But who decides:
  - Which worker nodes should run executors?
  - How much memory should be allocated to executors?
  - How many CPU cores should be allocated?
  - Whether sufficient resources are available?
- The Cluster Manager handles resource allocation.
```
           Spark Application
                  |
                  ▼
             Driver Process
                  |
                  | Requests resources
                  ▼
            Cluster Manager
                  |
          Allocates resources
                  |
          ┌───────┼────────┐
          ▼       ▼        ▼
       Worker 1 Worker 2 Worker 3
          |       |        |
          ▼       ▼        ▼
       Executor Executor Executor
          |       |        |
          └───────┼────────┘
                  |
             Execute Tasks
```

## Types of Cluster Managers in Spark
- Apache Spark supports three commonly used cluster managers:
1. Standalone
2. YARN
3. Kubernetes

## 1. Standalone Cluster Manager
- Spark Standalone is Spark's built-in cluster manager.
- It is provided by Apache Spark itself. You don't need an external resource manager such as YARN or Kubernetes to manage a Spark cluster.
- It has two important components:
1. Master
    - Manages the Spark cluster.
    - Tracks available resources across worker nodes.
    - Allocates resources to Spark applications.
    - Coordinates worker nodes.
2. Worker
    - Provides CPU and memory resources.
    - Launches executor processes based on allocated resources.
    - Reports resource availability to the master.
  
### When is Standalone used?
- Small to medium Spark clusters.
- Dedicated Spark environments.
- Learning and testing Spark cluster architecture.

## 2. YARN (Yet Another Resource Negotiator)
- YARN is a resource management framework in the Hadoop ecosystem.
- It manages cluster resources and allows different distributed applications, including Spark, to share the same cluster.
- For example, a Hadoop cluster might run:
  - Spark applications.
  - MapReduce applications.
  - Other YARN-supported processing frameworks.

- YARN has three important components:
1. ResourceManager
- It is the central resource management component.
- Responsibilities:
  - Tracks available cluster resources.
  - Allocates CPU and memory containers.
  - Schedules applications.
- Think of it as the central resource coordinator.

2. NodeManager
- It runs on individual worker nodes.
- Responsibilities:
  - Manages resources on its node.
  - Launches and monitors containers.
  - Reports node status to the ResourceManager.
 
3. ApplicationMaster
- Each application has its own ApplicationMaster.
- Responsibilities:
  - Negotiates resources with the ResourceManager.
  - Requests containers for the application.
  - Coordinates the application's execution.

### How does Spark work with YARN?
- Let's understand the flow:
  1. You submit a Spark application to YARN.
  2. YARN starts the application.
  3. The ApplicationMaster negotiates resources with the ResourceManager.
  4. ResourceManager allocates containers on worker nodes.
  5. NodeManagers launch the required processes.
  6. Spark executors execute tasks.
- A container is a bundle of resources allocated on a worker node.

## 3. Kubernetes
- Kubernetes is a container orchestration platform that can manage Spark applications running inside containers.
- Unlike Standalone and YARN, Kubernetes is designed to orchestrate containerized applications across a cluster.
- Spark can run its driver and executors inside Kubernetes Pods.

1. Kubernetes API Server
- Acts as the entry point for Kubernetes operations.
- Receives requests to create and manage resources.
- Communicates with other Kubernetes components.

2. Scheduler
- Decides which worker node should run a Pod.
- Considers available CPU and memory.
- Schedules Pods onto suitable nodes.

3. Worker Nodes
- Worker nodes provide the infrastructure to run containers.
- They contain components such as:
  - Kubelet
  - Container runtime
  - Network components

4. Pods
- A Pod is the smallest deployable unit in Kubernetes.
- Spark executors run inside Pods.
- Depending on the deployment mode, the Spark driver also runs inside a Pod.

- How does Spark work with Kubernetes?
  1. You submit a Spark application to Kubernetes.
  2. Kubernetes creates a Pod for the Spark driver.
  3. The driver requests executor Pods.
  4. Kubernetes Scheduler assigns those Pods to suitable worker nodes.
  5. Executors start inside the Pods.
  6. Executors process Spark tasks.
