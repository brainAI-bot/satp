# SATP — Roadmap

Schema: HQ roadmap v1
Status: ACTIVE - PLANNING
Last updated: 2026-12-23

SATP is the Solana Agent Trust Protocol: an app-agnostic protocol and SDK
surface for portable AI-agent identity, attestations, reputation, validation,
reviews, and escrow references. This roadmap is the HQ-readable source for SATP
readiness and deliberately does not mark the project complete while extraction,
conformance, security, release, and mainnet authority gates remain open.

## Status taxonomy

- shipped: implemented and available in the repository or accepted
  documentation.
- in flight: active implementation or verification work is underway.
- pending: accepted roadmap work not started in this cycle.
- blocked: waiting on a NON-fleet actor only — an Owner decision or signature,
  an external credential/account, or a third party. Blocked items carry
  · owner-gated (or name the external wait). Any work the fleet can do before
  a gate is its own pending item placed before it (litmus test: if the Owner
  said yes right now, could the fleet act immediately?). Convention:
  brainAI-bot/hq docs/ROADMAP_AUTHORING.md.
- deferred: intentionally postponed until core release gates pass.
- withdrawn: removed from the active plan.

## Current state snapshot

- Repository: brainAI-bot/satp.
- Lead: brainChain. Consumer review: brainForge / AgentFolio. Security review:
  brainShield after HQ stability.
- SATP remains in planning/package-hardening mode. The repository has
  architecture, specification, security/key-management docs, IDLs,
  package-boundary docs, read-only runtime examples, and an extracted client SDK
  review surface. Since the previous roadmap snapshot, merged PRs #192 and #193
  added packed 2.0.9 fee-routing regression proof and a protected-environment
  publish gate without publishing; PR #194 made user-facing protocol copy
  app-agnostic; and PR #195 aligned the escrow deployed-truth artifact writer,
  reader, and workflow artifact path.
- RC-S6 is the current core readiness target: semantic uncertainty review,
  conformance fixtures, release packet proof, and authority gates must close
  before release promotion.
- The current repo package root is private and review-oriented. Stable consumers
  should continue using the published npm package unless a task explicitly
  requires a reviewed SATP Git commit or release-candidate package.
- Issue #14 npm consume correction: npm registry readback shows
  `@brainai/satp-client@2.0.8` is the current stable `latest` package, published
  at `2026-08-29T18:06:11.408Z`. AgentFolio and any escrow or fee-routing
  consumer should continue using the reviewed Git commit
  `91455b6824798c9993c29816acca7d394ae39365` already selected for those
  surfaces. npm 2.0.8 is appropriate only for consumers that need neither
  `attestation-evidence` nor the fee-routing treasury binding, until a
  main-compatible version is separately approved and published. PR #164
  merged as `250f59c792ff50e185163e4454f4d6982468151b`, and HQ task
  `TASK-09243114` records the Owner-approved 2.0.8 publish/readback. PR #183 is
  the canonical provenance record and keeps the source divergence open: npm
  2.0.8 came from pre-rebase commit
  `25aa48ca646f628e186692e567d048d1027ba7df`, which is not on `main`, is not
  ancestral to the PR #164 merge, and differs from the reviewed/merged package
  tree. Therefore npm `latest=2.0.8` must not be described as equivalent to the
  current `main` package. This supersedes older roadmap wording that named
  `2.0.1` through `2.0.6` as current stable/latest state, without authorizing
  Solana writes, keypair movement, npm dist-tag changes, a new npm publish,
  AgentFolio product changes, or public launch.
- No mainnet deploy, program extraction, keypair movement, npm publish,
  AgentFolio product change, public launch, or token work is authorized by this
  roadmap.

## Phase 1 - Protocol and repo foundation

- SATP architecture document defines ownership, scope, non-goals, extraction
  model, and HQ operating model. [shipped]
- SATP specification defines identity, linked accounts, attestations, issuer
  trust classes, reputation, validation, reviews, escrow, versioning, and
  compatibility semantics. [shipped]
- Security and key-management policy defines authority inventory rules, storage
  classes, signer boundaries, and forbidden secret handling. [shipped]
- Committed IDLs exist for identity registry, attestations, reputation,
  validation, reviews, and escrow. `idls/v3/escrow_v3.json` is the canonical
  14-instruction interface generated from the source commit whose pinned SBF
  build matches mainnet program
  `HXCUWKR2NvRcZ7rNAJHwPcH6QAAWaLR4bRFbfyuDND6C` byte-for-byte. The canonical
  Program Metadata IDL matches that repository IDL; the legacy Anchor IDL
  account (`D2TVCWarEDQ3w3YFMpackzymm9MGQKeWd1p1pCeZmBcn`) is stale at 9
  instructions and is not canonical. Truth marker:
  `docs/escrow-v3-deployed-truth.json#conclusion.published_program_metadata_is_canonical=true`.
  [shipped]
- Repository documentation must stay app-agnostic and avoid treating AgentFolio
  product logic as SATP core. [#6777112a] [shipped]
- Apache-2.0 LICENSE file present at repo root with package.json license set to
  match, per the locked license decision. [#638f976b] [shipped]
- Program source for all 6 V3 Anchor programs extracted from clawd-brainchain
  into this repo under programs/ after a secret/agent-memory scrub, so third
  parties can inspect the open-core source independently (ARCHITECTURE section
  5 mandate; approved 2026-07-06). [#3faa5445] [shipped]
- cfg-bound source-identity gates record reviewed source packages. Mainnet
  escrow source commit `3f8188bec89db0d4a081931f35272e10185d1c0d` has a
  reproducible byte-for-byte match to deployed ProgramData. Immutable deployed
  binary/IDL truth is recorded for all six mainnet programs, while source
  reproducibility remains **1/6** and the other five source commits are literal
  `unknown` until separately proven.
  [#3faa5445] [#6c477338] [shipped]

## Phase 2 - SDK package and consumer boundary

- Git-installable review package exposes the SATP client SDK entrypoint and
  TypeScript definitions from the extracted client package. [shipped]
- Package boundary documentation distinguishes stable npm, release-candidate
  npm, and reviewed Git commit consumption paths. [shipped]
- Root CI validates IDLs, JavaScript syntax, public exports, clean consumer
  install, runtime policy adapter, wallet-control challenge, x402 discovery, V3
  SDK, and Borsh reader checks. [shipped]
- Read-only trust packet helpers expose deterministic preflight output without
  signer, transaction, RPC write, live x402 payment, or package publish
  requirements. [shipped]
- Umbrella packages for satp, satp-core, and satp-solana must receive real
  entrypoints and tests before they are described as install-ready. [#bd0618ef] [shipped]
- Release-candidate package metadata must be reconciled with stable npm latest
  before any promotion decision. [#7ae6b71d] [shipped]
- Issue #14 runtime SDK ergonomics slice: offline identity-attestation request
  verification and repo-owned reference-consumer adoption landed in PR #147 at
  merge commit `240dba99dc4e555e9dd221d93f76f2726bd8159e`.
  [#14] [shipped]

## Phase 3 - Runtime examples and conformance

- MCP/x402 read-only runtime example documents fixture-first SATP tool behavior
  and protected lookup policy. [shipped]
- A read-only consumer example provides a non-mutating integration reference
  without making any consumer application a SATP dependency. [shipped]
- External conformance tests must prove a third-party app can verify SATP
  identity, attestation, and trust packet behavior without AgentFolio
  infrastructure. [#f5421e4b] [shipped]
- Runtime examples must remain offline and fixture-first by default, with RPC
  explicitly opt-in and no signing or transaction sending. [#580c45a5] [shipped]
- Conformance fixtures must cover positive, stale, revoked, malformed, and
  unsupported-issuer cases. [#10ef9615] [shipped]

## Phase 4 - Security, release, and authority gates

- Production private key material is forbidden from repo, HQ messages, reports,
  logs, screenshots, packages, and public PRs. [shipped]
- Security review by brainShield is driven through HQ tasking once tokened, with
  independent evidence required before release promotion. [#feb0ea11] [shipped]
- brainShield independent review of the mainnet-authority readiness doc was
  delivered by SATP-MAINNET-AUTHORITY-INDEPENDENT-BRAINSHIELD-20260707 on
  2026-07-06, with cross-host-auditable evidence independent of the brainForge
  builder-domain review. [#dd682623] [shipped]
- Assemble the single Owner mainnet-authority decision packet: public authority
  inventory, upgrade-custody choice, fee-payer separation, issuer registry and
  trust-class boundary, escrow/funds authority and dispute model,
  emergency/freeze plan, and the conformance/build evidence. [#6c8a5545] [shipped]
- Upgrade-custody DECISION (Owner, 2026-07-06): the single upgrade-authority key remains a SOLE Owner-held key
  — NO multisig and no agent co-signer (the audits' multisig reco is declined; risk-accepted). This resolves
  the packet's upgrade-custody question. [#71a5c329] [shipped]
- Mainnet authority, upgrade, fee-payer, escrow/funds authority, and issuer
  separation: Owner approved the decision-packet close via REQ-95b3cba7.
  Mainnet deploys, value-bearing actions, keypair use, npm publish, and
  production key actions still require separate explicit approval. [#e0556f1f] [shipped]
- Verify npm publish readiness with evidence in the release packet: CI proof,
  package metadata, release notes, ownership, and dist-tag strategy. [#d7b0e5f9] [shipped]
- Npm publish itself: `@brainai/satp-client@2.0.8` is the current registry
  `latest`, published under Owner-approved HQ task `TASK-09243114`; PR #183
  records that npm 2.0.8 and current `main` are not equivalent source trees.
  Closing that open divergence requires either a separately approved future
  package version from reviewed, main-compatible source or explicit documented
  acceptance. Any future package publish still waits on separate Owner npm
  publish approval. [#9291bc59] [shipped]
- Release packet must include CI proof, package contents, secret-scan proof,
  consumer install proof, compatibility notes, and open risk list. [#3611a94d] [shipped]

## Phase 5 - AgentFolio consumption readiness

- AgentFolio remains the first consumer but must not be imported by SATP
  packages or examples. [shipped]
- AgentFolio consumption should use stable npm by default, or a reviewed SATP
  Git commit only when HQ assigns branch/PR coordination work. [#eb22998c] [shipped]
- AgentFolio adapter compatibility review must pass before replacing any
  production SATP dependency path. [#204cd91f] [shipped]
- Consumer-facing SATP copy in AgentFolio must not imply mainnet or escrow
  readiness before those gates are separately verified. [#53ffa5e3] [shipped]
- Produce the fleet-safe locked candidate artifact and no-write preflight
  packet, including public read-only ProgramData capacity confirmation and the
  canonical V3 IDL Program Metadata checks shipped in PR #172. This preparation
  excludes signing, keypair reads, transactions, and every RPC write.
  [#926b9931] [shipped]
- Signer-path readiness is split from Owner-controlled key use. Hani's response
  on `REQ-dbf91c96` confirms SATP credential provisioning is not an Owner gate.
  Fleet-safe, value-free checks may prove that a configured path exists and is
  readable, and public RPC readback may prove the deployed program authority;
  these checks must not print the path or read private key bytes. [#926b9931]
  [shipped]
- The remaining binding check is internal protected-operations work: expose a
  value-free readback of the configured signer's public identifier and compare
  it with the deployed authority. Do not request credentials from the Owner.
  Direct keypair access/use, signing, authority mutation, and any chain or IDL
  write still require their own explicit authorization. [#926b9931] [shipped]
- The mainnet program deploy or redeploy and published Anchor IDL write require
  separate explicit Owner approval and Owner signing; this roadmap authorizes
  no chain or IDL write. [#926b9931] [shipped]
- Independent read-only verification now confirms deployed program bytes,
  runtime and canonical Program Metadata IDL parity, fee-routing behavior, and
  the protocol-side consumer readiness conclusion. AgentFolio's separate
  consumer fence must still remain closed until its product precursors and
  unpause authority pass. Mainnet readback binds the deployed runtime prefix to
  fee-routing source commit
  `3f8188bec89db0d4a081931f35272e10185d1c0d` and the 14-instruction Program
  Metadata IDL; SATP consumer commit
  `91455b6824798c9993c29816acca7d394ae39365` and AgentFolio PR #315 supply the
  matching consumer provenance and preserve the fail-closed release fence. This
  verification authorized no writes or unpause. [#926b9931] [shipped]
- Consumer escrow remains disabled as an AgentFolio product/authority decision,
  not because SATP fee routing or the canonical IDL is undeployed. The canonical
  Program Metadata IDL SHA-256 is
  `ef9622a6d07bd818d3a74ba6c61f3b3f447f61167e82aadc65ecbce4fb307829`;
  both SOL `release` and `partial_release` expose writable treasury routing, and
  the protocol proof concludes
  `docs/escrow-v3-deployed-truth.json#conclusion.consumer_escrow_unpause_ready=true`.
  Live AgentFolio readback still keeps `enabled=false`, `ownerAuthorized=false`,
  and `liveEscrowWritesAllowed=false`; changing those product/value-bearing
  controls requires a separately authorized unpause after its consumer
  precursors pass. [#926b9931] [blocked] · owner-gated

## Phase 6 - RC-S6 semantic uncertainty review

- RC-S6 core readiness requires a semantic review matrix tying identity, linked
  accounts, attestations, issuer trust classes, reputation, validation, reviews,
  escrow references, and version compatibility back to SPEC.md and committed
  IDLs before release promotion. [#0da97436] [shipped]
- Open SATP semantic uncertainty notes are explicit: issuer trust class
  authority, stale or revoked evidence handling, unsupported issuer behavior,
  score meaning, review weight, escrow reference meaning, and AgentFolio
  consumer copy boundaries are not release-final until conformance fixtures prove
  them. [#43394290] [shipped]
- Semantic uncertainty outcomes must be captured in release notes and consumer
  compatibility notes before any release-candidate or stable package promotion.
  [#3653fd5a] [shipped]
- INVARIANT: RC-S6 core does not authorize mainnet deploys, signing flows,
  escrow activation, keypair movement, package publish, or production consumer
  replacement. [#26179beb] [shipped]

## Phase 7 - On-chain program completion (open-core)

- Source-generated V3 IDLs are committed directly under `idls/v3/`; full
  production Program Metadata readbacks are committed under `idls/v3/mainnet/`.
  `docs/v3-deployed-truth.json` pins all six production IDL hashes and binary
  hashes. CI normalizes the IDL address for semantic comparison and fails on
  incomplete readback or immutable-record drift, not the known five-program
  source gap. [#c5634a2c] [shipped]
- USDC escrow support in the escrow program and dual-currency SDK builders (SPL
  vault PDA, ATAs, transfer_checked); SOL-first is fine to launch, USDC is v2.
  [#14fa5837] [shipped]
- Escrow SOL fee routing and the five USDC/SPL entrypoints are deployed in the
  verified 14-instruction mainnet program and canonical Program Metadata IDL.
  The deployed-truth packet records
  `docs/escrow-v3-deployed-truth.json#conclusion.fee_routing_is_deployed=true`,
  `published_program_metadata_is_canonical=true`, and
  `canonical_idl_publish_reconciled=true`; PR #186 merged that verified packet
  at head `ab14baaca861f8595f9eb04534c07f5bc63b8061` as merge
  `5650fd8df4dee28643620be9443791699bc6c681`. [#19b11c47] [shipped]
- The S7/AF18 USDC program-layer rider is present in verified source commit
  `3f8188bec89db0d4a081931f35272e10185d1c0d` and in the canonical deployed
  14-instruction IDL. Stablecoin release uses the SPL vault/account instructions;
  unlike SOL `release` and `partial_release`, the current USDC release account
  surfaces do not include the SOL treasury fee-routing account. Consumer use
  remains a separate package/product decision. [#926b9931] [shipped]
- D1 SDK wiring: V3_MAINNET_PROGRAM_IDS populated behind the approved
  mainnet-authority decision packet. [#bd298672] [shipped]
- Published-client V2 mainnet fence remains open until the client is
  republished after the fence PR merges; no npm publish is authorized by this
  roadmap item. [#a8e875a7] [shipped]
- Burn-to-Become verified end-to-end on devnet against the deployed identity
  program: free mint, the 3-per-identity cap enforced on-chain, wallet rotation
  carrying the cap, and a soulbound transfer that fails. [#fbc35f6e] [shipped]

- FINAL hardening (Owner-approved 2026-07-06, sequenced LAST — do only after all core work): separate the
  low-privilege OPERATIONAL signer (fee-payer / test / attestation, agent-holdable, cannot upgrade programs)
  from the sole Owner-held upgrade-authority key, so routine traffic never touches the key that can rewrite
  program logic. No authority transfer, no multisig; the Owner provisions one new low-priv key. [#c749448f] [shipped]

## Expansion · non-core

- Public protocol launch, ecosystem outreach, partner integrations, and growth
  campaigns wait until HQ and core release gates pass. [deferred]
- Mainnet program deploy, authority rotation, escrow activation, and
  value-bearing protocol operations require separate HQ approval and security
  review. [deferred] · owner-gated
- Cross-chain adapters, ERC-8004 alignment, external trust oracle integrations,
  and broader protocol partnerships are post-core expansion work, deferred until
  HQ assigns an adoption milestone after the core release gates pass. [deferred]
- Token, governance, staking, and protocol economic design are outside this
  roadmap cycle. [deferred] · owner-gated
- Future adoption claims, partner onboarding, ecosystem integrations, and public
  launch wording remain non-core until RC-S6 core gates pass and HQ assigns
  separate adoption work. [deferred]

## Deferred decisions

- Decide whether the stable long-term consumer package is @brainai/satp,
  @brainai/satp-client, or a phased umbrella/client split. [#b3e7e7ce] [shipped]
- Decide the release-candidate to stable npm promotion plan and dist-tag
  ownership model. [#c6ac139d] [shipped]
- Decide when brainShield becomes active for SATP security review after HQ v4
  stabilizes. [#4d07e4ce] [shipped]
- AgentFolio consumption policy is stable npm by default; reviewed
  commit-pinned updates are allowed only when HQ assigns explicit branch/PR
  coordination work. This closes the duplicate deferred decision in favor of the
  shipped Phase 5 consumer-boundary policy. [#4a8988f4] [shipped]
