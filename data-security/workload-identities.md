# Secretless Workload Identities

Scope: Azure Data Factory (ADF) v2 Copy activity, `AzureBlobStorage` linked services, Azure integration runtime, and StorageV2 accounts in one Microsoft Entra tenant; rolling documentation reviewed 2026-11-16. Configuration and outcomes below are source-checked, unexecuted.

- **Bind identity to the workload**: Enable the factory's system-assigned identity and record its principal/object ID as `P`. [ADF obtains Entra tokens for that identity](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-service-identity); its lifecycle follows the factory. A replacement factory needs fresh permission assignments. Restrict who can edit and run pipelines because those operations use the factory's access.
- **Scope data permissions**: Grant `P` these container-level [Blob data roles](https://learn.microsoft.com/en-us/azure/storage/blobs/assign-azure-role-data-access). Assume private containers, no inherited grants, and reachable endpoints; management permissions alone do not establish data access. Contributor also permits reading and deleting destination blobs, so this example does not enforce a write-only sink.

| Principal | Resource scope | Role | Expected operation |
| --- | --- | --- | --- |
| P | `<source-account>/blobServices/default/containers/incoming` | Storage Blob Data Reader | Read `sample.csv`: allowed; write/delete: denied |
| P | `<destination-account>/blobServices/default/containers/curated` | Storage Blob Data Contributor | Write/read/delete `sample.csv`: allowed |
| P | `<source-account>/blobServices/default/containers/payroll` | None | Read `sample.csv`: denied |
| P | `<destination-account>/blobServices/default/containers/restricted` | None | Write `sample.csv`: denied |

Scopes above abbreviate `/subscriptions/<subscription>/resourceGroups/<group>/providers/Microsoft.Storage/storageAccounts/<account>/...`; assign each role at its full container resource ID.

## Connector configuration and checks

- **Select the supported authentication**: Create source linked service `SourceBlob` using the following [system-assigned identity configuration](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-blob-storage#system-assigned-managed-identity-authentication); create `TargetBlob` with `https://<destination-account>.blob.core.windows.net/` as its endpoint. Omitting key, SAS, and credential properties selects the documented system identity flow.

```json
{
  "name": "SourceBlob",
  "properties": {
    "type": "AzureBlobStorage",
    "typeProperties": {
      "serviceEndpoint": "https://<source-account>.blob.core.windows.net/",
      "accountKind": "StorageV2"
    }
  }
}
```

- **Test through ADF**: Configure Binary datasets with `AzureBlobStorageLocation` for `incoming/sample.csv` and `curated/sample.csv`. Run a Copy and compare synthetic file bytes. Then change only the source container to `payroll`, and only the sink container to `restricted` in separate runs: expect authorization failures and no new target blob. Test source write/delete separately with the same identity; retain run IDs, principal ID, and storage error details. A linked-service connection test alone cannot prove these object permissions.
- **Verify boundaries**: This connector supports both managed identity types; a user-assigned identity requires attachment and an ADF credential reference. Legacy `AzureStorage` linked services lack this flow. Mapping Data Flow does not support managed identity authentication when Blob soft delete is enabled. Recheck activity-specific restrictions before switching. Network access remains a separate prerequisite.
- **Keep tenant assumptions explicit**: Direct managed identity access [does not support another directory/tenant](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/managed-identities-faq#can-i-use-a-managed-identity-to-access-a-resource-in-a-different-directorytenant). Review other connectors' authentication contracts individually; [secretless authentication](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/secretless-authentication) does not make one ADF identity flow universal. See the [access basics](./data-access-best-practices.md) for credential handling when a connector needs another method.
