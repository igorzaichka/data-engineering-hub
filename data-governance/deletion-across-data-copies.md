# Deletion Across Data Copies

Reviewed 2026-11-16. Scope: Azure Blob Storage standard GPv2, flat namespace, versioning plus blob soft delete; [REST 2020-02-10](https://learn.microsoft.com/en-us/rest/api/storageservices/delete-blob) supports version-specific deletion and optional permanent delete. Cloud procedure is source-checked, unexecuted. Table deletion follows [table retention guidance](../data-storage/table-deletion-and-retention.md).

- **Set the decision rule**: Obtain the [data owner's policy](data-contracts.md): subject selector, scope, approved retention/holds, expiry basis, restore controls, and evidence approver. Record actual configuration and policy revision. No universal deadline is assumed. Require owners for marts, exports, caches, replicas, versions, snapshots, and backups; an unknown copy keeps the request incomplete.
- **Delete active copies**: Stop re-ingestion of the subject, delete current records and exports, and verify current queries plus downstream refreshes. Retain copy IDs, selectors, job/request IDs, timestamps, and counts without retaining deleted payloads. A successful mart query proves only current absence there.
- **Track retained copies separately**: In versioned Azure blobs, deleting current leaves a previous version; that version persists until explicitly deleted. Deleting a previous version with soft delete enabled starts its retention window. Enumerate versions and deleted objects explicitly. See [versioning behavior](https://learn.microsoft.com/en-us/azure/storage/blobs/versioning-overview#deleting-a-blob-or-version) and [soft-delete retention](https://learn.microsoft.com/en-us/azure/storage/blobs/soft-delete-blob-overview). Record expiry and recheck inventory afterward; a delete receipt alone proves neither physical cleanup nor immediate erasure.
- **Control restoration**: Restore a synthetic pre-deletion copy into an isolated location, reapply the deletion ledger, and verify target count zero and control count unchanged before release. Include regenerated exports and replicas. Keep the ledger through the last permitted recovery point; otherwise recovery can republish deleted data.
- **Close against evidence**: Resolve every copy or record an owner-approved retention exception with expiry, restrictions, and follow-up. Distinguish current deletion, retained recoverability, and verified service-level removal. Azure permanent delete, when enabled and authorized, can remove soft-deleted snapshots/versions early; it is not a blanket purge of every copy. [Permanent-delete scope](https://learn.microsoft.com/en-us/rest/api/storageservices/delete-blob#permanent-delete). Holds or unresolved copies remain visible.

## Synthetic copy receipt

Fixture: each copy initially contains subjects 41 and 42 once; request D42 targets 42. Policy P1 permits retained recovery copies until owner-recorded expiry E. Expected restore counts are `(41=1, 42=1)` before reapplication and `(41=1, 42=0)` afterward. These are expected fixture states, not execution evidence.

| Copy | Owner | Mechanism | Recovery state | Evidence / expected status |
| --- | --- | --- | --- | --- |
| Mart | Analytics | Delete 42 | Older table snapshot retained | Current 42=0; retention pending |
| Export blob | Integration | Delete current, enumerate/delete versions | Versions soft-deleted until E | Request/version IDs, expiry, later inventory; pending |
| Backup | Platform | Expire under P1; restore/reapply D42 | Recoverable until E | Backup ID, isolated restore counts; pending |
| Isolated restore | Platform | Reapply D42 before release | 42 absent after reapplication | Before/after counts and release receipt |
| Unlocated extract | Unassigned | Unknown | Unknown | **INCOMPLETE**; assign owner and locate copy |
