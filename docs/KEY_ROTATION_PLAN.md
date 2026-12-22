# Key rotation: active from Mainnet genesis

**Applies to:** `core-0.5.7` · **Last updated:** 20 December 2026

> [!IMPORTANT]
> **Executive Summary:** In-place account key rotation ships **active from Mainnet Epoch 0** (`ProtocolRules::key_rotation = KeyRotationRules::DEPLOYMENT`).
> Account owners can rotate spend keys, register durable FORS escape keys (`--escape-only`), replace escape roots (`ReplaceEscapeKey`), and register stateless `SLH-DSA-256s` guardian keys without changing their address. Every node handler queries `may_act` / `_in` ledger-aware helpers, enforced by a source-scanning inventory test.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/key-hierarchy-and-rotation-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/key-hierarchy-and-rotation-light.svg" />
    <img src="../assets/diagrams/key-hierarchy-and-rotation-dark.svg" alt="Credits (XCR) account key hierarchy, FORS escape root, SLH-DSA-256s guardian keys, and in-place key rotation lifecycle" width="100%" />
  </picture>
</p>

## Status

**Key rotation is active from Mainnet genesis.** (`KeyRotationRules::DEPLOYMENT`). Every node carries the full feature set:
- **Ledger & RPC:** `SetKeyRecord` (WAL tag 57), `RotateAccountKey` (213), `RegisterEscapeKey` (214), `GetKeyRecord` (215), and `ReplaceEscapeKey` (216).
- **Custody & recovery keys:** Stateless `SLH-DSA-256s` guardian keys, durable FORS escape keys, active rotated-account wallet support, and the complete handler inventory in §2.
- **Schedule gating:** Mainnet (`xcr-mainnet-2027`) enables `ProtocolRules::key_rotation = KeyRotationRules::DEPLOYMENT` from Epoch 0. On any schedule where `ProtocolRules::key_rotation == KeyRotationRules::OFF` (such as practice or custom test schedules prior to activation), a node refuses key changes with `xcr_state_transition::key_rotation::NOT_ACTIVE`, `aux_commitment` stays zero, and every check answers "the key hashes to the address".

> [!WARNING]
> **If a key or seed may have been exposed:**
> - **Mainnet spend-key exposure:** Rotate to a fresh spend key (or invoke a pre-registered hash-based FORS escape key) in one seal without changing the account address. You can also register stateless `SLH-DSA-256s` guardian keys for vault cancellations and inheritance vetoes.
> - **Full seed compromise (or `OFF` schedules):** Follow the emergency steps in [GETTING_STARTED.md](GETTING_STARTED.md) §6 (for users) and [RELEASE_AND_OPERATIONS.md](RELEASE_AND_OPERATIONS.md) §4, item 5 (for node, gateway and release operators) to rotate or sweep funds and republish a new stealth meta-address.

### The switch

`ProtocolRules::key_rotation: KeyRotationRules` (`crates/consensus/xcr-consensus/src/rules.rs`) is set to `KeyRotationRules::DEPLOYMENT` at Mainnet genesis under the permanently frozen Mainnet `RuleSchedule` (per-account `--escape-only` / `KeyRecord::escape_signed_only` is also active from genesis).

Practice and local development networks start with `KeyRotationRules::OFF` and can activate rotation via an 85% signalled deployment (`key_rotation_is_enabled_on_mainnet_and_signallable_on_devnet`). On non-Mainnet schedules with `KeyRotationRules::OFF`:
- Activation is a release adding a `RuleEntry` with `Activation::Signalled { bit, start_epoch, window_epochs, grace_epochs }` and `key_rotation: KeyRotationRules::DEPLOYMENT` ([UPGRADES.md](UPGRADES.md) §3).
- Once 85% of compute signals the bit within the window, the rules switch at the end of the grace period on every node at the same epoch. Nothing else changes: the ledger format, WAL record, and wire messages are already in place.

- `KeyRotationRules::DEPLOYMENT`: key changes signed by the outgoing key or by the escape key (or escape-key-only on any account that registers `--escape-only` / `KeyRecord::escape_signed_only`); a certificate runs from 60 epochs (one hour) before the epoch it names to 1,440 epochs (one day) after it.
- `KeyRotationRules::ESCAPE_SIGNED_ONLY`: the same, but refuses outgoing-key rotations network-wide (problem 7). Because Mainnet's `RuleSchedule` is permanently frozen at Epoch 0, Mainnet accounts harden individually via per-account `--escape-only` (`KeyRecord::escape_signed_only`), while a signalled `ESCAPE_SIGNED_ONLY` entry applies only to non-Mainnet test schedules.

### What exists in the code

| Item | Where |
| :--- | :--- |
| The rule: `KeyRecord`, `authorised_spend_key`, `may_act`, `verify_account_sig_in`, `check_key_rotation`, `check_escape_root_registration`, `key_record_commitment` | `xcr-contracts/src/key_rotation.rs` and `xcr-contracts/src/key_rotation/` (in `xcr-protocol`), specified in [FORMAL_SPECIFICATION.md](FORMAL_SPECIFICATION.md) §8.5 |
| Ledger-aware forms of every helper in §2.1 (`verify_address_sig_in`, `DigitalCheque::from_bytes_in`, …); the stateless forms stay for wallets | `xcr-contracts` (in `xcr-protocol`) |
| The record in the ledger, `LedgerState::key_records`, and its write-ahead-log record `SetKeyRecord` (tag 57) | `xcr-state/src/key_records.rs` (in `xcr-protocol`) |
| The requests `RotateAccountKey` (213), `RegisterEscapeKey` (214), `GetKeyRecord` (215), `ReplaceEscapeKey` (216) and the reply `KeyRecordInfo` (126) | `xcr-wire-protocol/src/rpc_key_rotation.rs`, `xcr-state-transition/src/key_rotation.rs` (in `xcr-protocol`) |
| The payment path, vote pruning, catch-up sync and reward crediting | `crates/xcr-node/src/mesh_node/` (`payment_verify.rs`, `payment_guards.rs`, `sync_handlers.rs`, `seal_apply.rs`) |
| Wallet and command line: `key-change`, `escape-key-register [--escape-only]`, `escape-key-replace`, `key-record`, and rotated-account spend signing | `crates/xcr-sdk/src/key_rotation.rs`, `crates/xcr-wallet/src/key_change.rs`, `crates/xcr-cli/src/commands/key_change.rs` |
| Tests: active from Mainnet genesis and refused on `OFF` schedules; an activated change hands every power to the new key in one seal; escape-signed only and escape-root replacement (`ReplaceEscapeKey`); stateless `SLH-DSA-256s` guardian keys; multisig and archived accounts refused; the record travels through the log, a restart, a compaction, a snapshot, an archive and a revival; the command line against a devnet node; the inventory scan | `crates/xcr-node/src/key_rotation_tests.rs`, `crates/xcr-wal-store/src/state_tests/key_records.rs`, `crates/xcr-cli/tests/key_change_daemon.rs`, `crates/xcr-node/src/key_rotation_inventory_tests.rs` |

### Settled design decisions and remaining client notes

1. **Replacing the escape root** (problem 8). **Active from Mainnet genesis:** `ReplaceEscapeKey` (RPC 216) is escape-signed only (`check_escape_root_replacement`); it consumes one durable FORS budget slot under the old root and updates the record commitment. Ordinary spend keys cannot replace the hatch.
2. **Mainnet Genesis parameters.** Mainnet launches with `KeyRotationRules::DEPLOYMENT` (certificates valid from 60 epochs ahead to 1,440 epochs behind) and per-account `--escape-only` (`KeyRecord::escape_signed_only`) active from genesis under its permanently frozen `RuleSchedule`. Practice and local devnets can signal `KeyRotationRules::DEPLOYMENT` or `KeyRotationRules::ESCAPE_SIGNED_ONLY` at 85% on non-Mainnet test schedules.
3. **The fee for a key change.** Charges the network's base fee, like other contract operations.
4. **Wallets after a change.** Rotated-account wallet signing is active: wallets track rotated account addresses alongside the active spend key so payments, contract operations, `key-change`, `escape-key-register`, `escape-key-replace`, and `key-record` all operate seamlessly after rotation.
5. **The stealth meta-address** (§3). A key change rotates the Account's spend key and does not replace its stealth meta-address. After a seed theft the wallet should also publish a fresh stealth meta-address and update any `@handle.xcr` pointing to it.
6. **Multisig accounts** (problem 12) are refused for in-place single-account key rotation. Changing a multisig policy in place remains a separate future design.
7. **Light clients** (problem 1). **Settled and active:** `StateLeaf` (`XCR.LIGHT.ACCOUNT_LEAF.V4`) carries `key_record_commitment` (Account `aux_commitment`), and `LightAccountProof` / `InspectResult` return it so light clients can prove who may spend after rotation.

This document lists every place that decides "may this key act for this address", and the design problems found while listing them, with what was built for each. A missed place would be a back door: after an account rotates away from a stolen key, any handler that still accepted "the key hashes to the address" would still accept the stolen key. A test now keeps the list (§2).

Places are given as a file and a function name. Paths under `xcr-contracts/`, `xcr-node/`, `xcr-state-transition/`, `xcr-wal-store/` and `xcr-sdk/` are relative to `crates/`.

## 1. The rule in brief

- **Ledger record & commitment:** The ledger stores `KeyRecord { generation, active_pubkey, escape_root, escape_signed_only }` for any account that has rotated or registered an escape root. The Account commits to it in its reserved slot (`aux_commitment = key_record_commitment(account, record)`, zero with no record).
- **Spend authorization predicate:** Every handler replaces its hash comparison with `authorised_spend_key(account, key_record, presented_pubkey)` — true iff there is no record and the key hashes to the account, or there is a record and the key is its active key.
- **Drop-in verification:** `verify_account_sig(account, key_record, pubkey, digest, sig)` combines that predicate with the signature check, replacing the stateless `verify_*_sig(pubkey, actor, digest, sig)` helpers below. `check_key_rotation` returns the record to store when a `KeyRotationCert` runs in a seal, and a node queries its ledger via `may_act(ledger, account, key)` and the `_in` form of each helper.

## 2. Inventory: where a key was matched to an address

**Done.** Every place below now asks the ledger: the helpers in §2.1 have `_in` forms that take the ledger's key records, and every handler calls them or `may_act`.

- **Automated guardrail:** `no_node_handler_matches_an_account_to_a_key_by_hashing_the_key` (`xcr-node/src/key_rotation_inventory_tests.rs`) scans the non-test sources of `xcr-state-transition`, `xcr-node`, `xcr-ledger-executor`, `xcr-state`, and `xcr-wal-store`. It fails on any `to_address()`, stateless §2.1 helper, or raw signature check without `may_act` outside a listed exception.
- **Explicit exceptions:**
  - Opening an account (an address is born from its first key; `account_ops::register` also asks `may_act`, which is equivalent when no record exists).
  - Delegated keys (limited, restricted, and trade keys; co-pilots), which are stored and looked up under their own hash.
  - Node identities (share authors, validator key bundles, reward keys).

The tables below record the inventory as it stood before the migration.

### 2.1 The helpers in `xcr-contracts` that hide the comparison

Each of these is `pubkey.to_address() == actor && pubkey.verify(digest, sig)`. They are stateless and are also called by wallets, so they cannot simply start reading the ledger: each needs a twin that takes `Option<&KeyRecord>` (or the handlers call `verify_account_sig` directly), and the stateless form stays for wallets (§4, problem 1).

| File | Function |
| :--- | :--- |
| `xcr-contracts/src/keys.rs` | `verify_address_sig` |
| `xcr-contracts/src/lanes.rs` (and `xcr-contracts/src/lanes/`) and `xcr-contracts/src/bundles.rs` | `verify_lane_sig`, `verify_bundle_sig` |
| `xcr-contracts/src/held_payments.rs` and `xcr-contracts/src/drops.rs` | `verify_gift_or_burn_sig` |
| `xcr-contracts/src/polls.rs` and `xcr-contracts/src/deposit_filter.rs` | `verify_gov_or_shield_sig` |
| `xcr-contracts/src/free_transfers.rs` | `verify_free_transfer_sig` |
| `xcr-contracts/src/deeds.rs` and `xcr-contracts/src/endorsements.rs` | `verify_deed_sig`, `verify_endorsement_sig` |
| `xcr-contracts/src/handles.rs` | `verify_handle_sig` |
| `xcr-contracts/src/oracle_feeds.rs` and `xcr-contracts/src/fiat_indexed_pay.rs` | `verify_price_sig` |
| `xcr-contracts/src/amm_pools.rs` and `xcr-contracts/src/smart_order_router.rs` | `verify_pool_sig` |
| `xcr-contracts/src/inheritance.rs` and `xcr-contracts/src/vault.rs` | `verify_owner_or_guardian_sig` (the owner branch; the guardian branch compares a WOTS+ root, §3) |
| `xcr-contracts/src/offline_allowance.rs` | `verify_owner_sig` (used by `verify_allowance_open` and `OfflinePayment::verify_signature`) |
| `xcr-contracts/src/cheques.rs` | `DigitalCheque::verify` (drawer key; reached through `from_bytes`) |
| `xcr-contracts/src/metered_cheques.rs` | the metered cheque's own verification (drawer key hashes to drawer), `check_metered_cash` (payee key) and `check_metered_cancel` (drawer key) |
| `xcr-contracts/src/order_book.rs` | `LimitOrder::verify` (maker key) |
| `xcr-contracts/src/tokens.rs` | `TokenIssue::verify` (issuer key) |
| `xcr-contracts/src/session_keys.rs` | `LimitedKeyGrant::verify_grant` (owner key; reached through `from_bytes`) and `verify_limited_key_adjust_sig` |
| `xcr-contracts/src/atomic_swap_offers.rs` | `AtomicSwapOffer::verify` (maker key; reached through `from_bytes`) |
| `xcr-contracts/src/guardian_keys.rs` | `verify_guardian_registration_sig` |
| `xcr-contracts/src/restricted_keys.rs` | `verify_restricted_key_sig`, `verify_trade_key_bind` |
| `xcr-contracts/src/cosigner_cancel.rs` | `SignedCopilotRegistration::verify` |

### 2.2 Contract operations: `xcr-state-transition/src/` (and the node's swap offer book)

| File | Function | What is compared |
| :--- | :--- | :--- |
| `xcr-state-transition/src/htlc.rs` | `htlc::lock` | `sender_pubkey.to_address() != *sender` |
| `xcr-state-transition/src/paychan.rs` | `paychan::open` | `payer_pubkey.to_address() != *payer`; the key is then stored on the channel (§3) |
| `xcr-state-transition/src/paychan.rs` | `paychan::close`, `paychan::close_sub_bit` | voucher signature against the stored `ch.payer_pubkey` (no hash comparison; §3) |
| `xcr-state-transition/src/cheques.rs` | `cheques::cash_or_cancel` | `DigitalCheque::from_bytes` (drawer key hashes to drawer); cancel: `actor_pubkey.to_address() != chk.drawer`; cash: `actor_pubkey.to_address() != chk.payee` |
| `xcr-ledger-executor/src/contracts/swaps.rs` | `handle_post_swap_offer` | `AtomicSwapOffer::from_bytes` (maker key hashes to maker) |
| `xcr-state-transition/src/metered_cheques.rs` | `metered_cheques::cash_or_cancel` | `check_metered_cash`, `check_metered_cancel` (§2.1) |
| `xcr-state-transition/src/script_vaults.rs` | `script_vaults::lock` | `depositor_pubkey.to_address() != *depositor` |
| `xcr-state-transition/src/session_keys.rs` | `session_keys::execute` | `LimitedKeyGrant::from_bytes` (owner key hashes to owner, and the owner key is inside the grant id); revoke: `actor_pubkey.to_address() != grant.owner`; fee sponsor: `sp_pk.to_address() != *sp_addr`. The spend itself compares `*actor_pubkey != grant.session_pubkey`, a delegated key that rotation does not affect |
| `xcr-state-transition/src/tokens.rs` | `tokens::issue` | `TokenIssue::verify` |
| `xcr-state-transition/src/tokens.rs` | `tokens::send` | `sender_pubkey.to_address() != *sender` |
| `xcr-state-transition/src/group_pledges.rs` | `group_pledges::create` | `creator_pubkey.to_address() != *creator` |
| `xcr-state-transition/src/group_pledges.rs` | `group_pledges::join` | `backer_pubkey.to_address() != *backer` |
| `xcr-state-transition/src/milestone_pledges.rs` | `milestone_pledges::create` | `creator_pubkey.to_address() != *creator` |
| `xcr-state-transition/src/milestone_pledges.rs` | `milestone_pledges::join`, `milestone_pledges::veto` | `backer_pubkey.to_address() != *backer` |

No account key is checked by `htlc::claim`, `htlc::refund` (a preimage or the expiry decides), `script_vaults::spend` (the script's witness decides) or `group_pledges::finalize`.

### 2.3 Exchange, identity and polls: `xcr-state-transition/src/`

| File | Function | Helper |
| :--- | :--- | :--- |
| `xcr-state-transition/src/orders.rs` | `orders::place` | `LimitOrder::verify` |
| `xcr-state-transition/src/orders.rs` | `orders::cancel` | `verify_bundle_or_lane_sig` |
| `xcr-state-transition/src/token_payments.rs` | `token_payments::converting_payment`, `token_payments::token_fee_transfer` | `verify_bundle_or_lane_sig` |
| `xcr-state-transition/src/handles.rs` | `handles::register_or_transfer`, `handles::release` | `verify_handle_sig`; the register and transfer operation stores `owner_pubkey` on the handle (§3) |
| `xcr-state-transition/src/lanes.rs` (and `xcr-state-transition/src/lanes/`) and `xcr-state-transition/src/bundles.rs` | `lanes::lane_pay`, `lanes::lane_advance`, `bundles::bundle` | `verify_lane_sig`, `verify_bundle_sig` |
| `xcr-state-transition/src/deeds.rs` and `xcr-state-transition/src/endorsements.rs` | `deeds::issue_or_transfer_deed`, `endorsements::issue_or_revoke_endorsement` | `verify_deed_sig`, `verify_endorsement_sig` |
| `xcr-state-transition/src/polls.rs` | `polls::action` | `verify_gov_or_shield_sig` |
| `xcr-state-transition/src/deposit_filter.rs` | `deposit_filter::set` | `verify_gov_or_shield_sig` |

### 2.4 Pools and onboarding: `xcr-state-transition/src/`

| File | Function | Helper or comparison |
| :--- | :--- | :--- |
| `xcr-state-transition/src/amm_pools.rs` | `amm_pools::pool_liquidity` | `verify_pool_sig` |
| `xcr-state-transition/src/smart_order_router.rs` | `smart_order_router::swap` | `verify_pool_sig` |
| `xcr-state-transition/src/prices.rs` | `prices::submit_report`, `prices::local_currency_payment` | `verify_price_sig` |
| `xcr-state-transition/src/free_transfers.rs` | `free_transfers::transfer` | `verify_free_transfer_sig` |
| `xcr-state-transition/src/held_payments.rs` | `held_payments::create`, `held_payments::claim_or_reclaim` | `verify_gift_or_burn_sig` |
| `xcr-state-transition/src/drops.rs` | `drops::create` | `verify_gift_or_burn_sig` |
| `xcr-state-transition/src/drops.rs` | `drops::claim`, `drops::reclaim` | `actor_pubkey.to_address() != *actor` |
| `xcr-state-transition/src/burns.rs` | `burns::burn_with_receipt` | `verify_gift_or_burn_sig` (two accepted forms) |
| `xcr-state-transition/src/restricted_keys.rs` | `restricted_keys::bind_or_use` | bind: `actor_pubkey.to_address() != *owner` with `verify_restricted_key_sig`. Use: the delegate is looked up by `actor_pubkey.to_address()` in `role_proxies` and compared with the bound key (a delegated key that rotation does not affect, but see §3) |
| `xcr-state-transition/src/restricted_keys.rs` | `restricted_keys::bind_trade_key` | `verify_trade_key_bind` |

### 2.5 Other `xcr-node` and `xcr-state-transition` files

| File | Function | What is compared |
| :--- | :--- | :--- |
| `xcr-state-transition/src/cancellable_sends.rs` | `cancellable_sends::create`, `cancellable_sends::cancel` | `verify_gift_or_burn_sig` |
| `xcr-state-transition/src/cosigner_cancel.rs` | `cosigner_cancel::register` | `verify_gift_or_burn_sig` (owner key). The co-pilot's `cosigner_cancel::cancel` is checked against the key stored on the send, which rotation does not affect (§3) |
| `xcr-state-transition/src/vault.rs` | `vault::deposit`, `vault::queue_withdrawal` | `verify_owner_or_guardian_sig` (owner) |
| `xcr-state-transition/src/vault.rs` | `vault::emergency_cancel` | `verify_owner_or_guardian_sig` (owner or guardian root) |
| `xcr-state-transition/src/inheritance.rs` | `inheritance::set_policy`, `inheritance::heartbeat` | `verify_owner_or_guardian_sig` (owner) |
| `xcr-state-transition/src/inheritance.rs` | `inheritance::cancel_claim` | `verify_owner_or_guardian_sig` (owner or guardian root) |
| `xcr-state-transition/src/guardian.rs` | `register_guardian_key` (through `guardian::execute`) | `verify_guardian_registration_sig` |
| `xcr-state-transition/src/family.rs` | `adjust_limited_key` (through `family::execute`) | `verify_limited_key_adjust_sig` |
| `xcr-state-transition/src/offline_allowance.rs` | `offline_allowance::open` | `verify_allowance_open`; the handler stores `owner_pubkey` on the allowance (§3) |
| `xcr-state-transition/src/offline_allowance.rs` | `offline_allowance::claim` | `OfflinePayment::verify_signature` and `p.terms.owner_pubkey != a.owner_pubkey`; also `recipient_pubkey ... to_address() == p.recipient`, which opens the recipient's Account with that key |
| `xcr-state-transition/src/pq_pool.rs` | `pq_pool::transact` | `verify_address_sig` on a deposit |
| `xcr-state-transition/src/account_ops.rs` | `account_ops::register` | `public_key.to_address() != address` (opening an Account: stays as it is, an address is still born from its first key) |
| `xcr-state-transition/src/account_ops.rs` | `account_ops::claim_stealth` | `claimant_pubkey.to_address() != claimant_account` |
| `xcr-node/src/mesh_node/payment_verify.rs` | `SenderKey::of` | **The payment path.** A `FastTransfer` is checked against `ledger.accounts[from].public_key` and `ledger.key_bundles[from]`, copied for a worker thread. The comment says "An address is the hash of its key, so neither changes while the check runs", which rotation makes false |
| `xcr-node/src/mesh_node/fast_pay.rs` | `check_fast_transfer_signature` | `verify_account_spend` with that copied key |
| `xcr-node/src/mesh_node/sync_handlers.rs` | `on_sync_chunk_response` | **State sync.** Refuses a peer's whole state if any Account has `public_key.to_address() != addr`. A node catching up would refuse every honest peer once one account has rotated |

Not account keys, and not affected: miner and validator identity (a share's author is the hash of the node key that signed it; `xcr-epoch-kernel/src/epoch.rs`, `xcr-epoch-kernel/src/seal.rs`) and reward keys (the reward address is the hash of the reward key, `share_reward_key_allowed` in `xcr-epoch-kernel/src/epoch.rs`; see problem 6).

### 2.6 `xcr-state` and `xcr-wal-store`

| File | Function or type | What it assumes |
| :--- | :--- | :--- |
| `records.rs`, `wal_record.rs` | `StoredAccount`, `WalRecord::UpsertAccount` | an Account stores its `public_key`; nothing lets it change |
| `ledger.rs` | `debited_accounts_of` | treats an `UpsertAccount` that keeps the held `public_key` and `aux_commitment` and only raises the balance as a credit. A record that changed either counts as spending, which is right, but the seal must then reserve the Account ([CONSENSUS_PONC.md](CONSENSUS_PONC.md) §4.2.2 already refuses a record that would "change how such a Pocket may spend") |
| `ledger_apply/`, `ledger_queries.rs` | `PublishKeyBundle`, `key_bundle_fits`, `key_bundle_matches` | one key bundle per address, recorded once (`or_insert`), and only if it hashes to the Account's key. After a rotation the old bundle must be replaced by the new key's |
| `ledger_apply/` | `apply_in_memory` (`UpsertRestrictedKey`) | restricted keys are stored under `(owner, proxy_pubkey.to_address())` |
| `archival.rs` | `revive_archived_account` | refuses a leaf with `public_key.to_address() != address` |
| `archival.rs` | `archive_accounts`, `apply_archive_mem` | an archived leaf carries the Account's `public_key` and its `aux_commitment`; a revived Account gets the leaf's key and keeps the commitment |
| `state_leaves.rs` | `account_leaf_hash` | the Account's state leaf commits to address, balance, nonce, daily limit, daily spend, current day and `aux_commitment`. It does **not** commit to the key: today the address pins it (the address is the key's hash), which stops holding once a key can rotate. Until a key record is committed, through the reserved slot or through a leaf of its own, two nodes could disagree about who may spend and still agree on the root |

## 3. What else hangs off an account's key, and what rotation should do to it

| Thing | Where the key is | Should rotation change it? | Why |
| :--- | :--- | :--- | :--- |
| **Payments (`FastTransfer`)** | `StoredAccount.public_key`, `key_bundles` | **Yes, at once.** | This is the point of rotating. The old key's payments must be refused from the seal that runs the rotation. A payment signed with the old key and not yet final is dropped. |
| **Pre-signed instruments signed by the old key** (lane payments and subscription schedules, cheques, limit orders not yet placed, bundles) | Verified when they are sent | **Yes: they stop working.** | If the old key was stolen, the thief may have pre-signed anything. The owner signs again with the new key. A subscription must be handed over again. |
| **Open pay channels** | `StoredPayChannel.payer_pubkey` (`records.rs`), set at open | **No.** | A voucher is checked against the key stored on the channel. The payee holds vouchers signed by that key and must be able to close with them. The cost: a thief with the old key can sign vouchers on channels the owner already opened, up to each deposit, and only to each channel's own payee. An owner rotating after a theft should expect open channels to be spent. |
| **Offline allowances** | `StoredOfflineAllowance.owner_pubkey` (`offline_allowances.rs`), compared at claim | **No.** | Same reasoning: payments already handed over offline must stay claimable; the allowance bounds the loss. |
| **Limited keys (family, app, agent)** | The owner's key is inside the grant (`LimitedKeyGrant.owner_pubkey`, part of the grant id). The grant is not stored: it is presented with every spend and checked again (`xcr_state_transition::session_keys::execute`, `LimitedKeyGrant::verify_grant`) | **Yes: grants signed by the old key stop working**, once that check uses the predicate. The owner issues new grants with the new key. | Keeping old grants alive would mean accepting the old key's signature for ever, including on grants a thief issued before the rotation, and nobody can list those because grants are not on the ledger until first used. The cost is that a child's or an app's key stops working at the rotation until the owner re-issues it; the wallet should do that in the same step. Left as it is today, the check would be wrong in both directions after a rotation: it would accept grants signed by the first key and refuse grants signed by the new one. |
| **Restricted keys (poll, trade)** | `role_proxies[(owner, hash(proxy key))]` | **No.** | They are separate keys with their own limits. Binding and revoking move to the new key. Same caveat: a thief may have bound one before the rotation; the wallet should list and revoke. |
| **Co-pilot** | `StoredCopilot` (`cosigner_cancel.rs`); a send's `copilot_at_creation` | **No.** | A separate person's key. Registering moves to the new key. |
| **Vault guardian key** | `StoredGuardianKey` (WOTS+ root, with its own 24-hour rotation delay, `GUARDIAN_ROTATION_DELAY_SECS`) | **No.** | It exists to outlive a stolen account key. Registering a new one moves to the new account key and keeps its delay. |
| **Savings Vault** | Owner-signed operations; `pq_guardian_root` copied at deposit | **Owner operations move to the new key.** Queued withdrawals stay queued. | A thief who queued a withdrawal before the rotation is stopped by the emergency cancel, as today. |
| **Legacy (inheritance) plans** | Owner-signed policy and heartbeat | **Move to the new key; the plan stays.** | The plan is about the account, not the key. A rotation should count as a sign of life (it is the owner acting). |
| **`@name.xcr` handles** | `StoredOnchainHandle.owner_pubkey` (`records.rs`), committed in the state root (`state_leaves.rs`); a resolver is given the owner's address and stealth address, not the key | **The stored key should be rewritten by the rotation, or no longer stored.** Transfers and releases are signed with the new key. | Nothing reads the stored key to authorise today (`verify_handle_sig` takes the key from the request), but a field in the state root that names a key the account has left invites a later check against it. The stealth address a handle resolves to is the part that matters after a theft: see the next row. |
| **Stealth meta-address** | Derived from the wallet seed (`XCR.WALLET.STEALTH_KEY.V1`), not from the account key | **Rotation does not and cannot change it; the wallet must publish a new one.** | If the seed was stolen, the thief still holds the stealth keys: they can find and claim every payment sent to the old meta-address, into any Account. Rotating the account key protects the Account's balance only. After a theft the owner must also publish a new meta-address (and update the handle), and payers who use the old one are still exposed. |
| **Cancellable sends in flight** | Cancel checked against the sender's key at cancel time | **Move to the new key.** | Only the current owner should be able to cancel. |
| **Deeds, endorsements, tokens issued** | Owned by address | **No.** | They belong to the address. |
| **Mining rewards** | The reward address is the hash of the reward key | **No change to crediting.** | Rewards are credits. See problem 6 for the one trap. |

> [!NOTE]
> **As built:** The table above is implemented as stated.
> - **Immediate cutoff:** A key change runs in a seal that reserves the Account; `SenderKey::of` reads the current key, old-key payments not yet final are dropped (problem 3), and the old key bundle is removed (problem 5).
> - **Invalidated instruments:** Pre-signed instruments, cheques, swap offers, and limited-key grants signed by the old key stop verifying because the node checks them through the ledger.
> - **Preserved state:** Pay channels, offline allowances (checked against the key stored on the allowance), restricted keys, co-pilots, and guardian keys remain unchanged.
> - **Migrated state:** Vault, inheritance plan (rotation counts as a heartbeat sign of life), cancellable-send, and handle operations move to the new key, and rotation rewrites `owner_pubkey` on the account's handles. The stealth meta-address remains the wallet's responsibility to republish (item 5 above).

## 4. Design problems found

Each problem is followed by what was built for it.

1. **Anything that checks "the key hashes to the address" without the ledger breaks or lies after a rotation.**
   - Stateless `verify()` methods in §2.1 are used by wallets and merchants without the chain: `DigitalCheque`, `AtomicSwapOffer`, `LimitedKeyGrant::verify_grant`, `OfflinePayment::verify_signature`, ownership proofs (`verify_ownership`, `xcr-sdk/src/ownership.rs`), and cold signing (`xcr-sdk/src/cold_sign.rs`).
   - After rotation, stateless checks (a) refuse instruments honestly signed by the new key, and (b) still accept instruments signed by the old key, which the chain will refuse—especially dangerous offline, where a thief with a rotated-away key could present a cheque or offline payment that verifies locally.
   - Fixing stateless checks requires supplying the account's `KeyRecord` with a proof against a trusted state root (beyond `verify_my_account` in `xcr-sdk/src/light_client.rs`, which originally verified balance and nonce only). Until proved, stateless verifiers must state "valid if the account has not rotated".
   - **Built:** Every stateless form now states "valid if the account has not rotated" and has a ledger-aware `_in` twin used by every node handler. `xcr_state::StateLeaf` (`XCR.LIGHT.ACCOUNT_LEAF.V4`) carries `key_record_commitment` (Account `aux_commitment`), and `LightAccountProof` / `InspectResult` return and prove it for light clients (item 7 above).
2. **State sync refuses rotated accounts** (`on_sync_chunk_response`).
   - Sync must verify each Account against its key record, and the record must be part of synced state and the state root (committed via the Account leaf's `aux_commitment` slot).
   - **Built:** The record lives in the ledger, the write-ahead log (`SetKeyRecord`), and catch-up sync, with `aux_commitment` committing to it. Sync checks each Account with `authorised_spend_key` against synced records and verifies its slot against `key_record_commitment`.
3. **The payment path copies the key out of the ledger** (`SenderKey::of`) on the assumption that it never changes.
   - Because rotation runs as a contract operation at a seal, the seal must reserve the Account ([CONSENSUS_PONC.md](CONSENSUS_PONC.md) §4.2.2) so no old-key payment is voted on across the rotation and pending old-key votes at or after the reserved number cannot complete.
   - **Built:** A key change writes a record that spends from the Account (`debited_accounts_of`), so the seal reserves it. `SenderKey::of` reads the key from the record, and votes locked on payments that no longer verify under the current key are dropped with their non-equivocation locks (`forget_applied_payment_votes`).
4. **Archiving loses the rotation unless the record goes with the Account.**
   - `archive_accounts` stores the Account's key in the leaf and `revive_archived_account` required that key to hash to the address. Without preserving `KeyRecord` (generation, active key, escape root) alongside `aux_commitment`, a rotated account could not be revived—or would revert to its first key.
   - **Built:** The key record stays in the ledger when the Account is archived. Revival checks a rotated leaf's bundle against the record's key instead of the address, and the revived Account answers to the record's key and slot, never to its first key.
5. **One key bundle per address, recorded once** (`PublishKeyBundle` in `ledger_apply/`, `key_bundle_fits` in `ledger_queries.rs`).
   - The first hybrid payment publishes the 5 kB bundle and later ones rely on it; rotation must clear the old bundle so the new key can publish its own.
   - **Built:** Applying `SetKeyRecord` drops any bundle that is not the new key's; the new key publishes its own on its first payment.
6. **An Account created later under the first key.**
   - Reward crediting at a seal, offline claims (`offline_allowance::claim` in `xcr-state-transition`), and Account registration (`register_account` in `account_ops.rs`) create an Account from a key when the address has none. If an Account stopped existing alongside its key record (archiving, problem 4), these paths would recreate it under the first key; therefore the key record must outlive the Account.
   - **Built:** The record outlives the Account (problem 4), applying any Account record preserves the record's key and slot, reward crediting uses the record's key, and registration and offline claims query `may_act`.
7. **In the scenario the escape root exists for, the ordinary rotation path is the attack.**
   - If hybrid signatures can be forged, an attacker can forge a routine certificate (outgoing-key signature and proof of possession) before the owner uses the escape key. The escape root only defends against this if routine rotation can be switched off—either network-wide via a rule-table flag refusing `RotationAuth::OutgoingSpendKey`, or per-account via an opt-in to escape-signed rotations only.
   - **Built:** Both. Per-account opt-in `KeyRecord::escape_signed_only` (set when registering the escape key with `--escape-only`, signed under its own digest) is active from Mainnet genesis under the frozen Mainnet `RuleSchedule`, and `KeyRotationRules::escape_signed_only` (`KeyRotationRules::ESCAPE_SIGNED_ONLY`) is available for non-Mainnet signalled test schedules. Either refuses `OutgoingSpendKey` (`OutgoingKeyNotAccepted`).
8. **The escape root must not be replaceable by the ordinary key** (`check_escape_root_registration` refuses a second active-key registration).
   - If the ordinary key could replace the root, a forger would replace it first (problem 7). Because FORS is a few-time signature (each use reveals 32 of 8,192 secrets), replacement is escape-signed only (`ReplaceEscapeKey` / `check_escape_root_replacement`), consuming a FORS budget slot under the old root.
   - **Built and active on Mainnet from genesis:** Escape-signed replacement (`ReplaceEscapeKey` / `check_escape_root_replacement`) with durable FORS leaf persistence plus light-client `key_record_commitment` (`XCR.LIGHT.ACCOUNT_LEAF.V4`) ship enabled under `KeyRotationRules::DEPLOYMENT`.
9. **The escape key comes from the same seed as the account key** (`escape_keypair`).
   - It protects against broken algorithms, not against a stolen seed. Against a stolen seed, the only protection is rotating first to a key from a new seed—whoever's certificate reaches a seal first keeps the account.
   - **Unchanged:** A property of the design. The escape key is a defence against a broken algorithm, not against a stolen seed.
10. **`effective_epoch` names a window, not a moment.**
    - `KeyRotationCert` carries one epoch field and applies in the seal that runs it, within `[effective_epoch - max_future, effective_epoch + max_age]`. Scheduled future rotations would require a pending record like the guardian key's.
    - **Kept:** No scheduled rotations. A change takes effect in the seal that runs it.
11. **Certificates do not name the network.**
    - Standard wallets derive per-network keys (`network_seed`), but an externally imported key reused across two networks could otherwise suffer cross-network replay when account, generation, and both keys coincide.
    - **Already resolved:** The certificate's digest is `chain_domain_hash("XCR.ACCOUNT.KEY_ROTATION.V2", chain, …)`, which binds the network's `ChainDomain`, like every other signed message.
12. **Multisig accounts.**
    - A `k`-of-`n` account's address is the hash of its policy key (`xcr-sdk/src/multisig.rs`); rotating it means changing the policy via a threshold signature.
    - **Built:** Refused. A multisig account (`HybridMultisig` key) can neither change its key nor register an escape key (item 6).
