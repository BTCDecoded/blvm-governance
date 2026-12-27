# retry-count-is-total-posts

Status: current
Symbols: `webhook_post_attempts`; `webhook_retry_count`; `notify_governance_event`

## Choice

`webhook_retry_count` is the total number of proposal-webhook posts. An omitted count, or `Some(0)`, posts once. The client stops after a success. Block posts do not use this count.

## Because

`webhook_post_attempts` returns the set count when it is greater than zero, otherwise 1. `notify_governance_event` loops that many times and returns on the first success. The field is named retry, so a later agent would treat `Some(3)` as one post plus three retries. `notify_block` posts once and does not read `webhook_retry_count`.

A later agent that added the first post to the count would send four times for `Some(3)`. A later agent that treated `Some(0)` as no posts would silence an omitted-style zero. Applying the same loop to `notify_block` would retry every new block.

## Rejected

Treating `webhook_retry_count` as extra attempts after the first post. Treating `Some(0)` as zero posts. Retrying `notify_block` with the same count.

## Falsify

`webhook_post_attempts(Some(3))` is not 3, or `notify_governance_event` keeps posting after a success, or `notify_block` loops on `webhook_retry_count`.

## Anchors

`webhook_post_attempts` and `notify_governance_event` in `src/webhook.rs`. `webhook_retry_count` in `src/config.rs`.
