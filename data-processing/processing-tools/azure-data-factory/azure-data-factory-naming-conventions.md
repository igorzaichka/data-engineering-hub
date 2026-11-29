# Azure Data Factory Naming Conventions

Naming rules limitations from Azure - <https://learn.microsoft.com/en-us/azure/data-factory/naming-rules>

**Linked services**: `LS_[SOURCE_IDENTIFIER]`

**Datasets**: `DS_[SOURCE_IDENTIFIER]`

**Pipelines**: `PL_[TYPE]_[NAME]`
`[TYPE]` can be:
TRANS: Pipeline with transformations
DATA: Pipeline with DataMovements
COPY: Pipeline with Copy Activities

**Data Flows**: `DF_[NAME]`

**Activities**: `ACT_[TYPE]_[NAME]`
`[TYPE]` can be:
COPY: Copy activity
SPRC: Stored procedure activity
DATABRICKS: Databricks activity
CUSTOM: Custom activity
SCRIPT: Script activity
FAIL: Fail activity
LOOKUP: Lookup activity
FILTER: Filter activity
VALIDATE: Validation activity
SETVAR: Set Variable Activity
WEB: Web Activity
WAIT: Wait Activity

**Triggers**: `TRG_[TYPE]_[NAME]`
`[TYPE]` can be:
SCH: Scheduled trigger
TUMBLING: Tumbling window trigger
EVENT: Event-based trigger

**Integration Runtimes**: `IR_[NAME]`

**Parameters**: `P_[NAME]`

**Variables**: `V_[NAME]`
