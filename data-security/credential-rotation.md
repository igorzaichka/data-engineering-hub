# Credential Rotation

Reviewed 2026-11-16. Scope: Azure Storage Shared Key, [Storage management REST 2024-01-01](https://learn.microsoft.com/en-us/rest/api/storagerp/storage-accounts/regenerate-key?view=rest-storagerp-2024-01-01), and [Key Vault Secrets REST 2025-07-01](https://learn.microsoft.com/en-us/rest/api/keyvault/secrets/set-secret/set-secret?view=rest-keyvault-secrets-2025-07-01). Cloud drill is source-checked, unexecuted. Prefer [managed identity](data-access-best-practices.md) where supported.

- **Inventory before overlap**: List every consumer, runtime identity, instance, scheduled job, secret version/reference, refresh mechanism, and key-derived SAS dependency. Assign an owner and rollback decision point. Confirm all consumers use key1 before regenerating unused key2; an unidentified key2 consumer blocks this step.
- **Create overlap**: Regenerate key2 at Storage, then publish it as secret version B through approved automation. Key Vault publication creates a version; it does not rotate or revoke the credential at Storage. Keep key1 valid while migrating. Microsoft's [dual-key rotation pattern](https://learn.microsoft.com/en-us/azure/key-vault/secrets/tutorial-rotation-dual) alternates these service keys.
- **Switch and verify**: Move every consumer to B, refresh secret references, and recreate clients holding cached key1. Test each runtime identity with a fresh connection and representative read/write. Record instance/job, version ID, time, outcome, and request correlation ID without values. A canary alone cannot clear the inventory. Before revocation, rollback means explicitly restoring version A references and recreating clients.
- **Revoke at the issuer**: After all consumers pass, regenerate key1 at Storage. Expect an isolated client still holding old key1 to fail authentication, while refreshed B clients succeed. Regeneration also invalidates dependent account SAS; migrate them first. Disabling a vault version cannot revoke an already cached Storage key. After revocation, A is unusable: repair forward with key2 or issue a fresh credential and republish.
- **Handle non-overlapping credentials separately**: A single-password service needs a coordinated pause, issuer update, vault publication, refresh, and reconnect before resuming. Record reconciliation and rollback at both systems; publishing first can temporarily advertise an unusable password. Microsoft's [single-credential example](https://learn.microsoft.com/en-us/azure/key-vault/secrets/tutorial-rotation) documents this mismatch window.

## Synthetic stale-client receipt

Assume two workers and one scheduled export. These are expected observations, not executed Azure results. [App Service references](https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references#understand-rotation) can cache versionless references for 24 hours; pinned references require a version change. Do not infer refresh from vault publication.

| Checkpoint | Worker A | Worker B | Export | Decision |
| --- | --- | --- | --- | --- |
| B published | B fresh request passes | A cached | A pinned | Block revocation; rollback available |
| Migration complete | B passes | B after client recreation passes | B fresh scheduled run passes | Record all receipts; authorize revocation |
| Old key1 regenerated | B passes | Isolated stale A request fails | B passes | Complete only after failures and retries reconcile |
