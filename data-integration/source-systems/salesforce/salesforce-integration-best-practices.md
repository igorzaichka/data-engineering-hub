# Salesforce Integration Best Practices

## Authentication and Extraction

- Use an [OAuth external client app](https://developer.salesforce.com/docs/platform/api-rest/guide/intro-oauth-and-connected-apps.html) for new integrations, with a dedicated integration identity and only required permissions. New connected-app creation is restricted from Spring '26; existing connected apps remain supported. Select credentials for the chosen OAuth flow; a password and security token are not required by every flow.
- For synchronous [REST queries](https://developer.salesforce.com/docs/platform/api-rest/guide/resources-query), follow `nextRecordsUrl` until `done` is true. The 2,000-record page size is not a total query limit. Consider [Bulk API 2.0](https://developer.salesforce.com/docs/platform/api-asynch/guide/bulk-api-2-0.html) for large asynchronous extracts; check job status and retrieve all result pages.
- Filter by [SystemModStamp](https://developer.salesforce.com/blogs/engineering/2014/11/force-com-soql-performance-tips-systemmodstamp-vs-lastmodifieddate-2) where the object exposes it. It includes system-driven updates and is indexed; verify selectivity rather than assuming every query will be fast.

## Example: Fixed Incremental Range

```sql
SELECT Id, Name, IsDeleted, SystemModStamp
FROM Account
WHERE SystemModStamp > 2026-11-15T00:00:00Z
  AND SystemModStamp <= 2026-11-16T00:00:00Z
```

Persist the upper checkpoint only after all pages are durably loaded. Upsert live rows by `Id`, protect against older updates, and reconcile late changes as in [ingestion patterns](../../data-integration.md).

- Handle deletes explicitly: [QueryAll](https://developer.salesforce.com/docs/platform/api-rest/guide/resources-queryall.html) includes soft-deleted records while retained. Apply the target's deletion or tombstone policy when `IsDeleted` is true; do not upsert these as live rows. QueryAll cannot recover purged records; monitor gaps against source retention.
- Confirm field types and object permissions. Review [formula-field limitations](./salesforce-integration-known-issues-and-behaviors.md) before relying on modification timestamps for computed values.
