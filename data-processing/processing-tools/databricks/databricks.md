# Databricks

[Databricks](https://www.databricks.com/) is a unified, open analytics platform for building, deploying, sharing, and maintaining enterprise-grade data, analytics, and AI solutions at scale. The Databricks Data Intelligence Platform integrates with cloud storage and security in your cloud account, and manages and deploys cloud infrastructure on your behalf.

Links:

1. Documentation - <https://www.databricks.com/databricks-documentation>
2. New releases - <https://docs.databricks.com/en/release-notes/product/index.html>
3. Solutions - <https://www.databricks.com/solutions/accelerators>
4. Blog - <https://www.databricks.com/blog>
5. Learning - <https://www.databricks.com/learn>
6. Knowledge base - <https://kb.databricks.com/>

## Known Issues and Troubleshooting

- Refer to the [Apache Spark issues and behaviors](https://issues.apache.org/jira/projects/SPARK/issues/) for existing problems and their behavior.
- For errors and troubleshooting related to Databricks Git folders, check [this guide](https://docs.databricks.com/en/repos/errors-troubleshooting.html).
- To troubleshoot compute issues, refer to [this documentation](https://docs.databricks.com/en/compute/troubleshooting/index.html).
- For troubleshooting Databricks on Azure, visit [this page](https://learn.microsoft.com/en-us/azure/databricks/scenarios/frequently-asked-questions-databricks).
- Search for existing issues on the [Databricks Knowledge base](https://kb.databricks.com/en_US/all-articles).
- The Azure Databricks Notebook Activity and Compute Linked service in [Azure Data Factory](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-databricks-notebook#create-a-pipeline) come with several limitations. If you need to execute Databricks from Azure Data Factory, it's advisable to use the [Databricks Jobs API](https://techcommunity.microsoft.com/t5/analytics-on-azure-blog/leverage-azure-databricks-jobs-orchestration-from-azure-data/ba-p/3123862). In fact, it is more efficient to bypass Azure Data Factory altogether and run the Databricks Jobs API directly from your orchestration tool.
