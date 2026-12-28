# proxy-forwards-only-block-bodies

Status: current
Symbols: `classify_inbound`; `handle`; `serve`

## Choice

The proxy forwards a POST only when the JSON body has a string `block_hash`. Other JSON is acknowledged with 204 and not forwarded. Invalid JSON is 400.

## Because

`classify_inbound` returns `Block` only when `block_hash` is a JSON string. Any other parsed object, including a GitHub ping or a proposal payload, is `Ignore` and `handle` answers 204. A parse error is `Bad` and 400. `forward_block` posts the original bytes to `{commons_url}/webhooks/block`. GitHub keeps calling commons at `/webhooks/github`. This process does not accept those webhooks.

A later agent that forwarded every POST would send GitHub or proposal bodies to the commons block route. A later agent that returned 400 for a non-block JSON body would make a quiet ignore look like a client error.

## Rejected

Forwarding every inbound POST. Returning 400 for JSON that is not a block body. Requiring more than a string `block_hash` before forwarding.

## Falsify

`handle` forwards a body whose JSON has no string `block_hash`, or it returns 400 for parsed JSON that is not a block body.

## Anchors

`classify_inbound`, `handle`, and `serve` in `src/proxy.rs`.
