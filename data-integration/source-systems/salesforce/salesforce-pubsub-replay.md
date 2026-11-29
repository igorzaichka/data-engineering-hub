# Salesforce Pub/Sub Replay and Recovery

Reviewed: 2026-11-16. Scope: Salesforce Pub/Sub API v1 (`eventbus.v1`), ordinary `Subscribe`, enabled Account CDC and high-volume platform events. The [official proto](https://github.com/forcedotcom/pub-sub-api/blob/main/pubsub_api.proto) defines v1; CDC subscriptions use the current event schema rather than a pinned REST version. Resolve each schema ID before decoding. Provider example: source-checked, unexecuted.

## Store Position Separately from Identity

- **Save opaque bytes after durable processing.** Persist Replay ID with org, topic and subscription generation; encode bytes losslessly for storage. `CUSTOM` resumes after that position. Never increment, compare numerically or infer missing events from Replay IDs. Salesforce guarantees [72-hour retention](https://developer.salesforce.com/docs/platform/pub-sub-api/guide/event-message-durability.html); maintenance can reset retained history, and older availability is not a recovery promise.
- **Deduplicate by event identity.** Platform events expose `ConsumerEvent.event.id`; CDC events do not. For ordinary CDC, use an application receipt key `(org, entityName, transactionKey, sequenceNumber, recordId)` after expanding `recordIds`; persist it with the target change. The [CDC header](https://developer.salesforce.com/docs/platform/change-data-capture/guide/cdc-event-fields-header.html) describes transaction and sequence identity. Replay ID alone is unsuitable for permanent deduplication. Treat CDC gap/overflow notifications as reconciliation signals.

## Fixture: Retained or Expired Cursor

Assume Account target `{A:10, B:20}`, last durable cursor `rA`; `rA`, `rB` and `rC` denote opaque byte arrays. CDC UPDATE `T7/1` sets A to 15 at rB; DELETE `T8/1` removes B at rC.

| Recovery | Action | Expected state |
| --- | --- | --- |
| 2-hour outage; rA retained | Subscribe CUSTOM rA; apply rB twice, then rC; commit receipts with effects | `{A:15}`, two receipts; durable cursor rC |
| 80-hour outage; rA rejected | Stop normal publication; execute rebootstrap below | `{A:15}` after reconciliation; new generation/cursor |
| Platform event P delivered twice | Insert receipt keyed by `event.id=P` with business effect | One effect |

- **Rebootstrap with an explicit boundary.** Do not silently switch an expired cursor to `LATEST`. For a bounded repair, pause source writes, establish and durably record a new subscription boundary, fully extract current Accounts into staging, compare keys to remove B, then publish the validated replacement before resuming writes and buffered events. This assumes writers can be paused throughout the boundary/extract; otherwise use a designed overlap protocol with version checks and delete reconciliation.
- **Escalate unrecoverable event history.** A current-record snapshot repairs a CDC mirror, not missing historical transitions. Platform-event business effects require a producer outbox/archive or authoritative business reconciliation; absent either, record the gap as unresolved. See [Subscribe flow control](https://developer.salesforce.com/docs/platform/pub-sub-api/references/methods/subscribe-rpc.html); request only what durable processing can handle.
