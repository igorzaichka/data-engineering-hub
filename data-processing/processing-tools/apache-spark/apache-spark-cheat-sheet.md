# Cheat sheet

- Execution model: transformations on DataFrames or Datasets only describe new datasets and build up a plan, while an action such as `count()`, `collect()`, or `write` runs that plan as a job that Spark splits into stages and tasks across executors ([RDD programming guide](https://spark.apache.org/docs/latest/rdd-programming-guide.html#rdd-operations), [cluster mode glossary](https://spark.apache.org/docs/latest/cluster-overview.html#glossary)).

- [SparkSession](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.SparkSession.html) class - the entry point to programming Spark

    ```python
    from pyspark.sql import SparkSession
    spark = SparkSession.builder.getOrCreate()
    ```

- [Spark read](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.SparkSession.read.html#pyspark.sql.SparkSession.read) allows to utilize [DataFrameReader](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrameReader.html#pyspark.sql.DataFrameReader) interface  to load data to a DataFrame from external storage systems.

    ```python
    df = spark.read.format("parquet").load(path)
    # or
    df = spark.read.parquet(path)
    df.show()
    ```

- DataFrames and SQL:
  - business logic in SQL or DataFrames (either in R, Python, Scala, or Java) - Spark will compile that logic down to the same underlying [plan](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.explain.html).
  - can register any DataFrame as a table or [view](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.createOrReplaceTempView.html) (a temporary table) and query it using [SQL](https://spark.apache.org/docs/latest/sql-getting-started.html#running-sql-queries-programmatically):

    ```python
    df.createOrReplaceTempView("temp_view_name")
    result = spark.sql("""
        SELECT *
        FROM temp_view_name
        """)
    ```

    a SQL query against a table or view returns another DataFrame object.
- Once application is bundled, it can be launched using the bin/spark-submit [script](https://spark.apache.org/docs/latest/submitting-applications.html)

    ```python
    #app.py
    from pyspark.sql import SparkSession

    def main(spark):
        # application code
        pass

    if __name__ == "__main__":
        main(SparkSession.builder.getOrCreate())
    ```

    ```bash
    ./bin/spark-submit \
      --master yarn \
      --deploy-mode cluster \
      --conf spark.executor.memory=4g \
      --py-files deps.zip \
      app.py \
      arg1 arg2
    ```

    For a Python application, pass the `.py` file where a JVM application would pass its JAR, and ship extra Python modules with `--py-files` (`.py`, `.zip`, or `.egg`). `--class` applies only to Java and Scala applications. Set `--master` to `local[*]`, `spark://HOST:PORT`, `yarn`, or `k8s://HOST:PORT`; standalone clusters do not support cluster deploy mode for Python applications ([submitting applications](https://spark.apache.org/docs/latest/submitting-applications.html)). Run `./bin/spark-submit --help` to list all options.
