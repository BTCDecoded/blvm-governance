# Decisions

| Slug | Choice | Symbols |
|------|--------|---------|
| proposal-bus-is-not-a-write-path | The proposal store is written only through the module API | `ProposalStore::handle_event`; `create_proposal` |
| forward-only-own-governance-events | Proposal webhooks post only this module's events | `forward_governance_event`; `handle_event` |
| commons-url-wins-for-block-posts | A set `commons_url` is where this process posts blocks | `block_post_url`; `notify_block` |
| retry-count-is-total-posts | `webhook_retry_count` is the total proposal-webhook posts | `webhook_post_attempts`; `notify_governance_event` |
| proposal-webhook-needs-webhook-url | Proposal webhooks post only to `webhook_url` | `notify_governance_event`; `webhook_url` |
| proxy-forwards-only-block-bodies | The proxy forwards only JSON with a string `block_hash` | `classify_inbound`; `handle` |
