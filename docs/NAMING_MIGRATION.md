<!-- xcr-rename: keep-begin (this page names the old identifiers on purpose) -->

# Naming migration (`0.5.8`)

**Applies to:** `xcr-protocol` *(formerly `xcr-immutable`)*, `xcr-core` and every downstream repository across `github.com/xcr-org`

Repositories, crates, source files and Rust identifiers across the Credits ecosystem were aligned to standard cryptographic, systems, networking and financial terminology. **Only repository, crate, module/file and Rust identifier names changed.** No domain-separation string (`"XCR.…"`), WAL / RPC / sync tag number, field order, byte layout, JSON key, CLI flag or user-facing string changed, so every digest, signature, state root and pinned vector is byte-for-byte what it was. (`XCR.STATE.POCKET_LEAF.V4`, `XCR.POCKET.REGISTER.V1` and `XCR.STORAGE.WAL_MAC.V1` keep their historical spelling because they are hashed.) The `sha256=` column of every pinned vector file is unchanged; only labels derived from Rust variant names were re-blessed.

## Migrating a branch

The rename is mechanical and safe to re-run:

```sh
python xcr-core/scripts/apply-renames.py --root <workspace>            # dry run: counts per rename
python xcr-core/scripts/apply-renames.py --root <workspace> --apply    # rewrite files
```

The engine never edits string, byte-string, raw-string or char literals (except inline format captures such as `"{pocket_addr}"`, which name a variable), never edits double-quoted text or `XCR.…` tags in comments and Markdown, matches whole identifier tokens only, and skips any region between `// xcr-rename: keep-begin` and `// xcr-rename: keep-end`. It reports files where a new name was already bound so shadowing can be reviewed by hand.

## Deprecated aliases (removed)

Old names of renamed **types, constants, functions, methods and modules** temporarily kept compiling during the transition through `#[deprecated(since = "0.5.8", note = "renamed to …")]` aliases at the end of each defining file (`gen-deprecated-aliases.py`), with matching re-exports beside each `pub use` (`gen-deprecated-reexports.py`). All temporary `#[deprecated]` shims have since been removed in `xcr-protocol` and `xcr-core`; branches still referencing old names must run `apply-renames.py`.

**Enum variants and struct fields cannot be aliased in Rust.** Branches that construct or match a renamed variant or field (for example `WalRecord::UpsertPocket`, `sig65`, `fee_year_bits`) must run `apply-renames.py`.

## Rename table

### Misleading security terminology

| Old | New | Why |
| :--- | :--- | :--- |
| `record_mac_16` | `record_checksum_16` | Unkeyed truncated hash: an integrity checksum, not a MAC |
| `ForsStatelessKeypair` / `PublicKey` / `Signature` | `ForsFewTimeKeypair` / `ForsFewTimePublicKey` / `ForsFewTimeSignature` | FORS is a few-time scheme (`MAX_FORS_ESCAPE_SIGNATURES = 8`) |
| `Signature65`, `signature_65`, `sig65`, `actor_sig65`, `voucher_sig65`, `owner_sig65`, `drawer_sig65`, `decode_sig65_hex` | `SignatureBytes`, `signature_bytes`, `actor_signature_bytes`, … , `decode_signature_hex` | Hybrid signatures are ≥ 3,375 bytes; "65" also clashed with ML-DSA-65 |
| `stealth_kdf`, `kdf` (and `scan_kdf`, `bad_kdf`, …) | `derive_stealth_tweak`, `stealth_tweak` | A KDF is the function; the value is the hashed shared secret that tweaks the one-time address |
| `compute_scan_tag`, `matches_scan_tag` | `compute_view_tag`, `matches_view_tag` | One name for the view tag |
| `Rng` (STARK prover) | `ZkMaskPrf` | Deterministic seed-expanded PRF, not an RNG |

### Mathematics and finance

| Old | New |
| :--- | :--- |
| `EndogenousThermodynamicIndex` | `WorkPerCreditEma` |
| `fee_year`, `fee_year_bits`, `fee_year_after_bits`, `next_fee_year_bits`, `FEE_YEAR_EPOCHS`, `SetFeeYear`, `TAG_SET_FEE_YEAR` | `trailing_fee_ems`, `trailing_fee_ems_bits`, `trailing_fee_ems_after_bits`, `next_trailing_fee_ems_bits`, `FEE_EMS_TIME_CONSTANT_EPOCHS`, `SetTrailingFeeEms`, `TAG_SET_TRAILING_FEE_EMS` |
| `drip_for_epoch`, `drip_for_epoch_drought_rationed`, `ENDURANCE_EPOCH_DRIP_DIVISOR` | `release_for_epoch`, `release_for_epoch_with_inflow`, `ENDURANCE_DECAY_TIME_CONSTANT_EPOCHS` |
| `supply_floor_bps`, `SUPPLY_FLOOR_BPS`, `compute_with_supply_guard`, `settle_epoch_with_supply_guard`, `effective_floor_bps` | `legacy_supply_floor_bps`, `LEGACY_SUPPLY_FLOOR_BPS`, `compute_with_legacy_supply_floor`, `settle_epoch_with_legacy_supply_floor`, `effective_legacy_floor_bps` |
| `PRACTICE_SUPPLY_FLOOR_EPOCH` | `PRACTICE_RULES_V2_EPOCH` (it activates the practice network's whole rule version 2) |
| `DigitalCheck`, `MeteredCheck`, `MeteredCheckError`, `check_status`, `check_cancelled_marker` | `DigitalCheque`, `MeteredCheque`, `MeteredChequeError`, `cheque_status`, `cheque_cancelled_marker` (`check_*` now always means "validate") |
| `ThreeRoomFeeController`, `FAST_PAY_ROOM_CAP`, `CONTRACT_SEAL_ROOM_CAP`, `SHIELDED_POOL_ROOM_CAP` | `LaneFeeMarket`, `FAST_PATH_LANE_CAPACITY`, `SEAL_LANE_CAPACITY`, `SHIELDED_LANE_CAPACITY` |

### Ledger and consensus

| Old | New |
| :--- | :--- |
| `WalRecord::UpsertHeldGiftOrBurn`, `TAG_UPSERT_HELD_GIFT_OR_BURN` | `WalRecord::UpsertHeldFundsOrBurn`, `TAG_UPSERT_HELD_FUNDS_OR_BURN` (tag 21) |
| `PersistentLedger::check_only`, `is_check_only_stop`, `CheckOnlyStop` | `PersistentLedger::preflight`, `is_preflight_stop`, `PreflightStop` (`dry_run_operation` is the run-to-completion form) |
| `watch_spenders`, `allow_spenders`, `spenders_of`, `spenders_of_state`, `UndeclaredSpender`, `undeclared_spender` | `track_debited_accounts`, `restrict_debited_accounts`, `debited_accounts_of`, `debited_accounts_of_state`, `UndeclaredDebit`, `undeclared_debit` |
| `HeartbeatPing`, `HeartbeatPingWire` | `ProofOfLife`, `ProofOfLifeWire` (RPC tag 185) |
| `encode_century_bytes` | `encode_century_rs_codeword` (the `RS(44, 36)` codeword) |
| `air::Boundary` | `air::BoundaryConstraint` |

### Pocket → Account

Every identifier containing `Pocket` / `pocket` / `POCKET` now says `Account` / `account` / `ACCOUNT` (case preserved, `a_account` → `an_account`), for example `PocketState` → `AccountState`, `StoredPocket` → `StoredAccount`, `PocketInfo` → `AccountInfo`, `UpsertPocket` → `UpsertAccount`, `RegisterPocket` → `RegisterAccount`, `GetPocket` → `GetAccount`, `pockets` → `accounts`, `pocket_updates` → `account_updates`, `DEFAULT_POCKET_DAILY_LIMIT` → `DEFAULT_ACCOUNT_DAILY_LIMIT`, `PocketSchnorr25519` → `AccountSchnorr25519`. Module files moved with them: `pocket_registration.rs` → `account_registration.rs` (`xcr-contracts`, `xcr-sdk`), `pocket_spending.rs` → `account_spending.rs` (`xcr-state`), `family_pockets.rs` → `family_accounts.rs` (`xcr-sdk`).

Two names avoid existing items: `verify_pocket_sig` → `verify_address_sig` and `verify_pocket_sig_in` → `verify_address_sig_in` (`verify_account_sig*` and `verify_owner_sig*` already mean something else).

**Unchanged on purpose:** the hashed domain strings above, and user-facing text in the apps and CLI ("Spending Pocket", "Pocket Address"), which is product copy, not an identifier. Release-probe checkpoint labels (for example `contracts.pocket_registration` in `release_suite_components.txt`) also keep their spelling, so a shadow run still compares like with like across versions.

---

## Repository architecture (12 code repositories (+ `.github` = 13 ecosystem repositories))

| Old repository | Canonical repository | Scope and structural changes |
| :--- | :--- | :--- |
| `xcr-immutable` | **`xcr-protocol`** (`https://github.com/xcr-org/xcr-protocol`) | 14 pure deterministic protocol, consensus, cryptography, proof, state and wire crates; zero external dependencies and zero network sockets (`unsafe` forbidden in 13 of 14, isolated solely to `xcr-csprng`). |
| `xcr-core` | **`xcr-core`** | 18 zero-dependency core runtime, SIMD crypto, storage, P2P mesh, node library, self-updater, wallet, CLI and verification crates (`unsafe` forbidden in 14 of 18). |
| `xcr-gateway` *(monolith)* | **`xcr-gateway`** | 5 headless HTTP/POS/HTTP-402/MCP/relay workspace crates (`xcr-http-kit`, `xcr-tx-broadcaster`, `xcr-merchant-pos`, `xcr-http402`, `xcr-gateway`). |
| *(extracted from `xcr-gateway`)* | **`xcr-web-wallet`** | Loopback-only browser wallet UI and standalone sandbox. |
| *(extracted from `xcr-gateway`)* | **`xcr-explorer`** | Keyless read-only public network status and validator snapshotter. |
| *(extracted from `xcr-gateway`)* | **`xcr-evm-swaps`** | Immutable Solidity EVM atomic-swap contract (`CreditAtomicSwap.sol`) and Hardhat test suite. |
| `xcr-ui` (+ retired `xcr-chain-review`) | **`xcr-client-shared`** | Shared `egui` design system (`xcr-ui`), mobile wallet engine (`xcr-mobile`) and unified feature-gated `xcr-multichain` (`xcr-chain-review` retired). |
| `xcr-tui`, `xcr-tui-linux`, `xcr-tui-windows`, `xcr-headless-node` | **`xcr-console`** (`https://github.com/xcr-org/xcr-console`) | Unified zero-third-party-dependency 40-FPS terminal workspace (`xcr-console`, `xcr-console-sys`, `xcr-console-render`, `xcr-console-node`, `xcr-console-wallet`, `xcr-console-ui`) and `install.sh` / `install.ps1` installers; replaces the retired `xcr-tui*` repositories and `xcr-headless-node` binary crate. |
| `xcr-keys` | **`xcr-operator-keys`** | Air-gapped custodian key-ceremony utility (`crates/xcr-operator-keys`). |
| `xcr-desktop`, standalone Android / iOS mobile repos | **`xcr-desktop`**, **`xcr-mobile`** | Windowed desktop and unified native mobile (`android/` + `ios/`) platform applications. |
| `xcr-websites` | **`xcr-web`** | Public websites (`xcr-credits.{com,org,dev,net}`), brand assets and source-generated developer reference (`scripts/dev-site.rs`). |

---

## Protocol rules crate and source-file architecture (`xcr-protocol`, 14 crates)

| Old crate path | Canonical crate path | Canonical source modules (renamed / relocated) |
| :--- | :--- | :--- |
| `crates/money/xcr-types` | **`crates/primitives/xcr-primitives`** | `account_state.rs`, `vault_state.rs`, `state_commitment.rs`, `credchip_status.rs`, `inheritance.rs` |
| `crates/messages/xcr-codec` | **`crates/messages/xcr-codec`** | Pure hex, base64url and wire codecs |
| `crates/crypto/xcr-os-rng` | **`crates/sys/xcr-csprng`** | `csprng.rs`, `zeroize.rs` *(dual-stack UDP socket FFI moved to `xcr-core/crates/xcr-net-socket`)* |
| `crates/crypto/xcr-crypto` | **`crates/crypto/xcr-crypto`** | `edwards25519.rs`, `schnorr25519.rs`, `hybrid_handshake.rs`, `session_cipher.rs`, `fors.rs`, `key_rotation_cert.rs`, `signing_keys.rs`, `wots_merkle.rs`, `sha256.rs`, `domain_hash.rs`, `constant_time.rs`, `zeroize.rs` |
| `crates/proofs/xcr-zk` | **`crates/proofs/xcr-bulletproofs`** | `pedersen.rs`, `bulletproof.rs`, `borromean_range.rs`, `confidential_balance.rs`, `iso20022_receipt.rs` *(`light_client.rs` moved to `xcr-state`)* |
| `crates/proofs/xcr-stark` *(engine + circuits)* | **`crates/proofs/xcr-stark`** + **`crates/proofs/xcr-stark-circuits`** | `xcr-stark`: pure Goldilocks / RPO-256 / FRI IOP engine; `xcr-stark-circuits`: `pool.rs`, `pool_air.rs`, `pool_tx.rs`, `association_set_air.rs`, `association_set_proof.rs`, `pq_reserves.rs`, `holder_signal.rs` |
| `crates/consensus/xcr-ponc` | **`crates/consensus/xcr-ponc`** | `zk_fold_vm.rs`, `share_weight.rs` |
| `crates/consensus/xcr-consensus` | **`crates/consensus/xcr-consensus`** | `bft_median_clock.rs`, `sequential_seed_delay.rs`, `genesis_beacon.rs`, `epoch_state_machine.rs` |
| `crates/seal/xcr-net-operator` | **`crates/consensus/xcr-epoch-kernel`** | Epoch difficulty derivation, seal judgment, emission schedule, seal-chain checks and constitutional money guard |
| `crates/ledger/xcr-state` | **`crates/ledger/xcr-state`** | `wal_header.rs`, `cosigner_cancel.rs`, `inheritance.rs`, `light_client.rs`, `ledger_apply.rs` |
| `crates/messages/xcr-net-protocol` | **`crates/messages/xcr-wire-protocol`** | `rpc_family.rs`, `rpc_guardian.rs`, `rpc_inheritance.rs` |
| `crates/contracts/xcr-contracts` | **`crates/contracts/xcr-contracts`** | `cheques.rs`, `metered_cheques.rs`, `handles.rs`, `cosigner_cancel.rs`, `inheritance.rs`, `session_keys.rs`, `fee_sponsorship.rs`, `amm_pools.rs`, `smart_order_router.rs`, `order_book.rs`, `token_payments.rs`, `oracle_feeds.rs`, `fiat_indexed_pay.rs`, `htlc.rs`, `atomic_swap_offers.rs`, `lanes.rs`, `key_rotation.rs` |
| `crates/contracts/xcr-request-handlers` | **`crates/contracts/xcr-state-transition`** | Pure deterministic contract state-transition handlers |

---

## Core crate and source-file architecture (`xcr-core`, 18 crates)

| Old crate | Canonical crate | Canonical source modules & role |
| :--- | :--- | :--- |
| *(added in `xcr-core`)* | **`xcr-crypto-simd`** | Scoped `x86_64` / `aarch64` SIMD `CryptoBackend` acceleration behind safe Rust wrappers (bit-exact parity with `xcr-crypto`) |
| `xcr-net-socket` | **`xcr-net-socket`** | `dual_stack_udp.rs` — scoped OS dual-stack UDP socket setup |
| `xcr-net-link` | **`xcr-p2p`** | `kademlia_table.rs`, `nat_detector.rs`, `peer_locator.rs`, `delay_tolerant_bridge.rs`, `partition_mode.rs`, `discovery/*`, `transport/datagram_endpoint.rs` (`DatagramEndpoint`), `transport/xq02_header.rs` (`Xq02Header`), `btc_genesis_fetch.rs` |
| `xcr-storage` | **`xcr-wal-store`** | `wal_frame_io.rs`, `wal_raid6_ecc.rs` — crash-safe WAL persistence, RAID-6 parity scrub, compaction and snapshots |
| `xcr-durable-fs` | **`xcr-durable-fs`** | Atomic temp-file, `fsync`, rename and directory `fsync` helper |
| `xcr-release` | **`xcr-release`** | Threshold release manifests, succession chains and `xcr-release-verify` |
| `xcr-secrets` | **`xcr-secrets`** | Master seed, per-network seed, key-file headers and owner-only `admin.cookie` (`owner_only::windows_acl`) |
| `xcr-gpu-sys` | **`xcr-gpu-sys`** | Isolated out-of-process OpenCL worker bridge on Linux |
| `xcr-node` *(lib + bin)* | **`xcr-node`** *(pure library)* | `xcr-node`: `fast_path_coordinator.rs`, `vote_batch_signer.rs`, `share_gossip.rs`, `fast_path_gossip.rs`, `dandelion_relay.rs`, `snapshot_server.rs`, `state_sync_client.rs`, `supply_line_tests.rs`; server & TUI binary consolidated into `xcr-org/xcr-console` (`xcr-console`) |
| `xcr-node-ledger` | **`xcr-ledger-executor`** | Node seal-time contract, pool, vault, handle and inheritance execution |
| `xcr-node-update-daemon` | **`xcr-self-update`** | P2P Merkle-swarm release staging, shadow replay, rollout waves and rollback |
| `xcr-sdk` | **`xcr-sdk`** | `reed_solomon_backup.rs`, `keystore_v6.rs`, `keystore_legacy.rs`, `duress_policy.rs`, `recipient_shield.rs`, `presigned_transfers.rs`, `subscription_schedules.rs`, `merchant_checkout.rs`, `http_client.rs`, `multipart_qr.rs` |
| `xcr-wallet` | **`xcr-wallet`** | `atomic_swaps.rs`, `fiat_escrow.rs`, `htlc.rs`, `paychan.rs`, `cheques.rs`, `metered_cheques.rs`, `handles.rs`, `inheritance.rs`, `cosigner_cancel.rs`, `recipient_shield.rs`, `credscript.rs`, `session_keys.rs`, `bolt11_swaps.rs`, `raw_lane_export.rs` |
| `xcr-cli`, `xcr-bench-fuzz`, `xcr-claims`, `xcr-sim`, `xcr-testnet` | **`xcr-cli`**, **`xcr-bench-fuzz`**, **`xcr-claims`**, **`xcr-sim`**, **`xcr-testnet`** | Command-line tool and verification suites (`xcr-testnet`: `network_impairment.rs`) |

<!-- xcr-rename: keep-end -->

## Live repository / crate names (current canonical layout)

The `0.5.8` table above records the historical rename wave (when `xcr-client-shared`, repo `xcr-operator-keys`, and `xcr-web` were briefly used, and the standalone Android/iOS mobile repositories were separate). **Current GitHub repositories and documentation use:**

| Live repository | Notes |
| :--- | :--- |
| **`xcr-protocol`** (`https://github.com/xcr-org/xcr-protocol`) | 14 deterministic rules crates *(formerly `xcr-immutable`; tags `protocol-X.Y.Z`)*. |
| **`xcr-core`** (`https://github.com/xcr-org/xcr-core`) | 18 zero-dependency runtime, SIMD crypto (`xcr-crypto-simd`), P2P, WAL, self-updater, SDK, wallet, CLI & test crates (`xcr-node` is a pure library; `xcr-wal-store` replaced `xcr-storage`). |
| **`xcr-console`** (`https://github.com/xcr-org/xcr-console`) | 6 crates: Day-1 unified 40-FPS terminal product & headless server *(replaces retired `xcr-tui*` and `xcr-headless-node`)*. |
| **`xcr-keys`** (`https://github.com/xcr-org/xcr-keys`) | Air-gapped key utility repo; contains crate **`xcr-operator-keys`** (+ binaries `xcr-operator-keys`, `xcr-keys`). |
| **`xcr-gateway`** (`https://github.com/xcr-org/xcr-gateway`) | 5 headless HTTP/POS/HTTP-402/broadcaster crates; companion repos **`xcr-web-wallet`**, **`xcr-explorer`**, **`xcr-evm-swaps`**. |
| **`xcr-ui`** (`https://github.com/xcr-org/xcr-ui`) | Shared `egui` design system (`xcr-ui`) and `xcr-multichain` *(replaces retired `xcr-client-shared`)*. |
| **`xcr-mobile`** (`https://github.com/xcr-org/xcr-mobile`) | Shared `xcr-mobile` engine plus `android/` and `ios/` apps *(consolidates the retired standalone Android and iOS mobile repositories)*. |
| **`xcr-desktop`** (`https://github.com/xcr-org/xcr-desktop`) | Windowed desktop application (post-console launch). |
| **`xcr-websites`** (`https://github.com/xcr-org/xcr-websites`) | Official static websites (`xcr-credits.{com,org,dev,net}`), brand assets, and developer reference *(formerly `xcr-web`)*. |
| **`xcr-state-transition`** (crate in `xcr-protocol`) | Successor of `xcr-request-handlers`. |

Product brand stays **Credits**, ticker **XCR**, code prefix **`xcr-`**. Do not add a second `credits-` prefix.

## Mining → computing (planned `0.5.9` vocabulary pass)

User-facing copy and runtime labels use “compute” / “compute node” terminology where safe, while the internal `xcr-core` and `xcr-protocol` Rust symbols below remain under their current live names until the planned `0.5.9` pass. **Frozen wire / WAL / domain tags are unchanged permanently.**

| Current live symbol | Planned `0.5.9` target | Status & notes |
| :--- | :--- | :--- |
| `mesh_node::ponc_miner` (`xcr-node`) | `mesh_node::ponc_compute` | Planned rename (live module is `crates/xcr-node/src/mesh_node/ponc_miner.rs`) |
| `set_ponc_miner_threads` / `current_ponc_miner_threads` (`xcr-node`) | `set_ponc_compute_threads` / `current_ponc_compute_threads` | Planned rename (live functions in `ponc_miner.rs`; deprecated aliases planned for one release) |
| `default_miner_threads` (`xcr-node`) | `default_compute_threads` | Planned rename (live helper in `ponc_miner.rs`) |
| `LedgerState::miner_balances` (`xcr-state`) | `LedgerState::compute_balances` | Planned Rust field rename (`xcr-protocol` frozen pre-launch; `#[doc(alias = "miner_balances")]`) |
| `miner_balance_leaf_hash` (`xcr-state`) | `compute_balance_leaf_hash` | Planned Rust helper rename; domain string stays `XCR.STATE_LEAF.MINER_BAL.V1` |
| `SyncItem::MinerBalance` (tag 14) | **keep** | Wire tag + variant name frozen |
| RPC `active_miners` | **keep** | Wire field; means active compute nodes |
| `GetMiningJob` / `MiningJob` | **keep forever** | Retired phone-mining tag reservation |
