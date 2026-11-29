# GitHub API Rate Limits and Retry Budgets

Reviewed: 2026-11-16. Scope: read-only GitHub.com REST ingestion with `X-GitHub-Api-Version: 2026-03-10`; see [API version support](https://docs.github.com/en/rest/about-the-rest-api/api-versions). Policy arithmetic below is synthetic; provider responses are source-checked, unexecuted.

## Classify Before Retrying

GitHub's [rate-limit documentation](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api) distinguishes primary quota exhaustion from secondary throttling. A `403` alone does not identify a retryable limit.

| Response / evidence | Required action |
| --- | --- |
| Any classified rate-limit response with `Retry-After` | Wait at least that many seconds; when remaining is zero, also wait until after the primary reset if later. |
| `403`/`429`, `x-ratelimit-remaining: 0` | Wait until after `x-ratelimit-reset` (UTC epoch seconds) and any supplied Retry-After; include clock-skew margin. |
| Secondary-limit message, no Retry-After, remaining nonzero | Wait at least 60 seconds, then increase delays exponentially on repeat failures. |
| `401`, permission `403`, missing-resource `404`, invalid-input `422` | Stop automatic retries; repair credentials/access/request. Inspect body: `422` can also indicate abuse, requiring separate classification. |
| Transient `502`/`503`/`504` or transport failure on GET | Apply bounded backoff; preserve the page checkpoint. Do not generalize safe GET replay to mutations. |

These waits follow GitHub's [retry guidance](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api). Never shorten a server wait to fit a local deadline; defer the request instead.

## Fixture: Cap Attempts and Wall Time

- **Set both budgets.** Policy: at most four total attempts, including the first; 250-second elapsed deadline; each request gets at most five seconds; secondary waits are `60,120,240` seconds plus nonnegative jitter. Include queueing, request time and sleeps in elapsed time. Before starting or sleeping, reserve the full next request timeout; cancel at the deadline. For this deterministic fixture jitter is zero.

| Attempt | Request interval | Secondary response | Next decision |
| --- | --- | --- | --- |
| 1 | t=0–5 | No retry headers | Sleep 60; next at 65 |
| 2 | t=65–70 | No retry headers | Sleep 120; next at 190 |
| 3 | t=190–195 | No retry headers | `195+240+5=440>250`; defer |

Expected: three requests, 180 seconds of sleep, stop at t=195 with checkpoint unchanged; attempt four is never issued. If shorter server waits permit four attempts, the attempt cap still forbids a fifth. Missing/malformed limit metadata must not trigger a tight loop.

## Coordinate Workers Sharing Capacity

- **Share admission and cooldown.** Use one queue/coordinator per actual quota principal and resource bucket: user tokens share user quota; installation tokens share installation quota. Publish cooldowns atomically so idle workers do not replace throttled ones. Count retries against shared capacity; keep an elapsed deadline per extraction.
- **Separate rate from concurrency.** Pace admissions and bound simultaneous requests independently; GitHub recommends serial requests. Its published secondary ceilings include 100 concurrent REST/GraphQL requests and 900 REST points/minute, with additional undisclosed limits. These are ceilings, not throughput promises. A semaphore alone cannot limit requests per minute; independent per-worker sleeps cannot coordinate a shared budget.
