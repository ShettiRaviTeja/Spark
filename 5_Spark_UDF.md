# Spark UDF
- UDF stands for User Defined Function.
- A UDF allows us to implement our own custom logic and apply it to DataFrame columns when Spark's built-in functions do not provide the functionality we need.

## Why do we need UDFs?
- Pyspark provides many built-in functions.
- For example:
  - upper()
  - lower()
  - substring()
  - concat()
  - when()
  - regexp_replace()
  - split()
  - date_format()
 
## How to create a UDF in PySpark?
- When our requirement is to convert employee names into uppercase.
### Creating the python function:
```
def convert_upper(name):
  return name.upper()
```
### Now register it as a Spark UDF:
```
from pyspark.sql.functions import udf
from pyspark.sql.types import StringType
upper_udf = udf(convert_upper, StringType())
```

## Syntax of the udf:
- udf(convert_upper, StringType())
- Here, first argument: Python function containing custom logic.
- Second argument: Return data type of the UDF.

## Why are Scala UDFs generally faster than Python UDFs?
- It is generally better to use Scala UDFs than regular Python UDFs when custom UDF logic is necessary and performance is important.
- Let's compare them.
### Python UDF
- Python code executes in Python worker processes.
- Data needs to cross the JVM-Python boundary.
- Serialization and communication introduce overhead.
- Regular Python UDFs generally do not benefit from Spark's whole-stage code generation in the same way as built-in expressions.
### Scala UDF
- Scala code executes on the JVM.
- No separate Python worker communication is required.
- Avoids the JVM-to-Python data transfer overhead.
- Can be more efficient than regular Python UDFs.
- However, Scala UDFs are not automatically as optimizable as built-in Spark expressions.

- Important distinction: Built-in Spark SQL functions are generally the best choice because Spark understands their expressions and can optimize them using Catalyst.

## Types of UDFs in PySpark
- There are different ways to implement custom functions in PySpark.
- The important ones are:
1. Regular Python UDF.
2. Pandas UDF.
3. Arrow-optimized Python UDF.
