# XGR 4.0 — Project AEGIS

**Status:** Architecture draft (not implemented or approved for activation)  
**Date:** 2026-12-17  
**Baseline:** xgr-node, branch XGR3.0  
**Scope:** Post-quantum migration; consensus/checkpoint architecture first. Account and transaction architecture deliberately remains open.

AEGIS is the internal development codename. XGR remains the network and product name.

## 1. Design requirements

- Preserve the existing two-second block interval, independent Layer-1 operation, IBFT/PoS architecture and stake-weighted consensus safety.
- Preserve existing chain history, balances, staking positions, delegations, contract state and pre-fork block hashes.
- Preserve normal block-by-block finality. Checkpointing must not delay transaction finality to the next checkpoint.
- Keep existing server hardware viable. Target the current approximately sub-10-GB node footprint; avoid unbounded growth of per-block consensus certificates. The 10-GB figure is an engineering target, not a proven cap on arbitrary transaction volume or archive retention.
- Use vetted standardized post-quantum primitives; do not rely on new custom cryptography, specialized proof servers or reduced validator counts.
- Preserve EVM functionality and maximize compatibility with existing wallets and tooling. Account and transaction design is not finalized.

## 2. Current implementation

In `consensus/ibft/signer/bls.go`, BLSKeyManager uses ECDSA for proposer seals and IBFT messages and BLS for committed seals. All consensus authentication paths must migrate, not only the BLS certificate.

`consensus/ibft/signer/extra.go` stores validator data, proposer seal, committed seals, parent committed seals and round in the header's ExtraData. `FilterHeaderForHash` in `signer.go` already excludes proposer and current committed seals from the canonical IBFT header hash; it retains parent committed seals and the validator set. `helper.go` hashes the resulting header representation. Therefore existing parent seals cannot simply be deleted.

The fork manager already selects signer/key-manager implementations by height, including the parent height. AEGIS will use an explicit hardfork rule, retaining legacy verification for pre-fork blocks.

## 3. Consensus architecture

### 3.1 Real-time block finality

For every AEGIS block, the active validator set authenticates proposals, prepare/commit/round-change messages and finality with post-quantum signatures. ML-DSA (FIPS 204) is the baseline candidate; parameter set and library require benchmarking and security review. Preserve the existing voting-power/quorum policy, round handling, validator eligibility and fork safety; no security downgrade or ECDSA-only fallback after PQ activation.

A finality certificate contains the signatures of distinct eligible validators and the corresponding canonical signer bitmap or indices. Signing messages must be domain-separated and bind the chain identity, protocol version, message role, height, round, block hash and authoritative consensus context as appropriate. Verify signatures against the historical set/weights in effect at that height, not today's set.

### 3.2 Separate immutable block data from certificates

From the AEGIS activation height, treat full proposer and commit signatures and parent certificate copies as detachable consensus witnesses. Store them once in a certificate store keyed by the block identity and context; do not include the detachable bytes in the canonical block hash or redundantly persist the parent certificate in the child header.

The immutable hash-bound block representation must retain the actual block contents and all consensus metadata required for execution, reward/uptime accounting, validator selection and historical verification. In particular, preserve explicit proposer identity, round and authenticated participation information wherever required, instead of recovering proposer identity from a removable signature. Parent certificate validation uses the parent's actual certificate or a valid historical checkpoint covering that block, according to the validation mode below.

Store large PQ public keys in a versioned historical key/validator registry, not repeated in every block header. The hash-bound validator-set commitment must unambiguously identify the ordered validator identities, exact keys or key versions and appropriate voting context. Historical key material must remain available for independent checkpoint verification. Encoding, storage deduplication and migration layouts remain to be specified.

Pre-fork header encoding, hash rules and verification remain unchanged, including the parent seal at the boundary. Do not recalculate or rewrite historic block hashes. Keep pre-fork certificates required by their original hash rules.

### 3.3 Permanent quorum checkpoints

At most every 10,000 blocks, create a new post-quantum quorum-signed checkpoint over the finalized range. Also checkpoint at authoritative validator-set/key transitions; define how changes in voting weights and micro-/macro-epoch context affect checkpoint authority before implementing. The outgoing authority must authenticate the handover to the incoming authority. The checkpoint must not span an authority transition without a verifiable handover.

A checkpoint is a new collective attestation over the canonical finalized history, not mathematical aggregation of the individual signatures or a proof of their original validity. Validators sign only ranges they have validated and finalized under the protocol rules.

The canonical signed checkpoint payload must bind at least:
- protocol version, checkpoint domain and chain identity (chain ID plus genesis identity);
- first and last covered block numbers and terminal canonical block hash;
- terminal state root;
- previous checkpoint commitment (or explicitly defined first-anchor value);
- authoritative validator-set/key/voting-context commitment and, when applicable, the authenticated successor context.

Because each block commits to its parent, the terminal block hash binds preceding immutable block content. Use a deterministic encoding and canonical certificate representation.

Checkpoint signatures are collected **after** the end block is finalized. The next valid block committing that checkpoint must include the 32-byte cryptographic commitment of its complete canonical checkpoint certificate in hash-relevant header data. This avoids signing a block that already includes the hash of its own certificate. Store the complete certificate permanently and verify the commitment and quorum on import. Do not permit multiple incompatible checkpoint commitments or conflicting range coverage. The exact mandatory inclusion boundary, retry/liveness rule and transition scheduling require specification; a failed checkpoint may never authorize pruning.

### 3.4 Certificate retention

- Retain complete original AEGIS per-block consensus witnesses for **at least the latest 10,000 blocks** (5h 33m 20s at 2s/block).
- A certificate older than that window is eligible for deletion only when covered by a verified, durably committed, finalized permanent checkpoint on the canonical chain.
- Retain permanently the checkpoints, historical verification context and immutable consensus metadata. If a valid checkpoint is missing, retain the original certificates; never delete originals to meet a disk target.
- Prune certificates only, not the canonical block history, transaction bodies, receipts, hashes or state roots. Existing independently configured block/state pruning policies remain separate.
- Make the sweeper restart-safe and idempotent. Persist checkpoint and indexing data before deletion; a partial write or crash must never destroy the only valid evidence for a range.

### 3.5 Synchronization and security

Live validation requires full per-block certificates. Historical replay of a pruned range requires verified checkpoint coverage, canonical hash linkage, authenticated validator transitions, and independent execution/validation of available block bodies and state transitions. Missing/invalid coverage is an error, never a permissive verification fallback. Sync must support the retained tail with original full verification, plus checkpoint retrieval, verification and evidence availability for older ranges. Full and separately pruned node modes must remain explicit.

Checkpoint attestations replace historical proof of individual signatures; they do not prove each original vote or give identical historical accountability. The safety model, historical slashing/evidence availability, and uptime/participation verification must be specified and tested. If necessary, retain equivocation evidence independently or extend retention to the applicable accountability window.

Long-range attacks are a PoS concern: an authentic recent reference hash prevents replacement of its ancestors, but a fresh node with no trusted reference cannot necessarily distinguish competing historical quorums. Specify trusted checkpoint bootstrap, historical key compromise/rotation, and activation anchoring before deployment. Hash-binding checkpoints alone does not solve this.

## 4. Storage model and qualification

Illustrative model only: 15 signers, ML-DSA-65 (3,309 bytes/signature), 2s blocks, regular checkpoint interval and minimum retention window both 10,000 blocks.

| Metric | Signature payload only |
|---|---:|
| Single quorum certificate | 49,635 B |
| Naive permanent per-block certificates/year | 782.64 GB |
| Rolling 10,000–20,000 block certificate window | 496–993 MB |
| Permanent regular checkpoints/year | about 78.26 MB |

Decimal units; 365 days/year. The rolling estimate assumes timely checkpoints. Missed checkpoints may enlarge the window. Extra transition checkpoints, proposer witnesses, registry data, headers, state, transactions, database/compaction overhead and other metadata are excluded. Frequent authority transitions can materially increase permanent storage; benchmark using real XGR epoch/weight-change behavior. Parent certificate copies must not double storage. The total footprint and 2-second block time must be measured, not inferred from the model.

Qualification gates:
- pre-fork hashes, state roots and balances replay identically;
- valid post-fork per-block consensus and weighted quorum; invalid/replayed/conflicting certificates rejected;
- identical post-fork canonical hashes and execution results before and after certificate pruning;
- checkpoint/validator transition, restart/crash, full sync and offline-node recovery tests;
- sustained 2-second block production, measured CPU/RAM, disk, network and sync performance on representative existing servers;
- independent cryptographic and protocol security review before activation.

## 5. Accounts, transactions and 20-byte addresses — OPEN

Preserving 20-byte addresses, existing addresses/balances, contracts, EVM semantics, standard transaction types and wallet compatibility is the preferred direction. Do not introduce a new transaction type without an explicit design decision. No commitment has been made to a new transaction envelope, external authorization witness, account registry, signing standard or migration protocol.

Investigate:
- separation of account identity from signing key, security implications of 160-bit address derivation and full-length PQ key commitments;
- secure registration/rotation/recovery of PQ keys for existing and new accounts, including already exposed ECDSA public keys;
- how to preserve legacy transaction encoding/RPC while supplying and validating PQ authorization, including signing UX, relays, fee/gas accounting, transaction/receipt roots and historical sync;
- migration deadlines, unmigrated accounts and prevention of ECDSA-only spending after protection is activated;
- existing wallet compatibility versus unchanged wallet software: an ordinary ECDSA-only wallet cannot create PQ signatures unaided;
- ECRECOVER, contract-level authorizations/permits, multisig, system transactions and external integrations;
- transaction witness storage and pruning, which is not solved by consensus checkpointing.

No final account/transaction architecture is selected in this draft.

## 6. Other workstreams

Interchain/XITA Direct-BLS and ECDSA authorizations, staking possession proofs and CLI/secrets, libp2p peer identity and transport security, RPC/tooling, and administrative signing keys must be evaluated separately. External chains and legacy contract authorization are outside the protection of a consensus-only upgrade.

## 7. References

- [Current signer implementation](../consensus/ibft/signer/signer.go)
- [IBFT extra encoding](../consensus/ibft/signer/extra.go)
- [BLS key manager](../consensus/ibft/signer/bls.go)
- [Fork manager](../consensus/ibft/fork/manager.go)
- [Current transaction model](../types/transaction.go)
- [NIST FIPS 204 — ML-DSA](https://csrc.nist.gov/pubs/fips/204/final)
