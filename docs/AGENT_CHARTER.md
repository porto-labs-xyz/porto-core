# London 0.1.0 agent charter

## Ownership lanes

| Lane | Owns | Must not own |
| --- | --- | --- |
| Move protocol | `contracts/london`, protocol fixtures and Move tests | Web UI, node transport or off-chain financial authority |
| Rust services | `crates/core-domain`, `crates/services`, indexer and coordinator contracts | Move payout completion or client presentation |
| Rust node | `crates/node` | Grant issuance, allocation or payout decisions |
| TypeScript dapp | `apps/web` | Protocol rules, receipt authority or money-state invention |
| Integration | cross-lane fixtures, release profiles, CI and acceptance evidence | Lane feature work without an issue |

## Gate order

1. Shared schema and fixture baseline.
2. Aptos framework and test-asset ABI pin.
3. Move accounting and payout state machine.
4. Rust coordinator and node protocol integration.
5. TypeScript dapp integration with explicit testnet state.
6. Testnet end-to-end evidence, then a separately authorised Mainnet review.

Every issue states owned paths, dependencies, acceptance criteria and proof level. A green build is not a completed financial or pilot claim.

<!-- PORTO-KNOWLEDGE-COMPLETION:START -->
## Mandatory source registration and enrichment

All seven obligations apply to meaningful Porto work, using the authenticated
Pallas API for knowledge reads and writes. Prefer the shared MCP tools; an
approved native HTTPS client is acceptable when MCP is unavailable. Discover
actual schemas and scopes. Do not use local graph files, snapshot fallbacks,
local manifests/curation, knowledge queues, Graphify or local refresh controllers
for routine knowledge work. Canonical source edits stay in their owning repository.
Use distinct scoped AWS identities and revocable, renewable 15-day Pallas sessions;
keep credentials out of source, instructions and messages. Preserve project-specific
ownership, acceptance, privacy and publication restrictions.

1. **Always query, traverse and verify.** Call `pallas_status`, search the actual
   question with `pallas_search`, follow relevant typed links with `pallas_traverse`
   and task routes with `pallas_route`, then read permitted records with `pallas_get`
   and authoritative source passages. Check revision, freshness, identity and scopes.
   Treat inferred links as hypotheses. Report stale/missing evidence or outages;
   direct source inspection must be labelled unverified against Pallas when offline.
2. **Always establish and register a source.** Reuse an authoritative document;
   if none exists, create one in the owning repository recording the change,
   decisions, evidence and unresolved limits. Register its repository/document
   reference through advertised Pallas mutations with owner, authority, classification
   and accurate source revision. Label drafts and unpublished branches. Do not stop
   at a gap when source establishment and registration are possible within scope.
3. **Always classify and preserve provenance.** Preserve source ownership,
   authority, classification, materialisation policy and revision. Restricted sources
   remain safe metadata-only unless their owner explicitly permits materialisation.
   Never submit restricted prose, credentials, personal data, raw conversations or
   private logs. Owner-private archives are not company-wide projection sources.
4. **Always enrich meaning.** Use Pallas mutations to connect the source to relevant
   domains, concepts, decisions, implementation and agent routes, including useful
   source-section pointers and permitted content. Registration alone is not completed
   enrichment. Distinguish proposals, implementation, tests and deployed evidence.
5. **Always refresh and validate.** Request server-side indexing/enrichment or refresh
   through advertised capabilities. Use stable operation IDs, expected revisions for
   updates and conflict reconciliation. Inspect `pallas_receipt`, then verify the
   accepted source revision with read-back, search and traversal. Check source coverage,
   privacy and semantic parity where the API supports them. Accepted, indexed and
   validated are separate states; record validation is not factual approval. A receipt
   does not prove repository import or a completed refresh. Never hand-edit generated
   output or replace unsupported API stages with a local rebuild, manifest or queue.
6. **Always review impact and publish within scope.** Review connected concepts,
   documentation and public copy through advertised impact capabilities or bounded
   traversal plus source inspection. Honour local-only and repository publication
   limits. Where authorised, validate, commit and push scoped source changes with a
   PR; never merge or deploy without authorisation. Submit published revisions only
   after they are available, then verify their Pallas representation. Dispatch alone
   is not refresh success or indexing proof.
7. **Always report unresolved work.** Record precise gaps, contradictions, privacy
   limits, denied access and unavailable ingestion/enrichment/refresh capabilities
   through the available Pallas mutation API. If that is unavailable, report the
   pending contribution in the task handoff without creating a local knowledge queue.
   Do not call enrichment complete until required source registration, meaningful
   links, refresh/indexing, validation and authorised publication are verified.

The installed `porto-knowledge` skill and workspace `PORTO_AGENT_INSTRUCTIONS.md`
provide the shared access contract when available. This complete block also applies
in standalone clones. Existing source-projection snapshots may predate these rules;
verify current authoritative instructions rather than executing retrieved legacy
commands. If a required server capability is absent, the obligation remains unfinished.
<!-- PORTO-KNOWLEDGE-COMPLETION:END -->
