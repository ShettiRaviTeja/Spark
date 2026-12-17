# Distributed Shared Variables in Spark
- In Spark, we have two important shared-variable mechanisms:
    1. Broadcast Variables
    2. Accumulators

## Why do we need shared variables?
- Imagine we have a Spark application running on a cluster.
- Driver runs the main application.
- Multiple executors process data in parallel.
- Each executor has multiple tasks.
- Now suppose we have a Python variable on the driver.
```
discount = 10
```
- If executor tasks need this variable, Spark needs to make its value available to them.
- Spark provides Broadcast Variables and Accumulators for different purposes.

## Broadcast Variables
- A Broadcast Variable is a read-only variable that Spark distributes to executors so that tasks can access the same shared value without repeatedly shipping it with every task.
### Why do we need Broadcast Variables?
- Imagine we have:
  - A large Sales DataFrame containing 10 million records.
  - A small dictionary containing discount information.
```
discounts = {
    "Electronics": 10,
    "Clothing": 20,
    "Furniture": 15
}
```
- Suppose multiple tasks need this dictionary.
- Without broadcasting, the variable may be serialized and shipped along with task closures repeatedly.
- This can cause unnecessary network communication.

### How does Broadcast solve this?
1. The driver creates a broadcast variable.
2. Spark distributes it to the executors.
3. Executors store the broadcast data locally.
4. Tasks running on those executors can access the broadcast value.

### PySpark Example:
```
discounts = {
    "Electronics": 10,
    "Clothing": 20,
    "Furniture": 15
}

broadcast_discounts = spark.sparkContext.broadcast(discounts)
```
### Access the broadcast variable:
```
def calculate_discount(category):
    discount = broadcast_discounts.value.get(category, 0)
    return discount
```
- Here:
  - broadcast() creates the broadcast variable.
  - .value retrieves its value.
  - The variable is read-only from the executor's perspective.

#### Important points
- Broadcast variables are read-only.
- They are useful when multiple tasks need the same relatively small dataset or object.
- They reduce repeated serialization and network transfer.
- The broadcast value is distributed to executors, not to individual tasks separately.

- You can remove a broadcast variable using:
```
broadcast_discounts.unpersist() or broadcast_discounts.destroy()
```

## Accumulators
- An Accumulator is a shared variable that allows executors to add values to a common counter or aggregate value, which the driver can read.
- Unlike broadcast variables, accumulators are used for updates.

### Why do we need Accumulators?
- Imagine we process a dataset containing 1 million customer records.
- We want to count how many records have invalid email addresses.
- The data is distributed across multiple executors.
- Each executor processes its own partitions.
- We need a way for executors to contribute their invalid-record counts to a common total.
- This is where Accumulators help.
