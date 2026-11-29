# Complete and Resumable REST Pagination

Reviewed: 2026-11-16. Scope: GitHub.com REST API, `X-GitHub-Api-Version: 2026-03-10`, `Accept: application/vnd.github+json`; see [supported API versions](https://docs.github.com/en/rest/about-the-rest-api/api-versions). Synthetic responses below are source-checked, unexecuted against GitHub.

## Follow Links and Commit Pages

- **Follow the returned `rel="next"` URL.** Start with `https://api.github.com/repos/example/orders/issues?state=all&sort=created&direction=asc&per_page=2`. Parse Link relations with an HTTP-aware library, preserving returned query parameters. Stop only when a successful response has no next relation; a remaining `prev` link is normal. Do not require `last` or stop on a guessed page count. See [GitHub pagination](https://docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api).
- **Commit data before progress.** Store run ID, API version, original filters, requested URL, next URL and completion flag alongside durable results. In one transaction, upsert page rows by issue `id` and advance the checkpoint. With separate stores, finish the idempotent write first, then checkpoint; a crash can repeat a page but cannot skip it. Prevent concurrent owners from advancing the same run.

## Fixture: Three Pages and Two Crash Points

Assume a fixed collection of five issue IDs; URLs below abbreviate the same origin/path and retain all original filters.

| Request | Returned IDs | Link response | Durable IDs / resume metadata |
| --- | --- | --- | --- |
| Initial URL, page 1 | 101, 102 | `<?state=all&sort=created&direction=asc&per_page=2&page=2>; rel="next"` | 101,102 / next=page2, complete=false |
| Exact page2 URL | 103, 104 | `<?state=all&sort=created&direction=asc&per_page=2&page=3>; rel="next"` | 101–104 / next=page3, complete=false |
| Exact page3 URL | 105 | `<?state=all&sort=created&direction=asc&per_page=2&page=2>; rel="prev"` | 101–105 / next=null, complete=true |

- **Crash before checkpoint:** page2 data written, checkpoint still page2; replay page2 upserts 103/104 without duplicates, then continues page3. With a single transaction, an uncommitted page2 rolls back instead.
- **Crash after checkpoint:** committed page2 resumes page3, yielding five unique IDs. Checkpointing page3 before page2 data is durable would permanently omit 103/104; reject that ordering.

## Bound the Completeness Claim

- **Reconcile changing collections.** Page numbers do not freeze membership. If a row disappears before page2, offsets shift and a row can be skipped; insertions/reordering can repeat rows. Stable sorting reduces churn but does not provide snapshot isolation. Use overlapping subsequent scans and ID/version reconciliation, including deletions; do not declare point-in-time completeness from pagination alone.
- **Keep endpoint semantics explicit.** The [repository issues endpoint](https://docs.github.com/en/rest/issues/issues#list-repository-issues) includes pull requests; filter `pull_request` only after processing pagination if the target needs issues alone. Apply the same [bounded retry policy](./api-rate-limit-retry-budgets.md) to each page, preserving the last durable checkpoint on failure.
