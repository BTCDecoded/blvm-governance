# commons-url-wins-for-block-posts

Status: current
Symbols: `block_post_url`; `notify_block`; `serve`

## Choice

When `commons_url` is set, this process posts its own blocks to `{commons_url}/webhooks/block`. `webhook_url` is used only when `commons_url` is absent.

## Because

`block_post_url` returns the commons block path first. `notify_block` posts to that URL. The proxy machine can also have a `webhook_url` that points at its own listen address. Preferring `webhook_url` would make that process post blocks back to itself. A leaf node with only `webhook_url` still posts to that URL. Empty or whitespace values count as unset.

A later agent that always posted to `webhook_url` would loop the proxy into its own listener. A later agent that required both URLs would silence a leaf that only set `webhook_url`.

## Rejected

Posting blocks to `webhook_url` when `commons_url` is set. Posting nowhere when only `webhook_url` is set. Treating a blank `commons_url` as a commons base.

## Falsify

`block_post_url` returns `webhook_url` while `commons_url` is a non-empty string, or `notify_block` posts to a different URL than `block_post_url` returns.

## Anchors

`block_post_url` in `src/proxy.rs`. `notify_block` in `src/webhook.rs`. Proxy spawn in `src/main.rs`.
