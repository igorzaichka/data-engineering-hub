# Apache Spark

[Apache Spark](https://spark.apache.org/) is an open-source engine for large-scale, distributed data processing with built-in libraries for SQL, streaming, machine learning, and graph workloads ([Spark overview](https://spark.apache.org/docs/latest/)):

- One engine serves batch, streaming, SQL, and ML code written in Python, Scala, Java, SQL, or R (deprecated), and the same program runs locally or on a cluster.
- Spark splits work into tasks that run next to the data partitions they read, so a job scales by adding executors rather than by moving all data to one machine.
- The driver plans the work and schedules tasks; a cluster manager supplies the executor processes that run them.

Links:

1. News and releases - <https://spark.apache.org/news/>
2. Source code - <https://github.com/apache/spark>
3. Issues tracker - <https://issues.apache.org/jira/projects/SPARK/issues/>
4. Official documentation - <https://spark.apache.org/docs/latest/>
5. Actions - [RDD actions](https://spark.apache.org/docs/latest/rdd-programming-guide.html#actions) and [DataFrame API reference](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/dataframe.html)
6. PySpark style guides - [Palantir](https://github.com/palantir/pyspark-style-guide) and [MrPowers](https://github.com/MrPowers/spark-style-guide/blob/main/PYSPARK_STYLE_GUIDE.md)

## Spark’s Basic Architecture

The diagram shows how the main Spark 4.x components layer on each other ([Spark overview](https://spark.apache.org/docs/latest/), [cluster mode overview](https://spark.apache.org/docs/latest/cluster-overview.html)).

```mermaid
flowchart TB
    subgraph apis["Language APIs"]
        direction LR
        sql["SQL"]
        python["Python (PySpark)"]
        scala["Scala"]
        java["Java"]
        r["R (SparkR, deprecated since 4.0)"]
    end
    subgraph libs["Libraries"]
        direction LR
        sqldf["Spark SQL and DataFrames"]
        streaming["Structured Streaming"]
        mllib["MLlib"]
        graphx["GraphX"]
    end
    core["Spark Core: task scheduling, memory management, RDDs"]
    subgraph managers["Cluster managers"]
        direction LR
        standalone["Standalone"]
        yarn["Hadoop YARN"]
        k8s["Kubernetes"]
    end
    subgraph storage["Data sources and storage"]
        direction LR
        files["HDFS and cloud object storage"]
        tables["Catalog tables"]
        external["JDBC, Kafka, other connectors"]
    end
    apis --> libs
    libs --> core
    core --> managers
    core --> storage
```

### Spark Applications

A Spark application is one driver process plus a set of executor processes that belong only to that application ([cluster mode overview](https://spark.apache.org/docs/latest/cluster-overview.html)).

```mermaid
flowchart LR
    subgraph driver["Driver process"]
        session["SparkSession and SparkContext"]
        scheduler["DAG and task schedulers"]
    end
    manager["Cluster manager: Standalone, YARN, or Kubernetes"]
    subgraph workers["Worker nodes"]
        exec1["Executor 1: tasks and cached data"]
        exec2["Executor 2: tasks and cached data"]
    end
    session -->|"request resources"| manager
    manager -->|"launch executors"| workers
    scheduler -->|"send tasks"| exec1
    scheduler -->|"send tasks"| exec2
    exec1 -.->|"status and results"| scheduler
    exec2 -.->|"status and results"| scheduler
```

1. The driver runs the application's `main()` code and owns the `SparkSession`, which wraps the `SparkContext`. It:
    - turns user code into jobs, stages, and tasks
    - asks the cluster manager for executors and sends tasks to them
    - tracks task progress and collects results returned to the program
2. Executors are JVM processes on worker nodes. They:
    - run the tasks the driver assigns
    - keep cached or persisted data in memory or on disk
    - report task status and results to the driver

The cluster manager (Standalone, YARN, or Kubernetes) allocates cluster resources and can host several Spark applications at once, each isolated in its own executors ([cluster mode overview](https://spark.apache.org/docs/latest/cluster-overview.html)). Each driver serves a web UI, by default on port 4040, with jobs, stages, storage, environment, and executor details ([web UI](https://spark.apache.org/docs/latest/web-ui.html)). With [Spark Connect](https://spark.apache.org/docs/latest/spark-connect-overview.html), a thin client sends unresolved plans to a remote Spark server that hosts the driver.

### Spark’s language APIs

- Scala - Spark itself is written mainly in Scala ([Scala API](https://spark.apache.org/docs/latest/api/scala/org/apache/spark/index.html))
- [Java](https://spark.apache.org/docs/latest/api/java/index.html)
- Python as [PySpark](https://spark.apache.org/docs/latest/api/python/index.html)
- [SQL](https://spark.apache.org/docs/latest/api/sql/index.html) - Spark SQL uses an ANSI-compliant dialect by default in Spark 4.x ([ANSI compliance](https://spark.apache.org/docs/latest/sql-ref-ansi-compliance.html)).
- R as [SparkR](https://spark.apache.org/docs/latest/sparkr.html) - deprecated since Spark 4.0.0 and planned for removal in a future release.

PySpark DataFrame and SQL operations are planned and executed by the JVM engine; the Python driver talks to the JVM through Py4J, and only Python-native functions or data, such as Python and pandas UDFs or RDD API lambdas, run in Python worker processes on executors ([PySpark debugging guide](https://spark.apache.org/docs/latest/api/python/development/debugging.html)).

### Spark Abstractions

Spark exposes two API levels ([SQL programming guide](https://spark.apache.org/docs/latest/sql-programming-guide.html), [RDD programming guide](https://spark.apache.org/docs/latest/rdd-programming-guide.html)):

1. Structured APIs:
    - Datasets - typed distributed collections, available in Scala and Java
    - DataFrames - Datasets organized into named columns, available in every language API; in Scala, `DataFrame` is an alias for `Dataset[Row]`. Prefer them for most workloads because the optimizer can plan them.
    - SQL tables and views - catalog objects that can be queried with SQL or loaded as DataFrames
2. Low-level APIs:
    - Resilient Distributed Datasets (RDDs) - partitioned collections of arbitrary objects without a schema
    - Shared variables - broadcast variables and accumulators

All of these represent data distributed across the cluster. They are immutable: each transformation returns a new object instead of changing its input.

#### Partitions

A partition is a chunk of rows processed by a single task, so partitioning determines how work spreads across the cluster:

- 1 partition - one task per stage, regardless of how many executors exist
- many partitions, few cores - tasks queue and run a few at a time
- concurrent tasks per stage are limited by the smaller of the partition count and the total executor task slots (executor cores divided by `spark.task.cpus`) ([configuration](https://spark.apache.org/docs/latest/configuration.html))

#### Transformations

A transformation, such as `filter`, `select`, or `join`, describes a new dataset derived from an existing one ([RDD programming guide](https://spark.apache.org/docs/latest/rdd-programming-guide.html#transformations)). Transformations fall into two groups:

- Narrow transformations: each output partition depends on one input partition, so no data moves between executors. Examples: `filter`, `select`, `withColumn`.
- Wide transformations: an output partition depends on many input partitions, so Spark shuffles data across the cluster. Examples: `groupBy`, `join`, `repartition`.

Spark evaluates transformations lazily: it only records them until an action runs. When an action runs, Spark:

- collects the recorded transformations into a logical plan
- optimizes the plan and chooses a physical execution strategy
- splits the work into stages at shuffle boundaries and runs their tasks on executors

#### Actions

An action asks Spark to produce a result, which starts a job ([RDD programming guide](https://spark.apache.org/docs/latest/rdd-programming-guide.html#actions)). Common action types:

- display rows in the console, for example `show()`
- return data to the driver as native objects, for example `collect()`, `take()`, or `count()`
- write results to an external data source, for example `df.write.save()`

To obtain the __execution plan__ of operations in Spark, use [EXPLAIN](https://spark.apache.org/docs/latest/sql-ref-syntax-qry-explain.html) statement or [PySpark explain()](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.explain.html) method. See also the [RDD actions](https://spark.apache.org/docs/latest/rdd-programming-guide.html#actions) list.

### Structured Spark Types

Structured APIs work with Spark SQL data types rather than the host language's types. The [Catalyst](https://www.databricks.com/glossary/catalyst-optimizer) optimizer tracks these types throughout planning, and each language API maps its own types to them ([data types reference](https://spark.apache.org/docs/latest/sql-ref-datatypes.html)). For the Python mapping, see [internal type representations](pyspark-internal-type-representations.md).

__Core Classes types__:

- [Column](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.Column.html) - an expression over a DataFrame's values; values can be simple (integer, string), complex (array, map, struct), or null
- [Row](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.Row.html) - a single record of a DataFrame

### Structured API Execution

SQL, DataFrame, and Dataset code all pass through the same Catalyst planning pipeline ([Catalyst optimizer](https://www.databricks.com/glossary/catalyst-optimizer), [EXPLAIN](https://spark.apache.org/docs/latest/sql-ref-syntax-qry-explain.html)).

```mermaid
flowchart TD
    code["User code: SQL, DataFrame, or Dataset"] --> unresolved["Unresolved logical plan"]
    unresolved --> analysis["Analysis"]
    catalog[("Catalog")] --> analysis
    analysis --> resolved["Resolved logical plan"]
    resolved --> optimize["Catalyst logical optimization"]
    optimize --> optimized["Optimized logical plan"]
    optimized --> planning["Physical planning"]
    planning --> candidates["Candidate physical plans"]
    candidates --> cost["Cost model and statistics"]
    cost --> selected["Selected physical plan"]
    selected --> codegen["Code generation"]
    codegen --> rdds["RDD operations: stages and tasks on executors"]
```

1. Spark parses SQL text, or records DataFrame and Dataset calls, as an unresolved logical plan.
2. The analyzer resolves table, column, and function names against the catalog; unknown names fail with an analysis error.
3. The optimizer rewrites the resolved plan with rule-based optimizations such as predicate pushdown, column pruning, and constant folding.
4. The planner maps the optimized logical plan to physical operators, using statistics to pick strategies such as broadcast or sort-merge joins ([performance tuning](https://spark.apache.org/docs/latest/sql-performance-tuning.html)).
5. Whole-stage code generation compiles parts of the selected plan into JVM bytecode, which runs as RDD operations.
6. The driver splits the job into stages and sends tasks to executors. With Adaptive Query Execution (enabled by default), Spark can re-optimize the remaining plan using runtime shuffle statistics ([AQE](https://spark.apache.org/docs/latest/sql-performance-tuning.html#adaptive-query-execution)).
7. Results go back to the driver or to an external storage system.

`EXPLAIN EXTENDED` or `df.explain(mode="extended")` prints the parsed, analyzed, optimized, and physical plans.
