# proposal-bus-is-not-a-write-path

Status: current
Symbols: `ProposalStore::handle_event`; `create_proposal`; `record_vote`; `record_merged`

## Choice

The proposal store is written only through the module API. A `ModuleEvent` on the bus does not create a proposal, record a vote, or mark a merge.

## Because

`ProposalStore::handle_event` ignores its argument and returns `Ok`. `GovernanceModuleApi` is the write path: `create_proposal`, `record_proposal_vote`, and `record_proposal_merged` call the store, then publish the matching event. Any loaded module can publish those event names. Applying a bus payload would let a foreign module rewrite this store.

A later agent that treated `GovernanceProposalCreated` on the bus as a create would accept a proposal this module never stored through its API. The handler stays so event delivery still has a store call. That call does not write.

## Rejected

Creating, voting, or merging from a `ModuleEvent` payload. Trusting `source_module` on the bus as proof that this module wrote the proposal. Dropping `handle_event` in a way that also drops the webhook path.

## Falsify

`ProposalStore::handle_event` inserts a proposal, appends a vote, or sets `Merged` from the event payload.

## Anchors

`ProposalStore::handle_event` in `src/proposals.rs`. `GovernanceModuleApi` in `src/api.rs`. `on_governance_event` in `src/module.rs`.
