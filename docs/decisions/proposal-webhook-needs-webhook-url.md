# proposal-webhook-needs-webhook-url

Status: current
Symbols: `notify_governance_event`; `webhook_url`; `commons_url`

## Choice

A proposal webhook posts only to `webhook_url`. A set `commons_url` enables the client and routes block posts. It does not send proposal events to commons.

## Because

The client is enabled when `block_post_url` finds either URL. `notify_block` then uses that helper, so a set `commons_url` receives blocks. `notify_governance_event` returns `Ok` when `webhook_url` is absent, even if the client is enabled. The proxy machine leaves `webhook_url` empty and sets `commons_url`. Proposal events on that machine stay unposted.

A later agent that sent proposal events through `block_post_url` would post `proposal_created` payloads to `{commons_url}/webhooks/block`. Commons expects block bodies there. A later agent that disabled the client whenever `webhook_url` was empty would also stop block posts on the proxy.

## Rejected

Posting proposal events to `commons_url`. Disabling the whole client when `webhook_url` is empty and `commons_url` is set. Treating `enabled` as proof that proposal webhooks have a destination.

## Falsify

`notify_governance_event` posts when `webhook_url` is absent, or it posts to the commons block URL.

## Anchors

`notify_governance_event` and `GovernanceWebhookClient::new` in `src/webhook.rs`. `block_post_url` in `src/proxy.rs`.
