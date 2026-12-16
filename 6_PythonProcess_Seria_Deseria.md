# Python Process
- A Python Process is an independent operating system process that runs the Python interpreter and executes Python code.
- First, remember that Apache Spark is primarily written in Scala and runs on the JVM (Java Virtual Machine).
- However, when we write PySpark code, we write it using Python.
```
from pyspark.sql.functions import col
df = spark.read.csv("/data/employees.csv", header=True)
df.filter(col("salary") > 50000).show()
```
- Here, we are writing Python code, but Spark's execution engine runs on the JVM.
- So, how does Python communicate with the JVM?
- Spark uses a separate Python process to execute Python code when required.

## Where does the Python Process run?
```
                  Driver Node
             ┌──────────────────┐
             │  Python Driver   │
             │  (PySpark Code)  │
             └────────┬─────────┘
                      │
             ┌────────▼─────────┐
             │   JVM Driver     │
             │  (Spark Engine)  │
             └────────┬─────────┘
                      │
               Cluster Manager
                      │
          ┌───────────┴───────────┐
          │                       │
      Worker Node 1          Worker Node 2
          │                       │
     ┌────▼─────┐            ┌────▼─────┐
     │ Executor │            │ Executor │
     │   JVM    │            │   JVM    │
     └────┬─────┘            └────┬─────┘
          │                       │
     Python Worker           Python Worker
       Process                 Process
```

- We have Python Driver and JVM Driver in the Driver Process.

# Serialization
- Serialization is the process of converting an object or data into a format that can be transferred or stored.
- Suppose we have:
```
employee = {
    "id": 101,
    "name": "Ravi",
    "salary": 50000
}
```
- This is a Python dictionary.
- If we want to transfer this object between different processes or machines, we need to convert it into a transferable format.
- That conversion is called serialization.
- Communication between them will happen using py4j (Python for Java).

- For example:
```
import pickle
employee = {
    "id": 101,
    "name": "Ravi",
    "salary": 50000
}
serialized_data = pickle.dumps(employee)
print(serialized_data)
```
- Here:
  - pickle.dumps() converts the Python object into bytes.
  - Those bytes can be transferred or stored.
 
### Why do we need serialization in PySpark?
- Suppose a Python UDF needs to process employee data.
- The data is initially processed by the Spark executor's JVM, but the custom Python function must execute in a Python worker.
- Therefore, data needs to cross the JVM-Python boundary.
- Serialization helps convert the data into a format that can be transferred between these processes.

# Deserialization
- Deserialization is the reverse process of serialization.
- It converts serialized data back into its original object or usable representation.
```
import pickle
employee = {
    "id": 101,
    "name": "Ravi",
    "salary": 50000
}
serialized_data = pickle.dumps(employee)
original_data = pickle.loads(serialized_data)
print(original_data)
```
- Here, pickle.dumps() -> Serialization and pickle.loads() -> Deserialization
- In PySpark, the receiving process deserializes the transferred data so that it can work with it.
