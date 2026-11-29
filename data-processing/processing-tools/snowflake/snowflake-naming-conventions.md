# Snowflake Naming Conventions

**User Accounts**: Use email addresses as they are unique within an organization. For service accounts, adopt the format `[ENV]_[PROJECT/PROGRAM]_[APP_CODE]_USER`.

**Roles**: `[PROJECT/PROGRAM]_[ROLE_NAME](_ROLE_PURPOSE)`

**Virtual Warehouses**: `[ENV]_[PROJECT/PROGRAM]_[APP_CODE]_[WH_SIZE]`

**Databases**: `[ENV]_[PROJECT/PROGRAM](_DATA_LAYER)`

**Schemas**: `[PROJECT/PROGRAM](_DATA_LAYER)_[DATA_GROUPING]`. Group data by source name or normalization technique for better organization.

**Schema Objects**: Adhere to these naming conventions:

- **Table**: `[FUNCTIONAL_PREFIX]_[TABLE_NAME]`
- **View**: `[FUNCTIONAL_PREFIX]_[VIEW_NAME]`
- **Materialized View**: `[FUNCTIONAL_PREFIX]_[VIEW_NAME]_MV`
- **Integration**: `[NAME]_[TYPE]_[SUB_TYPE]_INT`
- **File Format**: `[NAME]_[FORMAT]_FF`
- **Stage**: `[NAME]_[TYPE]_STG`
- **Snowpipe**: `[NAME]_PIPE`
- **Stored Procedure**: `[NAME]_SP`
- **Function**: `[NAME]_FN`
- **Stream**: `[NAME]_STREAM`
- **Task**: `[NAME]_TASK`
- **Sequences**: `[NAME]_SEQ`

The functional prefix for tables, views, and materialized views should indicate the type or purpose of the table/view (e.g., "FACT", "DIM", "STG", "REPORT").
[Identifiers](https://docs.snowflake.com/en/sql-reference/identifiers) can contain up to 255 characters, must start with a letter or underscore, and cannot be a reserved word in Snowflake. For case sensitivity, enclose names in quotation marks.
Identifiers must be unique within the context of the object type and the “parent” object.
