<p align="center"><img src="../assets/brand/doc-banner.jpg" alt="Credits (XCR) — shield mark over vertical ∀ cryptographic and mathematical streams" width="100%" /></p>

# Credits (`XCR`) Coding Standards & Security Hardening Guide

**Applies to:** All 13 Credits ecosystem repositories (`xcr-protocol`, `xcr-core`, `xcr-console`, and sibling client/service repos) · **Last updated:** 22 December 2026

> [!IMPORTANT]
> **Executive Summary — Mandatory Defensive Rust & Protocol Hardening**
> - **Zero-dependency, zero-de-scoping baseline:** All shipping workspaces (`xcr-protocol`, `xcr-core`, `xcr-console`) compile with zero external `crates.io` dependencies (`CLAIM-INV-05`), ship all Mainnet Genesis features enabled (`2027-01-01T00:00:00Z`), and forbid stubbing or silent error drops (§1, §4).
> - **Strict boundary & wiring discipline:** Every pure consensus rule, wire codec, custody format, and §3.4 Sans-I/O driver lives exclusively inside read-only `xcr-protocol` with `>= 1` non-test production caller and zero unsealed bypasses (§2–§3).
> - **Fail-closed safety & OS hardening:** Untrusted inputs must never panic; validator votes and WOTS+/FORS leaves require write-before-sign `fsync` durability; secrets redact `Debug` and compare via constant-time `ct_eq_slice`; and all 8 `unsafe`-override crates mirror the full workspace Clippy strictness table (§4–§7).

This document defines the mandatory engineering, boundary-isolation, wiring, defensive-Rust, cryptographic, supply-chain, and cross-platform OS hardening standards for Credits (`XCR`). Every human contributor and AI coding agent must comply with these rules before writing or modifying code. It pairs with [PROTOCOL_SPEC.md](PROTOCOL_SPEC.md), [POST_LAUNCH_CHANGE_BOUNDARIES.md](POST_LAUNCH_CHANGE_BOUNDARIES.md), [TESTING.md](TESTING.md), [UPGRADES.md](UPGRADES.md), [RELEASE_AND_OPERATIONS.md](RELEASE_AND_OPERATIONS.md), and [CODE_EFFICIENCY_AND_QUALITY.md](CODE_EFFICIENCY_AND_QUALITY.md).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/defensive-rust-hardening-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/defensive-rust-hardening-light.svg" />
    <img src="../assets/diagrams/defensive-rust-hardening-dark.svg" alt="Credits (XCR) Defensive Rust and Security Hardening Architecture covering zero-dep builds, panic-freedom, write-before-sign durability, and scoped unsafe isolation" width="100%" />
  </picture>
</p>

---

## 1. Launch & Product Non-Negotiables

1. **Canonical Mainnet Launch Timestamp:** Mainnet (`xcr-mainnet-2027`) launches at **`2027-01-01T00:00:00Z`** (`MAINNET_GENESIS_UNIX = 1_798_761_600`). Do not ship stale Wave-D early-launch timestamps in any repository.
2. **All Features Ship Enabled at Genesis:** Every protocol feature ships **enabled** at Mainnet Epoch 0 (`recursive_zk_fold_enabled`, `shielded_pool_deposits`, `fast_pool_spends`, `key_rotation`, `edge_relay_rewards`, `elastic_fee_rooms`, `certified_bft_dag_ordering`, `supply_line`, `records_release_handover`, `records_work_rate`, `median_seal_clock`, etc.).
3. **Zero Feature De-Scoping, Stubbing, or Error Swallowing:** NEVER "fix" a security, consensus, privacy, or wiring defect by disabling a Genesis feature flag, stubbing out a verifier or handler, falling back to a fake/simulated backend on Mainnet (such as a loopback Lightning simulator), or silently swallowing an error. Fix the root cause completely and prove the fix with a regression test.
4. **Zero Third-Party Dependencies (`CLAIM-INV-05`):** `xcr-protocol` (14 crates), `xcr-core` (18 crates), and `xcr-console` (6 crates) MUST have **zero** external `crates.io` crates in `Cargo.lock` and pass `cargo deny check` against `deny.toml`. External reference crates are permitted *only* in isolated standalone test workspaces (`tools/differential`, standalone fuzz harnesses) that are never members of the shipping workspaces.

---

## 2. The Iron `xcr-protocol` Boundary Barrier

`xcr-protocol` will be locked **read-only** before Mainnet launch as the single deterministic source of truth across all 13 repositories. Every line of code must sit on the right side of the barrier:

| Placement Rule | Required / Forbidden Contents |
| :--- | :--- |
| **MUST BE INSIDE `xcr-protocol` (100%, zero exceptions)** | • **ALL consensus-breaking rules & state transitions:** difficulty derivation & step caps, emission & fee/weight formulas (`weight_scaled_fee`, `required_min_fee_bits`, `operation_weight_units`), BFT DAG & Tendermint seal rules, unified seal-op selection/verification (`select_and_verify_seal_ops`), snapshot record serialization (`xcr-state::snapshot`), `state_merkle_root()`, and `check_frozen_mainnet_constitution_report`.<br>• **ALL wire codecs & magics:** P2P, RPC, transport (`XQ02`, `XQF2`/`XQF3`), discovery (including unified dual-stack sharded Mainline DHT `info_hash` derivation), alt-transport (`XAL1`, `XRF1`, `XDTN`, `XLB1`), encrypted stealth lookup (`b"\xfeXCRSL"`), Stealth V3 gossip (`GossipStealthOutputV3`), `p2p/sync_envelopes.rs` (`XCRR` `SealHeader::extensions` TLV, `XCRRAA01`, `XCRCWW01`), release authority/manifests & detached signatures (`release_wire/authority.rs`, `XCRSIG01`), and self-update CLI ABI (`update_abi.rs`).<br>• **ALL cryptographic primitives & domain-separation tags:** every `domain_hash(...)` string registered uniquely in `xcr-crypto/src/domain_inventory.rs` (`ACTIVE`), plus custodian KDFs (`operator_keys.rs`).<br>• **ALL custody, wallet, backup, sidecar, & URI byte codecs:** `XCRENC01`–`XCRENC06`, `XCRSCUR1`, `XCRSC02\0`, `XCRHBS01`, `XCRRPIN1`, `XCRHIST1`/`XCRHIST2`, `XCRSUBS1`/`XCRSUBS2`, `XCRCOPL1`/`XCRCOPL2`, `XCRGTAB1`, `XCRABND1`, `XCRSPND1`, `XCRWAL02` & node persistence envelopes, `xcrpair2:`/`xcrpaired2:` (legacy `xcrpair1:`/`xcrpaired1:`), `xcrcash1_` (`XCR.CASH_LINK.*`), `xcrwatch1:`/`XCRWCH01`, `estate_seal`, `family_accounts`, `silent_sos`, `payment_receipts`, `ownership`, `stealth_outputs_v2`, and non-colliding `MultisigShare` / `ShamirShare` prefixes.<br>• **ALL 11 §3.4 Sans-I/O drivers, write-before-sign guards, and bit-exact backend parity gates.** |
| **FORBIDDEN INSIDE `xcr-protocol`** | • **OS I/O & non-determinism:** `std::fs`, `std::net` sockets (`UdpSocket`, `TcpStream`, `TcpListener`, `ToSocketAddrs`), `std::time` (`SystemTime`, `Instant`), `std::thread` (outside listed deterministic `xcr-stark/src/par.rs` helpers), `std::env`, `std::process`, `HashMap`, `HashSet`, `RandomState`, floats (`f32`/`f64`) in consensus/wire paths.<br>• **Global mutable state & leaks:** `OnceLock<Mutex<...>>`, `LazyLock`, `Mutex`, `RwLock`, `Atomic*`, `thread_local!`, `Box::leak` (determinism firewall enforced by `firewall.rs`).<br>• **Mutable post-launch operational config:** post-launch Bitcoin genesis crossing block hints, mutable third-party DNS/DHT router hostnames, downstream crate semver pins (`XCR_SEMVER_VERSION` must never be coupled to `xcr-primitives`'s frozen `CARGO_PKG_VERSION`), and future testnet/practice-network run overrides (`PRACTICE_NETWORK_RUN`).<br>• **Unconditional test/probe leakage:** `release_probe()` code must stay behind `#[cfg(any(test, feature = "release-suite"))]`, and production builds of `xcr-node` must never unconditionally enable `release-suite`. |
| **FORBIDDEN OUTSIDE `xcr-protocol`** | Re-implementing or duplicating ANY consensus formula, fee/weight formula, snapshot encoder, `XCRWAL02` parser, wire magic (`b"XCR..."`, `b"\xfeXCR..."`), `domain_hash(...)` tag, Argon2id/SHA-512 custodian KDF, or custody/sidecar envelope in `xcr-core`, `xcr-console`, or any client/service repo. Delegate 100% to `xcr-protocol`. |

### `#![no_std]` & Domain-Inventory Rules in `xcr-protocol`
- All 14 `xcr-protocol` crates MUST compile under `#![cfg_attr(not(feature = "std"), no_std)]` with `extern crate alloc;` (tested via `--no-default-features` and `--all-features`).
- Every new `domain_hash(...)` tag MUST be registered in `xcr-protocol/crates/crypto/xcr-crypto/src/domain_inventory.rs` (`ACTIVE`) with zero duplicates or collisions.
- Every boundary-sensitive source file across the ecosystem MUST carry a `Post-Launch Change Impact` header using the seven canonical tags defined in [POST_LAUNCH_CHANGE_BOUNDARIES.md](POST_LAUNCH_CHANGE_BOUNDARIES.md) §1.

---

## 3. End-to-End Wiring Mandate ("No Orphan Code")

A feature, consensus rule, RPC tag, P2P message tag, or Sans-I/O driver is **NOT DONE** until every item below holds:

1. **Full Vertical Wiring:** Implemented cleanly across every applicable layer (`xcr-protocol` → `xcr-ledger-executor` → `xcr-node` → `xcr-sdk`/`xcr-wallet` → `xcr-cli` → `xcr-console`). No dead RPC or P2P tags, no one-sided escrows (every deposit/lock/offer path ships with its accept, cancel, and expiry-refund sweep), and no unexposed recovery/approval UX (e.g., TOFU handle key-change approval, key rotation `ReplaceEscapeKey` + explicit rotated `account_address`, `ClaimStealthUtxoV3` across all wallet claim paths).
2. **Non-Test Production Caller:** Every library rule, codec, and safety guard MUST have `>= 1` real non-test production caller. Code that only runs in `#[cfg(test)]` proves nothing about the running network ([TESTING.md](TESTING.md) §2).
3. **Zero Unsealed Bypass APIs for §3.4 Sans-I/O Drivers:** All **11** Sans-I/O drivers and sealed capability guards in [POST_LAUNCH_CHANGE_BOUNDARIES.md](POST_LAUNCH_CHANGE_BOUNDARIES.md) §3.4 MUST be wired as the **sole** production execution path:
   - `CryptoBackend` parity gate (`xcr_crypto_simd::install_simd_backend()` / `SimdBackend::install()` via `register_verified_crypto_backend` + `active_crypto_backend()` dispatch in `xcr-crypto`)
   - `WotsLeafGuard` / `DurableWotsLeafSink` / `ReservedWotsLeaf` and `ForsLeafGuard` / `DurableForsSink` (`FileForsLeafStore`)
   - `WalEngine` / `WalByteSink` / `WalSpendGuard`
   - `DurableGuardSink` (`PersistedFastPayVote` / `PersistedPoolSpendVote`, `XCRPGRD1`/`XCRPGRD2` + v2 `payment_guard_slots.bin` `XCRPGSL1`)
   - `apply_certified_fast_pay_into_wal`
   - `apply_sealed_pool_spends_into_wal`
   - `execute_contract_op_into_wal`
   - `DurableVoteJournal` (`PersistedSealVote` / `PersistedDagVote` / `PersistedDagVertex`) + `judge_proposed_seal_step` + `apply_verified_seal_step` + `verify_protocol_constitution_and_pins`
   - `PeerAdmissionTable` + `SessionNonceGuard` (`xcr_p2p::Session` with live `SessionCipher` rekey) + `GossipRetryQueue`
   - `WanSyncMachine` + `HandoverAggregator`
   - `SwarmChunkAssembler` + `NoticePeriodAndRolloutGate` + `TrialConductGate` + sealed 5-gate `MaySwapBinary` (`ready_to_apply_authorized` / `swap_authorized_binary` / `install_authorized_executable`)
   - **Never** leave an unsealed public bypass (such as public `stage_atomic_binary_swap`, fail-open `ready_to_apply`, or `reconcile_and_retry` bypassing `admit_and_persist_fast_pay_vote`) alongside a sealed driver.
4. **End-to-End Integration & Regression Proof:** Every feature and every bug fix MUST include a focused test proving both the valid path and that the failure/attack case is rejected safely.

---

## 4. Defensive Rust, Durability & Error Hygiene

1. **Zero Panics on Untrusted Input:**
   - NEVER use `.unwrap()`, `.expect()`, unchecked slice indexing (`slice[i]`), or panicking `wire_table!` encoders on network datagrams, P2P/RPC frames, WAL records, snapshot pages, keystores, URIs, or CLI inputs.
   - All `wire_table!` / wire encoders MUST return fallible `Result` on length overflow (never panic on oversized proofs or error strings). Size `InspectResult` inclusion proofs for the full `RadixAccountProof` maximum (`>= 9,216 B`) and clamp all RPC `Error` strings safely on UTF-8 `char` boundaries.
   - Recover poisoned mutexes or avoid panicking locks on long-lived node threads; preserve `overflow-checks = true` in `[profile.release]` across all workspaces and use checked/saturating arithmetic on all untrusted integers.
2. **Zero Silent Error Drops:**
   - NEVER write `let _ =` on WAL commits, `compact_checkpoint()`, `apply_burn()`, custody/keystore/swap/preimage writes, `OfflineBook` loads, or anti-equivocation journals.
   - Fail closed on corrupted policy files (`pay_to.policy`), invalid CLI flags (never silently fall back via `.unwrap_or(...)` on security-critical flags like `--min-units` slippage bounds), and mismatched explicit `--admin-cookie` values.
3. **Write-Before-Sign Durability:**
   - Every validator vote, seal proposal, BFT DAG vertex/vote, and WOTS+/FORS one-time signature MUST durably persist (`fsync` + parent-directory sync on Unix; `FlushFileBuffers` + `MOVEFILE_WRITE_THROUGH` on Windows) **before** emitting the signature.
   - NEVER derive `Clone` or `Copy` on one-time-key or persisted-vote capability guards (`WotsLeafGuard`, `ReservedWotsLeaf`, `Persisted*Vote`).
   - Prefer `StatelessGuardianKey` for vault/inheritance guardians; where stateful WOTS+/FORS counters exist, reconcile against on-chain leaf/nonce state before signing so backup restores or cloud sync cannot trigger leaf reuse.
4. **Atomic Crash-Safe Storage (`CLAIM-SAFE-28`):**
   - Acquire an exclusive OS file lock on `credit.wal` across all binaries and maintenance tools (`xcr-node`, `compact-wal`, `repair-wal`).
   - Compaction (`compact_checkpoint()`) and genesis-header writes MUST stage to a temporary file, `fsync`, verify reload/checksum, atomically replace the live file, and sync the parent directory — never overwrite `credit.wal` before reload verification and never leave `wal_file == None` on error.
   - Never clone full `LedgerState` in `xcr-wal-store` (use `WalEngine` / `O(k)` `LedgerUndoLog`); keep RAID-6 WAL open streaming (`64 KiB` blocks, not `2.14x |WAL|` full-file RAM loads).
5. **Workspace Clippy Strictness & 8-Crate `unsafe`-Override Mirroring Rule:**
   - Workspace `[lints.rust]` and `[lints.clippy]` tables enforce strict defensive lints on production code: `unwrap_used`, `expect_used`, `panic`, `indexing_slicing`, `arithmetic_side_effects`, narrowing/sign cast lints (`cast_possible_truncation`, `cast_sign_loss`, `cast_possible_wrap`, `cast_lossless`), `unused_must_use`, and `unreachable_patterns`. Scoped `#[allow(...)]` attributes require a concrete safety/invariant comment (and test-only exemptions remain strictly under `#[cfg(test)]`).
   - **Mandatory Cargo Manifest Mirroring Rule:** Cargo prohibits combining `[lints] workspace = true` with crate-local `[lints.rust]` overrides. Therefore, every one of the **8 `unsafe`-override member crates** (`xcr-csprng` in `xcr-protocol`; `xcr-gpu-sys`, `xcr-crypto-simd`, `xcr-secrets`, `xcr-net-socket` in `xcr-core`; `xcr-console-sys` in `xcr-console`; and the iOS and Android shells in `xcr-mobile`) MUST explicitly mirror the entire workspace `[lints.rust]` and `[lints.clippy]` strictness table into its own `Cargo.toml`. Overriding `unsafe_code` must **never** silently opt a crate out of workspace Clippy or Rust safety lints.
6. **`#[non_exhaustive]` Public API Evolution Policy:**
   - Apply `#[non_exhaustive]` to public error and event enums in `xcr-core`, SDK/wallet crates (`xcr-sdk`, `xcr-wallet`), `xcr-gateway`, `xcr-console`, and GUI/client crates (`xcr-ui`, `xcr-desktop`, `xcr-mobile`, `xcr-web-wallet`, `xcr-explorer`) so additive error/event variants never break downstream callers across version pins.
   - Keep consensus, wire-protocol, and WAL enums inside `xcr-protocol` **exhaustive** (do **not** mark consensus-critical `xcr-protocol` enums `#[non_exhaustive]`) so the Rust compiler forces every state-transition, wire codec, and verification match arm to handle every variant explicitly.
7. **Zero-Dep Link-Time Panic-Freedom Verification, Secret-Redacting `Debug`, & Constant-Time Comparison:**
   - **Zero-dep link-time panic-freedom verification:** Consensus-critical decoders and constant-time primitives in `xcr-protocol` must verify panic-freedom on untrusted inputs using zero-dependency link-time symbol/object verification (checking that compiled release objects for panic-free hot paths do not reference panic/formatting entrypoints, without adding `crates.io` dependencies).
   - **`#[derive(Debug)]` secret-redaction rule:** NEVER `#[derive(Debug)]` on structs or enums holding raw seeds, private keys, passphrases, mnemonics, HTLC preimages, AEAD/session keys, or `admin.cookie` tokens. Implement a manual `fmt::Debug` that outputs redacted placeholders (e.g. `"[REDACTED]"`) or omit `Debug` entirely (as with `ZeroizingSeed`).
   - **Constant-time secret comparison rule:** NEVER compare secrets, MACs, AEAD tags, passphrases, `admin.cookie` tokens, CSRF tokens, or webhook HMACs with `==` or `!=`. Always compare via `xcr_crypto::ct_eq_slice` (or an equivalent constant-time comparator).

---

## 5. Consensus, State-Root & Economic Invariants

1. **State-Root & Snapshot Completeness:** Every field that affects consensus execution, difficulty calculation, fee floors, or eviction MUST be persisted in WAL, serialized in identical deterministic order in `xcr-state::snapshot`, and committed into `state_merkle_root()`:
   - `pq_pool_recent_roots`: serialize strictly in FIFO `VecDeque` order (NEVER hash-sorted `BTreeSet`!).
   - `AccountIndexRegistry`: persist dense indices, archived tombstones, and next index (see [POST_LAUNCH_CHANGE_BOUNDARIES.md](POST_LAUNCH_CHANGE_BOUNDARIES.md) §6 Trap 3).
   - `finalized_tx_order` epochs: preserve original finalization epochs across sync and compaction (never stamp pre-sync txs with `settled_epoch`).
   - `LaneFeeMarket`: derive deterministically from sealed on-chain epoch metrics, never local unpersisted counts.
   - `last_epoch_difficulty_q8`: persist in `SealHeader`, WAL, and snapshots; pass `Some(prev_difficulty_q8)` identically in every prover and verifier with bounded symmetric up/down step caps (never fall back to `floor_q8`).
2. **Unified Deterministic Proposal & Verification (`CLAIM-CONS-01`):**
   - Seal proposal selection and verifier runnability MUST execute the exact same deterministic function (`select_and_verify_seal_ops`) with identical cumulative reserve accounting and reserve caps `>= MAX_SEAL_OPS`.
   - Certified BFT DAG operations in `runnable_certified` MUST appear as a strict prefix of `proposed_ops` up to `min(runnable_certified.len(), MAX_SEAL_OPS)` before any uncertified op is permitted.
3. **BFT Liveness, Safety & Fair Ordering:**
   - Embed or retain compact `valid_round` polka certificates across rounds in `SealEngine` so past-round vote pruning cannot livelock an epoch.
   - Persist signed `SealProposal` and `state_root` in `SealVoteSafetyGuard` and enforce `self.state.valid` on precommit.
   - Accept any BFT DAG parent vertex referenced by a valid `r+1` certificate (cap only *unreferenced* equivocations per `(round, author)` slot).
   - Compute BFT fair-ordering medians with `2f+1` quorum weight (never `f+1`), and enforce `MAINNET_SEED_VDF_ITERATIONS` with an explicit upper bound.
4. **Commutativity, Escrows & Economic Safety:**
   - Keep fast-path transfers commutative under unordered delivery (e.g., `DirectStealthTransfer` debits `input_amount` when `held >= input_amount` and resolves wave-specific nullifiers rather than hardcoding Wave 0).
   - Enforce `asset_id == Hash32::ZERO && pool_shard_id == 0` unless explicit per-asset accounting is active; bind `EdgeRelay` admission/ranking to verified `RelayReceiptBundle` proofs; cap ZK work weight before governance tallying and restrict launch-hour weight equalization to verified CPU PoNC shares.
   - Require `>= 3` active oracle reporters before activating the 15% deviation circuit breaker, enforce `limit.max(1)` + minimum sane price floor, and check `deadline_unix` on local-currency payments.
   - Require an outer `inner_payer` signature on `ConsensusTx` committing to `(inner_rpc_hash, builder_tip, access_list, paymaster)` and charge accurate weight-scaled fees for large PQ/STARK/multi-sig operations.

---

## 6. Cryptographic, ZK & Math Hygiene

1. **Named Wide-Integer Structs:** Always use a named `struct U256 { hi: u128, lo: u128 }` with canonical `(hi, lo)` ordering for wide intermediate products — NEVER raw `(u128, u128)` tuples where `(hi, lo)` and `(lo, hi)` can silently invert.
2. **32-Bit Target Counter Safety:** Compute counter limits in `u64` (never `usize`) so `wasm32` and `i686` targets cannot overflow (e.g., `(u32::MAX - counter) as u64 + 1` in `chacha20_xor` in both `xcr-crypto` and `xcr-crypto-simd`).
3. **Strict Curve, PQ & Sponge Validation:**
   - Validate every X25519 public key with `is_canonical_high_order_x25519_point`.
   - Never allow a classical signature/tweak path to bypass post-quantum security: bind `spend_pub`'s PQ identity / verify WOTS+ proofs on hybrid stealth claims, bind `tx.kind.spend_pub == claim.spend_pub`, never publish raw shared secret `ss` or static `spend_pub` on-chain, and domain-separate stealth `memo_key` from any on-chain tweak.
   - Include explicit domain-length padding in sponge hashes (RPO) so variable-length inputs like `&[]` and `[0; 8]` never collide.
   - Pin expected STARK `ProofSuiteId` explicitly at every verifier call site, bind `outer_suite` into `public_inputs_digest`, and never ship non-proving placeholder AIRs (every on-chain ZK proof must constrain the full underlying signature, membership, or state-transition relation in-circuit).
4. **Cheap Checks Before Heavy Work & Allocations:**
   - Always check message/proof size caps, suite IDs, return-routability cookies, and PoW nonces **before** compiling STARK periodic schedules, running INTTs, verifying Bulletproofs, or allocating heap buffers.
   - During state sync, verify per-page Merkle/chunk proofs committed in the snapshot manifest, attest/cap `ValidatorKeyBundle`s inside `SnapshotDigest`, and strictly attribute pages to the assigned peer before quarantining.
5. **Domain-Namespaced Nullifiers:**
   - Prefix/hash every entry inserted into global `state.spent_nullifiers` with a unique subsystem domain tag (`XCR.POOL.NULLIFIER.KEY.V1`, fast-path PoI, vault settlement, FORS escape, WOTS+ guardian, stealth claim, contract tx replay). Never insert an unvalidated caller-supplied `innocence_nullifier` into `spent_nullifiers`.
6. **Keystore, Pairing & Secret Hygiene:**
   - Reject plaintext `XCRSEED1` whenever `Some(passphrase)` is supplied (across `xcr-protocol`, `xcr-wallet`, `xcr-web-wallet`, and `xcr-gateway`).
   - Zeroize every secret stack and heap intermediate (`Zeroize`/`ZeroizeOnDrop`/volatile wipe) and avoid unzeroized `Vec` reallocations on passphrases, mnemonics, or seeds.
   - Never construct MAC keys solely from public keys: `OverlayBridgeDriver` and all authenticated links must derive MAC keys from authenticated X25519 + ML-KEM shared secrets (or explicit PSKs) and verify the MAC **before** mutating `peer_routes` or durable nullifier state.
   - Device pairing must mutually authenticate over `(ek, ct, sender_pk)` and export scoped, revocable `LimitedKeyGrant` sub-keys rather than raw unrestricted `master_seed`.
   - Never derive a Mainnet mediator key from a hardcoded public string; enforce `seller != mediator != buyer` and PQ keys in `decode_fiat_escrow_ticket`.

---

## 7. Cross-Platform OS, Network & Terminal Security

1. **Single Canonical `unix_o_nofollow()` in `xcr-durable-fs` (re-exported by `xcr-secrets`):**
   - Linux/Android `arm`, `aarch64`, `powerpc`, and `powerpc64` MUST use `0x8000` (octal `0100000`), **NEVER** `0x10000` (`O_DIRECT` on ARM/ARM64, which fails non-sector-aligned I/O with `EINVAL`!) or `0x100000` (`__O_SYNC` on PowerPC!).
   - Never copy-paste `unix_o_nofollow()` into `stealth_store.rs` or other crates; call the single canonical helper enforced by `xcr-claims`.
2. **Windows Hardening:**
   - Set `SO_EXCLUSIVEADDRUSE` on UDP/IPC sockets (`xcr-net-socket`).
   - Open secret files, keystores, cookies, and lockfiles with `FILE_FLAG_OPEN_REPARSE_POINT` and enforce protected owner-only DACLs (`xcr-secrets::owner_only::windows_acl`).
   - Release `node.lock` before spawning a newly swapped child process on Windows.
   - Never invoke `powershell.exe -NonInteractive` with `Read-Host` for interactive passphrase prompts; use direct Win32 Console APIs (`ReadConsoleInputW` / `SetConsoleMode`) or native stdin without echoing.
3. **Dedicated Loopback-Only Admin Channel (`CLAIM-NET-06`):**
   - Public validators binding `0.0.0.0` / `[::]` MUST bind a **dedicated loopback-only** (`127.0.0.1` / `::1`) admin socket for privileged RPCs (`ShutdownDaemon`, `UnlockGenesisWithHeaders`, `SeedNodeReleaseChunk`, `SubmitLocalityBridgeCommit`).
   - Check loopback privilege exclusively via `admin_received_on_loopback` (never raw `src.ip().is_loopback()` or `peer.ip().is_loopback()`).
   - Rotate `admin.cookie` on every launch, enforce owner-only permissions (`0600` / protected DACL), fail closed if an explicit `--admin-cookie` mismatches, and remove stale `bound_port.txt` / `port-*.cookie` files on clean shutdown.
4. **Self-Update, Rollback & Installer Security:**
   - Capture `std::env::current_exe()` **before** unlinking or replacing the running executable (on Linux, unlinking first causes `/proc/self/exe` to resolve to `"<path> (deleted)"` → `ENOENT` on re-exec).
   - Write `update_boot_guard.txt` **before** swapping `<exe>`, and permanently record failed builds in `rolled_back.txt` so an unhealthy binary cannot loop crash-rollback-reinstall indefinitely.
   - Enforce exact channel/tag matching in all shell/PowerShell installers and workflows, including explicit lowercase-only `refs/tags/v*` release-tag gating (never GitHub Actions' case-insensitive `startsWith()` or `*testnet*` substring checks that weaken Mainnet fail-closed gates). Never run an unprivileged-user-owned binary as `root` or follow unverified symlinks in redeploy scripts.
5. **Network, Bootstrap & Swap Safety:**
   - Zero hardcoded public IPv4 literals in production source code (enforced by `xcr-claims`).
   - Use dual-stack IPv4 + IPv6 Mainline DHT querying `[utc_day, utc_day - 1]` (preventing UTC-midnight genesis partitions) with a mandatory shard-0 bootstrap bucket, backed by operator-overridable router/seed config in `xcr-p2p`.
   - Keep DHT/LAN-discovered peers in `xcr_p2p::EclipseSafeCandidatePool` (never mutate `cfg.seed_peers`).
   - Maintain per-peer `next_fragment_id`, IP-keyed pre-auth/ban/reassembly quotas with real heap accounting, and total wall-clock deadlines + retries on Bitcoin genesis header fetches.
   - On BOLT-11 / atomic swaps: validate `bolt11.network` against active Credits network, enforce `invoice_expiry + safety_margin <= xcr_htlc_expiry` (or HOLD invoices), set explicit `cltv_limit` & `timeout_seconds` on LND pay calls, require `>= 30 min` claim margin, and enforce Bitcoin `MINIMALDATA` locktimes.
6. **Terminal Sanitization & Secret-Free CLI Invocation:**
   - Sanitize **every** untrusted string (handles, memos, peer addresses, log lines, `ColdReview::lines()`, `multisig-sign` payloads, RPC error strings) against ANSI CSI/OSC escape sequences, C0/C1 control characters, and Unicode BiDi override/isolate characters (`U+202A`–`U+202E`, `U+2066`–`U+2069`, `U+200E`, `U+200F`, `U+061C`) before printing to any terminal or TUI.
   - Never pass passphrases, seeds, mnemonics, or admin cookies via CLI argv (exposed to `ps` / WMI process tables).
7. **Graceful Daemon & HTTP Server Shutdown (`SIGTERM` / `SIGINT` / `SetConsoleCtrlHandler`):**
   - Every long-lived daemon, node, or HTTP server (`xcr-node`, `xcr-console`, `xcr-gateway`, `xcr-web-wallet`, `xcr-explorer`, `xcr-desktop`) MUST install native shutdown handlers: `SIGTERM` and `SIGINT` on Unix, and `SetConsoleCtrlHandler` (`CTRL_C_EVENT`, `CTRL_BREAK_EVENT`, `CTRL_CLOSE_EVENT`) on Windows.
   - On shutdown signal, stop accepting new RPC/HTTP/P2P work, drain in-flight commits, flush and `fsync` WAL and anti-equivocation journals, release `node.lock`, and remove stale `bound_port.txt` / `port-*.cookie` files before exiting cleanly.

---

## 8. Workspace Structure, `unsafe_code` Allowlist & Naming Rules

1. **`unsafe_code = "forbid"` Everywhere Outside the Exact Allowlist (`CLAIM-INV-06`):**
   - **`xcr-protocol` (13 of 14 forbid):** Only `xcr-csprng` may use `unsafe` (OS randomness & volatile wipe).
   - **`xcr-core` (14 of 18 forbid):** Only `xcr-gpu-sys` (`allow`) and scoped `#[allow(unsafe_code)]` modules inside `unsafe_code = "deny"` crates: `xcr-crypto-simd` (2: `x86_64`, `aarch64`), `xcr-secrets` (1: `owner_only::windows_acl`), `xcr-net-socket` (3: Windows, Linux/Android, and Apple/FreeBSD dual-stack UDP FFI).
   - **`xcr-console` (5 of 6 forbid):** Only `xcr-console-sys` (Win32/POSIX terminal & process FFI behind safe wrappers).
   - **Never** add a new `unsafe` crate or relax `unsafe_code = "forbid"` without an approved security review and matching `xcr-claims` update.
2. **Naming & Layout Invariants (enforced by `xcr-claims`):**
   - Use `foo.rs` alongside `foo/` — **never** `foo/mod.rs`.
   - No re-export-only stub files (`< 45` lines with no definitions) in `xcr-sdk/src/`.
   - No retired file names (`checks.rs`, `metered_checks.rs`, `onchain_names.rs`, `cancel_copilot.rs`, `cancel_copilots.rs`, `*pocket*`, `*sig65*`, or co-existing `vote.rs` + `votes.rs`).
   - No duplicate Cargo package names across sibling `xcr-*` repositories.
   - Never cite unknown concrete claim IDs in `.github/docs/*.md` or place `CLAIM-*` tags inside production `pub fn` doc comments (use `CLAIM-*` wildcard syntax for general prose, or cite only verified IDs from [CLAIMS.md](CLAIMS.md) in tests/docs).
3. **File Headers & Git Discipline:**
   - Every source file starts with the canonical 33-line, 100-column Credits Apache-2.0 banner, followed by one blank line, and a `Post-Launch Change Impact` header on boundary-sensitive files.
   - AI-assisted commits name the human maintainer as Git author and credit the agent via a `Co-Authored-By:` trailer; sign every commit; rebase or squash (no merge commits). Agents must never run `git commit` or `git push` unless explicitly instructed.

---

## 9. Mandatory CI & Pre-PR Verification Checklist

Keep the pinned Rust toolchain synchronized across all `rust-toolchain.toml` files (`1.100.0`) and `contrib/repro/Dockerfile`.

### Shell & Windows MSVC Build Rules
- On **Windows PowerShell 5.1**, do **not** use POSIX `&&`, `||`, `grep`, `head`, `tail`, or `rm -rf`; use `;` with `$LASTEXITCODE` and PowerShell cmdlets (`Select-String`, `Get-Content`, `Remove-Item`).
- When compiling/testing Rust on Windows with MSVC, invoke Visual Studio 2022's `vcvars64.bat` inside `cmd /c` so `link.exe` and Windows SDK libs are on `PATH`:
  ```powershell
  cmd /c '"C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvars64.bat" && cargo test --offline --workspace'
  ```

### Pre-PR Gate Matrix

| Gate | Exact Command / Verification | Applies To |
| :--- | :--- | :--- |
| **Zero external deps** | Verify `Cargo.lock` has zero `crates.io` (`registry+`) sources + `cargo deny check` (`deny.toml`) | `xcr-protocol`, `xcr-core`, `xcr-console` |
| **Formatting** | `cargo fmt --all -- --check` | All repos |
| **Clippy zero warnings** | `cargo clippy --workspace --all-targets -- -D warnings` *(plus `--all-features` in `xcr-protocol`)* | All repos |
| **`#![no_std]` purity** | `cargo check --workspace --no-default-features` | `xcr-protocol` |
| **Layer DAG & Firewall** | `cargo test -p xcr-contracts --test layers --test firewall` | `xcr-protocol` |
| **Domain inventory & crypto vectors** | `cargo test -p xcr-crypto --all-features` *(checks `domain_inventory`, FIPS 202/203/204, Wycheproof)* | `xcr-protocol` |
| **Golden vectors** | `cargo test -p xcr-wire-protocol -p xcr-state` *(confirm `rpc_wire.txt`, `p2p_wire.txt`, `wal_records.txt`, `wal_leaf_hashes.txt` have zero unintended drift)* | `xcr-protocol` |
| **Claims ledger & regression guards** | `cargo test -p xcr-claims` + `cargo run -p xcr-claims -- report --require-launch` *(zero third-party deps, `unsafe_code` allowlist, naming, no public IPv4, `CLAIMS.md`, ARM64 `0x8000` `O_NOFOLLOW`, loopback/WAL/rollout guards)* | `xcr-core` |
| **Release suite & pins** | `cargo test -p xcr-release` + `cargo test -p xcr-node the_release_suite_matches_its_pins` *(verify on Medium-Integrity Windows & Linux)* | `xcr-core` |
| **Multi-node, attack & sim tests** | `cargo test -p xcr-testnet --test network -- --test-threads=1`, `--test attacks`, and `cargo test -p xcr-sim` | `xcr-core` |
| **Console tests & ABI parity** | `cargo test --workspace` *(verifies headless ABI delegation, terminal sanitization, multi-profile layout, watch-only pagination)* | `xcr-console` |
| **Regression tests for every fix** | Dedicated unit/integration test proving the old exploit/bug fails safely and the legitimate path succeeds | Every PR |

---

## 10. Supply-Chain Hygiene (3 GUI Repos) & `xcr-evm-swaps` Verification Gates

While the seven shipping core/service workspaces (`xcr-protocol`, `xcr-core`, `xcr-console`, `xcr-gateway`, `xcr-keys`, `xcr-web-wallet`, `xcr-explorer`) maintain **zero** third-party `crates.io` crates, the three windowed/mobile GUI repositories and the Solidity swap contract enforce strict external supply-chain and static-analysis gates:

### 10.1 Scoped Third-Party Hygiene for the 3 GUI Repos (`xcr-ui`, `xcr-desktop`, `xcr-mobile`)
1. **Single `rustls` Crypto Provider:** Pin exactly **one** `rustls` cryptographic provider across the dependency graph (never pull duplicate TLS stacks or both `ring` and `aws-lc-rs` simultaneously); verify via `cargo tree` / `cargo deny check bans`.
2. **Full Multi-Target `deny.toml` Graph:** Declare explicit `[graph] targets` covering all supported build targets (Linux `x86_64`/`aarch64`, Windows MSVC, macOS, and Android/iOS triples for `xcr-mobile`) so platform-specific transitive crates are never skipped by `cargo deny`.
3. **Strict License & Advisory Policy:** Enable `[licenses]` allowlist enforcement (matching bundled `assets/licences.txt` checks) and set `unmaintained = "all"` in `[advisories]` so `cargo deny check` fails on unmaintained, yanked, or copyleft-incompatible crates.
4. **Auditing & Binary Provenance Tooling:**
   - **`cargo-vet`:** Maintain scoped supply-chain audits (`supply-chain/audits.toml`) tracking first-party reviews and trusted upstream criteria for third-party UI/OS crates.
   - **`cargo-auditable`:** Build release binaries with `cargo auditable build` so compressed dependency SBOM metadata is embedded directly in published GUI executables.
   - **`cargo-geiger`:** Track and review `unsafe` usage across third-party UI/windowing/GPU/camera dependencies in CI to flag unexpected `unsafe` regressions on dependency bumps.

### 10.2 `xcr-evm-swaps` Verification Gates (`CreditAtomicSwap.sol`)
- Run both **Foundry** (`forge test`, including stateful fuzz and invariant tests covering exact-arrival ERC-20 transfers, fee-on-transfer reverts, non-standard USDT void returns, reentrancy, and L2 timelock boundaries) and **Slither** static analysis (`slither .` with zero high/medium unresolved findings) alongside the Hardhat test suite in CI.
- Keep Mainnet EVM atomic-swap offers strictly gated off (`EVM_SWAP_CONTRACT_AUDITED` unset) until an independent external Solidity audit completes and a canonical audited deployment is formally reviewed.
