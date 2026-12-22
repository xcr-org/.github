<p align="center"><img src="../assets/brand/doc-banner.jpg" alt="Credits (XCR) — shield mark over vertical ∀ cryptographic and mathematical streams" width="100%" /></p>

# Imminent feature requirements (pre-launch & Day-1 integration)

**Applies to:** `core-0.5.7` / `protocol-0.5.7` · **Last updated:** 20 December 2026 · **Living specification:** update §5 as each `IFR-*` item lands across `xcr-protocol`, `xcr-core`, `xcr-console` and `xcr-gateway`

> [!IMPORTANT]
> **Executive Summary**
> - **All 21 Day-1 requirements (`IFR-01`..`IFR-21`) active for Mainnet Genesis:** Spans three pre-launch classes—same-day UX & node hardening (`IFR-01`..`IFR-08`, `IFR-21`), frozen V1 wire & Epoch-0 consensus defences (`IFR-09`..`IFR-14`), and launch-week liquidity, commerce & gossip scale multipliers (`IFR-15`..`IFR-20`).
> - **Zero-friction Day-1 onboarding & operator safety:** Delivers handle-first `@name.xcr` onboarding, multi-profile local wallets with owner-signed `pay_to.policy`, hot-reloaded mining targets, dual-stack IPv6 (`[::]:9501`) zero-seed discovery, `readiness` / `verify-backup` pre-flights, quorum-root light verification with `TOFU` handle guards, and sponsored `0 XCR` onboarding.
> - **Clean V1 wire & Epoch-0 security freeze:** Locks in the Epoch `0..60` cloud-Sybil shield, 1-RTT direct stealth spending, compact plaintext `FastTransfer` framing, mandatory `expires_epoch`, 1–8 output batching, non-custodial `XCR ↔ Lightning BTC` `swap-maker`, HTTP-402 paid-API proxying, and salted short-ID gossip reconciliation.

Credits (`XCR`) already enforces self-regulating difficulty, sliding-window committee continuity, resilient checkpoint handovers, priority safety lanes, ledger conservation checks and binary canary rollbacks ([SELF_REGULATION.md](SELF_REGULATION.md) `SR-01`..`SR-21`). Before Epoch `0` seals on Mainnet, two classes of work carry the highest leverage in the life of the protocol:

1. **Same-day launch polish (`IFR-01`..`IFR-08`, `IFR-21` — now Active):** surgical improvements in `xcr-console`, `xcr-wallet`, `xcr-sdk`, `xcr-node` and `xcr-gateway` that close real Day-1 operator traps, multi-user shared-node login dilemmas, remote-RPC trust gaps and user-onboarding friction without destabilising consensus.
2. **Pre-Genesis wire and Epoch-0 hardening (`IFR-09`..`IFR-14` — now Active):** compact wire-format refinements and launch-hour Sybil defences frozen before Genesis across `xcr-protocol`, `xcr-core` and `xcr-console`.
3. **Launch-week liquidity, utility and scale multipliers (`IFR-15`..`IFR-20` — now Active):** turnkey tools that give Credits immediate two-way liquidity, machine-to-machine HTTP payments, recurring commerce and low-bandwidth gossip from Day 1.

All terminology in this document follows Credits-native naming ([NAMING_MIGRATION.md](NAMING_MIGRATION.md)): plain, general engineering terms with no borrowed slang from other chains.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/epoch-zero-feature-matrix-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/epoch-zero-feature-matrix-light.svg" />
    <img src="../assets/diagrams/epoch-zero-feature-matrix-dark.svg" alt="Credits (XCR) Epoch-0 launch feature matrix across Day-1 UX, frozen V1 wire hardening, and launch-week liquidity and scale multipliers" width="100%" />
  </picture>
</p>

---

## 1. Integrate today — same-day launch blockers, wallet loop & node hardening

Every item in this section has bounded scope (`~40–250` lines of Rust), touches well-isolated modules, and eliminates a concrete failure mode discovered by auditing the Day-1 user and miner journey end to end.

### `IFR-01` — Complete the `xcr-console` receive / send / stealth-balance loop
* **Audited gap (`xcr-console-wallet/src/ops.rs`, `xcr-wallet/src/transfers.rs`):**
  1. `receive_address` displays `address:...` (public Account) first and a ~2,400-character hex `address/private:...` (`ML-KEM-768 + X25519`) stealth URI second, without publishing or showing the compact `xcrsid1_...` short code.
  2. When a sender pastes `address:...` into `xcr-console` Send (`send_payment -> private_default::cli_pay`), `resolve_stealth_target` rejects public Account strings because `FastTransfer` expects a stealth destination, `@handle.xcr`, or `xcrsid1_...`.
  3. When a sender instead pays `address/private:...`, the funds arrive in a `StealthUtxo`—yet `balance_line` only queries `cli_get_balance` (`Account` balance) and never calls `cli_stealth_scan` or `cli_stealth_claim`, leaving the recipient's TUI balance showing `0.000000000000 XCR`.
* **Requirement:**
  * Auto-publish and display the wallet's `xcrsid1_...` short code (and any owned `@name.xcr` handle) on the `xcr-console` Receive screen so terminal users never need to copy-paste a 2.4 KB post-quantum URI.
  * Scan owned `StealthUtxo`s in `balance_line` alongside `Account` balance, displaying total spendable balance (and auto-claiming or offering one-keystroke claim into spendable state).
  * Accept `address:...` cleanly in `send_payment` (with a clear public-transfer notice) or resolve the recipient's published stealth key when available.

### `IFR-02` — Hot-reload `pay_to` reward target & sweep early `node.wallet` rewards
* **Audited gap (`xcr-console-node/src/lifecycle.rs`, `xcr-console-wallet/src/ops.rs`, `xcr-node`):** `node_ops::prepare` reads `pay_to` (`PAY_TO_FILE`) once at process startup, and `create_wallet` leaves `PAY_TO_FILE` unset until `pay_this_wallet` is invoked manually. On Launch Night, an operator who starts `xcr-console peer` in Bitcoin Genesis standby first and creates their wallet five minutes later must either restart the node (dropping live peer sessions) or silently mine `100 XCR/epoch` rewards into `node.wallet`.
* **Requirement:**
  * Re-check `PAY_TO_FILE` (`33`-byte public key) on every epoch transition inside `MeshNode` and atomically update the active mining reward key without restarting the node.
  * When `create_wallet` or `restore_wallet` seals a wallet and `PAY_TO_FILE` does not yet exist, write `PAY_TO_FILE` automatically by default.
  * Add a one-action **Sweep node wallet** command in `xcr-console` and `xcr-cli` so any early epochs mined to `node.wallet` transfer cleanly into the user's passphrase-sealed wallet.

### `IFR-03` — Dual-stack IPv6 (`[::]:9501`) & non-blocking zero-seed peer discovery in `xcr-console`
* **Audited gap (`xcr-console-node/src/lifecycle.rs`):** `node_ops::prepare` originally bound IPv4-only `0.0.0.0:9501` (bypassing `xcr-net-socket/src/dual_stack_udp.rs`) and relied on blocking startup resolution. Under Credits' zero-seed architecture, there are zero hardcoded seed IPs or DNS hostnames; startup must never stall on network lookups and must continuously discover peers in the background.
* **Requirement:** Bind dual-stack IPv6/IPv4 UDP (`[::]:9501` with automatic port fallback when running alongside another local service) and run non-blocking background peer discovery (`spawn_nonblocking_peer_discovery_refresh`) combining LAN UDP broadcast, dual-stack BEP-5/BEP-32 sharded BitTorrent Mainline DHT (persisting routers in `dht_routers.bin`), Kademlia DHT, `peers.txt`/`anchors.txt`, and optional operator-supplied `--seed` / `XCR_SEED_PEERS` whenever connected peer count drops below target.

### `IFR-04` — Launch-Night `readiness` pre-flight & dry-run `verify-backup` commands
* **Audited gap (`xcr-console/src/`):** Operators preparing hours before Genesis have no single command to prove their setup end to end or test their written 24-word / `RS(44,36)` recovery card without overwriting their live wallet file.
* **Requirement:**
  * Add `xcr-console readiness` (and matching TUI panel check) reporting: UDP reachability, peer handshake count, local clock drift (`<= 5 s` consensus window), `pay_to` reward target match against `wallet.xcr`, pinned release-authority fingerprint, disk headroom, and Bitcoin Genesis standby status.
  * Add `xcr-console verify-backup` (interactive and CLI dry-run) that decodes a 24-word phrase or damaged `RS(44,36)` metal-plate grid in memory and confirms it derives the exact public key of the sealed wallet on disk—writing zero bytes to disk.

### `IFR-05` — Quorum-root light verification & `@handle.xcr` key-change guard
* **Audited gap (`xcr-wallet/src/node_rpc.rs`, `xcr-wallet/src/names.rs`, `xcr-sdk/src/light_client.rs`):**
  1. `cli_verify_light_balance` verifies `StateInclusionProof` against an uncorroborated `state_root` (`expected_root = None`) fetched from the same RPC server's `GetStatus`.
  2. `validate_handle_resolution_response` checks syntax and non-zero owner on `ResolveHandle`, but an untrusted remote RPC node can substitute its own valid `owner` and `StealthMetaAddress` for `@alice.xcr` unless the reply is anchored to a quorum-signed state root or corroborated across peers.
* **Requirement:**
  * Persist the latest quorum-certified `SealCertificate` / `MobileLightClient` handover root beside the wallet and pass `Some(certified_state_root)` into `cli_verify_light_balance_against_root` whenever talking to a non-loopback RPC endpoint.
  * Commit handle records under an authenticated state proof (or multi-peer quorum check across `--peers` / discovered DHT peers / optional `--seed` peers) and enforce a **trust-on-first-use (`TOFU`) key-change warning** in `LocalHandleBook` whenever a previously paid `@handle.xcr` changes its `stealth_uri`.

### `IFR-06` — Zero-balance sponsored onboarding (`cover-fee`) in `xcr-wallet` & `xcr-console`
* **Audited gap (`xcr-contracts/src/fee_sponsorship.rs`, `xcr-gateway`, `xcr-wallet`):** `fee_sponsorship.rs` (`covered_fee_digest`, `sign_covered_fee`) and `xcr-gateway`'s `/api/cover-fee` endpoint already exist, but `xcr-wallet` and `xcr-console` still require a new user to hold `XCR` before registering an `Account`, claiming a voucher/cash-link, or registering `@name.xcr`.
* **Requirement:** Allow `xcr-wallet` and `xcr-console` to attach an optional sponsor signature (from a local miner node, merchant gateway, or invite link) to first-time `RegisterAccount` and `@handle.xcr` registration requests so a brand-new user can onboard with `0 XCR` balance in under 10 seconds.

### `IFR-07` — Encrypted local activity feed & decrypted stealth memos in `xcr-console`
* **Audited gap (`xcr-console-wallet/src/ops.rs`, `xcr-wallet`):** `xcr-sdk::EncryptedActivityLog` and 64-byte end-to-end encrypted stealth memos are already recorded by `xcr-wallet`, yet `xcr-console` only displays a single `Balance:` line with no recent payment history or incoming memo view.
* **Requirement:** Add a **Recent activity** view in `xcr-console` (and `xcr-console history` CLI subcommand) rendering sanitized timestamps, direction, amounts, `@handle` / short-code labels, and decrypted stealth memos from the wallet's AEAD-sealed activity log.

### `IFR-08` — Turnkey HTTP-402 paid-API reverse proxy in `xcr-gateway`
* **Audited gap (`xcr-gateway`):** `xcr-gateway` already verifies finalized `FastTransfer` receipts and sub-bit payment-channel ticks (`paychan_tick_subbit`), but wrapping an existing REST or AI inference endpoint still requires custom integration code.
* **Requirement:** Add a zero-code CLI mode (`xcr-gateway --proxy-upstream http://127.0.0.1:8000 --price-bits 100`) that returns `HTTP 402 Payment Required` with a machine-readable Credits invoice / channel challenge and forwards requests upstream the instant a valid 1-RTT `FastTransfer` receipt or sub-bit channel tick is presented—giving developers instant, non-custodial machine-to-machine API monetisation on Day 1.

### `IFR-21` — Handle-first onboarding, multi-profile wallet login, owner-signed `@handle` mining policy & device pairing
* **Audited gap (`xcr-console-node/src/layout.rs`, `xcr-console-wallet/src/ops.rs`, `xcr-node`, `xcr-wallet`):**
  1. **Single unnamed `wallet.xcr`:** Only one wallet file can exist per directory; a second user logging onto a shared machine cannot open their wallet without overwriting the first user's file.
  2. **Unsigned `node/pay_to` hijacking:** `PAY_TO_FILE` is an unauthenticated `33`-byte file, so any second user who clicks *Pay this wallet* silently redirects the machine's mining rewards away from the node owner—while sharing a single 24-word seed between roommates or teammates exposes `100%` of funds with zero audit trail.
  3. **Disconnected handle & node setup:** Users want to pick `@name.xcr` + local PIN/passphrase + 24 words once, and thereafter point any node at `@name.xcr` (without copying hex keys or exposing their 24 words on a server or shared machine). Storing an encrypted seed + 6-digit PIN on-chain is forbidden because `10^6` PIN combinations can be brute-forced offline from public ledger state in under a second.
* **Requirement:**
  * **Security invariant:** `@name.xcr -> (Account, PublicKey, StealthMetaAddress)` lives persistently on-chain (`handles.rs`); 24-word spending seeds never touch the network, and local PIN/passphrase unlock enforces local rate-limiting / OS-keychain protection.
  * **Handle-first onboarding + pending auto-claim:** First-time setup collects desired `@name.xcr` + local unlock secret + 24-word backup in one flow, saving `@name.xcr` as *pending auto-claim* at `0 XCR` and registering it on-chain automatically the moment the wallet mines or receives `>= 0.10 XCR` (or immediately via `IFR-06` sponsorship).
  * **Zero-secret "Mine-to-Handle" (`--pay-to @name.xcr`):** Allow `MeshNode` and `xcr-console peer` to accept `@name.xcr` directly as a mining target, resolving `@name.xcr -> owner -> current PublicKey` from local ledger state on every epoch boundary (automatically following `key_rotation`) with zero secret keys or PINs stored on the node.
  * **Named local profiles (`wallets/<handle>.wallet`) + Owner-Signed Reward Policy (`pay_to.policy`):**
    * Support multiple isolated local profiles (`Select profile: @alice.xcr | @bob.xcr | + Add wallet`, keeping legacy `wallet.xcr` working seamlessly) against one shared local node.
    * Bind node reward ownership via a signed `pay_to.policy` created by the initial node owner so guest wallet logins never hijack mining rewards, while supporting an optional **Epoch Reward Split** (e.g. `@alice.xcr 50% / @bob.xcr 50%` rotating epoch-by-epoch into each person's own private wallet, or into a `multisig_accounts` shared household account).
  * **10-second new-device login (`Watch & Mine` + `ML-KEM-768` pairing):** Entering `@name.xcr` alone opens live watch-only balance + mining routing; spending on a second device uses a one-time 6-word `ML-KEM-768` peer-to-peer pairing approval from an existing logged-in device (or issues a revocable, daily-capped device sub-key) so the 24 words remain offline in cold storage.

---

## 2. Freeze before Genesis — V1 wire format & Epoch-0 consensus hardening

Changing packet layouts or Epoch-0 admission rules is effortless before Genesis and requires coordinated `RuleSchedule` activation afterwards. Freezing or scheduling these six items before Mainnet Epoch `0` keeps V1 clean for decades.

### `IFR-09` — Epoch-`0..60` launch-hour cloud-Sybil shield
* **Why before Genesis:** At `t = 0`, accumulated PoNC work history is zero and initial `min_cpu_zero_bits` starts low (`10` bits). An attacker renting a short burst of cloud VMs during Hour 1 must not be able to capture `>= 15 / 21` (`2f + 1`) Epoch-1 committee seats even though `SR-02` enforces a 7-seat rotation cap thereafter.
* **Requirement (`xcr-consensus/src/committee.rs`, `xcr-epoch-kernel/src/epoch.rs`):**
  1. **Equal `1`-seat lottery weight during Epochs `0..60`:** Every distinct miner meeting the epoch share floor receives equal `1`-unit committee-lottery weight during the first hour (while `100 XCR/epoch` mining rewards remain strictly proportional to sealed PoNC work).
  2. **Subnet diversity cap:** Limit committee and peer-directory concentration per `/16` IPv4 block and `/48` IPv6 prefix so one cloud datacentre region cannot monopolise committee seats.
  3. **Calibrated Mainnet Genesis floor:** Raise `NetworkProfile::Mainnet`'s Epoch-0 initial `min_cpu_zero_bits` from `10` bits (~1 ms) to `13–14` bits (~8–16 ms per share) so Hour-1 share floods require genuine sustained CPU work from the very first minute.

### `IFR-10` — 1-RTT direct stealth-output spending (`StealthUtxo -> StealthUtxo`)
* **Why before Genesis:** Mainnet ships with `shielded_pool_deposits: true` enabled at Genesis ([ZK_COMPLIANCE.md](ZK_COMPLIANCE.md) §2–§3), and direct stealth-output spending complements the shielded pool by letting `StealthUtxo` recipients spend stealth outputs directly without first claiming them into a public `Account` at the 60-second epoch seal (eliminating both the 60-second claim delay and public Account linkage).
* **Requirement (`xcr-primitives/src/transactions.rs`, `xcr-node/src/mesh_node/fast_pay.rs`):** Add a fast-path input variant (or `DirectStealthTransfer`) that locks `claim_nullifier` across the 21-seat committee in `~200 ms` (`1` RTT) and emits a fresh recipient `StealthUtxo` (plus optional stealth change output) directly—delivering sub-second, unlinkable Day-1 address privacy using only standard elliptic-curve + `ML-DSA-65` / `ML-KEM-768` primitives.

### `IFR-11` — Bind or trim the `FastTransfer` commitment & 672-byte range proof
* **Why before Genesis ([ZK_COMPLIANCE.md](ZK_COMPLIANCE.md) §2.2):** Every `FastTransfer` currently carries a `32`-byte commitment digest and a `672`-byte `BulletproofRange64` (`~16%` of packet bytes and the majority of fast-path EC verification CPU), while `amount` is already plaintext on the wire and nodes check `amount <= MAX_SUPPLY_BITS` directly without verifying `C - amount·B == gamma·H`.
* **Requirement (`xcr-primitives/src/transactions.rs`, `xcr-state`, `xcr-state-transition`):** Before freezing Wire V1, choose one clean invariant:
  * **Option A (Compact Wire V1 — implemented for public-amount `FastTransfer`):** Make `range_proof` empty/omitted on plaintext-amount `FastTransfer`s (`672 B` saved per tx, `~2×` higher committee fast-path throughput, smaller WAL/archive footprint) and reserve `BulletproofRange64` exclusively for confidential-amount envelopes.
  * **Option B (Cryptographically bound commitment):** Include the commitment opening check `C == amount·B + gamma·H` in `FastTransfer` validation so the range proof is mathematically bound to the debited `amount`.

### `IFR-12` — Mandatory transaction expiry horizon (`expires_epoch`)
* **Why before Genesis:** A signed `FastTransfer` or contract envelope that fails to gather quorum during a transient network split—or is intentionally withheld by a relay or merchant—currently stays valid indefinitely until the sender's `nonce` advances, risking surprise execution hours or days later.
* **Requirement (`xcr-primitives/src/transactions.rs`, `xcr-contracts`):** Add `expires_epoch: EpochId` to V1 signed transaction and contract digests (defaulting in wallets to `current_epoch + 10`, bounded to `<= current_epoch + 1_440`). Nodes and committee signers reject any envelope once `current_epoch > expires_epoch`, giving callers deterministic expiry guarantees.

### `IFR-13` — Multi-recipient batch `FastTransfer` (`1..=8` outputs per hybrid signature)
* **Why before Genesis:** Post-quantum hybrid signatures (`Ed25519 + ML-DSA-65`) are `~3,373 bytes`—roughly `85–90%` of a single payment's wire footprint. Paying 8 contributors, splitting a group tab, or sweeping merchant payouts currently sends 8 separate `~4 KB` transactions (`~32 KB`) across 8 sequential nonces.
* **Requirement (`xcr-primitives/src/transactions.rs`, `xcr-state`, `xcr-state-transition`):** Allow `FastTransfer` (or `BatchFastTransfer`) to carry `1..=8` stealth outputs under **one** `(from, nonce)` lock and **one** `3.4 KB` hybrid signature, charging base fee + a small per-additional-output state fee—cutting multi-payout bandwidth, signature verification CPU, and fees by up to **`7.5×`**.

### `IFR-14` — Stuck-nonce self-cancel (`CancelPendingNonce`) & offline heartbeat batches
* **Why before Genesis:**
  1. If a client disconnects mid-quorum after fewer than `2f + 1` validators locked `(from, nonce)`, the user needs a clean, immediate way to supersede or clear that nonce via the priority safety lane.
  2. Safety Vaults and `inheritance.rs` dead-man switches rely on periodic liveness proofs; owners travelling or hospitalised should never need to bring a cold master seed online just to reset an inactivity timer.
* **Requirement (`xcr-node`, `xcr-contracts/src/inheritance.rs`, `xcr-wallet`):**
  * Support a fee-only self-replacement (`to == from`, `amount == 0`, higher fee) on the same `(from, nonce)` lock when no quorum certificate has been issued.
  * Allow air-gapped wallets to pre-sign a sequence of epoch-gated `HeartbeatPing { account, min_epoch, max_epoch }` envelopes (`valid only if sealed within [min_epoch, max_epoch]`) that a watch-only companion can submit on schedule with zero spending authority.

---

## 3. Launch-week liquidity, everyday commerce & scale multipliers

These six features build directly on contracts and cryptographic primitives already present in `xcr-contracts`, `xcr-sdk` and `xcr-p2p`, turning Credits into a self-sufficient economy from Day 1 without relying on centralized exchanges or custodians.

### `IFR-15` — Automated non-custodial `XCR ↔ BTC (Lightning)` quote responder (`swap-maker`)
* **Foundation already in repo:** `bolt11_swap.rs`, `atomic_swap_offers.rs` (`htlc`), and `trade_keys` already verify BOLT-11 payment hashes and settle atomic hash-timelocked swaps on-chain.
* **Requirement (`xcr-cli`, `xcr-wallet/src/bitcoin_swaps.rs`):** Ship a headless `xcr-cli swap-maker` responder that watches incoming swap RFQ requests, quotes live spreads within operator-configured inventory bounds (`--max-per-swap-xcr`, `--min-spread-bps`), connects to a standard LND / Core Lightning REST/gRPC socket, and completes non-custodial `XCR ↔ Lightning BTC` swaps in `~3–5 seconds`.

### `IFR-16` — Multi-hour adversarial launch & chaos soak (`xcr-testnet`)
* **Foundation already in repo:** `xcr-sim` verifies 1,000-year deterministic control loops (`29.43B` epochs) and `xcr-testnet` spins up multi-node local meshes.
* **Requirement (`xcr-testnet`, CI rehearsal script):** Add an automated multi-process chaos rehearsal (`xcr-testnet-node --chaos-launch-soak`, plus integration suites `chaos_soak.rs`, `deep_chaos_soak.rs`, and `adversarial_launch_soak.rs`) that drives real UDP sockets and WAL stores through: (1) Bitcoin Genesis standby -> Epoch-0 unlock, (2) 25% UDP packet drop / asymmetric peer blackhole, (3) `SIGKILL` mid-seal WAL crash + restart, (4) accelerated checkpoint handover + seal-chain pruning, and (5) staged self-update binary canary swap + automatic rollback—asserting zero quorum deadlocks and bit-exact supply conservation throughout.

### `IFR-17` — Multi-tier constant-product pools (`5 / 30 / 100 bps`) in `BestPriceSwap`
* **Foundation already in repo:** `amm_pools.rs` (`ConstantProductPool`) and `BestPriceSwap` already route deterministically across on-chain pools and orderbook offers at a fixed `30 bps` fee.
* **Requirement (`xcr-contracts/src/amm_pools.rs`, `xcr-node`):** Key pools by `(asset_a, asset_b, fee_tier_bps)` supporting canonical `5 bps` (pegged/stable pairs), `30 bps` (standard pairs), and `100 bps` (thin/volatile pairs) tiers, and update `BestPriceSwap` to split or route across all three tiers automatically for minimal price impact.

### `IFR-18` — Bounded on-chain pull subscriptions (`RecurringMandate`)
* **Foundation already in repo:** `xcr-wallet/src/subscriptions.rs` (`SubscriptionBook`) runs client-pushed recurring payments when the user's wallet is open, and `SR-18` (`hygiene.rs`) establishes refundable storage deposits.
* **Requirement (`xcr-contracts`, `xcr-node`, `xcr-wallet`):** Add an optional on-chain `RecurringMandate { payer, payee, max_amount_per_period, period_epochs, expires_epoch, undo_window_epochs, deposit_bond }` contract so a subscriber's phone can stay powered off for weeks while merchants claim up to `max_amount_per_period` once per period—protected by an optional 24-hour user reversal window and instant 1-RTT `CancelMandate` revocation that refunds `100%` of the storage bond.

### `IFR-19` — Watch-only & treasury audit mode in `xcr-wallet` & `xcr-console`
* **Foundation already in repo:** `xcr-crypto` cleanly separates `Account` public addresses and `StealthKeyPair` viewing keys from `ML-DSA-65` / `Ed25519` spending keys, and `cli_tax_export` exports CSV ledgers.
* **Requirement (`xcr-wallet`, `xcr-console-wallet`):** Support importing a **watch-only descriptor** (`address` + stealth viewing key, zero secret spending material) into `xcr-console` and `xcr-cli` so miners, merchants and cold-vault owners can monitor live `Account` + `StealthUtxo` balances, incoming memos and tax exports on everyday machines while keeping spending seeds air-gapped.

### `IFR-20` — Salted short-ID sketch reconciliation for share & contract gossip
* **Foundation already in repo:** `SR-11` (`xcr-p2p`) already paces gossip fanout and bounds relay memory.
* **Requirement (`xcr-p2p`, `xcr-node`):** Before forwarding `~3.8 KB` post-quantum signed shares or contract envelopes to non-eager mesh peers, exchange compact `64-bit` per-link salted short-ID sketches (`SipHash(link_salt, envelope_id)`) every `250 ms` and transmit full bytes only for missing IDs—reducing steady-state P2P bandwidth by **`75–80%`** at `10,000+` nodes.

---

## 4. Same-day parallel execution plan (post-refactor multi-agent waves)

**Wave A (`IFR-01`..`IFR-08`, `IFR-21`)** was executed across **four parallel subagents** with zero overlapping file edits:

| Agent lane | Assigned items | Exclusive crate / file ownership | Verification |
| :--- | :--- | :--- | :--- |
| **Lane 1 — Node `@handle` Payout, Signed Split Policy & Dual-Stack** | `IFR-02`, `IFR-03`, `IFR-04` (node half), `IFR-21` (`pay_to.policy` & `@handle` routing) | `xcr-node/src/mesh_node/`, `xcr-console-node/src/` | `110 + 15` unit tests passing |
| **Lane 2 — Trustless Remote RPC, Sponsored Onboarding & Pairing** | `IFR-01` (public routing), `IFR-05`, `IFR-06`, `IFR-21` (auto-claim & `ML-KEM-768` pairing) | `xcr-sdk/src/`, `xcr-wallet/src/` | `221 + 99` unit tests passing |
| **Lane 3 — Console Multi-Profile, Handle Onboarding & Wallet Loop** | `IFR-01`, `IFR-02` (sweep), `IFR-04` (`verify-backup`), `IFR-07`, `IFR-21` (profiles & CLI/TUI) | `xcr-console-wallet/src/`, `xcr-console-ui/src/`, `xcr-console/src/` | `20` console unit tests passing |
| **Lane 4 — HTTP-402 Paid-API Reverse Proxy** | `IFR-08` | `xcr-http402/src/`, `xcr-gateway/src/` | `112` gateway workspace tests passing |

Immediately after Wave A landed, **Wave B (`IFR-09`..`IFR-14`)** was executed across **four parallel subagents** (2 in `xcr-protocol`, followed by 2 in `xcr-core` + console CLI wiring):

| Agent lane | Assigned items | Exclusive crate / file ownership | Verification |
| :--- | :--- | :--- | :--- |
| **Wave B1 Lane 1 — Consensus Sybil Shield & Cold Heartbeats** | `IFR-09`, `IFR-14` (protocol layer) | `xcr-consensus`, `xcr-epoch-kernel`, `xcr-contracts`, `xcr-state-transition` | `328` unit tests passing |
| **Wave B1 Lane 2 — Wire V1 Fast-Path Primitives & Codecs** | `IFR-10`..`IFR-14` (wire & digests) | `xcr-primitives`, `signing_digest.rs`, `xcr-wire-protocol` | `76` unit & vector tests passing |
| **Wave B2 Lane 1 — Node Fast-Path Engine & Subnet Cap** | `IFR-09`..`IFR-14` (node execution) | `xcr-node/src/mesh_node/` | `118` node unit tests passing |
| **Wave B2 Lane 2 — Wallet Batch, Direct Stealth & Heartbeat CLI** | `IFR-10`..`IFR-14` (wallet/SDK/console) | `xcr-sdk/src/`, `xcr-wallet/src/`, `xcr-console` | `330` wallet/SDK + live E2E daemon tests passing |

---

## 5. Living implementation tracker

| ID | Requirement | Target crates / modules | Wire impact | Horizon | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`IFR-01`** | Complete `xcr-console` receive short-code (`xcrsid1_`), stealth balance scan/claim & public-address routing | `xcr-console-wallet/src/ops.rs`, `xcr-wallet/src/private_default.rs` | None | **Integrate today** | **Active** |
| **`IFR-02`** | Epoch-boundary hot-reload of `PAY_TO_FILE` / `pay_to.policy`, default first-wallet link & `node.wallet` reward sweep | `xcr-node/src/mesh_node/identity.rs`, `xcr-console-wallet/src/ops.rs` | None | **Integrate today** | **Active** |
| **`IFR-03`** | Dual-stack IPv6 (`[::]:9501`) UDP bind + zero-seed non-blocking peer discovery (`spawn_nonblocking_peer_discovery_refresh`, LAN broadcast, Mainline DHT `dht_routers.bin`, optional `--seed` / `XCR_SEED_PEERS`) | `xcr-console-node/src/lifecycle.rs`, `xcr-node/src/mesh_node/peers.rs` | None | **Integrate today** | **Active** |
| **`IFR-04`** | `xcr-console readiness` pre-flight check & `xcr-console verify-backup` dry-run recovery proof | `xcr-console-node/src/readiness.rs`, `xcr-console-wallet/src/backup_verify.rs` | None | **Integrate today** | **Active** |
| **`IFR-05`** | Monotonic AEAD root pinning (`<wallet>.rootpin`) + `@handle.xcr` peer corroboration & `TOFU` guard (`<wallet>.handlepins`) | `xcr-wallet/src/{node_rpc.rs, handles.rs, transfers.rs}` | None | **Integrate today** | **Active** |
| **`IFR-06`** | Zero-balance sponsored first action (`SponsoredFeeVoucher`) & pending `@handle.xcr` onboarding | `xcr-wallet/src/handle_onboarding.rs`, `xcr-contracts/src/fee_sponsorship.rs` | Uses existing `fee_sponsorship` | **Integrate today** | **Active** |
| **`IFR-07`** | Local AEAD-encrypted activity history & decrypted stealth memo view (`xcr-console history` / `[h]`) | `xcr-console-wallet/src/activity.rs`, `xcr-console/src/{cli.rs, modals.rs}` | None | **Integrate today** | **Active** |
| **`IFR-08`** | Turnkey `--proxy-upstream` HTTP-402 / sub-bit channel reverse proxy in `xcr-gateway` | `xcr-http402/src/reverse_proxy.rs`, `xcr-gateway/src/headless_gateway.rs` | HTTP header only | **Integrate today** | **Active** |
| **`IFR-09`** | Epoch-`0..60` equal-seat lottery weight, `/16` & `/48` subnet caps & `13`-bit Mainnet Genesis floor | `xcr-consensus/src/{committee.rs, rules.rs}`, `xcr-epoch-kernel/src/seal.rs`, `xcr-node/src/mesh_node/peers.rs` | Consensus rule (Genesis) | **Before Genesis** | **Active** |
| **`IFR-10`** | 1-RTT direct `StealthUtxo -> StealthUtxo` fast-path spend (Day-1 unlinkable privacy) | `xcr-primitives/src/transactions.rs`, `xcr-node/src/mesh_node/{fast_pay.rs, payment_guards.rs}`, `xcr-wallet/src/batch_fast_pay.rs` | New V1 `disc_tag = 3` | **Before Genesis** | **Active** |
| **`IFR-11`** | Compact zero-range-proof (`0`-byte `bulletproof_672`) plaintext `FastTransfer` mode ([ZK_COMPLIANCE.md](ZK_COMPLIANCE.md) §2.2) | `xcr-consensus/src/signing_digest.rs`, `xcr-node/src/mesh_node/{fast_pay.rs, payment_verify.rs}`, `xcr-wallet/src/transfers.rs` | `0`-byte proof on existing V1 tag | **Before Genesis** | **Active** |
| **`IFR-12`** | Mandatory `expires_epoch` TTL (`<= 1,440` epochs) on `BatchFastTransfer` & `DirectStealthTransfer` | `xcr-primitives/src/transactions.rs`, `xcr-node/src/mesh_node/{fast_pay.rs, fast_path_coordinator.rs}` | V1 signing digest | **Before Genesis** | **Active** |
| **`IFR-13`** | Multi-recipient `BatchFastTransfer` (`1..=8` outputs under one `3.4 KB` `ML-DSA-65` hybrid signature) | `xcr-primitives/src/transactions.rs`, `xcr-wire-protocol`, `xcr-node/src/mesh_node/fast_pay.rs`, `xcr-wallet/src/batch_fast_pay.rs` | New V1 `disc_tag = 2` | **Before Genesis** | **Active** |
| **`IFR-14`** | Same-nonce `0`-output priority self-cancel (`cli_cancel_pending_nonce`) & `XCRHBS01` watch-only pre-signed `HeartbeatPing` schedule | `xcr-contracts/src/inheritance.rs`, `xcr-state-transition/src/inheritance.rs`, `xcr-wallet/src/{batch_fast_pay.rs, inheritance.rs}` | `disc_tag = 2` (`0` outputs) + existing `ProofOfLife` | **Before Genesis** | **Active** |
| **`IFR-15`** | Headless `xcr-cli swap-maker` responder for 3-second non-custodial `XCR ↔ BTC (Lightning)` swaps | `xcr-cli`, `xcr-wallet/src/bolt11_swaps.rs`, `atomic_swap_offers.rs` | None (uses existing HTLC) | **Launch week** | **Active** |
| **`IFR-16`** | Multi-hour adversarial chaos soak (`xcr-testnet-node --chaos-launch-soak`: Bitcoin standby -> 25% loss -> `SIGKILL` WAL -> handover -> canary) | `xcr-testnet/src/chaos_soak.rs`, `xcr-testnet/tests/{chaos_soak.rs, deep_chaos_soak.rs, adversarial_launch_soak.rs}` | None | **Launch week** | **Active** |
| **`IFR-17`** | Multi-tier constant-product pools (`5 / 30 / 100 bps`) aggregated in `BestPriceSwap` | `xcr-contracts/src/amm_pools.rs`, `xcr-node` | Pool key extension | **Launch week** | **Active** |
| **`IFR-18`** | On-chain bounded pull subscriptions (`RecurringMandate` with refundable bond & undo window) | `xcr-contracts`, `xcr-node`, `xcr-wallet/src/subscriptions.rs`, `xcr-cli` (`mandate-*`) | New contract op | **Launch week** | **Active** |
| **`IFR-19`** | Watch-only & cold-treasury audit descriptors (`xcrwatch1:` / `XCRWCH01`, zero spend keys) | `xcr-contracts/src/watch_uri.rs`, `xcr-wallet/src/watch_only.rs`, `xcr-console-wallet`, `xcr-cli` | Local file only | **Launch week** | **Active** |
| **`IFR-20`** | Salted `64-bit` short-ID sketch reconciliation for PoNC share & contract gossip (`-75..80%` bandwidth) | `xcr-wire-protocol/src/discovery_wire.rs`, `xcr-p2p/src/sketch_reconcile.rs`, `xcr-node` | P2P relay frame | **Launch week** | **Active** |
| **`IFR-21`** | Handle-first onboarding + auto-claim, multi-profile wallet login, owner-signed `@handle` reward/split policy & `ML-KEM-768` device pairing | `xcr-console-node/src/layout.rs`, `xcr-console-wallet/src/{profiles.rs, policy_and_pairing.rs}`, `xcr-node/src/mesh_node/identity.rs`, `xcr-sdk/src/device_pairing.rs` | Local policy + P2P pairing | **Integrate today** | **Active** |
