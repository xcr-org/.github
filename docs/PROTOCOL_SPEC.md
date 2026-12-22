<p align="center"><img src="../assets/brand/doc-banner.jpg" alt="Credits (XCR) — shield mark over vertical ∀ cryptographic and mathematical streams" width="100%" /></p>

# Credits (`XCR`) Auditor-Ready Protocol Specification

**Applies to:** `xcr-protocol 0.5.7` / `xcr-core 0.5.7` (December 2026) · **Chain ID:** `xcr-mainnet-2027` · **Genesis:** `2027-01-01T00:00:00Z` (`MAINNET_GENESIS_UNIX = 1_798_761_600`)

> [!IMPORTANT]
> **Executive Summary**
> - **Frozen `#![no_std]` protocol core:** `xcr-protocol` (14 deterministic crates, zero third-party `crates.io` dependencies, `unsafe_code = "forbid"` in 13 of 14 crates) is the sole source of truth for consensus, cryptography, wire/WAL codecs, and 11 mandatory Sans-I/O drivers; Mainnet rules lock permanently at Epoch 0 (`check_frozen_mainnet_constitution_report`).
> - **End-to-end post-quantum & fail-closed framing:** Ships hybrid `Schnorr + ML-DSA-65` accounts (`verify_hybrid`), `X25519 + ML-KEM-768` transport/stealth, Suite `0x02` SHA3-384 STARKs, injective `chain_domain_hash` network scoping, zero-panic `wire_table!` codecs, and write-before-sign disk barriers (`DurableVoteJournal`, `DurableGuardSink`, `WotsLeafGuard`).
> - **Honest pre-launch audit posture:** All primitives are hand-rolled Rust verified by NIST KATs, Wycheproof, cross-library differential tests, `ct_timing`/Valgrind, fuzzing, Kani, and `xcr-sim`; no independent third-party audit has been completed prior to launch (planned post-launch).

This document is a concise technical specification written for independent security auditors and protocol engineers reviewing Credits (`XCR`). It summarizes the architecture, canonical wire and storage layouts, domain-separation framing, cryptographic suites, consensus and state-root invariants, and threat model in one place. For equation-level derivations and pinned vectors see [FORMAL_SPECIFICATION.md](FORMAL_SPECIFICATION.md); for cross-repository freeze maps see [POST_LAUNCH_CHANGE_BOUNDARIES.md](POST_LAUNCH_CHANGE_BOUNDARIES.md); for defense-in-depth runtime mitigations and disclosure posture see [SECURITY.md](SECURITY.md).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/transaction-and-state-merkle-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/transaction-and-state-merkle-light.svg" />
    <img src="../assets/diagrams/transaction-and-state-merkle-dark.svg" alt="Credits (XCR) transaction signing, domain-separated hashing, XCRWAL02 framing, and compressed RadixMerkleSet state root pipeline" width="100%" />
  </picture>
</p>

---

## 1. Architecture and Read-Only `xcr-protocol` Boundary

Credits enforces a strict downward dependency DAG across three core workspaces:

`xcr-console` (and client/gateway apps) $\longrightarrow$ `xcr-core` (18 OS/runtime/node/wallet crates) $\longrightarrow$ `xcr-protocol` (14 deterministic protocol crates)

All shipping workspaces (`xcr-protocol`, `xcr-core`, `xcr-console`, `xcr-gateway`, `xcr-keys`, `xcr-web-wallet`, `xcr-explorer`) build with **zero third-party `crates.io` dependencies** in `Cargo.lock` and `[profile.release] overflow-checks = true`. Windowed GUI/mobile apps (`xcr-ui`, `xcr-desktop`, `xcr-mobile`) link scoped platform/UI crates only.

### 1.1 The 14 Read-Only `xcr-protocol` Crates

Before Mainnet Epoch 0 launches, `xcr-protocol` locks permanently read-only as the single source of truth for all consensus rules, wire codecs, custody/storage formats, and cryptographic primitives. Every crate compiles under `#![cfg_attr(not(feature = "std"), no_std)]` with `alloc` and enforces a compile/test determinism firewall (`xcr-contracts/tests/{layers,firewall}.rs`) prohibiting sockets, filesystems, wall clocks, `HashMap`/`HashSet`, consensus/wire floating-point math, and global mutable state (`OnceLock`/`LazyLock`/`Mutex`/`RwLock`/`Box::leak`/`thread_local!`). `unsafe_code = "forbid"` applies to **13 of 14** crates; `xcr-csprng` alone uses `unsafe` strictly for OS entropy (`BCryptGenRandom` / `/dev/urandom`, fail-closed with no fallback) and volatile memory wipes (`write_volatile` + `SeqCst` fence).

| Layer | Crates in `xcr-protocol` | Deterministic Responsibility |
| :--- | :--- | :--- |
| **Primitives & Codecs** | `xcr-primitives`, `xcr-codec`, `xcr-csprng` | `Amount(u128)`, `U256 { hi, lo }`, `ChainDomain`, `FeeSplit`, `LaneFeeMarket`, `StateCommitment`, `wire_table!`/Bech32m/LZ77, OS RNG & volatile wipe |
| **Cryptography & Proofs** | `xcr-crypto`, `xcr-bulletproofs`, `xcr-stark`, `xcr-stark-circuits` | Hand-rolled classical/PQ primitives, `domain_hash`, `domain_inventory`, keystore/custody codecs, 64-bit Bulletproofs, Goldilocks/M31/RPO STARKs & shielded-pool / PoI / PoR AIRs |
| **Consensus & State** | `xcr-ponc`, `xcr-consensus`, `xcr-epoch-kernel`, `xcr-state` | PoNC scratchpad & `Q8.8` difficulty, `ProtocolRules`, BFT `SealEngine` & Mysticeti-C DAG, `seal_body_digest`, `WalEngine`, `RadixMerkleSet`, `state_merkle_root()`, canonical `snapshot`, `XCRWAL02`/RAID-6 formats |
| **Wire & Contracts** | `xcr-wire-protocol`, `xcr-contracts`, `xcr-state-transition` | `XCR1`/`XQ02`/`XQF2`/`XQF3`, `P2pMessage`, `NodeRpcRequest`, discovery/alt/release/update ABI codecs, `ConsensusTx`, Vault/Legacy/HTLC/Stealth/Handle/Pool state transitions |

Mutable post-launch operational settings (Bitcoin crossing block hints, downstream crate semver `XCR_SEMVER_VERSION`, practice-network run overrides, and third-party Mainline DHT router DNS hostnames) are explicitly evicted from `xcr-protocol` into `xcr-core` (`[OPERATIONAL-MUTABLE]`).

### 1.2 The 11 Mandatory Sans-I/O Drivers & Sealed Capability Guards

To stop thin OS shells in `xcr-core` from reordering consensus steps, emitting un-fsynced validator votes, reusing one-time WOTS+/FORS leaves, installing divergent SIMD code, or swapping unverified binaries, `xcr-protocol` owns **11** `#![no_std]` Sans-I/O drivers that serve as the **sole** production entrypoints (no unsealed public bypass APIs permitted):

1. **`CryptoBackend` parity gate** (`xcr-crypto/src/backend.rs`): `register_verified_crypto_backend` refuses any SIMD accelerator (`xcr-crypto-simd`) with a 1-bit mismatch against `ScalarBackend`.
2. **`WotsLeafGuard` / `ForsLeafGuard`** (`xcr-crypto/src/wallet_derivation.rs`): non-`Clone`, non-`Copy` `ReservedWotsLeaf` capability tokens force durable `fsync` of `next_leaf + 1` before signing.
3. **`WalEngine` / `WalByteSink` / `WalSpendGuard`** (`xcr-state/src/wal_engine.rs`): atomic batch validation, `O(k)` `LedgerUndoLog` rollback, `XCRWAL02` framing, torn-tail recovery, and streaming RAID-6 heal.
4. **`DurableGuardSink`** (`xcr-state-transition/src/tx_driver.rs`): sealed `PersistedFastPayVote` / `PersistedPoolSpendVote` enforcing `XCRPGRD1`/`XCRPGRD2` (`XCRPGSL1`) and `XCRPSV01` disk barriers prior to signing.
5. **`apply_certified_fast_pay_into_wal`** (`xcr-state-transition/src/tx_driver.rs`): indivisible certified fast-payment validation and WAL emission.
6. **`apply_sealed_pool_spends_into_wal`** (`xcr-state-transition/src/tx_driver.rs`): indivisible canonical settlement of sealed shielded-pool spends.
7. **`execute_contract_op_into_wal`** (`xcr-state-transition/src/tx_driver.rs`): indivisible contract execution into WAL with conservation checks.
8. **`DurableVoteJournal` & Seal Drivers** (`xcr-epoch-kernel/src/{vote_safety,consensus_driver}.rs`): persisted `SealProposal` + `state_root` (`PersistedSealVote`, `PersistedDagVote`, `PersistedDagVertex`), `judge_proposed_seal_step`, `apply_verified_seal_step`, and `verify_protocol_constitution_and_pins`.
9. **`PeerAdmissionTable` / `SessionNonceGuard` / `GossipRetryQueue`** (`xcr-wire-protocol/src/session_machine.rs`): subnet caps (`/24` IPv4, `/32` IPv6), IP-keyed bans, live session rekey, and bounded gossip retry.
10. **`WanSyncMachine` / `HandoverAggregator`** (`xcr-wire-protocol/src/sync_machine.rs`): `<= 1,200 B` MTU sync, per-page Merkle attribution, and equivocation-safe checkpoint handovers.
11. **Self-Update 5-Gate Machine** (`xcr-wire-protocol/src/update_machine.rs`): `SwarmChunkAssembler`, `NoticePeriodAndRolloutGate`, `TrialConductGate`, and sealed `MaySwapBinary` gating `--self-check`, `--constitution-report`, and `--shadow-replay` before binary replacement.

---

## 2. Canonical Binary Wire, Storage, and Custody Framing

### 2.1 Endianness, Bounds, and Strict Decoding Rules

- **Canonical little-endian:** All protocol integers (`u16`, `u32`, `u64`, `u128`), lengths, field limbs, nonces, epoch numbers, and timestamps are serialized in unsigned two's-complement **little-endian** (`LE16`, `LE32`, `LE64`, `LE128`).
- **Explicit big-endian exceptions:** Big-endian ordering applies *only* where mandated by mathematical bit order or external standards: (a) big-endian leading-zero bit counting on 32-byte PoNC digests (`Q8.8` difficulty), (b) external interoperability formats (BIP-32 child indices/depth, Bitcoin/Lightning script & BEP-5/BEP-32 network-order IP/port fields, and FIPS 180-4 SHA-2 / FIPS 205 SLH-DSA internal big-endian state words).
- **Single-definition codecs & zero-panic encoding:** `wire_table!`, `struct_codec!`, and `payload_table!` (`xcr-codec/src/wire.rs`) generate encoder, decoder, and exact size hint from one declarative table. All fallible encoders (`try_encode*`) return `Result<_, WireError>` with output-buffer rollback on length overflow, never panicking on untrusted or oversized payloads.
- **Pre-allocation DoS guards & strict trailing-byte rejection:** Collection codecs (`List8`/`List16`/`List32`, `Unique32`, `UniqueSorted32`) enforce hard per-field ceilings and check `count <= remaining_bytes / min_encoded_bytes().max(1)` before heap allocation. Top-level decoders require exact input consumption (`pos == bytes.len()`), rejecting any trailing garbage bytes. Non-canonical discriminants (`Option` tags outside `{0, 1}`, unsorted `UniqueSorted32`, non-canonical field elements `>= p`, invalid UTF-8) fail closed.
- **`NodeRpcRequest` tag space & `0xFF` extended-tag escape:** Single-byte RPC request tags span `1..=254` (with retired tags `7, 50, 51, 52, 160, 161, 186, 188, 189` permanently rejected and never reused). Tag `0xFF` (`255`) is reserved as the extended-tag escape prefix (`0xFF || u16 LE` extended discriminant), mirroring `XCRWAL02`'s `TAG_EXTENDED = 0xFF` (`0xFF || u16 LE`) so future additive extensions never exhaust the 1-byte tag space or collide with frozen tags. Note that mutating `NodeRpcRequest` tags and `encoded_size_hint()` values are `[CONSENSUS-FROZEN]` because V1 `contract_op_id` hashes exact encoded RPC bytes and `weight_min_fee` reads `encoded_size_hint()`.

### 2.2 Magic Prefixes and Versioning Catalog

| Surface | Magic / Prefix | Wire / On-Disk Layout & Security Properties |
| :--- | :--- | :--- |
| **Inner packet frame** | `XCR1` (`WireFrame`) | `b"XCR1" \|\| ver(1: 1..=2) \|\| channel(1: 1..=9) \|\| len(4 LE) \|\| payload \|\| sha256_trunc(8)` (`18 B` overhead; max `4 MiB` payload) |
| **1-RTT UDP datagram** | `XQ02` (`FLAG = 0x01`) | `b"XQ02" \|\| 0x01 \|\| conn_id(8 LE) \|\| pkt_num(8 LE) \|\| XCR1 WireFrame` (`21 B` header; legacy `XQ01` retired and rejected) |
| **Fragmentation** | `XQF2` / `XQF3` | Authenticated / return-routable fragmentation up to `4 MiB + 39 B` `XQ02` packets; unestablished sources must echo a valid `XQR1` cookie before any reassembly buffer is allocated |
| **Return-routability cookies** | `XQC1` / `XQR1` | `XQC1` client request padded to `1,200 B` (zero amplification) $\rightarrow$ stateless `20 B` `XQR1` reply carrying an 8-byte rotating keyed cookie bound to `(src_ip, src_port)` |
| **Encrypted stealth lookup** | `\xfeXCRSL` | Prefix for privacy-preserving stealth output lookup frames (`xcr-wire-protocol/src/transport_frame.rs`) |
| **Seal-header TLV extensions** | `XCRR` (`XCRP`, `XCRC`) | Structured TLV inside `SealHeader::extensions`: `[b"XCRR"][32u32 LE][rpo_committee_root: 32 B]` (`40 B`) for Suite-`0x04` recursive checkpoints; `XCRP`/`XCRC` for release-authority anchors |
| **Write-Ahead Log** | `XCRWAL02` | `8 B` header + sequential frames `seq(8 LE) \|\| len(4 LE) \|\| tag(1) \|\| payload \|\| CK16` (`CK16` = first 16 B of `XCR.STORAGE.WAL_MAC.V1`; `TAG_EXTENDED = 0xFF`). Torn tails truncate safely; mid-log damage halts fail-closed |
| **Node sidecars & RAID-6** | `XCRRAA01`, `XCRCWW01`, `XCRPGSL1`, `XCRSCRB1`–`3` | Release-authority anchors, Genesis convergence witnesses, v2 payment-guard slots, and streaming `GF(2^8)` RAID-6 WAL parity sidecars |
| **Encrypted wallet keystore** | `XCRENC06` (legacy `01`–`05`) | Two-slot Argon2id (64 MiB, 3 passes, 1 lane) + ChaCha20-Poly1305 with header AAD (slot 2 holds decoy/random bytes). Plaintext `XCRSEED1` is unconditionally rejected when a passphrase is supplied |
| **Releases & signatures** | `XCR_NODE_RELEASE_V1`, `XCR_UPDATE_V1`, `XCRSIG01` | Requires classical Schnorr **and** hybrid `Schnorr + ML-DSA-65` (or `k`-of-`n` `HybridMultisig`) under pinned `ReleaseAuthority`, plus per-32 KiB chunk Merkle proofs |

---

## 3. Domain Separation Tags (DST) and Canonical Transcripts

Every non-trivial hash, commitment, nullifier, Merkle node, signature digest, and Fiat-Shamir challenge uses injective length-prefixed framing (`xcr-crypto/src/domain_hash.rs`):

$$\text{domain\textunderscore{}hash}_H(D, [P_0, \dots, P_{n-1}]) = H\Big(\text{LE}_{32}(|D|) \,\|\, D \,\|\, \text{LE}_{32}(n) \,\|\, \text{LE}_{64}(|P_0|) \,\|\, P_0 \,\|\, \cdots \,\|\, \text{LE}_{64}(|P_{n-1}|) \,\|\, P_{n-1}\Big)$$

where $H \in \{\text{SHA-256},\; \text{SHA3-384},\; \text{SHA3-512},\; \text{SHAKE256}\}$. Because both the domain string length, part count, and every part length are encoded unambiguously in little-endian, distinct $(D, [P_i])$ tuples cannot collide without breaking $H$.

- **Mandatory network-bound signing (`chain_domain_hash`):** Every signed digest prepends `[chain.chain_id, chain.genesis_hash]` (`n + 2` parts) into the tuple, where `genesis_hash = domain_hash("XCR.GENESIS.V1", [chain_id, LE32(run), LE64(launch_unix), checkpoint])`. No unscoped signing digest exists, eliminating cross-network and cross-run replay across payments, committee votes, contract ops, cheques, vouchers, key rotations, and shielded-pool bindings (`XCR.POOL.TX.BINDING.V2`, `XCR.POOL.TX.ID.V2`).
- **Central DST registry (`domain_inventory.rs`):** Every active `XCR.<MODULE>.<PURPOSE>.V<n>` tag (over 1,000 entries in `ACTIVE`, plus `RESERVED_SUCCESSORS` for future suite bumps) is registered uniquely in `xcr-crypto/src/domain_inventory.rs`. Unit tests and `xcr-contracts/tests/new_domains.rs` fail CI on duplicate tags or unregistered contract domains.
- **Domain-namespaced global nullifiers:** Entries written into `state.spent_nullifiers` are strictly prefixed/hashed with subsystem-unique domains (`XCR.POOL.NULLIFIER.KEY.V1`, fast-path PoI, vault settlement, FORS escape, WOTS+ guardian, stealth claim, contract replay), preventing cross-subsystem nullifier collisions.
- **Canonical Fiat-Shamir & sponge transcripts:** STARK transcripts bind the expected `ProofSuiteId`, `ChainDomain` binding digest, statement parameters, and public inputs before squeezing any challenge. Algebraic RPO-256 sponge absorption applies explicit domain-length padding so variable-length inputs such as `&[]` and `[0; 8]` never collide.

---

## 4. Cryptographic Suite Catalog

All primitives below are **custom, zero-dependency, hand-rolled Rust implementations** inside `xcr-protocol` (not wrapped `dalek`, `ring`, or `RustCrypto` in shipping builds).

### 4.1 Primitives, Signature Suites (`SigSuiteId`), and Proof Suites (`ProofEnvelope`)

| Category | Suites / Primitives | Key Parameters & Protocol Role |
| :--- | :--- | :--- |
| **Classical & Symmetric** | `Curve25519`/`Edwards25519` Schnorr, `X25519`, `P-256`, `ChaCha20-Poly1305` / `XChaCha20-Poly1305`, `SHA-256`/`SHA-512`, `SHA3-256/384/512`, `SHAKE128/256`, `BLAKE2b`, `Argon2id` | Classical half of hybrids, AEAD transport & `XCRENC06` keystore, WebAuthn session keys (`P-256`), injective hashing, and memory-hard KDF |
| **Account / Validator Signatures (`SigSuiteId`)** | `0x01` `HybridMlDsa65` *(Mainnet default)*, `0x02` `HybridMlDsa87`, `0x03` `SlhDsaShake128s`, `0x04` `RpoXmss`, `0x05` `ReservedFnDsa`, `0x06` `P256WebAuthnSession`, `0x07` `SlhDsaShake256s` | `hybrid_accounts_only` active at Mainnet Genesis; `MAX_AGILE_SIG_BYTES = 36,864 B` accommodates `SLH-DSA-256s` (`29,857 B`) across consensus, validator, relay, and release paths |
| **Hybrid KEM & P2P Transport** | `X25519 + ML-KEM-768` (plus `ML-KEM-1024`), `ChaCha20-Poly1305` | 4-flight v2 mutually authenticated handshake (hybrid signatures over full transcript + network; no downgrade negotiation), `1,024`-packet replay window, key ratchet every $2^{20}$ packets |
| **Hash-Based Guardians & Escape Keys** | `WOTS+` (height-10 Merkle, 1,024 leaves), `FORS-SHA256-32x8` / `FORS-SHAKE256`, `XMSS` hypertree, `SLH-DSA-256s` (FIPS 205) | Safety Vault guardians (`WotsLeafGuard` / stateless option) and post-lattice account key rotation (`KeyRotationRules::DEPLOYMENT`, active at Genesis) |
| **STARK Suites (`ProofEnvelope`)** | `0x01` Goldilocks + SHA-256 (`32 B`, ~85.3-bit BHT)<br>`0x02` Goldilocks + SHA3-384 (`48 B`, 128-bit BHT) *(Genesis shielded pool)*<br>`0x03` M31/CM31/QM31 + SHAKE256-384 *(independent backup)*<br>`0x04` Recursive STARK batch aggregation (inner `0x05` in outer `0x01`/`0x02`)<br>`0x05` Goldilocks + RPO-256 algebraic inner suite | Goldilocks $\mathbb{F}_p$ ($p = 2^{64}-2^{32}+1$, cubic extension $\mathbb{F}_{p^3}$); consensus parameters (blowup 32, 36 queries, 20 grinding bits) achieve **$\ge 109$ bits proven Johnson-regime soundness** (`xcr-stark/src/soundness.rs`). Verifiers pin expected `ProofSuiteId` and consensus `StarkParams` regardless of proof claims |
| **Range Proofs** | `xcr-bulletproofs` (672-byte 64-bit IPA) | Optional confidential commitments and Proof-of-Reserves; plaintext fast transfers default to compact 0-byte proofs bound to deterministic plaintext commitments |

### 4.2 Strict Verification and Nonce Discipline

- **Mandatory AND hybrid verification:** Every hybrid check (accounts, multisig, stealth claims, P2P handshakes, release manifests) routes through `verify_hybrid` (`xcr-crypto/src/hybrid.rs`), which evaluates **both** Schnorr and ML-DSA halves and requires both to pass with zero classical fallback.
- **Subgroup & canonicality enforcement:** Edwards25519 decoding (`EdwardsPoint::from_bytes_torsion_free`) enforces canonical byte representation and prime-order subgroup membership (`[8]P != O && [l]P == O`); X25519 public keys must pass `is_canonical_high_order_x25519_point`. Every STARK field element must decode strictly below $p$.
- **Nonce, counter & constant-time discipline:** Schnorr signing uses hedged deterministic nonces (`XCR.SCHNORR.HEDGED.V1` + OS CSPRNG); WOTS+/FORS one-time/few-time leaves require write-before-sign persistence via non-`Clone` guards; ChaCha20 counter ceilings use `u64` math (32-bit safe); secret arithmetic avoids secret-dependent branches/divisions (`black_box` barriers in ML-KEM NTT); all tag/MAC/cookie checks use `ct_eq_slice`; cheap size, cookie, suite, and PoW checks run strictly before STARK/crypto allocations.

---

## 5. Consensus, Fee Market, Shielded Pool, and State-Root Invariants

### 5.1 Two-Speed Consensus: PoNC Share-DAG (Layer A) + BFT Committee Settlement (Layer B)

- **Layer A — Proof of Network Compute (`PoNC`):** Nominal 60-second epochs. Mainnet genesis unlocks only from a valid Bitcoin header chain anchored at pinned `MAINNET_BTC_GENESIS_CHECKPOINT` crossing `MAINNET_GENESIS_UNIX = 1_798_761_600` (`2027-01-01T00:00:00Z`) with 6 confirming headers at real Bitcoin `nBits` difficulty. Mainnet CPU PoNC executes `4,096` rounds over a `2 MiB` (`262,144`-word) scratchpad; share scores use `Q8.8` fractional difficulty with persisted `last_epoch_difficulty_q8` and bounded symmetric up/down step caps. Verified `EdgeRelay` forwarding shares settle through a bounded two-pool thermostat (`edge_relay_rewards: true`).
- **Layer B — Fast-Path & BFT-DAG Epoch Seals:** A 21-seat sliding-window committee (elected from multi-epoch compute to maintain `> 33.3%` adjacent-epoch honest overlap) certifies 1-RTT `FastTransfer` and `fast_pool_spends` payments with `> 2/3` committee weight after persisting `(sender, nonce)` payment guards on disk. Contract operations never execute on arrival: Mysticeti-C `certified_bft_dag_ordering` orders certified operations as a strict prefix up to `min(runnable_certified.len(), MAX_SEAL_OPS)` inside `select_and_verify_seal_ops` (identical code path for proposer and verifier), executed deterministically at the seal's median timestamp (`median_seal_clock`). Two-step BFT `SealEngine` requires `> 2/3` precommit weight (retaining `valid_round` polkas across rounds, with no uncertified fallback). Catch-up sync adopts snapshots only via verified seal/checkpoint-handover chains staged in `credit.sync_stage.wal` and committed only when `> 1/3` committee precommits attest the staged root.

### 5.2 Monetary Conservation (`Amount(u128)`) and `LaneFeeMarket`

- **Exact 12-decimal accounting:** `1 XCR = 100 Chips = 10^12 bits` (`Amount(u128)`). Epoch issuance starts at `100 XCR` (`10^14 bits`) and halves every `525,600` epochs (`~1 year`) down to a permanent `5 XCR` tail (`I_tail + floor((I_0 - I_tail) / 2^h)`).
- **70 / 15 / 15 `FeeSplit` & dynamic `supply_line`:** Fees split `70%` workers, `15%` `SecurityEndurancePool`, and `15%` burn baseline, modulated on Mainnet from Epoch 0 by `supply_line` (`L = trailing_fee_year_A`, live supply `S_live = S_circ - A_unrep`) so burns above issuance route into the Endurance Pool near the supply line and replenish archived supply (`FeeSplit::compute_with_supply_line`). Total money conservation (`live balances + pool + unsettled fees + endurance pool + total_burned == total_minted`) is checked on every transition and seal.
- **Deterministic `LaneFeeMarket`:** Minimum fees derive strictly from sealed on-chain epoch metrics via `weight_scaled_fee` / `required_min_fee_bits` (`ELASTIC_FEE_FLOOR_BITS = 1,000,000` quiet floor down to `1 bit` hard floor), charging proportional weight for large PQ/STARK/multisig operations. Up to 3 free transfers per UTC seal day are permitted only if the sender retains `>= 1 XCR` post-transfer.

### 5.3 Shielded Pool & `state_merkle_root()` Completeness Invariants

- **Shielded pool (`shielded_pool_deposits: true`, `fast_pool_spends: true` at Genesis):** Uses Suite `0x02` SHA3-384 STARKs proving note ownership, Merkle inclusion, 60-bit non-negative note values, native-only `asset_id == Hash32::ZERO && pool_shard_id == 0`, and exact value balance (`withdrawal + fee - deposit == value_balance`). Turnstile conservation (`pool_after + accounts_after + fee_burned <= pool_before + accounts_before`) is enforced in release builds and on every WAL append/replay (`xcr-state/src/pq_pool_check.rs`). Optional user-controlled viewing keys (`xcrivk1_`, `xcrfvk1_`) and `CleanSet` (`XCS3`) `CleanOriginProof` STARKs provide selective compliance without protocol backdoors.
- **`state_merkle_root()` & snapshot parity:** `LedgerState::state_merkle_root()` maintains an `O(1)` incremental compressed binary `RadixMerkleSet` (256-bit at Genesis; `V2_384`/`V3_512` and native `RadixMerkleSet384` ready for governed widening). **Hard consensus invariant:** every field that influences execution, fee floors, difficulty, or eviction MUST be persisted identically across WAL, `xcr-state::snapshot`, and `state_merkle_root()`, specifically including:
  - `Account` leaves (`XCR.STATE.POCKET_LEAF.V4`: balance, nonce, daily limit, daily spend/day, and `key_record_commitment`),
  - `pq_pool_recent_roots` serialized in **exact FIFO `VecDeque` order** (never hash-sorted `BTreeSet`),
  - `AccountIndexRegistry` dense indices and archived tombstones (preserving `BuilderTip` resolution),
  - `finalized_tx_order` original finalization epochs, `LaneFeeMarket` state, `last_epoch_difficulty_q8`, `WalRecord::AppendPqPoolFastFrozen` (`tag 100`), and atomic `WalRecord::PublishKeyBundle` (`tag 23`) emissions.
- **Frozen Mainnet constitution:** `check_frozen_mainnet_constitution_report` rejects any post-launch `RuleSchedule` mutation, `PauseModule` entry, or `Activation::Fixed` on Mainnet, enforcing permanent read-only consensus rules from Epoch 0.

---

## 6. Threat Model, Security Assumptions, and Audit Posture

### 6.1 Adversary Model & Security Assumptions

| Adversary Class | Assumed Capability | Core Protocol Defense & Assumption |
| :--- | :--- | :--- |
| **Post-quantum adversary** | Harvest-now-decrypt-later eavesdropping today plus future cryptographically relevant quantum computer breaking discrete-log / ECDLP | Hybrid `Schnorr + ML-DSA-65` (`verify_hybrid`), `X25519 + ML-KEM-768` transport & stealth, Suite `0x02` SHA3-384 STARKs (128-bit BHT), `FORS`/`WOTS+`/`SLH-DSA-256s` post-lattice fallback; assumes standard ML-DSA/ML-KEM/SHA-3/FRI hardness |
| **Byzantine validator / miner coalition** | Controls `< 1/3` of epoch committee weight (with `> 1/3` honest overlap across adjacent committees and `< 1/3` corruption across 24-hour checkpoint handovers) | Two-step BFT seals (`> 2/3`), write-before-sign `DurableVoteJournal` & `DurableGuardSink`, deterministic `select_and_verify_seal_ops`, certified snapshot chains; stalls safely (no uncertified fork) if `>= 1/3` weight goes offline |
| **Network & DDoS / eclipse adversary** | Arbitrary packet spoofing, injection, reordering, delay, amplification, and Sybil routing on public UDP/DHT | Stateless `XQC1`/`XQR1` cookies before allocation, zero hardcoded seeds, dual-stack sharded Mainline DHT (`[utc_day, utc_day - 1]`), `/16`/`/32` diversity caps, 4 pinned anchors, per-IP pre-auth quotas |
| **Hostile wire / RPC / WAL / storage input** | Malformed, truncated, overlong, non-canonical, or trailing-byte frames on P2P, RPC, HTTP, WAL, snapshot, keystore, or CLI surfaces | Zero-panic `wire_table!` decoders, `overflow-checks = true`, strict trailing-byte & canonical-element rejection, cheap checks before heavy crypto, dedicated loopback `admin.cookie`, ANSI/BiDi terminal sanitization |

**Out-of-scope / explicit boundaries:** Compromise of the host OS/kernel/RAM/swap (volatile wipes cannot clear compiler register spills or swap), theft of an unencrypted seed without an escape-only lock, Epoch 0 peer selection prior to pinning `MAINNET_BTC_GENESIS_CHECKPOINT` / genesis seal, and `CreditAtomicSwap.sol` (gated off on Mainnet until externally audited).

### 6.2 Honest Pre-Launch Audit Posture

All core cryptographic primitives are **custom, zero-dependency, hand-rolled Rust implementations** in `xcr-protocol`. Pre-launch verification relies on NIST FIPS 180/202/203/204/205 KATs, C2SP Wycheproof vectors, isolated cross-library differential tests (`RustCrypto`/`dalek`/Python `cryptography`), `ct_timing` Welch's t-test + Valgrind taint (`ctgrind`), `cargo-fuzz`, Kani formal proofs, `xcr-sim` 1M/1B-node × 1,000-year simulations, and a 12-scenario live multi-node chaos soak.

**No independent third-party audit has been completed prior to Mainnet launch; a formal independent third-party audit of `xcr-protocol` and `xcr-core` is planned post-launch.** Automated testing and internal security reviews must never be misrepresented as a completed third-party protocol audit. See [SECURITY.md](SECURITY.md) §4–§5 and [../SECURITY.md](../SECURITY.md) for private vulnerability reporting (`3-day` acknowledgement SLA, `90-day` disclosure cap, OpenPGP `36A2 0ACB C02C 0A92 9C7E 05B9 1489 52FA 169D DFA4`).
