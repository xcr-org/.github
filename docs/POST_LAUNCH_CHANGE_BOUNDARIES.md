<p align="center"><img src="../assets/brand/doc-banner.jpg" alt="Credits (XCR) — shield mark over vertical ∀ cryptographic and mathematical streams" width="100%" /></p>

# Post-Launch Change Boundaries

**Applies to:** `core-0.5.7` (all 13 ecosystem repositories) · **Last updated:** 19 December 2026

> [!IMPORTANT]
> **Executive Summary — The Iron `xcr-protocol` Boundary**
> - **Single read-only source of truth:** Once Mainnet launches (`2027-01-01T00:00:00Z`), `xcr-protocol` locks read-only as the sole home of all pure consensus rules (`1A`), P2P/upgrade wire codecs (`1B`), custody/storage byte formats (`1C`), and all **11** `#![no_std]` Sans-I/O drivers & write-before-sign safety guards (§3.1–§3.4).
> - **Seven standardized impact tags:** Every boundary-sensitive file declares its blast radius via `[CONSENSUS-FROZEN]`, `[P2P-WIRE-FROZEN]`, `[UPGRADE-ABI-FROZEN]`, `[CUSTODY-STORAGE-FROZEN]`, `[INTEROP-FROZEN]`, `[OPERATIONAL-MUTABLE]`, or `[SAFE-LOCAL]` (§1).
> - **Clean separation of mutable ops & OS shells:** Mutable operational config (post-launch Bitcoin crossing hints, downstream semver, practice-network overrides, third-party DHT router DNS lists) is evicted to `xcr-core` (§3.5), leaving only irreducible OS syscalls, bit-exact hardware backends, and platform shells outside `xcr-protocol` (§4).

Once Credits (`XCR`) Mainnet launches, `xcr-protocol` is locked read-only as the single source of truth for **every pure breaking consensus rule, P2P/upgrade wire codec, and custody/storage byte format**. Changing the wrong file in the wrong way after launch can fork the chain, break live peer sync, strand running nodes on old binaries, or lock users out of their seeds and encrypted backups — even when a file is a thin OS or platform shell outside `xcr-protocol`. Conversely, many files inside `xcr-protocol` and across the runtime and client repositories remain safe to evolve locally or through built-in governed hooks.

This document is the canonical cross-repository map of **what is consolidated and frozen inside `xcr-protocol`, what mutable operational surfaces and irreducible thin shells remain outside it, and what stays safe to change**. It pairs with [CODING_STANDARDS_AND_HARDENING.md](CODING_STANDARDS_AND_HARDENING.md) (mandatory engineering, wiring, and security standards), [UPGRADES.md](UPGRADES.md) (how consensus rules evolve via `RuleSchedule` and self-updates), and [RELEASE_AND_OPERATIONS.md](RELEASE_AND_OPERATIONS.md) (the multi-repository release order).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/change-boundaries-map-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/change-boundaries-map-light.svg" />
    <img src="../assets/diagrams/change-boundaries-map-dark.svg" alt="Post-Launch Change Boundaries Map showing frozen consensus, wire, upgrade-ABI, and custody codecs inside xcr-protocol versus mutable operational config and thin OS shells outside" width="100%" />
  </picture>
</p>

**In brief.**
- Every boundary-sensitive source file carries a `Post-Launch Change Impact` header using one or more of **seven standardized tags** (§1).
- **Complete consolidation into `xcr-protocol`:** All pure deterministic consensus rules (`1A`), P2P/transport/discovery/release/self-update-ABI wire codecs (`1B`), custody/key-derivation/keystore/backup/sidecar/URI/sealed-blob/WAL/node-envelope byte codecs (`1C`), **and all 11 pure `#![no_std]` Sans-I/O orchestration drivers, write-before-send anti-equivocation/WOTS+ guards, `WalEngine`, `CryptoBackend` parity gate, and P2P/sync/self-update state machines** live exclusively inside the 14 `#![no_std]`, zero-dependency crates of `xcr-protocol` (§3.1–§3.4).
- **Mandatory §3.4 production wiring rule:** Every one of the **11** §3.4 Sans-I/O drivers and sealed capability guards MUST have `>= 1` non-test production caller in `xcr-core`, with **zero** co-existing public unsealed bypass entrypoints (§3.4).
- **Mutable operational surfaces evicted FROM `xcr-protocol`:** Post-launch Bitcoin genesis crossing block hints, downstream crate semver (`XCR_SEMVER_VERSION`), future practice-network `PRACTICE_NETWORK_RUN` overrides, and mutable third-party Mainline DHT router DNS host lists live outside `xcr-protocol` in `xcr-core`, and global mutable `OnceLock<Mutex>`/`Box::leak` state is prohibited so `xcr-protocol` can remain strictly read-only after launch (§3.5).
- **Remaining surfaces outside `xcr-protocol`:** Only irreducible OS syscalls (`UdpSocket`, `File::sync_data`, `std::process::Command`, OS file locks/ACLs), mutable operational config (§3.5), `unsafe` hardware backends (`xcr-crypto-simd` gated by `xcr-protocol`'s bit-exact parity verifier, `xcr-gpu-sys`), non-Rust/platform surfaces (`xcr-evm-swaps`, Android Keystore / iOS Keychain, `xcr-desktop` updater URLs, HTTP/RPC servers, and downstream repos migrating onto `xcr-protocol`'s staged codecs), and Build/CI/Reproducible-Release gates remain outside (§4).
- Inside `xcr-protocol`, several modules are `[SAFE-LOCAL]` or off-chain only, while wire/WAL/report formats have additive lanes and consensus rules have explicit governed hooks (§5).
- Three non-obvious consensus traps inside `xcr-protocol` look like wire or cache code at first glance but directly affect `state_merkle_root()` or `seal_body_digest` (§6).

---

## 1. Standardized source-comment tags

Source files across the ecosystem annotate their post-launch blast radius with these seven canonical tags in their module or file header (`Post-Launch Change Impact`):

| Tag | Meaning & post-launch failure mode | How to change safely after launch |
| :--- | :--- | :--- |
| `[CONSENSUS-FROZEN]` | Diverging after Mainnet launch forks the chain, splits `state_merkle_root()` / `SealHeader` / `seal_body_digest`, or stalls finality. | Append a new future-epoch `RuleEntry` in `RuleSchedule` using `Activation::Signalled` (or a pre-sunset non-core `Activation::PauseModule`, or fixed-epoch emergency consensus bug fix per [UPGRADES.md](UPGRADES.md) §3–§4). Never edit historical rules. |
| `[P2P-WIRE-FROZEN]` | Mutating existing message tags, handshake flights, compression tokens, erasure-coding math, or framing breaks live peer/sync interop with un-upgraded nodes. | Strictly additive extensions only: capability-negotiated new tags, new `supported_suites` bits, or trailing fields ignored by older decoders. Never mutate or reuse existing tags. |
| `[UPGRADE-ABI-FROZEN]` | Changing pinned release keys, manifest/rotation/succession formats, or `--self-check` / `--constitution-report` / `--shadow-replay` stdout schemas prevents already-running Mainnet nodes from verifying or installing future updates. | Preserve all existing flags, manifest fields, and stdout line schemas indefinitely; only append backward-compatible lines or introduce versioned v2 formats alongside v1. |
| `[CUSTODY-STORAGE-FROZEN]` | Does **not** fork L1 consensus, **but breaks user seed/key recovery, active atomic swaps, encrypted backups, or local node WAL / anti-equivocation state** (can strand funds or risk WOTS+ leaf reuse / validator equivocation). | Never change existing derivation paths, KDF parameters, AEAD envelopes, or magic headers in place. Add new versioned formats (`vN+1`) while retaining read/migration paths for all shipped formats. |
| `[INTEROP-FROZEN]` | Does **not** fork L1 consensus, **but breaks off-chain wallet, merchant, HTTP 402, JSON-RPC, or auditor interoperability** unless versioned additively. | Keep existing prefixes, checksums, headers, routes, and schemas stable; add new optional fields, versioned endpoints, or additive TLV tags. |
| `[OPERATIONAL-MUTABLE]` | Post-launch operational configuration intentionally evicted from read-only `xcr-protocol` (used by `xcr-p2p/src/mainline_dht.rs`, `xcr-release/src/operational_pins.rs`, and `xcr-node/src/mesh_node/operational_pins.rs` for default third-party DHT router hostnames, post-launch Mainnet genesis pins, and `practice_network_run`). Does not alter consensus rules. | Update in `xcr-core` releases or operator runtime configuration without editing read-only `xcr-protocol`. |
| `[SAFE-LOCAL]` | Purely local: performance optimizations, caching, SIMD/GPU backends that preserve bit-exact output, probes, diagnostics, UI/styling, or read-only telemetry. | Safe to change post-launch without network coordination (subject to normal tests and bit-exact equivalence where applicable). |

A single file can carry **multiple tags** when different items inside it sit on different boundaries (for example, `xcr-wire-protocol/src/p2p.rs` is `[CONSENSUS-FROZEN]` for `GossipShare` tag `5` and `[P2P-WIRE-FROZEN]` for all other existing tags; `xcr-bulletproofs/src/bulletproof.rs` is `[CONSENSUS-FROZEN]` for verification/encoding and `[SAFE-LOCAL]` for prover optimizations).

---

## 2. Repository-by-repository impact matrix

All 13 workspace repositories (matching [UPGRADES.md](UPGRADES.md) §10 and [RELEASE_AND_OPERATIONS.md](RELEASE_AND_OPERATIONS.md)):

| # | Repository | Primary tags present | L1 fork risk? | Post-consolidation status & highest-risk surfaces |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `xcr-protocol` | `[CONSENSUS-FROZEN]`, `[P2P-WIRE-FROZEN]`, `[UPGRADE-ABI-FROZEN]`, `[CUSTODY-STORAGE-FROZEN]`, `[INTEROP-FROZEN]`, `[SAFE-LOCAL]` | **Yes** | **Single source of truth (read-only after Mainnet launch).** Holds all 14 deterministic crates, including every consolidated pure `1A` consensus rule, `1B` wire/upgrade-ABI codec, and `1C` custody/backup/storage byte codec (§3). |
| 2 | `xcr-core` | `[CONSENSUS-FROZEN]`, `[P2P-WIRE-FROZEN]`, `[UPGRADE-ABI-FROZEN]`, `[CUSTODY-STORAGE-FROZEN]`, `[INTEROP-FROZEN]`, `[SAFE-LOCAL]` | **Yes** *(thin shells & SIMD/GPU)* | Pure breaking rules/codecs delegated to `xcr-protocol`. Retains thin OS/async/socket/disk orchestration shells (`xcr-node`, `xcr-ledger-executor`, `xcr-p2p`, `xcr-wal-store`, `xcr-release`, `xcr-self-update`, `xcr-secrets`, `xcr-sdk`, `xcr-wallet`) plus bit-exact hardware backends (`xcr-crypto-simd`, `xcr-gpu-sys`). |
| 3 | `xcr-ui` (`xcr-ui` + `xcr-multichain`) | `[CUSTODY-STORAGE-FROZEN]`, `[SAFE-LOCAL]` | No | `xcr-multichain` pure BIP-32/44/84/SLIP-0010 derivation & `XCRXSTA1`/`XCRXHST1` sealing delegated to `xcr_crypto::multichain_hd`. Retains local file I/O, chain RPCs, and `[SAFE-LOCAL]` UI widgets. |
| 4 | `xcr-keys` (`xcr-operator-keys`) | `[UPGRADE-ABI-FROZEN]`, `[CUSTODY-STORAGE-FROZEN]` | No | Pure custodian Argon2id derivation, `XCRSEED1`/`XCRNKEY1`, phrase normalization, and OpenSSH Ed25519 formatting delegated to `xcr_crypto::operator_keys`. Retains thin air-gapped CLI & file-permission shell. |
| 5 | `xcr-evm-swaps` | `[CUSTODY-STORAGE-FROZEN]` *(once deployed)* | No | `CreditAtomicSwap.sol` SHA-256 HTLC preimage check, `_escrowId` derivation, ABI, and L2 timelock staggers (EVM Solidity — cannot live in Rust `xcr-protocol`; immutable on-chain once audited and deployed). |
| 6 | `xcr-mobile` (`xcr-mobile`, `android/`, `ios/`) | `[CUSTODY-STORAGE-FROZEN]`, `[INTEROP-FROZEN]`, `[SAFE-LOCAL]` | No | Platform-native Keystore/Keychain FFI: Android Keystore aliases (`android_keystore.rs`), iOS Keychain service/slots (`ios_keychain.rs`), device secure-store wrapping (`core/secure.rs`), recovery/QR UI. |
| 7 | `xcr-desktop` | `[UPGRADE-ABI-FROZEN]`, `[CUSTODY-STORAGE-FROZEN]`, `[SAFE-LOCAL]` | No | Desktop updater URLs (`UPDATE_MANIFEST_URLS`), reproducible-builder signers (`contrib/repro/builders/allowed_signers`), local keystore/swap/outbox orchestration; egui screens are `[SAFE-LOCAL]`. |
| 8 | `xcr-web-wallet` | `[CUSTODY-STORAGE-FROZEN]`, `[INTEROP-FROZEN]`, `[SAFE-LOCAL]` | No | Loopback HTTP/wallet bridge plus local `XCRHTLC1`/`XCRVCH01` stores delegated to `xcr_contracts::sealed_blobs`. |
| 9 | `xcr-console` | `[UPGRADE-ABI-FROZEN]`, `[CUSTODY-STORAGE-FROZEN]`, `[SAFE-LOCAL]` | No* | Headless CLI hooks (`--self-check`, `--constitution-report`, `--shadow-replay`) delegate via `xcr-node` (`xcr_wire_protocol::update_abi`) and `xcrwatch1:` / `XCRWCH01` watch descriptors delegate via `xcr_sdk::watch_only` (`xcr_contracts::watch_uri`). Retains CLI wiring, wallet profile paths, and `[SAFE-LOCAL]` TUI. *Ships the node binary linking `xcr-core`.* |
| 10 | `xcr-gateway` | `[INTEROP-FROZEN]`, `[CUSTODY-STORAGE-FROZEN]`, `[SAFE-LOCAL]` | No | HTTP servers (`JSON-RPC 2.0`, `XCR-402` / `XCR-402-Stream`, webhooks, relay endpoints) and `XCRMPAS1` persistence; pure wire/HMAC/sealed-blob codecs delegate to `xcr_contracts::{gateway_interop, sealed_blobs}`. |
| 11 | `xcr-explorer` | `[INTEROP-FROZEN]`, `[SAFE-LOCAL]` | No | Public read-only status/validator JSON snapshot schema consumed by `xcr-credits.net` and third-party monitors; keyless, no custody or consensus surface. |
| 12 | `xcr-websites` (`xcr-org/xcr-websites`) | `[INTEROP-FROZEN]`, `[SAFE-LOCAL]` | No | Public static sites (`xcr-credits.com`, `.org`, `.dev`, `.net`) and docs generators; keep `.well-known/` files, download/release manifest links, and `pay.js` payment-URI links backward-compatible. |
| 13 | `.github` | `[SAFE-LOCAL]` *(process & specs)* | No | Canonical specifications (`docs/`), claims ledger (`docs/CLAIMS.md`), improvement proposals (`docs/proposals/`), and org assets. Never silently edit pinned specifications or claim statuses without matching code/tests. |

---

## 3. Consolidated frozen rules and codecs inside `xcr-protocol`

To eliminate drift between the read-only protocol repository and downstream implementations after Mainnet launch, **every pure deterministic breaking rule (`1A`), wire/upgrade-ABI codec (`1B`), and custody/backup/storage byte codec (`1C`)** is consolidated inside the 14 `#![no_std]`, zero-dependency crates of `xcr-protocol`:

### 3.1 Consolidated `1A` consensus rules (`xcr-epoch-kernel`, `xcr-state`, `xcr-state-transition`, `xcr-primitives`)

| `xcr-protocol` module | Delegated from (`xcr-core`) | Frozen consensus responsibility |
| :--- | :--- | :--- |
| `xcr-epoch-kernel/src/snapshot_commitment.rs` | `xcr-node/src/mesh_node/{snapshot_server, sync_handlers}.rs` | Multi-width snapshot commitment digests, per-page Merkle proofs, attested `ValidatorKeyBundle`s, contract anchors, and synced-account validation. |
| `xcr-state/src/snapshot.rs` | `xcr-wal-store/src/ledger_sync.rs` *(duplicated 392-LOC snapshot builder deleted)* | Sole canonical snapshot record encoder/decoder covering FIFO `pq_pool_recent_roots`, `WalRecord::AppendPqPoolFastFrozen` (`tag 100`), atomic `WalRecord::PublishKeyBundle` (`tag 23`) emission across key rotation (`key_rotation.rs`), archival revival, and sync, `AccountIndexRegistry` tombstones, `finalized_tx_order` epochs, deterministic `LaneFeeMarket`, and `last_epoch_difficulty_q8`. |
| `xcr-epoch-kernel/src/bft_dag_order.rs` | `xcr-node/src/mesh_node/bft_dag_ordering.rs` | Deterministic Mysticeti-C wave verification, quorum runnability, strict certified-op prefix ordering (`CLAIM-CONS-01`), `dag_order_ref` hashing, and canonical op flattening. |
| `xcr-epoch-kernel/src/relay_bundle.rs`, `seal_shares.rs` | `xcr-node/src/mesh_node/{relay_rewards, share_gossip, seal_agreement/messages}.rs` | Relay receipt bundle digests, publishable bundle selection, quorum confirmation medians, `RelaySealContext`, and verified `EdgeRelay` share-DAG quota/ranking. |
| `xcr-epoch-kernel/src/genesis_unlock.rs` | `xcr-ledger-executor/src/genesis_unlock.rs`, `xcr-node/src/mesh_node/seal_agreement/genesis.rs` | Bitcoin genesis checkpoint verification and unlock judgement (pure checkpoint + header chain; post-launch crossing fast-skip hints stay outside in `xcr-core`, §3.5). |
| `xcr-epoch-kernel/src/{seal, seal_apply_plan, consensus_driver}.rs` | `xcr-node/src/mesh_node/{seal_apply, vote_batch_signer, seal_agreement/{driving, judging, known_work}}.rs` | Difficulty derivation & step caps, supply-before-seal, quorum vote-batch payload rules, proven-miner reward upserts, canonical seal WAL record generation, archival plan, and consensus MTP clock advance. |
| `xcr-epoch-kernel/src/constitution.rs` | `xcr-self-update/src/constitution.rs` | `check_frozen_mainnet_constitution_report` and canonical successor-report constitutional validation. |
| `xcr-primitives/src/fees.rs`, `xcr-state-transition/src/lib.rs` | `xcr-wallet/src/{helpers, batch_fast_pay}.rs` | Canonical `operation_weight_units`, `weight_scaled_fee`, `required_min_fee_bits`, and wrapper-unwrapping fee math (zero duplicated fee formulas in wallets). |
| `xcr-state-transition/src/fast_pay.rs` | `xcr-node/src/mesh_node/{fast_pay, payment_verify, payment_guards}.rs` | Fast-path transfer & commutative `DirectStealthTransfer` validation, Bulletproof/commitment/signature verdicts, slot/reserve checks, and WAL record emission. |
| `xcr-state-transition/src/pool_spends.rs` | `xcr-node/src/mesh_node/{pool_spends, pool_spend_handlers}.rs` | Shielded-pool spend STARK/nullifier/anchor validation, vote caps, seal spend-list ordering & judgement, and state application. |
| `xcr-state-transition/src/epoch_ordering.rs` | `xcr-node/src/mesh_node/{contract_ops, contract_routing}.rs` | Unified deterministic `select_and_verify_seal_ops`, canonical epoch contract-op eligibility ordering, classification, spender extraction, and cumulative seal-reserve verification. |
| `xcr-state-transition/src/estate_cascade.rs` | `xcr-ledger-executor/src/inheritance/estate_cascade.rs` | Inheritance estate payout cascade, claim windows, and heir-escrow claim IDs. |
| `xcr-state-transition/src/legacy_distribution.rs` | `xcr-ledger-executor/src/inheritance/legacy_distribution.rs` | Legacy allocation splits, token/deed transfers, and epoch-due estate advancement. |
| `xcr-state-transition/src/pq_pool.rs` | `xcr-ledger-executor/src/pq_pool.rs` | Shielded-pool deposit/spend transitions and `expand_legacy_sweep_with_estate_cascade`. |
| `xcr-state-transition/src/handle_sweep.rs` | `xcr-ledger-executor/src/exchange.rs` | Abandoned `@handle.xcr` expiry sweep cadence and release-record builder. |

### 3.2 Consolidated `1B` wire, discovery, release, and self-update ABI codecs (`xcr-wire-protocol` & `xcr-crypto`)

| `xcr-protocol` module | Delegated from | Frozen wire / ABI surface |
| :--- | :--- | :--- |
| `xcr-wire-protocol/src/transport_frame.rs` | `xcr-p2p/src/{transport/*, handshake.rs}`, `xcr-node/src/mesh_node/frames.rs` | `XQ02` headers, `XQF2`/`XQF3` binary fragmentation codecs & replay windows, `XQC1`/`XQR1` retry cookies, `ENCRYPTED_STEALTH_LOOKUP_PREFIX` (`b"\xfeXCRSL"`), inbound handshake IDs, and source buckets. |
| `xcr-wire-protocol/src/p2p.rs`, `p2p/sync_envelopes.rs` | `xcr-node/src/mesh_node/{stealth_handlers, sync_handlers}.rs` | Canonical `P2pMessage` codecs including `GossipStealthOutputV3` (preserving `janus_tag` + `out_ciphertext`), fallible `wire_table!` encoders (zero panics on overflow), and `p2p/sync_envelopes.rs` (`XCRR` `SealHeader::extensions` TLV, `XCRRAA01`, `XCRCWW01`). |
| `xcr-wire-protocol/src/alt_wire.rs` | `xcr-p2p/src/{peer_locator, delay_tolerant_bridge, alt_transport, loopback_link}.rs` | `XAL1`, `XRF1` KISS radio fragments, `XDTN` bundles, `XLB1` loopback frames, and 80-byte `LocalityBridgeCommit`. |
| `xcr-wire-protocol/src/discovery_wire.rs` | `xcr-p2p/src/{discovery/*, mainline_dht, sketch_reconcile}.rs` | `XCL1` LAN beacons, `XCHP`/`XCPP` hole-punch plans, BEP-5/BEP-32 dual-stack KRPC codecs, unified sharded Mainline DHT rendezvous (`"XCR.MAINLINE_DHT.SHARD.V1"`, `[utc_day, utc_day - 1]`, mandatory shard-0 bootstrap bucket), and SipHash-2-4 gossip sketches. *(Mutable third-party router DNS host lists live outside in `xcr-p2p`, §3.5.)* |
| `xcr-wire-protocol/src/release_wire/{authority, node_manifest, desktop_manifest, archive_manifest, signals, pe_build_hash}.rs` | `xcr-release/src/{*, bin/xcr-release-verify.rs}`, `xcr-self-update/src/handover.rs` | Pinned release authority keys (`authority.rs` / `ReleaseAuthority`), `XCR_NODE_RELEASE_V1`, `XCR_UPDATE_V1`, `XCR_RELEASE_POLICY_ROTATION_V1`, `XCR_RELEASE_SIGNAL_V1`, `XCRSIG01` detached signatures, archive manifests, PE signature stripping / `build_hash`, and `verify_release_installable`. |
| `xcr-wire-protocol/src/update_abi.rs` | `xcr-self-update/src/{self_check, constitution, shadow, handover}.rs`, `xcr-console-node/src/headless.rs` | `--self-check`, `--constitution-report`, and `--shadow-replay` CLI flags, sentinels, and stdout line formatters/parsers. |
| `xcr-wire-protocol/src/cold_sign_wire.rs` | `xcr-sdk/src/{cold_sign*, reserves}.rs` | `xcrunsigned1_`, `xcrsigned2_`, and `xcrreserves1_` offline signing and Proof-of-Reserves framing. |
| `xcr-crypto/src/operator_keys.rs` | `xcr-keys/crates/xcr-operator-keys/src/*`, `xcr-cli/src/release_phrase.rs` *(duplicated Argon2id/SHA-512 deleted)* | Custodian Argon2id + FIPS 180-4 SHA-512 derivation (`PHRASE_KDF`, `ROOT_SALT`, `search_mark`), `XCRSEED1`/`XCRNKEY1`, phrase normalization, and OpenSSH Ed25519 encoding. |

### 3.3 Consolidated `1C` custody, backup, multichain, URI, sealed-blob, and disk-format codecs (`xcr-crypto`, `xcr-contracts`, `xcr-state`)

| `xcr-protocol` module | Delegated from | Frozen custody / storage / interop format |
| :--- | :--- | :--- |
| `xcr-crypto/src/wallet_derivation.rs` | `xcr-secrets/src/*`, `xcr-sdk/src/{wallet_keys, guardian_keys, wots_leaf_store}.rs`, `xcr-wallet/src/pq_wallet.rs` | Network/marked seeds, stealth/guardian keys, `XCR_WOTS_NEXT_LEAF_V1` counter codec, PQ pool viewing keys (`xcrivk1_`/`xcrfvk1_`), and `XCRPSC01` scan cache. |
| `xcr-crypto/src/keystore_codec.rs` | `xcr-secrets/src/key_file.rs`, `xcr-sdk/src/{keystore_v6, keystore_legacy}.rs`, `xcr-wallet/src/wallet_file.rs` | `KeyFileFamily` magics, `XCRENC06` Argon2id + ChaCha20-Poly1305 keystore (rejecting plaintext `XCRSEED1` whenever a passphrase is supplied), and legacy `XCRENC01`–`XCRENC05` open/seal codecs. |
| `xcr-crypto/src/multichain_hd.rs` | `xcr-ui/crates/xcr-multichain/src/{hd, keys, sealed}.rs` | BIP-32/44/84/SLIP-0010 & XRPL seed derivation (BTC, LTC, EVM, SOL, XRPL) and encrypted `XCRXSTA1`/`XCRXHST1` store envelopes. |
| `xcr-contracts/src/{mnemonic, century_backup, shamir_codec, multipart_qr, payment_uri, watch_uri}.rs` | `xcr-sdk/src/*`, `xcr-console-wallet/src/*` | 24-word mnemonic, Century RS-ECC backup cards, GF(256) Shamir shares & disambiguated `MultisigShare` prefixes (eliminating the `xcrshare1_` collision), multipart QR frames, `xcr:` payment URIs / vouchers, and `xcrwatch1:` / `XCRWCH01`. |
| `xcr-crypto/src/custody_codecs.rs` (`cash_and_estate`, `pairing`, `sidecars`, `social_recovery`) + `xcr-contracts/src/{sealed_blobs, gateway_interop}.rs` | `xcr-sdk/src/*`, `xcr-wallet/src/*`, `xcr-console-wallet/src/*` *(and staged for `xcr-web-wallet` & `xcr-gateway`)* | All **14+ custody, wallet-sidecar, and interop byte codecs**: `cash_links` (`xcrcash1_`, `XCR.CASH_LINK.*`), `estate_seal`, `family_accounts`, `device_pairing` (`xcrpair2:`/`xcrpaired2:`, legacy `xcrpair1:`/`xcrpaired1:`), `silent_sos`, `payment_receipts`, `ownership`, `stealth_outputs_v2` (and V3 metadata), sidecar envelopes `XCRSCUR1` (deduplicated from 3 copies), `XCRSC02\0`, `XCRHBS01`, `XCRRPIN1`, `XCRHIST1`/`XCRHIST2`, `XCRSUBS1`/`XCRSUBS2`, `XCRCOPL1`/`XCRCOPL2`, `XCRGTAB1`, `XCRABND1`, `XCRSPND1`, `XCRSEG01`, plus `XCRNOTE1`, `XCRHTLC1`, `XCRVCH01`, `XCRMPAS1`, `XCR-402` headers, `X-XCR-Signature` / checkout HMACs, and `xcrrelay1_`/`xcroffline1_`. |
| `xcr-state/src/disk_formats/{wal_frame, kv_store, raid6, node_envelopes}.rs` | `xcr-wal-store/src/*`, `xcr-node/src/mesh_node/*`, `xcr-console-node/src/readiness.rs` *(manual `XCRWAL02` parsing deleted)* | `XCRWAL02` frame codec, `DiskStateStore` (`XCRKWL01`/`XCRSST01`–`02`/`XCRMNF01`/`XCRSNP01`), RAID-6 `GF(2^8)` (`XCRSCRB1`–`3`), and live node envelopes (`XCRSCH01`, `XCRSSN01`–`03`, `XCRPND02`, `XCRSCR02`, `XCREPST1`–`2`, `XCRLSS02`–`03`, `STEALTH_V3_META`, `XCRPGRD1`–`2` + v2 `payment_guard_slots.bin` `XCRPGSL1`, `XCRPSV01`, `XCRCMT01`, `XCRRCP01`, `XBN1`–`2`, `XCRSCI01`/`XSCL`, `XCRRCA01`, `XCRPROP1`, `XCRSCB01`, `XCRSSR01`, `XCRNKEY1`/`XCRSEED1`/`XCRPOL01`). |

### 3.4 Consolidated Sans-I/O drivers, write-before-send safety guards, and parity gates (Mandatory Wiring Rule)

To prevent post-launch bugs in thin OS shells (`xcr-core`) from reordering consensus steps, sending un-fsynced validator votes, reusing one-time WOTS+ leaves, installing a divergent SIMD backend, or swapping an unverified binary, `xcr-protocol` owns all **11** indivisible `#![no_std]` Sans-I/O state machines and sealed capability tokens:

| # | `xcr-protocol` module | Driver / Sealed capability & invariant enforced | Required sole production caller in `xcr-core` |
| :-: | :--- | :--- | :--- |
| 1 | `xcr-crypto/src/backend.rs` | `CryptoBackend` parity gate (`verify_backend_bit_exact`, `register_verified_crypto_backend`, `active_crypto_backend()`) — refuses any 1-bit mismatch against `ScalarBackend`. | `xcr_crypto_simd::install_simd_backend()` (`SimdBackend::install()`) at binary startup (`xcr-node`, `xcr-cli`, `xcr-console`); `xcr-crypto` primitives dispatch via `active_crypto_backend()`. |
| 2 | `xcr-crypto/src/wallet_derivation.rs` | `WotsLeafGuard` + `DurableWotsLeafSink` + non-`Clone`/non-`Copy` `ReservedWotsLeaf` — forces durable persistence of `next_leaf + 1` **before** releasing a one-time leaf index. | OS file lock + durable atomic write in `xcr-sdk/src/wots_leaf_store.rs` (plus `ForsLeafGuard`/`FileForsLeafStore` in `fors_leaf_store.rs` and `StatelessGuardianKey` where applicable). |
| 3 | `xcr-state/src/wal_engine.rs` | `WalEngine` + `WalByteSink` + `WalSpendGuard` — atomic batch validation, `O(k)` `LedgerUndoLog` rollback, sequential `XCRWAL02` frames, torn-tail recovery, RAID-6 heal. | Raw `File` write/`sync_data`/atomic-replace adapter in `xcr-wal-store` & `xcr-durable-fs`. |
| 4 | `xcr-state-transition/src/tx_driver.rs` | `DurableGuardSink` + sealed `PersistedFastPayVote` / `PersistedPoolSpendVote` — forces `XCRPGRD1`/`XCRPGRD2` (plus v2 `payment_guard_slots.bin` `XCRPGSL1`) and `XCRPSV01` `fsync` **before** signing. | `xcr-node` fast-path & pool-spend voting (including `reconcile_and_retry` via `admit_and_persist_fast_pay_vote`). |
| 5 | `xcr-state-transition/src/tx_driver.rs` | Indivisible `apply_certified_fast_pay_into_wal` — validates and emits canonical WAL records atomically. | `xcr-node` / `xcr-ledger-executor` certified fast-pay application. |
| 6 | `xcr-state-transition/src/tx_driver.rs` | Indivisible `apply_sealed_pool_spends_into_wal` — applies sealed shielded-pool spends into WAL in canonical order. | `xcr-node` / `xcr-ledger-executor` sealed pool-spend settlement. |
| 7 | `xcr-state-transition/src/tx_driver.rs` | Indivisible `execute_contract_op_into_wal` — executes contract ops into WAL atomically (live execution, not dry-run only). | `xcr-ledger-executor` / `xcr-node` sealed contract-op execution. |
| 8 | `xcr-epoch-kernel/src/{vote_safety, consensus_driver}.rs` | `DurableVoteJournal` (`PersistedSealVote`, `PersistedDagVote`, `PersistedDagVertex`, persisting signed `SealProposal` + `state_root`), `judge_proposed_seal_step`, `apply_verified_seal_step` / `EpochSealCommitPlan::commit_into`, and `verify_protocol_constitution_and_pins`. | `xcr-node` seal agreement, BFT DAG voting, and `seal_apply.rs` (matching `POST_SEAL_HYGIENE_ORDER`). |
| 9 | `xcr-wire-protocol/src/session_machine.rs` | `PeerAdmissionTable` (`/24` IPv4, `/32` IPv6, IP-keyed bans, pre-auth caps), `SessionNonceGuard`, and `GossipRetryQueue`. | `xcr-p2p` (`xcr_p2p::Session` with live `SessionCipher` rotation in `complete_rekey`) and `xcr-node` peer admission & reliable gossip. |
| 10 | `xcr-wire-protocol/src/sync_machine.rs` | `WanSyncMachine` (`<= 1,200 B` MTU, per-page Merkle & peer attribution) and `HandoverAggregator` (equivocation-safe). | `xcr-node` `state_sync_client.rs` and `handovers.rs`. |
| 11 | `xcr-wire-protocol/src/update_machine.rs` | `SwarmChunkAssembler`, `NoticePeriodAndRolloutGate`, `TrialConductGate`, and **sealed 5-gate `MaySwapBinary`**. | `xcr-self-update` `ready_to_apply_authorized` + `swap_authorized_binary(&MaySwapBinary)` / `install_authorized_executable` invoked by `NodeState::drive_self_update`. |

> **Mandatory Production Wiring Rule (Zero Unwired Drivers, Zero Bypasses):**
> A §3.4 Sans-I/O driver or sealed capability token is **not compliant** if it exists only in `xcr-protocol` with zero non-test production callers in `xcr-core`! Every single one of the **11** rows above MUST be wired as the **sole** production path, backed by an end-to-end wiring/integration test in `xcr-core`, and MUST NOT coexist with a public unsealed bypass API (such as a public unsealed `stage_atomic_binary_swap`, a fail-open `ready_to_apply()`, raw `SessionCipher` skipping `xcr_p2p::Session`, or a fast-path retry loop skipping `admit_and_persist_fast_pay_vote`).

### 3.5 Mutable operational surfaces explicitly evicted FROM `xcr-protocol`

Because `xcr-protocol` locks **read-only** before Mainnet launch, **zero** mutable operational surfaces or global mutable state may remain trapped inside `xcr-protocol`:

| Evicted operational surface | Why it cannot live in read-only `xcr-protocol` | Canonical home outside `xcr-protocol` |
| :--- | :--- | :--- |
| **Post-launch Bitcoin genesis crossing block hints** | Pinning an observed 2027 crossing block hash after launch is impossible if `xcr-protocol` is read-only. `xcr-protocol` keeps only the pre-launch `MAINNET_GENESIS_UNIX` (`1_798_761_600`), `MAINNET_BTC_GENESIS_CHECKPOINT`, and pure Bitcoin header-chain verification. | Evicted to `xcr-core`: optional fast-skip crossing hints and Mainnet genesis pins live in `xcr-release/src/operational_pins.rs` and `xcr-node/src/mesh_node/operational_pins.rs` (`[OPERATIONAL-MUTABLE]`) plus local data dir config. |
| **Downstream crate semver (`XCR_SEMVER_VERSION`)** | Coupling downstream version strings to `xcr-primitives`'s frozen `CARGO_PKG_VERSION` would freeze `xcr-core` and `xcr-console` semver forever. | Completed: `xcr-primitives/build.rs` already resolves `XCR_SEMVER_VERSION` / `XCR_CORE_ROOT` cleanly so each downstream workspace (`xcr-core`, `xcr-console`, etc.) owns its own crate/binary semver independently. |
| **Practice-network / testnet run overrides (`PRACTICE_NETWORK_RUN`)** | Resetting or rotating future practice testnets after Mainnet launch must not require modifying read-only `xcr-protocol`. | Evicted to `xcr-core`: `operational_pins.rs` (`xcr-release` and `xcr-node`, `[OPERATIONAL-MUTABLE]`) holds the mutable `practice_network_run` pin and runtime overrides. |
| **Third-party Mainline DHT router DNS host lists** | External third-party domains can expire, change, or be hijacked over multi-decade lifetimes. `xcr-protocol/src/discovery_wire.rs` owns only the pure BEP-5/BEP-32 codecs and sharded `info_hash` derivation. | Evicted to `xcr-core`: default router host lists and operator CLI/config peer/DNS overrides live in `xcr-p2p/src/mainline_dht.rs` (`[OPERATIONAL-MUTABLE]`). |
| **Global mutable state & production probe leakage** | Global mutable state violates `#![no_std]` determinism and leaks memory; enabling `release-suite` in production `xcr-node` would pull un-firewalled test probes into shipping binaries. | Completed: `xcr-wire-protocol/src/p2p/fields.rs` has zero `OnceLock`/`Mutex`/`Box::leak` and uses bounded `no_std`-compatible types; `release-suite` is gated strictly to tests / explicit probe builds (never unconditional in `xcr-node`). |

---

## 4. Remaining thin shells and platform boundaries outside `xcr-protocol`

Even after consolidating all pure rules and codecs into `xcr-protocol`, four irreducible categories of code remain outside `xcr-protocol` because they require OS I/O, hardware intrinsics, non-Rust toolchains, or live service orchestration:

### 4.1 Consensus-adjacent thin shells & bit-exact accelerators (`xcr-core`)

| Crate & files (under `xcr-core/crates/`) | Why it stays outside `xcr-protocol` & its post-launch risk |
| :--- | :--- |
| `xcr-node/src/mesh_node/{seal_apply, seal_agreement*, epoch_state, bft_dag_ordering, fast_pay, fast_path_coordinator, payment_verify, payment_guards, pool_spends, pool_spend_handlers, contract_ops, contract_routing, epoch_shares, relay_rewards, genesis, handovers, vote_batch_signer, tick, startup, seal_chain_store, stealth_store}.rs` | Async networking, timers, lockfiles, and WAL/envelope persistence orchestration — including `SealChainStore::bundles` (4,096-entry hot cache + `validator_bundles/` disk archive `XCRSSR01`), `PaymentGuards` v2 `payment_guard_slots.bin` (`XCRPGSL1`), and `stealth_store.rs` (16-way radix bounded-RAM compaction + `MAX_STEALTH_CANDIDATES_PER_UTXO = 4`). Pure consensus rules delegate to `xcr-epoch-kernel` and `xcr-state-transition`, **but reordering calls, dropping a delegated validation check, or mis-persisting anti-equivocation files (`dag_votes.bin`, `seal_votes.bin`, `payment_guard_slots.bin`) still risks divergence or equivocation**. |
| `xcr-ledger-executor/src/*` | Durable `PersistentLedger` WAL-commit wrapper over `xcr-state-transition` and `xcr-epoch-kernel`. Dropping or reordering WAL commits diverges local state from `state_merkle_root()`. |
| `xcr-crypto-simd/src/{lib, x86_64, aarch64}.rs` | Runtime-dispatched `SimdBackend` (AVX2/SSE2/NEON ChaCha20, SHA-NI SHA-256, AVX2 Keccak-f\[1600\]). Safe to optimize locally **only while staying 100% bit-identical to `xcr_crypto::backend::ScalarBackend`** — a single bit mismatch splits consensus roots and PoNC shares between accelerated and scalar CPUs. |
| `xcr-gpu-sys/src/*` | Optional GPU PoNC search backend (unsafe FFI). Must produce valid PoNC solutions verified identically by `xcr-ponc`. |

### 4.2 Thin OS / socket / filesystem / process-spawning shells (`xcr-core`, `xcr-keys`, `xcr-ui`)

| Repository & files | Irreducible OS / runtime surface |
| :--- | :--- |
| `xcr-core/crates/xcr-p2p/src/*`, `xcr-net-socket/src/*` | Dual-stack UDP sockets, OS multicast/NAT execution, KISS serial/DTN spool drivers, live peer sessions, and RPC transport. Wire bytes delegate to `xcr-wire-protocol`. |
| `xcr-core/crates/xcr-wal-store/src/*`, `xcr-durable-fs/src/*` | `std::fs` atomic writes, `fsync`/directory barriers, file locks, crash-safe replay, and RAID-6 sidecar file I/O. Frame/SST/RAID-6/envelope codecs delegate to `xcr_state::disk_formats`. |
| `xcr-core/crates/xcr-release/src/bin/xcr-release-verify.rs`, `xcr-self-update/src/{swarm*, binary_swap, safeguards, rollout, trial, self_check, constitution, shadow, handover}.rs` | Child-process spawning (`std::process::Command`), atomic binary swap + `.prev` watchdog rollback, P2P chunk seeding, and OS installer scripts. Manifest/authority/ABI codecs delegate to `xcr_wire_protocol::{release_wire, update_abi}`. |
| `xcr-core/crates/xcr-secrets/src/{owner_only, owner_only/windows_acl, admin_cookie}.rs`, `xcr-sdk/src/*` (including `wots_leaf_store.rs`, `fors_leaf_store.rs`), `xcr-wallet/src/{wallet_file, backup, pq_wallet, atomic_swaps, bolt11_swaps, htlc, offline/book, watch_only}.rs` | OS randomness, Windows ACLs / Unix `0600` permissions, `admin.cookie` IPC, **stateful WOTS+ and FORS leaf counter file locking (`wots_leaf_store.rs`, `fors_leaf_store.rs` — resetting risks one-time/few-time leaf reuse)**, active HTLC/Lightning preimage files, and offline payment books. Pure key/keystore/backup/URI/framing codecs delegate to `xcr-protocol`. |
| `xcr-keys/crates/xcr-operator-keys/src/bin/{xcr-operator-keys, xcr-keys}.rs`, `xcr-ui/crates/xcr-multichain/src/{ledger, app/store}.rs` | Air-gapped CLI file I/O and multichain local storage/RPC wrappers (all pure derivation & sealing delegate to `xcr-crypto`). |

### 4.3 Platform-native, non-Rust, and external-chain boundaries

| Repository & files | Frozen non-Rust / platform surface |
| :--- | :--- |
| `xcr-evm-swaps/CreditAtomicSwap.sol` | On-chain EVM HTLC escrow contract (unaudited and undeployed today; immutable on EVM once deployed). |
| `xcr-mobile/crates/xcr-mobile/src/core/{secure, storage, recovery/phrase}.rs`, `xcr-mobile/android/` (`android_keystore.rs`), `xcr-mobile/ios/` (`ios_keychain.rs`) | Device passphrase wrapping, Android Keystore key aliases (`credits-secure-store-v2` / legacy `credits-secure-store`), and iOS Keychain `SERVICE` (`org.credits.mobile`) & slot names. |
| `xcr-desktop/crates/xcr-desktop/src/{updater, recovery, atomic_swap, backend/keystore_ops, backend/swap_ops, backend/outbox}.rs` | `UPDATE_MANIFEST_URLS`, pinned `ReleaseAuthority`, reproducible-builder signers (`contrib/repro/builders/allowed_signers`), and local desktop swap/outbox orchestration. |
| `xcr-explorer/crates/xcr-explorer/src/explorer.rs`, `xcr-websites/web/com/pay.js`, `.well-known/` | Public read-only status/validator JSON output schema, payment-link decoder, and well-known metadata endpoints. |

### 4.4 Downstream repos delegated to `xcr-protocol` codecs

Both HTTP-facing downstream repositories delegate their pure frozen wire/HMAC/sealed-blob codecs to `xcr-protocol`, retaining only thin server/UI shells:

| Repository & files | Delegated `xcr-protocol` target | Runtime surface staying in repo |
| :--- | :--- | :--- |
| `xcr-web-wallet/crates/xcr-web-wallet/src/live_wallet/{instruments, vouchers}.rs` | `xcr_contracts::sealed_blobs` (`XCRHTLC1`, `XCRVCH01`) | Loopback HTTP/wallet bridge and browser UI. |
| `xcr-gateway/crates/{xcr-http-kit, xcr-http402, xcr-merchant-pos, xcr-tx-broadcaster}/src/*` | `xcr_contracts::{gateway_interop, sealed_blobs}` (`XCR-402`, webhooks, `xcrrelay1_`/`xcroffline1_`, `XCRMPAS1`) | Live HTTP/JSON-RPC 2.0/MCP servers, stream channel persistence, and merchant invoice routing. |

### 4.5 Build, CI, and reproducible-release boundaries outside `xcr-protocol`

Even without touching consensus rules, changes to the build/CI/packaging layer outside `xcr-protocol` can break builds, CI gates, or Mainnet `reproducible_build_hash` attestation:

| Surface & files | Failure mode if broken | How to change safely |
| :--- | :--- | :--- |
| `xcr-core/crates/xcr-claims/tests/{workspace, ledger, checker}.rs` & `xcr-protocol/.../tests/{firewall, layers}.rs` | Adding any third-party crate in `Cargo.lock`, mis-counting workspace crates across docs, altering the exact `unsafe_code` allowlist (`xcr-gpu-sys`: allow; `xcr-crypto-simd`: 2, `xcr-secrets`: 1, `xcr-net-socket`: 3), adding `mod.rs` / retired names / duplicate package names / hardcoded public IPv4 literals, citing unknown `CLAIM-*` IDs in docs, placing `CLAIM-*` in production `pub fn` doc comments, sneaking `LazyLock`/`Mutex`/`RwLock`/`Box::leak`/`[target.*.dependencies]` into `xcr-protocol`, or duplicating wire magics (`b"XCR..."`/`b"\xfeXCR"`), `domain_hash`, or consensus fee formulas outside `xcr-protocol` fails CI. | Keep zero third-party deps in `xcr-protocol`/`xcr-core`/`xcr-console`, keep doc crate counts and `CLAIMS.md` in sync, delegate 100% of protocol rules/codecs to `xcr-protocol`, and run `cargo test -p xcr-claims` plus `layers.rs` and `firewall.rs`. |
| `xcr-core/crates/xcr-node/src/self_update/{release_suite.rs, release_suite_money.txt, release_suite_components.txt}` & golden vectors | Adding a shipped `xcr-*` dep or `xcr-node` module without a matching probe line fails `every_shipped_crate_and_module_is_named`; drifting probe outputs fail `the_release_suite_matches_its_pins` and block release signing. | Keep every shipped crate/module covered and only append additive pins on approved releases. |
| `contrib/repro/{Dockerfile, build.sh, build-inside.sh, strip-authenticode.py, builders/allowed_signers}`, `xcr-core/contrib/repro/xcr-immutable.rev`, `xcr-console/contrib/repro/{xcr-protocol.rev, xcr-core.rev}`, `xcr-console/.github/workflows/build.yml`, `xcr-core/Cargo.toml` `[profile.release]`, and all 13 `rust-toolchain.toml` files | Leaving `HEAD` instead of a 40-hex SHA on `v*` tags, letting `rust-toolchain.toml` drift from `contrib/repro/Dockerfile`, weakening `xcr-console/.github/workflows/build.yml`'s lowercase-only `refs/tags/v*` gating or `release_wire/authority.rs` checks, changing `[profile.release]` (`overflow-checks = true`, `lto = "thin"`, `codegen-units = 1`, `strip = "symbols"`), or introducing timestamps/paths/locale/`HashMap` non-determinism (including in `xcr-desktop/crates/xcr-desktop/build.rs`) breaks `reproducible.yml` and Mainnet compute-attested release builds. | Pin exact 40-hex SHAs on release tags, keep all 13 `rust-toolchain.toml` files synchronized (`1.100.0`), preserve `[profile.release]` and `build.yml`'s lowercase `refs/tags/v*` / `authority.rs` gates, and verify two independent `reproducible.yml` builders match byte-for-byte. |
| Cross-repo git commit pins (`publish = false`) & platform toolchains | Breaking a public Rust API in `xcr-core` breaks downstream repos (`xcr-console`, `xcr-desktop`, `xcr-mobile`, `xcr-web-wallet`, `xcr-gateway`, `xcr-explorer`, `xcr-ui`) on their next pin bump; breaking glibc 2.36 / MinGW / Android NDK / Xcode Swift FFI / Solidity breaks platform release targets. | Keep `xcr-core` public APIs additive, coordinate multi-repo pin bumps in [RELEASE_AND_OPERATIONS.md](RELEASE_AND_OPERATIONS.md) tier order, and verify platform CI workflows. |

---

## 5. What inside `xcr-protocol` does NOT break Mainnet

Not every line in `xcr-protocol` forks Mainnet if edited (prior to read-only lock, or in a future audited revision). Changes inside `xcr-protocol` fall into four non-forking categories alongside the `[CONSENSUS-FROZEN]` core:

### 5.1 Completely safe `[SAFE-LOCAL]` internals, prover code, caches, probes, and tests

These files never alter consensus verification outputs, wire bytes, or `state_merkle_root()` when their local contracts are preserved:

| Crate & file (under `xcr-protocol/crates/`) | Why it is `[SAFE-LOCAL]` |
| :--- | :--- |
| `sys/xcr-csprng/src/lib.rs`, `csprng.rs`, `zeroize.rs` | Local OS entropy and volatile memory-wipe wrappers; never invoked in consensus verification (must preserve the no-weaker-fallback OS RNG contract). |
| `crypto/xcr-crypto/src/os_random.rs`, `backend.rs`, `constant_time.rs`, `prepared_cache.rs` | Local OS RNG wrapper, `CryptoBackend` dispatch trait (bit-identical outputs required), constant-time comparison helpers, and `PreparedKeyCache` (in-memory ML-DSA-65 verification cache; tuning capacity/eviction affects only RAM/CPU). |
| `crypto/xcr-crypto/src/domain_inventory.rs` *(index table itself)* | Audit metadata index only — **warning:** changing any actual domain-separation string at its call site is `[CONSENSUS-FROZEN]` (or `[P2P-WIRE-FROZEN]`/`[INTEROP-FROZEN]`). |
| `primitives/xcr-primitives/src/credchip_status.rs` | Local hardware-card / wallet UI status struct; never serialized on-chain or committed into consensus state. |
| `proofs/xcr-bulletproofs/src/bulletproof.rs` *(prover & generator cache only)* | Prover-side optimizations and the lazy-initialized generator table cache are `[SAFE-LOCAL]` (verifier equations, Fiat-Shamir transcript, and 672-byte proof encoding remain `[CONSENSUS-FROZEN]`). |
| `proofs/xcr-stark/src/prover.rs`, `par.rs`, `soundness.rs` | Prover-side execution and scoped-thread parallelism (as long as emitted proofs verify under the `[CONSENSUS-FROZEN]` verifier) plus analytical soundness-bit estimation (never invoked during consensus verification). |
| `messages/xcr-codec/src/lz77.rs` *(compressor heuristics only)* | Match-search heuristics are `[SAFE-LOCAL]` as long as emitted streams decode identically under the `[P2P-WIRE-FROZEN]` decoder and `16:1` expansion-bomb guard. |
| `ledger/xcr-state/src/store.rs` *(`StateStore`, `WriteBatch`, `KeyBundleLru` only)* | Local storage-backend trait and witness LRU cache (note: `AccountIndexRegistry` in the same file is `[CONSENSUS-FROZEN]` — see §6 Trap 3). |
| `ledger/xcr-state/src/ledger_queries.rs` *(read-only queries only)* | Read-only telemetry, counts, and supply reports (note: `check_deposit_filter_allowed` in the same file is `[CONSENSUS-FROZEN]`). |
| `messages/xcr-wire-protocol/src/wire_test_kit.rs`, all `*/src/release_probe.rs`, and all `tests/` | Test-only mutation harnesses, `#[cfg(any(test, feature = "release-suite"))]` release probes, and unit/vector test code (never edit golden vector files without an approved format change). |

### 5.2 Off-chain `[CUSTODY-STORAGE-FROZEN]`, `[UPGRADE-ABI-FROZEN]`, and `[INTEROP-FROZEN]` modules inside `xcr-protocol`

These modules live inside `xcr-protocol` so nodes, wallets, signers, and auditors share one read-only zero-dependency implementation, **but they do not fork L1 consensus**. Mutating them still breaks existing user custody, backups, node persistence, self-updates, or off-chain interoperability:

| Crate & file (under `xcr-protocol/crates/`) | Tag | Impact of breaking changes |
| :--- | :--- | :--- |
| `crypto/xcr-crypto/src/{hd_derivation, wallet_derivation, multichain_hd, keystore_codec, argon2, custody_codecs}.rs` *(incl. `custody_codecs/{cash_and_estate, pairing, sidecars, social_recovery}.rs`)* | `[CUSTODY-STORAGE-FROZEN]` | Breaks recovery of existing user seeds, multichain HD keys, PQ pool viewing keys, WOTS+/FORS leaf counters, `XCRENC01`–`XCRENC06` / `XCRXSTA1` / `XCRXHST1` encrypted stores, and custody/sidecar codecs (`XCRSUBS1`–`2`, `XCRCOPL1`–`2`, `XCRABND1`, `XCRSPND1`, `XCRSEG01`, `xcrpair2:`/`xcrpaired2:`). |
| `crypto/xcr-crypto/src/operator_keys.rs` | `[UPGRADE-ABI-FROZEN]`, `[CUSTODY-STORAGE-FROZEN]` | Breaks air-gapped custodian key derivation (`XCRSEED1`/`XCRNKEY1`, OpenSSH Ed25519). |
| `ledger/xcr-state/src/{wal_header.rs, disk_formats/{wal_frame, kv_store, raid6, node_envelopes}.rs}` | `[CUSTODY-STORAGE-FROZEN]` | Local on-disk WAL header, `XCRWAL02` frames, `DiskStateStore` (`XCRSST01`–`02`/`XCRSNP01`), RAID-6 ECC (`XCRSCRB1`–`3`), and live node persistence envelopes (`XCRPND02`, `XCRSCR02`, `XCREPST1`–`2`, `XCRLSS02`–`03`, `XCRPGRD1`–`2`/`XCRPGSL1`, `XBN1`–`2`, `XCRSCI01`/`XSCL`, `XCRRCA01`, `XCRPROP1`, `XCRSCB01`, `XCRSSR01`, etc.; never hashed into `state_merkle_root()`); breaking them renders existing node data directories unreadable. |
| `messages/xcr-wire-protocol/src/{release_wire/{authority, node_manifest, desktop_manifest, archive_manifest, signals, pe_build_hash}.rs, update_abi.rs, p2p/sync_envelopes.rs}` | `[UPGRADE-ABI-FROZEN]`, `[CUSTODY-STORAGE-FROZEN]` | Breaks pinned release authority (`authority.rs`), release manifest/rotation/succession verification, `--self-check` / `--constitution-report` / `--shadow-replay` CLI compatibility, and `p2p/sync_envelopes.rs` (`XCRR` TLV, `XCRRAA01`, `XCRCWW01`). |
| `messages/xcr-wire-protocol/src/cold_sign_wire.rs`, `contracts/xcr-contracts/src/{mnemonic, century_backup, shamir_codec, multipart_qr, payment_uri, watch_uri, sealed_blobs, gateway_interop, unified_address}.rs` | `[CUSTODY-STORAGE-FROZEN]`, `[INTEROP-FROZEN]` | Breaks recovery phrases, Century/Shamir backups, air-gapped cold-signing/reserves envelopes, payment/watch URIs, sealed local blobs, and gateway/HTTP 402/webhook interop. |
| `crypto/xcr-crypto/src/{address_text, omr}.rs`, `messages/xcr-codec/src/{base64url, bech32m, xpsbt}.rs`, `proofs/xcr-bulletproofs/src/iso20022_receipt.rs`, `proofs/xcr-stark-circuits/src/{association_set_proof, pq_reserves}.rs` | `[INTEROP-FROZEN]` | Breaks text addresses, Bech32m/XPSBT containers, OMR clues, ISO 20022 compliance receipts, Proof-of-Innocence, and post-quantum Proof-of-Reserves verification across wallets, custodians, and auditors. |

### 5.3 Strictly additive P2P, RPC, WAL, and constitutional-report paths

Even on frozen wire/storage/ABI surfaces inside `xcr-protocol`, four explicit additive lanes are designed for post-launch evolution without breaking existing nodes:

1. **P2P wire (`xcr-wire-protocol/src/p2p.rs`, `transport_frame.rs`, `xcr-crypto/src/hybrid_handshake.rs`):** Adding new capability-negotiated `P2pMessage` tags, trailing `Hello` fields, or new `supported_suites` handshake bits is backward-compatible with live peers. Never modify or reuse an existing tag (and never touch `GossipShare` tag `5`; see §6 Trap 2).
2. **Read-only / local-admin RPC (`xcr-wire-protocol/src/rpc.rs`, `rpc/request_table.rs`, `rpc/response_table.rs`):** Adding new read-only `Get*`, `InspectQuery`, or local-admin tags with fresh unused tag numbers is safe for consensus (never reuse any of the 9 `RETIRED_REQUEST_TAGS`: `7`, `50`, `51`, `52`, `160`, `161`, `186`, `188`, `189`, or `RETIRED_RESPONSE_TAGS`: `24`, `95`, and never alter any existing mutating tag; see §6 Trap 1).
3. **Local WAL records (`xcr-state/src/wal_header.rs`, `wal_record.rs`, `wal_table.rs`, `disk_formats.rs`):** Extending local persistence via `TAG_EXTENDED` or versioned envelopes (`vN+1`) keeps existing on-disk WAL and store files readable without touching `state_merkle_root()`.
4. **Constitutional report (`xcr-epoch-kernel/src/constitution.rs`, `xcr-wire-protocol/src/update_abi.rs`):** Appending new lines to `money_report` is forward-compatible under `check_successor_report` (provided existing lines remain byte-for-byte identical and existing `RuleSchedule` rows are only appended to, never mutated).

### 5.4 Built-in governed hooks (safe *only* via governance activation)

Credits ships forward-compatible consensus extension points already wired in `xcr-protocol`. Unilateral edits to active defaults fork Mainnet, **but activating new values through the built-in governance machinery is explicitly supported**:

| Governed hook | Location (under `xcr-protocol/crates/`) | How it activates post-launch |
| :--- | :--- | :--- |
| `RuleSchedule` & `Activation::Signalled` | `consensus/xcr-consensus/src/rules.rs`, `governance.rs` | Append a new `RuleEntry` with `Activation::Signalled` (`>= 85%` compute over `43,200` epochs + `43,200`-epoch grace delay; [UPGRADES.md](UPGRADES.md) §3). Never edit historical rows. |
| `Activation::PauseModule` (bootstrap window only) | `consensus/xcr-consensus/src/rules.rs` | Emergency pause of a **non-core** module (`!is_core_module(module_id)`) at or before `BOOTSTRAP_SUNSET_EPOCHS` (`788,400` epochs ≈ 18 months). Permanently disabled after sunset; core money/consensus modules can never be paused. |
| `TunableParams` | `consensus/xcr-consensus/src/governance.rs` | Governed parameter tuning clamped to hard min/max bounds and at most `1,000 bps` (`10%`) relative change per window. |
| `DigestWidth` widening | `primitives/xcr-primitives/src/digest_width.rs`, `consensus/xcr-consensus/src/rules.rs` | Genesis uses `DigestWidth::Bits256`; `StateCommitment` already round-trips `Bits384` and `Bits512` for a future signalled widening via `state_commitment_width`. |
| `ProofEnvelope` suites (`0x01..=0x05`) | `proofs/xcr-stark/src/lib.rs`, `verifier.rs`, `recursive.rs` | Suites `0x01` (`PROOF_SUITE_GOLDILOCKS_SHA256_V1`) and `0x02` (SHA3-384) are active at Genesis; `ProofEnvelope` also dispatches `0x03` (M31/QM31+SHAKE256-384 emergency backup), `0x04` (recursive aggregation), and `0x05` (RPO-256) once activated by governance. |
| `SigSuiteId` | `crypto/xcr-crypto/src/signing_keys.rs` | Versioned signature-suite identifier enabling future post-quantum signature-suite transitions without rewriting historical accounts. |
| `extensions` & reserved opcodes / encrypted-mempool mode | `primitives/xcr-primitives/src/transactions.rs`, `contracts/xcr-contracts/src/consensus_tx.rs` | `Transaction::extensions` and `ConsensusTx::extensions` (bounded by `MAX_CONSENSUS_EXTENSIONS_BYTES`), reserved opcodes `0x0100..=0x0102` (`OP_VERIFY_EXTENSION_BATCH`, `OP_ORACLE_CURSE`, `OP_CENSORSHIP_VETO`), and `MODE_THRESHOLD_LWE_RESERVED`. |
| `RESERVED_SUCCESSORS` | `crypto/xcr-crypto/src/domain_inventory.rs` | Pre-reserved successor domain-separation strings (e.g., `"XCR.PONC.ZK_FOLD_CTX.V4"`, `xcr_ponc::ZK_FOLD_CTX_DOMAIN_NEXT`) so future suite bumps activate pre-registered domains instead of inventing unvetted tags after freeze. |

---

## 6. Three non-obvious consensus traps inside `xcr-protocol`

Even experienced contributors can accidentally introduce a Mainnet fork in three places that look like ordinary wire, gossip, or storage code:

### Trap 1: Mutating `NodeRpcRequest` tags and `encoded_size_hint()` wire sizes
- **Where:** `xcr-protocol/crates/messages/xcr-wire-protocol/src/rpc.rs`, `rpc/request_table.rs`, and `xcr-protocol/crates/contracts/xcr-state-transition/src/lib.rs`, `consensus_dispatch.rs`.
- **Why it looks benign:** RPC definitions normally belong to the client-node boundary.
- **Why it forks Mainnet:**
  1. `xcr-state-transition/src/consensus_dispatch.rs` decodes V1 sealed contract payloads directly as `NodeRpcRequest` variants alongside canonical V2 `ConsensusTx` envelopes (`P2pMessage::ConsensusTxOp`).
  2. Canonical `ConsensusTx` envelopes derive their operation ID via `consensus_tx_op_id(chain, tx_bytes)` (`ConsensusTx::try_tx_id`, domain `XCR.CONSENSUS_TX.V1`), while active V1 `NodeRpcRequest` contract payloads hash their exact encoded RPC bytes via `contract_op_id(encoded_rpc)` (`XCR.CONTRACT.OP.V1`) for seal commitments and replay guards.
  3. `weight_min_fee(req, ctx)` computes the consensus minimum fee floor from `req.encoded_size_hint()`. Changing a mutating variant's tag, field layout, or size hint changes V1 `contract_op_id` (and canonical `consensus_tx_op_id` where `ConsensusTx` encodes the op) as well as minimum-fee rejection outcomes, immediately splitting consensus across nodes.

### Trap 2: `P2pMessage::GossipShare` (tag `5`) hashed into `seal_body_digest`
- **Where:** `xcr-protocol/crates/messages/xcr-wire-protocol/src/p2p.rs` and `xcr-protocol/crates/consensus/xcr-epoch-kernel/src/seal.rs`.
- **Why it looks benign:** Every other `P2pMessage` variant is `[P2P-WIRE-FROZEN]` (affecting peer interop, not L1 roots).
- **Why it forks Mainnet:** `seal_body_digest()` in `xcr-epoch-kernel/src/seal.rs` encodes each sealed share using `P2pMessage::GossipShare` (tag `5`) and hashes those exact wire bytes under `XCR.MESH.SEAL.SHARE.V3` into `seal_body_digest` (which is bound into `SealHeader`). Any change to `GossipShare`'s tag or serialization layout immediately changes `seal_body_digest` and forks the chain.

### Trap 3: `AccountIndexRegistry`, FIFO `pq_pool_recent_roots`, `finalized_tx_order`, `LaneFeeMarket`, & `last_epoch_difficulty_q8`
- **Where:** `xcr-protocol/crates/ledger/xcr-state/src/{store, snapshot}.rs`, `xcr-protocol/crates/ledger/xcr-state/src/ledger_apply/pq_pool.rs`, `xcr-protocol/crates/consensus/xcr-epoch-kernel/src/{seal, epoch}.rs`, and `xcr-protocol/crates/contracts/xcr-state-transition/src/consensus_dispatch.rs`.
- **Why it looks benign:** Dense index maps, rolling anchor queues, fee-market windows, and prior difficulty look like local caches or runtime state.
- **Why it forks Mainnet:**
  1. `resolve_builder_tip_recipient()` resolves `ConsensusTx`'s compact `BuilderTip::recipient` (`AccountRef`) through `state.account_index` — omitting archived tombstones or replaying accounts alphabetically shifts higher indices downward and pays the wrong address.
  2. Serializing `pq_pool_recent_roots` from hash-sorted `BTreeSet` instead of FIFO `VecDeque` scrambles eviction order on tx `#4,097`, diverging `state_merkle_root()`.
  3. Omitting `finalized_tx_order` epochs, deterministic on-chain `LaneFeeMarket` state, `last_epoch_difficulty_q8`, `WalRecord::AppendPqPoolFastFrozen` (`tag 100`), or atomic `WalRecord::PublishKeyBundle` (`tag 23`) emissions during key rotation (`key_rotation.rs`), archival revival, and sync from WAL, `xcr-state::snapshot`, and `state_merkle_root()` splits online, restarted, and freshly synced nodes.
- **Hard rule:** Every field that affects consensus execution, difficulty derivation, fee floors, or eviction MUST be persisted in WAL, serialized in identical deterministic order in `xcr-state::snapshot`, and committed into `state_merkle_root()`.

---

## 7. Developer pre-PR checklist

Before editing any file or opening a pull request in any of the 13 repositories:

1. **Read the repository's `AGENTS.md`, [CODING_STANDARDS_AND_HARDENING.md](CODING_STANDARDS_AND_HARDENING.md), and the file's `Post-Launch Change Impact` header first.** Identify every tag on the file (`[CONSENSUS-FROZEN]`, `[P2P-WIRE-FROZEN]`, `[UPGRADE-ABI-FROZEN]`, `[CUSTODY-STORAGE-FROZEN]`, `[INTEROP-FROZEN]`, `[OPERATIONAL-MUTABLE]`, `[SAFE-LOCAL]`). If a file lacks a header, determine its tier from §2–§4 and add one.
2. **Respect the read-only `xcr-protocol` lock, mutable-ops separation, and thin-shell discipline:**
   - Never re-implement frozen consensus, wire, upgrade-ABI, or custody/storage codecs outside `xcr-protocol` — always delegate to the canonical `xcr-protocol` module (§3.1–§3.3).
   - Never place mutable post-launch operational surfaces inside `xcr-protocol` (§3.5).
   - Confirm all **11** §3.4 Sans-I/O drivers remain wired with `>= 1` production caller and zero public unsealed bypasses.
   - If a change touches a consensus-adjacent shell (`xcr-node`, `xcr-ledger-executor`, `xcr-crypto-simd`, `xcr-gpu-sys`) or any `[CONSENSUS-FROZEN]` surface (including §6 Traps 1–3), prove bit-exact equivalence against scalar/reference outputs and verify every golden vector stays untouched.
3. **Check pinned golden vectors for unintended format drift:**
   - `xcr-protocol/crates/messages/xcr-wire-protocol/tests/vectors/rpc_wire.txt` and `p2p_wire.txt`
   - `xcr-protocol/crates/ledger/xcr-state/tests/vectors/wal_records.txt` and `wal_leaf_hashes.txt`
   - `xcr-core/crates/xcr-sdk/tests/vectors/signing_digests.txt`
   - `xcr-ui/crates/xcr-multichain/tests/frozen_seed_derivation.rs`
   - An added line indicates an additive extension; a **modified or deleted** line on a shipped format is a breaking change.
4. **Check `[UPGRADE-ABI-FROZEN]` compatibility** before changing `xcr-release`, `xcr-self-update`, `xcr-console-node`, `xcr-desktop/crates/xcr-desktop/src/updater.rs`, or `xcr-keys`: confirm an already-deployed previous binary can still verify, `--self-check`, `--constitution-report`, `--shadow-replay`, and install the new binary.
5. **Check `[CUSTODY-STORAGE-FROZEN]` and `[INTEROP-FROZEN]` backward compatibility:** ensure existing 24-word recovery phrases, `XCRENC06` keystores, WOTS+ leaf indices, active HTLC preimages, WAL files, anti-equivocation files (`dag_votes.bin`, `seal_votes.bin`), and merchant/JSON-RPC/HTTP 402 clients continue working without migration data loss.
6. **Follow the repository's release tier and CI gates** ([RELEASE_AND_OPERATIONS.md](RELEASE_AND_OPERATIONS.md), [CODING_STANDARDS_AND_HARDENING.md](CODING_STANDARDS_AND_HARDENING.md) §9): zero third-party deps (`Cargo.lock` + `deny.toml`), `cargo fmt --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`, plus `layers.rs`, `firewall.rs`, `domain_inventory`, and `xcr-claims` where applicable.
