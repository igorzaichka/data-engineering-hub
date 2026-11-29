# Azure Data Factory

[Azure Data Factory](https://learn.microsoft.com/en-us/azure/data-factory/introduction) - a cloud-based data integration service that allows you to create, schedule, and orchestrate data workflows to ingest, prepare, transform, and move data between different storage and processing systems.

Links:

1. Documentation - <https://learn.microsoft.com/en-us/azure/data-factory/>
2. Azure Status - <https://azure.status.microsoft/en-us/status>
3. New releases - <https://learn.microsoft.com/en-us/azure/data-factory/whats-new>
4. Limitations - <https://learn.microsoft.com/en-us/fabric/data-factory/data-factory-limitations>
5. Learning - <https://learn.microsoft.com/en-us/training/modules/intro-to-azure-data-factory/> and <https://learn.microsoft.com/en-us/azure/data-factory/data-factory-tutorials>
6. Community forum - <https://techcommunity.microsoft.com/t5/azure-data-factory/bd-p/AzureDataFactory>

## Best Practices

- Use Copy Activity Over Data Flow for Simple Data Movement: Copy Activity in Azure Data Factory is more performance-efficient for simple data movement without transformation. [Decision table.](https://learn.microsoft.com/en-us/fabric/get-started/decision-guide-pipeline-dataflow-spark)
- Use Mapping Data Flow for Complex Transformations: it allows to visually design and implement complex transformations for the incoming data. Data flows are executed as activities within Azure Data Factory pipelines that use scaled-out Apache Spark [clusters](https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-overview#what-are-mapping-data-flows).
