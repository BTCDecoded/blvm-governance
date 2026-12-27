# forward-only-own-governance-events

Status: current
Symbols: `forward_governance_event`; `GovernanceWebhookClient::handle_event`; `notify_governance_event`

## Choice

A governance proposal webhook is posted only when `source_module` equals this module's id. A foreign module's `GovernanceProposal*` event is not posted.

## Because

`handle_event` maps `GovernanceProposalCreated`, `GovernanceProposalVoted`, and `GovernanceProposalMerged` to webhook kinds. It then requires `forward_governance_event(source_module, module_id)`. That helper is true only when `module_id` is non-empty and the two strings match. This module publishes those names after its own API writes. Another loaded module can publish the same names. Posting those would forward a record this module did not write.

A later agent that posted every `GovernanceProposal*` event would send another module's payload to `webhook_url`. An empty `module_id` also refuses the post.

## Rejected

Posting a governance webhook for any module's `GovernanceProposal*` event. Treating an empty `module_id` as a match. Using the event name alone as proof that this module published it.

## Falsify

`handle_event` posts a governance webhook whose `source_module` is not this module's id, or it posts when `module_id` is empty.

## Anchors

`forward_governance_event` and `handle_event` in `src/webhook.rs`.
