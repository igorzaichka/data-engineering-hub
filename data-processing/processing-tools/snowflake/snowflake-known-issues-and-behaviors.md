# Known Issues and Behaviors

1. The statement "queryID" was aborted due to exceeding the [20 statements limit](https://community.snowflake.com/s/article/Query-Failed-with-Lock-Exceeds-Error). Snowflake sets a limit on the number of queries that can wait for a lock on the same resource to prevent long waiting times and idle threads. As an OLAP system, Snowflake does not support OLTP system load by default. The current limit is 20, which includes the first query that locks the resource.
__Possible Solutions__:
    - Consider using [Unistore](https://www.snowflake.com/en/data-cloud/workloads/unistore/), Snowflake's solution to bridge the gap between OLAP and OLTP systems.
    - Submit a support request to Snowflake to increase the limit of concurrent statements.
    - Reorganize your data pipeline to reduce the number of concurrent writes to the same table - [from OLTP load to OLAP](https://resultant.com/blog/technology/overcoming-concurrent-write-limits-in-snowflake/#:~:text=Snowflake%20has%20a%20built%2Din,MERGE).
2. Materialized views have [several limitations](https://docs.snowflake.com/en/user-guide/views-materialized#limitations-on-creating-materialized-views) that need to be considered when creating a specific data set to persist. It may be more beneficial to use [Dynamic tables](https://docs.snowflake.com/en/user-guide/dynamic-tables-intro) and adjust the refresh rate based on your requirements.
