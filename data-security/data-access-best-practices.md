# Data Access Best Practices

- **Separate Workload Identities**: Give ingestion, transformation, and reporting their own identities and minimum permissions. An ingestion role writes raw orders; analysts read approved marts without raw write access.

- **Inspect Inherited Permissions**: Review direct grants and role membership before approving access. [Snowflake roles inherit privileges](https://docs.snowflake.com/en/user-guide/security-access-control-overview), so a narrow direct grant can hide broader effective access.

- **Keep Secrets Out of Pipelines**: Prefer managed identity where supported; store remaining credentials in a secret manager. [Azure Data Factory guidance](https://learn.microsoft.com/en-us/azure/data-factory/secure-your-azure-data-factory) describes managed identities and Key Vault. Exclude secret values from code, examples, and logs.

- **Restrict Connection Paths**: Encrypt connections and storage, and allow only required network sources and destinations to reduce exposure beyond database grants.

- **Test Actual Consumer Access**: Classify sensitive fields before publication. Query row filters and column masks with consumer roles, including their active role context, and verify both allowed and denied results.

- **Sanitize Development Copies**: Use synthetic or sanitized extracts. [Snowflake dynamic masking](https://docs.snowflake.com/en/user-guide/security-column-ddm-intro) changes query results, leaving stored values unchanged; an authorized unmasked export still contains sensitive data.

- **Verify Retention Across Copies**: Apply the [owner's policy](../data-governance/data-contracts.md) to exports, snapshots, and backups. Account for recoverability: [Azure Blob soft delete](https://learn.microsoft.com/en-us/azure/storage/blobs/soft-delete-blob-overview) retains deleted data during its configured window.

- **Review Access Activity**: Audit grants and data access; route unexpected privilege changes or bulk exports to the responsible team with documented investigation steps.
