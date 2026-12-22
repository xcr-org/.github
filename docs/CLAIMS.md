<p align="center"><img src="../assets/brand/doc-banner.jpg" alt="Credits (XCR) — shield mark over vertical ∀ cryptographic and mathematical streams" width="100%" /></p>

# Credits (`XCR`) — Claims Ledger

This ledger maps every protocol, security, and operational guarantee made across the Credits documentation to its current implementation state and the automated tests that verify it. Serving as **Layer 1** of the verification suite ([TESTING.md](TESTING.md) §1), it is enforced on every `cargo test --workspace` run by `crates/xcr-claims`—ensuring documentation can never promise behaviour that the test suite does not prove.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/verification-pyramid-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/verification-pyramid-light.svg" />
    <img src="../assets/diagrams/verification-pyramid-dark.svg" alt="Credits (XCR) Five-Layer Verification Pyramid showing Layer 1 Claims Ledger tied to Wiring, Network, Attack, and Simulation proofs" width="100%" />
  </picture>
</p>

**Entry Schema & Colour Legend**

| Field | Colour-Coded Values | Meaning |
| :--- | :--- | :--- |
| **`status`** | `🟢 active`<br>`🟡 planned`<br>`🔵 reserved`<br>`🔴 open` | **Active:** implemented and proven by the listed tests.<br>**Planned:** agreed design; not yet built or not yet enabled.<br>**Reserved:** architectural hook kept in place with no scheduled activation.<br>**Open:** known defect or limitation; its stress/attack test is marked ignored until resolved. |
| **`launch`** | `🔶 required`<br>`🔹 not required` | **Required:** blocks Mainnet genesis until the entry reaches `🟢 active`.<br>**Not required:** post-launch or audit-gated activation; does not block genesis. |
| **`proof`** | `⬜ unit`<br>`🟦 wiring`<br>`🟩 network`<br>`🟥 attack`<br>`🟪 simulation` | Minimum test tier required to satisfy the guarantee:<br>`⬜ unit` isolated crate logic · `🟦 wiring` node or consensus kernel · `🟩 network` multi-process live nodes · `🟥 attack` adversarial exploit harness · `🟪 simulation` 1,000-year horizon. |
| **`doc`** | `path \| "anchor"` *(optional `\| "status"`)* | Target file path, exact substring identifying the paragraph/row/bullet making the promise, and (where applicable) the status wording that passage must carry. |
| **`test`** | `path::function_name` | Automated test proving the guarantee; each referenced test carries the entry's identifier in its preceding comment. |
| **`note`** | *Free text* | Design context, activation gates, audit references, or edge constraints. |

**CI Enforcement Rules (`crates/xcr-claims`)**

The workspace check fails automatically if any of the following hold:
- A `🟢 active` entry lacks tests, or lacks a test meeting its required `proof` tier.
- A referenced test function is missing, marked `#[ignore]`, or omits the entry identifier in its doc/comment header.
- Any source test or documentation file cites an identifier absent from this ledger.
- A target document's prose or status wording diverges from the ledger's `doc` specification.

Consequently, changing a guarantee's status requires an atomic commit updating this ledger, the corresponding documentation wording, and (when promoting to `🟢 active`) the passing tests. Run `cargo run -p xcr-claims -- check` to verify the ledger, or `cargo run -p xcr-claims -- report --require-launch` (or `report`) at any time to print the Mainnet launch-readiness summary and fail on any launch blocker.

---

# Workspace

## CLAIM-INV-01: The money supply fits inside 12-decimal `Amount(u128)` (`1 XCR = 10^12 bits`) integer amounts for millennia, conserving value to the exact bit across issuance, fees, burns, and the Security Endurance Pool

- status: 🟢 active
- launch: 🔶 required
- proof: 🟪 simulation
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **Fixed-point monetary supply (`Amount(u128)`)** |"
- test: crates/xcr-sim/tests/money.rs::a_thousand_years_of_money_is_conserved_and_never_overflows
- note: Monetary amounts use 12-decimal fixed-point `Amount(u128)` (`BITS_PER_CREDIT = 1_000_000_000_000`, `1 bit = 10^-12 XCR`), giving over 340 trillion XCR of headroom with exact checked integer arithmetic across issuance, fees, burns, and the Security Endurance Pool.

## CLAIM-INV-05: Every crate in xcr-core compiles with zero third-party Rust dependencies

- status: 🟢 active
- launch: 🔶 required
- proof: ⬜ unit
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **No external Rust dependencies** |"
- doc: README.md | "compile with **zero external Rust dependencies**"
- doc: docs/SECURITY.md | "**Zero external Rust crates in shipping core workspaces:**"
- test: crates/xcr-claims/tests/workspace.rs::the_workspace_has_no_third_party_crates_and_the_documents_count_it_right

## CLAIM-INV-06: Unsafe Rust is forbidden across the workspace except in the narrowly scoped OS/GPU/SIMD crates (`xcr-gpu-sys`, `xcr-net-socket`, `xcr-crypto-simd`) and the single Windows ACL module in `xcr-secrets`

- status: 🟢 active
- launch: 🔶 required
- proof: ⬜ unit
- doc: README.md | "`unsafe` code is forbidden in"
- test: crates/xcr-claims/tests/workspace.rs::only_the_two_operating_system_crates_may_use_unsafe_code

# Mining

## CLAIM-MINE-01: Mobile devices do not mine: every network rejects earn-only shares so rewards accrue strictly to full nodes

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/CONSENSUS_PONC.md | "This class was once for phones"
- doc: docs/WHITEPAPER.md | "Phones do not mine—only nodes do."
- test: crates/xcr-node/src/mesh_node/share_work_tests.rs::no_network_accepts_earn_only_work

## CLAIM-MINE-02: Nodes earn rewards for relaying peer traffic via verified receipts, bounded by anti-collusion limits, square-root diminishing returns, and a self-adjusting relay share capped at 50%

- status: 🟢 active
- launch: 🔶 required
- proof: 🟩 network
- doc: docs/CONSENSUS_PONC.md | "- **Status:** active in the node and protocol" | "active"
- doc: docs/WHITEPAPER.md | "**Forwarding traffic (" | "active"
- test: crates/xcr-testnet/tests/network.rs::relay_nodes_earn_verified_forwarding_rewards_within_thermostat_bounds
- test: crates/xcr-testnet/tests/attacks.rs::forged_and_colluding_relay_receipts_and_throttling_cannot_steal_rewards
- test: crates/xcr-sim/tests/forwarding_pay.rs::a_thousand_years_of_forwarding_rewards_conserves_supply_and_resists_throttling
- test: crates/xcr-node/src/mesh_node/relay_rewards.rs::relay_book_rejects_forged_self_and_sybil_bundles_and_accepts_genuine
- test: crates/xcr-node/src/mesh_node/relay_rewards.rs::relay_book_caps_outbound_acks_and_computes_median_confirm_ms
- test: crates/xcr-wal-store/src/tests.rs::work_rate_and_forwarding_phi_survive_compaction_reopen_and_snapshot_import
- note: Specified in CONSENSUS_PONC.md §2.3 and UPGRADES.md §5 item 4. Fully wired end-to-end across `xcr-ponc`, `xcr-epoch-kernel`, `xcr-state`, `xcr-wire-protocol`, and `xcr-node` (`RelayBook`, `SignedRelayReceipt`, `ForwardingPhi` WAL persistence, two-pool settlement) and verified by multi-process network tests, adversarial forgery/collusion/throttling tests, and 1,000-year economic simulations. Governed by `ProtocolRules::edge_relay_rewards` (`true` from Mainnet genesis under the permanently frozen protocol rules; see CLAIM-GEN-01).

## CLAIM-MINE-03: OpenCL GPU drivers execute inside an isolated worker process rather than the node; a worker crash, hang, or invalid nonce never halts the node or credits unverified CPU work

- status: 🟢 active
- launch: 🔹 not required
- proof: 🟦 wiring
- doc: docs/CONSENSUS_PONC.md | "**Process isolation for OpenCL:**"
- test: crates/xcr-node/src/mesh_node/gpu_prover.rs::a_gpu_worker_that_crashes_is_stopped_restarted_after_a_pause_then_given_up
- test: crates/xcr-node/src/mesh_node/gpu_prover.rs::a_gpu_worker_that_hangs_or_answers_nonsense_is_stopped
- test: crates/xcr-node/src/mesh_node/gpu_prover.rs::a_nonce_from_the_gpu_earns_only_if_the_cpu_finds_the_work_in_it

# Privacy

## CLAIM-PRIV-01: Standard payments are private by default from Mainnet genesis—hiding sender, recipient, and amount while permitting user-controlled disclosure via viewing keys and receipts

- status: 🟢 active
- launch: 🔶 required
- proof: 🟩 network
- doc: docs/ZK_COMPLIANCE.md | "**Private by default"
- test: crates/xcr-testnet/tests/network.rs::an_ordinary_payment_is_private_by_default_and_final_in_one_round_trip
- test: crates/xcr-wallet/src/private_default.rs::payments_are_private_by_default_once_the_pool_opens
- note: Private-by-default routing is active from Mainnet genesis under the permanently frozen protocol rules (`ProtocolRules::shielded_pool_deposits: true`). Relies on the shielded fast path in CLAIM-PRIV-10 and CLAIM-PRIV-11.

## CLAIM-PRIV-02: Proofs of Innocence are zero-knowledge: wallets attach a STARK clean-origin proof bound to the spend nullifier and recipients verify it without learning the source note

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/ZK_COMPLIANCE.md | "**Zero-knowledge proof** (`xcr_stark_circuits::CleanOriginProof`)" | "active"
- test: crates/xcr-ledger-executor/src/pq_pool_innocence_attack_tests.rs::a_proof_about_clean_note_a_cannot_vouch_for_a_spend_of_note_b
- test: crates/xcr-ledger-executor/src/pq_pool_innocence_attack_tests.rs::a_proof_of_innocence_cannot_be_replayed_or_reused
- test: crates/xcr-wallet/src/pq_wallet.rs::the_wallet_attaches_the_clean_origin_proof_and_the_recipient_verifies_it
- test: crates/xcr-stark-circuits/tests/association_set_proof.rs::the_recipient_learns_no_leaf_path_or_commitment
- test: crates/xcr-stark-circuits/src/association_set_air.rs::the_proof_is_bound_to_the_spend_nullifier_of_the_proven_note
- note: Each proof binds cryptographically to the shielded-pool spend nullifier of the note it vouches for (ZK_COMPLIANCE.md §4). Verified at the edge by recipients rather than consensus validators; transparent Public Account transfers carry no proof. Direct output-extension of clean sets is not yet built.

## CLAIM-PRIV-03: Proofs of Innocence compose forward: a clean-set publisher admits the outputs of any transfer whose inputs all proved membership against its set, learning nothing beyond public chain data

- status: 🟢 active
- launch: 🔶 required
- proof: 🟥 attack
- doc: docs/ZK_COMPLIANCE.md | "**Carry-forward.**" | "Active"
- test: crates/xcr-ledger-executor/src/pq_pool_innocence_attack_tests.rs::a_publisher_carries_a_proven_payment_forward_to_its_outputs
- test: crates/xcr-ledger-executor/src/pq_pool_innocence_attack_tests.rs::a_publisher_refuses_foreign_partial_replayed_and_duplicated_proofs
- test: crates/xcr-stark-circuits/src/association_set_air.rs::a_clean_leaf_names_a_note_at_its_pool_position
- note: Per ZK_COMPLIANCE.md §4 items 1 and 6, each leaf commits to a note at its exact pool index, H(cm, position); publishers verify proofs against their own published roots, network finality of the spend, and unambiguous output positions without requiring consensus changes.

## CLAIM-PRIV-04: Mainnet shielded-pool deposits are open from genesis under the permanently frozen protocol rules, while any schedule with deposits disabled refuses deposits without blocking spends or withdrawals

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/ZK_COMPLIANCE.md | "**Open on Mainnet from genesis.**"
- test: crates/xcr-consensus/src/rules.rs::shielded_pool_deposits_are_open_at_genesis_and_toggleable_via_schedule
- test: crates/xcr-cli/src/commands/shielded_pool.rs::pool_shield_allows_deposits_on_mainnet_from_genesis
- test: crates/xcr-ledger-executor/src/pq_pool_turnstile_attack_tests.rs::a_deposit_before_the_pool_opens_is_refused_but_spends_and_withdrawals_are_not
- note: Governed by `ProtocolRules::shielded_pool_deposits` (`true` from Mainnet genesis under the permanently frozen protocol rules, as well as on testnet and local devnets). Inside `xcr_state_transition::pq_pool::transact_decoded` and the fast path (`crates/xcr-node/src/mesh_node/pool_spend_attack_tests.rs::a_deposit_cannot_enter_the_pool_through_the_fast_path`), any test or custom rule with `shielded_pool_deposits: false` still refuses deposits while never gating spends, withdrawals, or stealth addresses.

## CLAIM-PRIV-05: The shielded-pool turnstile invariant holds on every node: aggregate pool balance is tracked in the state root, uncovered withdrawals are rejected regardless of proof validity, and value is conserved to the bit across restarts

- status: 🟢 active
- launch: 🔶 required
- proof: 🟥 attack
- doc: docs/ZK_COMPLIANCE.md | "**Turnstile.** The pool's public balance limits every withdrawal"
- test: crates/xcr-ledger-executor/src/pq_pool_turnstile_attack_tests.rs::a_withdrawal_the_pool_cannot_cover_is_refused_by_every_node
- test: crates/xcr-ledger-executor/src/pq_pool_turnstile_attack_tests.rs::pool_operations_conserve_money_and_the_pool_total_survives_restart
- note: State validation (`crates/ledger/xcr-state/src/pq_pool_check.rs`, error E18) rejects value-inflating pool records on both live append and WAL replay (`crates/xcr-wal-store/src/tests.rs::shielded_pool_records_that_create_money_are_refused_on_append_and_replay`). Catching-up nodes accept pool totals exclusively inside certified state roots.

## CLAIM-PRIV-10: Shielded-pool spends reach finality in one round trip once the committee certifies their nullifiers, and the subsequent epoch seal applies every certified spend even if omitted by the seal proposer

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/CONSENSUS_PONC.md | "**Status: active** in the node, under `fast_pool_spends`"
- doc: docs/ZK_COMPLIANCE.md | "**Fast confirmation (active).**"
- test: crates/xcr-node/src/mesh_node/pool_spend_tests.rs::a_certified_pool_spend_is_final_and_the_seal_applies_it
- test: crates/xcr-node/src/mesh_node/pool_spend_tests.rs::a_conflicting_second_spend_is_refused
- test: crates/xcr-node/src/mesh_node/pool_spend_tests.rs::a_seal_that_omits_a_certified_spend_is_refused_and_the_spend_still_applies

## CLAIM-PRIV-11: No shielded note can be double-spent via the fast path: split-committee race attempts settle at most once, stale Merkle roots are rejected, and certificates cannot replay across networks or genesis hashes

- status: 🟢 active
- launch: 🔶 required
- proof: 🟥 attack
- doc: docs/CONSENSUS_PONC.md | "**The conflict rule.**"
- test: crates/xcr-node/src/mesh_node/pool_spend_attack_tests.rs::a_double_spend_raced_across_two_halves_of_a_committee_settles_at_most_once
- test: crates/xcr-node/src/mesh_node/pool_spend_attack_tests.rs::a_spend_against_a_stale_root_is_refused_at_the_vote_and_at_the_seal
- test: crates/xcr-node/src/mesh_node/pool_spend_attack_tests.rs::a_certificate_replayed_on_another_network_or_genesis_proves_nothing
- test: crates/xcr-node/src/mesh_node/pool_spend_attack_tests.rs::a_deposit_cannot_enter_the_pool_through_the_fast_path

## CLAIM-PRIV-12: Viewing-key isolation holds strictly: only the recipient's incoming or full viewing key decrypts private payment details, and unrelated keys reveal nothing

- status: 🟢 active
- launch: 🔶 required
- proof: ⬜ unit
- doc: docs/ZK_COMPLIANCE.md | "**User-controlled disclosure only.**"
- test: crates/xcr-wallet/src/pq_wallet.rs::only_the_recipients_viewing_key_opens_what_a_payment_paid

# Consensus

## CLAIM-CONS-01: Shared multi-party contract state is ordered by a quorum-certified three-round BFT DAG and settled atomically in the epoch seal

- status: 🟢 active
- launch: 🔶 required
- proof: 🟩 network
- doc: docs/CONSENSUS_PONC.md | "**Status: active** in `xcr-consensus` and `xcr-node` under `ProtocolRules::certified_bft_dag_ordering`" | "active"
- test: crates/xcr-testnet/tests/network.rs::bft_dag_orders_shared_contract_state_with_quorum_certificates
- test: crates/xcr-node/src/mesh_node/bft_dag_ordering.rs::bft_dag_enforces_quorum_certs_rejects_equivocation_reordering_omission_and_persists_safety
- note: Wired in `xcr-node` (`BftDagCoordinator`, `dag_votes.bin`, `DagOrderCertificate` `>= 2f+1` quorum certification, `SealReserves.dag_batches`) under `ProtocolRules::certified_bft_dag_ordering` (active from Mainnet and devnet genesis, and Testnet v2). Preserves audit fix XCR-02: every certified DAG wave fixes canonical op order sub-second inside the epoch and executes atomically under the epoch seal's `OpenSeal`, `SealReserves`, and `PaymentGuards`, while honest validators reject any seal omitting or reordering a certified wave.

# Network

Verified across multi-process local networks of live node instances (`crates/xcr-testnet`, [TESTING.md](TESTING.md) §3).

## CLAIM-NET-01: Valid fast-path payments reach unanimous finality across all peers, while underfunded transfers are rejected network-wide

- status: 🟢 active
- launch: 🔶 required
- proof: 🟩 network
- doc: docs/CONSENSUS_PONC.md | "**Never dropped:** a node that cannot apply a final payment yet"
- test: crates/xcr-testnet/tests/network.rs::payments_confirm_across_the_network

## CLAIM-NET-02: Epochs seal sequentially with identical state transitions across all nodes, paying eligible workers and minting zero unauthorised coins

- status: 🟢 active
- launch: 🔶 required
- proof: 🟩 network
- doc: docs/CONSENSUS_PONC.md | "An epoch closes when its **seal** is applied."
- test: crates/xcr-testnet/tests/network.rs::epochs_seal_and_every_miner_is_paid

## CLAIM-NET-03: A crashed node that misses multiple epochs recovers cleanly from disk and synchronises via certified seals to the exact canonical state

- status: 🟢 active
- launch: 🔶 required
- proof: 🟩 network
- doc: docs/CONSENSUS_PONC.md | "A node that falls behind, or joins late, never takes a peer's word"
- test: crates/xcr-testnet/tests/network.rs::a_crashed_node_rejoins_through_catch_up_sync

## CLAIM-NET-04: Network partitions lacking committee quorum halt sealing cleanly without forking, and converge onto a single canonical state once connectivity heals

- status: 🟢 active
- launch: 🔶 required
- proof: 🟩 network
- doc: docs/CONSENSUS_PONC.md | "**There is no fallback.**"
- test: crates/xcr-testnet/tests/network.rs::a_partition_heals_into_one_network

## CLAIM-NET-05: Nodes booting simultaneously at genesis converge deterministically onto a single canonical Epoch 0

- status: 🟢 active
- launch: 🔶 required
- proof: 🟩 network
- doc: docs/CONSENSUS_PONC.md | "**Nodes that start together seal one Epoch 0**"
- doc: docs/SECURITY.md | "**Simultaneous Epoch 0 convergence:**"
- test: crates/xcr-testnet/tests/network.rs::seven_nodes_started_together_agree_on_one_epoch_0
- note: Resolved a December 2026 localnet race where simultaneous seven-node boot left two to four peers stranded on isolated provisional Epoch 0 forks. Epoch 0 now runs its full duration under standard seal verification, and any node holding an uncertified provisional Epoch 0 switches exclusively to a certified chain signed by >1/3 of its own genesis committee. The 20-node simultaneous-boot variant (`twenty_nodes_started_together_agree_on_one_epoch_0`) runs in nightly CI (`.github/workflows/nightly.yml`) due to wall-clock duration.

## CLAIM-NET-06: Loopback operator authentication cookies (`admin.cookie`) enforce strict owner-only file permissions on both Unix and Windows

- status: 🟢 active
- launch: 🔶 required
- proof: ⬜ unit
- doc: docs/SECURITY.md | "**Loopback operator IPC authentication (`admin.cookie`):**"
- test: crates/xcr-secrets/src/admin_cookie.rs::a_new_cookie_is_owner_only_and_leaves_no_temporary_file
- test: crates/xcr-secrets/src/admin_cookie.rs::a_cookie_others_can_read_or_behind_a_link_is_ignored
- test: crates/xcr-secrets/src/admin_cookie.rs::on_windows_the_cookie_has_an_owner_only_list
- note: Enforced on Windows natively via the internally reviewed Win32 ACL module (`owner_only::windows_acl`—the sole `unsafe` module in `xcr-secrets`) rather than shelling out to `icacls`, and verified continuously on the Windows CI runner.

## CLAIM-NET-07: Twenty co-located nodes sustain continuous multi-epoch sealing without quorum timeouts

- status: 🟢 active
- launch: 🔶 required
- proof: 🟩 network
- doc: docs/SECURITY.md | "**Twenty-node multi-epoch verification:**"
- test: crates/xcr-testnet/tests/network.rs::open_weakness_twenty_nodes_keep_sealing
- note: Promoted from an earlier December 2026 open weakness after the multi-node sealing fix landed in `xcr-core`: 20 co-located node processes (3 founders + 17 joiners) seal continuously through epoch 16 and converge on a single agreed state. The twenty-node simultaneous-boot variant (`twenty_nodes_started_together_agree_on_one_epoch_0`) runs on the nightly schedule due to wall-clock duration.

# Attacks

Adversarial exploit regressions executed against live node processes ([TESTING.md](TESTING.md) §4), covering all findings from the December 2026 security review and localnet harness testing.

## CLAIM-ATK-01: Catch-up synchronisation rejects uncertified state snapshots outright, preventing malicious peers from injecting forged ledgers

- status: 🟢 active
- launch: 🔶 required
- proof: 🟥 attack
- doc: docs/CONSENSUS_PONC.md | "A node that falls behind, or joins late, never takes a peer's word"
- test: crates/xcr-testnet/tests/attacks.rs::catch_up_sync_refuses_a_ledger_without_a_seal_certificate

## CLAIM-ATK-02: Unverified source addresses trigger zero cryptographic key-exchange work: nodes enforce stateless return-routability before executing ML-KEM or X25519 handshakes

- status: 🟢 active
- launch: 🔶 required
- proof: 🟥 attack
- doc: docs/SECURITY.md | "**Return-routability before any work**"
- test: crates/xcr-testnet/tests/attacks.rs::spoofed_handshakes_force_no_key_exchange

## CLAIM-ATK-03: Daily free transfers resist Sybil farming: a fee-free send must leave a 1 XCR minimum balance, Accounts open strictly under their own key, and free-transfer signatures expire outside their calendar day

- status: 🟢 active
- launch: 🔶 required
- proof: 🟥 attack
- doc: docs/CONSENSUS_PONC.md | "**Free transfers.** Three transfers a day from an Account pay no fee"
- doc: docs/CONSENSUS_PONC.md | "**Only an Account's own key opens it.**"
- doc: docs/SECURITY.md | "| **Fee-free transfers farmed from empty Accounts** |"
- doc: docs/CONSENSUS_PONC.md | "Free daily transfers must name the exact seal UTC day"
- test: crates/xcr-testnet/tests/attacks.rs::hopping_one_coin_through_new_accounts_earns_no_free_transfers
- test: crates/xcr-node/src/mesh_node/seal_clock_tests.rs::a_free_transfer_runs_only_in_a_seal_of_its_own_day

## CLAIM-ATK-04: A minority partition sealing a rival Epoch 0 cannot pull honest nodes off canonical genesis: provisional Epoch 0 handover requires signatures from >1/3 of the node's own genesis committee

- status: 🟢 active
- launch: 🔶 required
- proof: 🟥 attack
- doc: docs/CONSENSUS_PONC.md | "**The one exception: a provisional Epoch 0**"
- test: crates/xcr-testnet/tests/attacks.rs::a_minority_that_seals_its_own_epoch_0_cannot_pull_honest_nodes_onto_it
- test: crates/xcr-epoch-kernel/src/seal_chain_tests.rs::a_minority_epoch_0_cannot_pull_a_node_off_its_own
- test: crates/xcr-epoch-kernel/src/seal_chain_tests.rs::handover_signatures_of_the_own_committee_back_a_rival_epoch_0

# Wallets

## CLAIM-WAL-01: Wallet keystores carry explicit format versions: legacy formats migrate safely with automatic backups, newer unknown formats fail closed without mutation, and wallet creation never overwrites existing files

- status: 🟢 active
- launch: 🔶 required
- proof: ⬜ unit
- doc: docs/SECURITY.md | "**Immutable wallet file versions & atomic migration:**"
- doc: docs/UPGRADES.md | "**Every wallet file says its format.**"
- test: crates/xcr-sdk/tests/wallet_file_formats.rs::every_wallet_file_version_ever_written_still_opens
- test: crates/xcr-sdk/tests/wallet_file_formats.rs::a_wallet_file_from_a_newer_version_is_refused
- test: crates/xcr-sdk/src/keystore_v6.rs::the_current_wallet_file_format_has_not_changed
- test: crates/xcr-wallet/tests/wallet_file_versions.rs::an_older_wallet_file_is_migrated_with_a_backup_kept_until_the_next_open
- test: crates/xcr-wallet/tests/wallet_file_versions.rs::a_wallet_file_from_a_newer_version_is_never_opened_or_written_over
- test: crates/xcr-wallet/tests/wallet_file_versions.rs::the_plain_wallet_format_has_not_changed
- test: crates/xcr-wallet/tests/wallet_file_versions.rs::making_a_wallet_never_writes_over_an_existing_one
- note: Prevents silent keystore corruption or fund loss across client upgrades or downgrades. Pinned regression fixtures in `crates/xcr-sdk/tests/vectors/wallet_files/` preserve immutable artefacts for every historical format (`XCRSEED1` and `XCRENC01` at `7eba071`, `XCRENC02` at `a7eef5a`, `XCRENC03` at `7cd32aa`, `XCRENC04` at `119e73f`, and `XCRENC05`/`06` at `a7a5d5d`).

# Swaps

## CLAIM-SWAP-01: Client wallets refuse to counter-lock a cross-chain HTLC swap whose timeout margin falls below the chain's safe inclusion gap or whose funding lock lacks finality

- status: 🟢 active
- launch: 🔶 required
- proof: ⬜ unit
- doc: docs/BITCOIN_ETHEREUM_XRP.md | "**Current Enforcement Boundary:**" | "by design"
- test: crates/xcr-wallet/src/swap_schedule.rs::a_counter_lock_below_the_chain_gap_or_without_finality_is_refused

## CLAIM-SWAP-02: Mainnet rejects cross-chain swap offers requiring the Solidity EVM swap contract until its independent external audit completes, while keeping Bitcoin, Litecoin and Lightning script swaps open

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/BITCOIN_ETHEREUM_XRP.md | "**What Mainnet lists:**"
- test: crates/xcr-ledger-executor/src/contracts/tests.rs::mainnet_lists_bitcoin_and_lightning_swaps

# Releases

## CLAIM-REL-01: Nodes verify k-of-n threshold release signatures and follow signed policy rotations from the pinned root, transitioning permanently into keyholder-free Phase 2 (`ReleaseAuthorityPhase::Network`) on ledger handover or 5-year custodian inactivity sunset

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/UPGRADES.md | "**Status:** active in the node updater and in the ledger."
- doc: docs/WHITEPAPER.md | "**Software release handover.** Release keys govern when an update can be offered"
- test: crates/xcr-self-update/src/release_authority_attack_tests.rs::a_release_signed_by_too_few_keyholders_is_refused
- test: crates/xcr-self-update/src/release_authority_attack_tests.rs::a_replacement_policy_chain_is_checked_from_the_pinned_root
- test: crates/xcr-self-update/src/release_authority_attack_tests.rs::keys_send_the_update_and_a_concentrated_window_cannot_veto_it
- test: crates/xcr-self-update/src/release_authority_attack_tests.rs::a_broad_window_installs_only_after_a_real_rebuild_and_the_grace_period
- note: In Phase 1 (`ReleaseAuthorityPhase::Keyholders`), the pinned release keys (or signed replacement chain) decide when an update can be sent; a concentrated or incomplete compute window cannot veto a signed release whose shadow run passed, while a full broad window installs only after 85% compute signalling for a real rebuild and the grace period. Once ledger handover (`CLAIM-REL-02`) or 5-year custodian inactivity (`CUSTODIAN_INACTIVITY_SUNSET_EPOCHS`) triggers permanent keyholder-free Phase 2 (`ReleaseAuthorityPhase::Network`), keyholders retire permanently and installs require a full broad compute window with >= 85% signalling plus grace.

## CLAIM-REL-02: Release-authority handover triggers deterministically from on-chain sealed metrics: ≥10,000 distinct compute authors comprising half of daily work, zero single author >15%, and non-fading fees in every epoch across 30 consecutive days

- status: 🟢 active
- launch: 🔶 required
- proof: 🟥 attack
- doc: docs/UPGRADES.md | "**When it starts.**"
- doc: docs/WHITEPAPER.md | "**Software release handover.** Release keys govern when an update can be offered"
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **3** | Self-updates |"
- test: crates/xcr-state/src/release_handover_attack_tests.rs::one_operator_splitting_its_work_across_many_addresses_is_not_counted
- test: crates/xcr-state/src/release_handover_attack_tests.rs::one_author_above_the_blocking_share_holds_the_keys
- test: crates/xcr-state/src/release_handover_attack_tests.rs::fading_fees_or_an_epoch_without_fees_hold_the_keys
- test: crates/xcr-state/src/release_handover_attack_tests.rs::a_gap_or_a_part_day_starts_the_measurement_again
- test: crates/xcr-state/src/release_handover_attack_tests.rs::the_keys_retire_at_the_end_of_two_windows_of_broad_compute_and_steady_fees
- test: crates/xcr-state/src/release_handover_attack_tests.rs::the_leaves_kept_seal_by_seal_match_a_rebuilt_tree
- test: crates/xcr-state/src/release_handover_attack_tests.rs::the_ledger_records_the_handover_and_a_snapshot_carries_it
- test: crates/xcr-node/src/mesh_node/reward_binding_tests.rs::a_seal_records_its_compute_for_the_release_handover
- test: crates/xcr-self-update/src/release_authority_attack_tests.rs::the_handover_comes_from_the_ledger_even_for_a_node_that_joined_from_a_snapshot
- test: crates/xcr-self-update/src/release_authority_attack_tests.rs::keys_send_the_update_and_a_concentrated_window_cannot_veto_it
- test: crates/xcr-cli/tests/release_authority.rs::a_miner_signals_a_build_with_its_node_key
- note: Replaced earlier off-chain heuristics (autonomous-system counts and external DEX liquidity) with strictly objective on-chain sealed metrics (December 2026). Tracked from genesis on Mainnet and local devnets (`records_release_handover`); disabled on the practice network.

## CLAIM-REL-03: Credits Desktop updates are cryptographically signed per platform and never install silently—applying strictly upon explicit user confirmation

- status: 🟢 active
- launch: 🔶 required
- proof: ⬜ unit
- doc: docs/GETTING_STARTED.md | "it shows **A new update is available.**"
- test: crates/xcr-cli/tests/release_authority.rs::one_manifest_signs_every_platform_and_each_build_verifies_only_as_itself
- note: Unlike headless nodes, Credits Desktop never auto-swaps binaries silently; on launch, when a newer signed manifest is detected, it prompts **A new update is available.** (**Update now** / **Later**, deferring 24 hours). UI prompt logic lives and is tested in `xcr-desktop` (`updater/prompt.rs`), backed by platform-bound manifests signed here.

## CLAIM-REL-04: Node and CLI install scripts fail closed on Mainnet, refusing to install or update any Mainnet binary lacking a verified release signature

- status: 🟢 active
- launch: 🔶 required
- proof: ⬜ unit
- doc: docs/RELEASE_AND_OPERATIONS.md | "**Mainnet fails closed:**"
- doc: README.md | "**A Mainnet updated version is never installed that way:**"
- test: crates/xcr-release/tests/install_scripts.rs::unsigned_mainnet_installs_are_refused

## CLAIM-REL-05: Mainnet node updaters and installers accept releases strictly under a compiled-in pinned hybrid launch key or k-of-n threshold authority, rejecting placeholder or operator-overridden configurations

- status: 🟢 active
- launch: 🔶 required
- proof: ⬜ unit
- doc: docs/RELEASE_AND_OPERATIONS.md | "**Mainnet trusts a pinned launch key until keyholders are added.**"
- test: crates/xcr-release/src/release_authority.rs::mainnet_trusts_a_pinned_launch_key_until_new_keyholders_are_added
- test: crates/xcr-self-update/src/tests.rs::a_mainnet_node_without_a_pinned_launch_key_refuses_every_release
- test: crates/xcr-release/tests/verifier_program.rs::on_mainnet_the_verifier_accepts_a_launch_key_and_refuses_the_placeholder
- note: Compiled `ReleaseAuthority::is_mainnet_ready()` accepts a single pinned hybrid launch key (`04...`, paired with the classical key) until additional keyholders are added as a `k`-of-`n` `HybridMultisig` policy (`05...`), and strictly refuses the all-zero placeholder as well as `XCR_RELEASE_AUTHORITY` operator overrides on Mainnet. Once custodians are compiled or rotated into a `k`-of-`n` policy, a single launch-key signature no longer verifies; any single founder key sunsets hard after 10 years (`FOUNDER_RELEASE_KEY_SUNSET_EPOCHS`). Verified end to end in CI by `scripts/test-install-scripts.sh`.

## CLAIM-REL-06: Desktop installer scripts verify every downloaded binary against the release authority's signed update manifest for that exact tag

- status: 🟢 active
- launch: 🔶 required
- proof: ⬜ unit
- doc: docs/RELEASE_AND_OPERATIONS.md | "**What each check proves.**"
- test: crates/xcr-release/tests/verifier_program.rs::the_verifier_checks_a_desktop_build_against_its_signed_update_manifest
- note: Desktop installer scripts (`scripts/install-desktop.sh`, `.ps1`) live in `xcr-desktop`, where CI exercises `scripts/test-install-desktop.sh` against freshly packaged release artefacts.

## CLAIM-REL-07: Deterministic seed-to-key and address derivation is permanently frozen across client releases and guarded by golden test vectors

- status: 🟢 active
- launch: 🔶 required
- proof: ⬜ unit
- doc: docs/UPGRADES.md | "**Golden vectors guard it.**"
- test: crates/xcr-wallet/tests/frozen_seed_derivation.rs::the_test_phrase_and_the_word_list_are_frozen
- test: crates/xcr-wallet/tests/frozen_seed_derivation.rs::mainnet_keys_and_addresses_are_frozen
- test: crates/xcr-wallet/tests/frozen_seed_derivation.rs::practice_network_keys_and_addresses_are_frozen
- test: crates/xcr-wallet/tests/frozen_seed_derivation.rs::derivation_domain_strings_are_frozen
- note: Any future key scheme must introduce a distinct versioned domain-separation string rather than mutating existing paths. Companion multi-chain derivation vectors across seven external networks are similarly frozen in `xcr-ui` (`crates/xcr-multichain/tests/frozen_seed_derivation.rs`).

## CLAIM-REL-08: Release binaries build reproducibly byte-for-byte, and release signing scripts refuse to sign unless a fault-tolerant quorum of listed builders attest matching hashes (normalising Windows Authenticode headers)

- status: 🟢 active
- launch: 🔶 required
- proof: ⬜ unit
- doc: docs/GOVERNANCE.md | "**Outside review & reproducible builds:**"
- test: crates/xcr-release/tests/reproducible_builds.rs::a_release_passes_only_when_three_listed_builders_reproduced_it
- test: crates/xcr-release/tests/reproducible_builds.rs::builders_who_disagree_stop_the_release
- test: crates/xcr-release/tests/reproducible_builds.rs::a_release_file_that_is_not_the_reproduced_build_is_refused
- test: crates/xcr-release/tests/reproducible_builds.rs::fault_tolerant_builder_quorum_scales_from_solo_launch_and_handles_dissent
- test: crates/xcr-release/tests/reproducible_builds.rs::the_publishing_script_checks_the_builders_before_it_signs
- note: Determinism across independent runners is verified nightly and on every build-affecting commit by `.github/workflows/reproducible.yml` (docs/REPRODUCIBLE_BUILDS.md). Release signing computes the fault-tolerant quorum `K(N) = min(3, (N + 1) / 2)` over `N` builders listed in `contrib/repro/builders/allowed_signers` (`1->1`, `2->1`, `3->2`, `4->2`, `5+->3`, failing closed on `N = 0`), grouping signatures by majority hash, halting on dissent unless explicitly excluded with `--ignore-dissent`, and supporting an explicit, loudly logged `--emergency-single-builder` fallback (never below 1 matching local rebuild).

# Upgrades

## CLAIM-UPG-01: Every node audits staged releases against immutable monetary rules (`--constitution-report`) prior to installation, rejecting violations regardless of signer authority or compute signalling

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/UPGRADES.md | "**What every node checks before it installs a release.**"
- doc: docs/UPGRADES.md | "| Upgrades that can't touch the money (§12)"
- test: crates/xcr-epoch-kernel/src/constitution.rs::a_release_that_changes_the_money_rules_is_refused
- test: crates/xcr-self-update/src/tests.rs::a_binary_that_reports_another_build_than_its_manifest_is_not_staged
- note: Specified in UPGRADES.md §12 (`self_update/safeguards.rs`), executing `--constitution-report` against the staged binary immediately following its self-check.

## CLAIM-UPG-02: Staged releases shadow-verify against the node's live ledger prior to cutover and abort immediately on any state divergence

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/UPGRADES.md | "### 2. Shadow run before switching"
- test: crates/xcr-self-update/src/shadow.rs::a_shadow_passes_on_agreeing_seals_and_is_rejected_on_one_difference
- test: crates/xcr-cli/tests/p2p_self_update_swarm.rs::p2p_merkle_swarm_distributes_multi_chunk_release_and_executes_live_binary_swap_with_zero_cdn
- note: Specified in UPGRADES.md §12. The candidate binary tails the live write-ahead log read-only via `xcr_wal_store::WalFollower` and verifies state checkpoints ahead of each epoch seal before the P2P swarm updater commits the binary swap.

## CLAIM-UPG-04: Nodes automatically roll back to the prior verified binary if epoch sealing or fast-path confirmation latency degrades significantly after an upgrade

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/UPGRADES.md | "### 4. Automatic rollback"
- test: crates/xcr-self-update/src/health.rs::a_clear_slowdown_after_a_switch_rolls_back_and_noise_does_not
- note: Specified in UPGRADES.md §12, distinguishing sustained post-cutover degradation from transient network jitter.

## CLAIM-UPG-05: Every release installation (and, on non-Mainnet schedules, any fixed-epoch bug-fix activation) enforces a mandatory advance notice window with a public countdown

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/UPGRADES.md | "### 5. A notice period with a public countdown"
- test: crates/xcr-self-update/src/notice_tests.rs::no_release_installs_without_its_notice_and_the_countdown_is_public
- test: crates/xcr-epoch-kernel/src/constitution.rs::a_release_that_changes_the_money_rules_is_refused
- note: Specified in UPGRADES.md §12. Under the Frozen Mainnet Protocol Invariant, fixed-epoch activation (`Activation::Fixed`) and Mainnet `RuleSchedule` mutations are forbidden on Mainnet (`check_frozen_mainnet_constitution_report` / `check_frozen_mainnet_release`) and apply only to non-Mainnet schedules, while Mainnet node-binary release installations still enforce the mandatory shadow-run notice window and public countdown.

## CLAIM-UPG-06: Consensus runtime and WAL startup checks strictly enforce the emission schedule, rejecting any over-issuance seal, duplicate epoch payout, or above-schedule Mainnet ledger

- status: 🟢 active
- launch: 🔶 required
- proof: ⬜ unit
- doc: docs/UPGRADES.md | "**Every node guards the money while it runs.**"
- test: crates/xcr-epoch-kernel/src/money.rs::a_settlement_never_mints_more_than_the_schedule_or_twice
- test: crates/xcr-epoch-kernel/src/money.rs::a_restated_ledger_is_held_to_the_schedule
- note: Specified in UPGRADES.md §12; enforced live inside `mesh_node/seal_apply.rs` prior to epoch settlement and inside `mesh_node/startup.rs` upon opening the WAL.

# Long-horizon safeguards

Tracks each of the 27 century-scale protocol risks documented in [LONG_TERM_SUSTAINABILITY.md](LONG_TERM_SUSTAINABILITY.md) §2 alongside crash-consistent WAL integrity ([SECURITY.md](SECURITY.md)).

## CLAIM-SAFE-01: Minimum share difficulty adapts dynamically from each preceding epoch seal and decays smoothly during quiet periods, preventing stalls under sudden hash-rate surges or drops

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **1** | PoNC scaling |"
- test: crates/xcr-node/src/mesh_node/share_work_tests.rs::stateless_q8_difficulty_scaling

## CLAIM-SAFE-02: Spent nullifiers and long-dormant Accounts compress out of active validator RAM into archival commitments

- status: 🟡 planned
- launch: 🔹 not required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **2** | State size |"
- note: Archival compression remains intentionally disabled at genesis while retaining tested foundational data structures for future growth.

## CLAIM-SAFE-03: Any initial single-key fallback sunsets hard after 10 years, interim k-of-n threshold authorities support cryptographic rotation, and 85% compute signalling assumes permanent control at handover

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **3** | Self-updates |"
- test: crates/xcr-self-update/src/release_authority_attack_tests.rs::a_single_founder_key_sunsets_and_the_policy_it_handed_to_outlives_it
- test: crates/xcr-self-update/src/release_authority_attack_tests.rs::a_replacement_policy_chain_is_checked_from_the_pinned_root
- test: crates/xcr-self-update/src/release_authority_attack_tests.rs::keys_send_the_update_and_a_concentrated_window_cannot_veto_it
- note: In addition to ledger handover (CLAIM-REL-02), 5 years of custodian inactivity (`CUSTODIAN_INACTIVITY_SUNSET_EPOCHS` = 2,628,000 epochs) also triggers permanent keyholder-free Phase 2 (`ReleaseAuthorityPhase::Network`) governed strictly by 85% compute signalling.

## CLAIM-SAFE-04a: Accounts can migrate seamlessly to purely hash-based signatures should lattice assumptions behind ML-DSA-65 ever weaken

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **4** | Post-lattice signatures |" | "active"
- doc: docs/GETTING_STARTED.md | "**Key rotation is active from Mainnet genesis.**"
- doc: docs/RELEASE_AND_OPERATIONS.md | "**Key rotation is active from Mainnet genesis.**"
- test: crates/xcr-node/src/key_rotation_tests.rs::an_activated_key_change_hands_the_account_to_the_new_key_in_one_seal
- test: crates/xcr-node/src/key_rotation_tests.rs::escape_signed_only_accounts_take_key_changes_from_the_escape_key_alone
- note: Active from Mainnet genesis under `ProtocolRules::key_rotation = KeyRotationRules::DEPLOYMENT` (permanently frozen protocol rules; paired with CLAIM-SAFE-04b and docs/KEY_ROTATION_PLAN.md).

## CLAIM-SAFE-04b: Key-rotation infrastructure ships in every node—active from Mainnet genesis under `KeyRotationRules::DEPLOYMENT`—ensuring only an account's current key (or registered escape key) is authorised while schedules with key rotation disabled reject rotation requests

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/KEY_ROTATION_PLAN.md | "**Key rotation is active from Mainnet genesis.**"
- test: crates/xcr-consensus/src/rules.rs::key_rotation_is_enabled_on_mainnet_and_signallable_on_devnet
- test: crates/xcr-node/src/key_rotation_tests.rs::every_network_refuses_key_rotation_until_a_signalled_upgrade_switches_it_on
- test: crates/xcr-node/src/key_rotation_tests.rs::an_activated_key_change_hands_the_account_to_the_new_key_in_one_seal
- test: crates/xcr-node/src/key_rotation_tests.rs::escape_signed_only_accounts_take_key_changes_from_the_escape_key_alone
- test: crates/xcr-node/src/key_rotation_tests.rs::multisig_and_archived_accounts_cannot_change_their_key
- test: crates/xcr-node/src/key_rotation_inventory_tests.rs::no_node_handler_matches_an_account_to_a_key_by_hashing_the_key
- test: crates/xcr-wal-store/src/state_tests/key_records.rs::a_key_record_moves_the_account_bundle_and_handles_to_the_new_key_and_travels
- test: crates/xcr-wal-store/src/state_tests/key_records.rs::a_rotated_account_survives_archiving_and_never_returns_to_its_first_key
- test: crates/xcr-cli/tests/key_change_daemon.rs::the_wallet_builds_a_key_change_and_a_devnet_node_refuses_it_until_switched_on

## CLAIM-SAFE-05: Minimum base fees step down dynamically to a single bit (`10^-12 XCR`) under low network utilisation

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **5** | Fee floor |" | "active"
- test: crates/xcr-node/src/mesh_node/fee_floor_wiring_tests.rs::elastic_fee_rooms_drop_to_one_bit_accept_rollover_and_isolate_congestion
- note: Genesis starts at `min_base_fee_bits = 10_000_000` (`0.00001 XCR` at 12-decimal `BITS_PER_CREDIT = 10^12`) per CLAIM-GEN-03; under `ProtocolRules::elastic_fee_rooms` (active from Mainnet genesis and Testnet v2), all three lanes (`fast_pay`, `contract_seal`, `shielded_pool`) step down dynamically to `1 bit` (`10^-12 XCR`) across quiet epochs (including epoch-rollover re-votes and `GetFeeMarket` RPC visibility) and step back up independently under congestion.

## CLAIM-SAFE-06: Long-term purchasing-power references anchor to verified PoNC compute cost rather than sovereign fiat currencies

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **6** | Price references |" | "active"
- test: crates/xcr-node/src/mesh_node/work_credit_tests.rs::work_per_credit_ema_updates_on_real_seals_persists_and_bounds_volatility
- test: crates/xcr-wal-store/src/tests.rs::work_rate_and_forwarding_phi_survive_compaction_reopen_and_snapshot_import
- note: Wired into `seal_outcome_with_context`, `WalRecord::SetWorkRate` (tag 65), `LedgerState::state_merkle_root()` (`XCR.STATE.WORK_RATE.V1`), compaction/snapshot sync, and `GetWorkCreditRate` RPC under `ProtocolRules::records_work_rate` (active from Mainnet and devnet genesis, and Testnet v2).

## CLAIM-SAFE-07: Nodes peer natively over IPv6 and bridge seamlessly across dual-stack IPv4/IPv6 topologies

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **7** | Networking |" | "active"
- test: crates/xcr-node/tests/ipv6_peers.rs::nodes_peer_over_ipv6_and_dial_no_unreachable_address
- test: crates/xcr-node/tests/ipv6_peers.rs::dual_stack_bridge_connects_ipv4_only_and_ipv6_only_peers
- test: crates/xcr-p2p/src/transport/fragments.rs::canonical_peer_addr_and_can_dial_refuse_unspecified_and_multicast
- test: crates/xcr-p2p/src/transport/tests.rs::an_endpoint_dials_only_unicast_addresses_of_its_family
- note: Verified with live IPv6-only (`[::1]`), IPv4-only (`127.0.0.1`), and dual-stack bridge (`[::]`) nodes confirming canonical address tracking, strict socket-family dial gating (`can_dial_mode`), and cross-family state-root convergence.

## CLAIM-SAFE-07b: Nodes support censorship-resistant overlay transports, packet radio meshes, and delay-tolerant bundle links

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **7** | Networking |" | "active"
- test: crates/xcr-node/tests/alt_transports.rs::overlay_pubkey_locator_announcement_and_payload_delivery
- test: crates/xcr-node/tests/alt_transports.rs::kiss_framed_lora_and_ble_multi_fragment_delivery_and_tamper_rejection
- test: crates/xcr-node/tests/alt_transports.rs::dtn_store_and_forward_locality_bridge_survives_restart_and_blocks_replay_and_inflation
- note: Wired in `xcr-p2p` (`OverlayBridgeDriver`, KISS-framed `PacketRadioKissDriver` for LoRa/BLE with MAC-authenticated fragmentation, persistent `DtnBundleSpoolDriver`) and `xcr-node` (`AltTransportManager`, `AnnounceTransportLocators` P2P tag 68, `GetTransportLocators` / `SubmitLocalityBridgeCommit` / `GetLocalityBridgeStatus` RPCs, and restart-durable `dtn_bridge_nullifiers.bin`).

## CLAIM-SAFE-08: Custodial proof-of-reserves attestations use curve-free, post-quantum STARKs binding individual customer balances to total liabilities

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **8** | Proof of reserves |" | "active"
- test: crates/xcr-ledger-executor/tests/pq_reserves_wiring.rs::pure_pq_stark_proof_of_reserves_verifies_against_live_ledger_and_rejects_forgeries
- note: `xcr-sdk::reserves`, `xcr-wallet`, and `xcr-cli` now emit and verify curve-free PQ V3 `xcrreserves1_` reports (`PqSolvencyProof`) and V2 `xcrreserve1_` entries carrying `PqCustomerSumSibling` Merkle-sum paths, removing Curve25519 Pedersen commitments and Bulletproofs and rejecting legacy curve reports.

## CLAIM-SAFE-09a: Nodes prune spent stealth announcements and encrypted memos automatically on startup

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **9** | Namespaces |" | "active"
- test: crates/xcr-node/src/mesh_node/stealth_page_tests.rs::start_up_drops_announcements_and_memos_of_claimed_stealth_outputs

## CLAIM-SAFE-09b: Registered `@name.xcr` handles remain permanently bound while funded or active, recycling only when a wallet sits completely empty with zero signed activity for five years plus a grace window

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **9** | Namespaces |" | "Active"
- test: crates/xcr-ledger-executor/src/exchange/handle_expiry_tests.rs::a_funded_dormant_wallet_keeps_its_handle_and_an_empty_one_frees_it_after_five_years_and_grace
- test: crates/xcr-ledger-executor/src/exchange/handle_expiry_tests.rs::an_empty_wallet_with_recent_signed_activity_keeps_its_handle
- test: crates/xcr-ledger-executor/src/exchange/handle_expiry_tests.rs::an_owner_can_release_its_handle_and_nobody_else_can
- note: Also supports explicit owner release (`ReleaseHandle`), while `owner_since_epoch` in lookup responses enables clients to warn users when a handle recently changed hands. Active from genesis on Mainnet and from `PRACTICE_RULES_V2_EPOCH` (rule version 2) on testnet.

## CLAIM-SAFE-10: Each epoch seal advances consensus time monotonically by at least 1 second and at most 3 epoch intervals

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **10** | Timekeeping |" | "active"
- test: crates/xcr-node/src/mesh_node/seal_agreement/tests.rs::consensus_time_moves_at_least_a_second_and_at_most_three_epochs_per_seal
- note: Controlled by `seal_time_cap` (`SEAL_TIME_CAP_EPOCHS = 3`): active from genesis on Mainnet and devnets, and from `PRACTICE_RULES_V2_EPOCH` on testnet, allowing consensus clocks to catch up smoothly after network halts without unbounded time jumps (CONSENSUS_PONC.md §4.2.5).

## CLAIM-SAFE-10b: Consensus seal timestamps derive from a compute-weighted median-time-past validator clock

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **10** | Timekeeping |" | "active"
- test: crates/xcr-node/src/mesh_node/seal_agreement/tests.rs::multi_validator_median_seal_clock_resists_outliers_forgeries_and_restarts
- note: Wired across `SealVoteV2` (P2P tag 67), `SealPrecommit` (`XCR.CONSENSUS.SEAL_VOTE.V3`), `SealSafetyState` V3 crash-restart persistence, `SealCertificate::weighted_median_unix`, `ConsensusClock::advance_from_quorum_bounded`, `judge_seal`, and `seal_chain` under `ProtocolRules::median_seal_clock` (active from Mainnet and devnet genesis, and Testnet v2).

## CLAIM-SAFE-11: Outdated node protocol versions decay out of the upgrade-signalling denominator so abandoned miners cannot deadlock governance

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **11** | Governance |"
- test: crates/xcr-epoch-kernel/tests/signal_tally.rs::stale_releases_are_discounted_in_the_signalling_tally_and_recent_ones_are_not

## CLAIM-SAFE-12: Epochs seal strictly under committee quorum, and unresponsive validators rotate out automatically at the next seal

- status: 🟢 active
- launch: 🔶 required
- proof: ⬜ unit
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **12** | Committee liveness |" | "by design"
- test: crates/xcr-consensus/src/seal_bft_tests.rs::survivors_below_quorum_never_seal

## CLAIM-SAFE-13: Off-chain payment channels settle fractional sub-bit (`10^-18 XCR`, `1,000,000` sub-bits per `10^-12 XCR` bit) micro-vouchers deterministically on close

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **13** | Divisibility |"
- test: crates/xcr-ledger-executor/src/contracts/paychan_subbit_tests.rs::sub_bit_close_pays_the_rounded_down_amount_and_returns_the_rest_to_the_payer

## CLAIM-SAFE-14: Ledger state commitments support seamless widening to 384-bit and 512-bit cryptographic digests

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **14** | Digest width |" | "active"
- test: crates/xcr-node/src/mesh_node/state_commitment_tests.rs::wide_state_commitments_widen_256_384_512_without_wal_migration_and_reject_downgrades
- note: Governed by `ProtocolRules::state_commitment_width` (256-bit at genesis per CLAIM-GEN-02; widens seamlessly to full-width `Sha3_384` `V2_384` and `Sha3_512` `V3_512` under `XCR.STORAGE.STATE_ROOT.V4` across `LedgerState::state_commitment`, `SealVoteV2` / `SealCertificate::attests_state_commitment`, `check_certified_snapshot_commitment`, `seal_chain_root.bin`, `XCRSSN02` snapshots, and `GetStateCommitment` RPC with zero WAL migration).

## CLAIM-SAFE-15: Language-independent Reed-Solomon century paper/metal backups reconstruct wallet seeds bit-exactly

- status: 🟢 active
- launch: 🔶 required
- proof: ⬜ unit
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **15** | Archival and seeds |"
- test: crates/xcr-cli/tests/canonical_century_vectors.rs::canonical_century_reimplementation_vectors_are_bit_exact

## CLAIM-SAFE-16: Fee burns automatically redirect into the reward pool whenever circulating supply reaches the one-year fee floor

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **16** | Supply deflation |"
- test: crates/xcr-node/src/mesh_node/supply_line_tests.rs::the_seal_burns_fees_above_the_supply_floor_and_pools_the_burn_below_it
- test: crates/xcr-node/src/mesh_node/supply_line_tests.rs::every_charge_path_leaves_its_whole_fee_for_the_seal_under_a_supply_floor

## CLAIM-SAFE-17: Shielded-pool Merkle trees roll over seamlessly into new note-tree eras upon reaching capacity without stranding prior notes

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **17** | Shielded pool |" | "active"
- test: crates/xcr-ledger-executor/src/pq_pool.rs::a_full_note_tree_starts_a_new_era_whose_notes_are_spendable
- test: crates/xcr-ledger-executor/src/pq_pool.rs::a_spend_claiming_a_later_era_for_an_era_0_root_is_refused
- test: crates/xcr-stark-circuits/tests/pool_tx.rs::the_same_commitment_at_the_same_index_in_two_eras_is_two_notes
- note: Governed by `pool_note_eras` (active from genesis on Mainnet and from `PRACTICE_RULES_V2_EPOCH` on testnet). Nullifiers and clean-origin leaves bind to global coordinates `era * 2^32 + index`, keeping Era 0 bit-identical. Multi-era wallet scanning is tracked separately as planned client work.

## CLAIM-SAFE-17b: Wallets bypass trial decryption on unrelated shielded notes via a lightweight 1-byte view tag

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **17** | Shielded pool |" | "active"
- test: crates/xcr-ledger-executor/src/pq_pool.rs::wallets_bypass_ml_kem_trial_decryption_via_lightweight_view_tag
- note: Implemented in `xcr-stark-circuits` (`SpendingKey::tagged_address`, `NOTE_FLAG_X25519_VIEW_TAG = 0x8000`, `cheap_kex_view_tag`, `IncomingViewingKey::decrypt_with_stats` with `PreparedMlKemDecapsKey`) and wired in `xcr-wallet` (`pq_wallet.rs`), skipping ~255/256 ML-KEM-768 decapsulations while keeping payload encryption 100% ML-KEM-768 keyed and preserving full V1 address/IVK/FVK backward compatibility (`CLAIM-REL-07`).

## CLAIM-SAFE-18: Next-epoch randomness seeds bind to a sequential-delay proof so share withholding cannot bias committee election

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **18** | Seed grinding |"
- test: crates/xcr-epoch-kernel/src/seal.rs::supply_line_sequential_seed_delay_and_bounded_difficulty_verification
- note: Active on Mainnet from genesis and on the practice network from epoch 1,000,000 (`supply_line`): `seal_outcome` derives `next_epoch_seed` through `MAINNET_SEED_VDF_ITERATIONS` (`65,536`) sequential-delay steps on Mainnet (`DEFAULT_SEED_VDF_ITERATIONS` = `4,096` on practice/devnet) bound to the sorted Share-DAG commitment.

## CLAIM-SAFE-19a: Mainnet on-chain inheritance plans support configurable owner inactivity windows of up to 25 years

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **19** | Inheritance |" | "active"
- test: crates/xcr-ledger-executor/src/inheritance/tests.rs::mainnet_legacy_plans_allow_a_25_year_window_and_no_longer

## CLAIM-SAFE-19b: Unclaimed inheritance allocations cascade proportionally to responsive surviving heirs once the claim window closes

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **19** | Inheritance |" | "Active"
- test: crates/xcr-ledger-executor/src/inheritance/estate_cascade_tests.rs::unclaimed_estate_shares_go_to_the_heirs_who_claimed_when_the_window_closes
- test: crates/xcr-ledger-executor/src/inheritance/estate_cascade_tests.rs::shares_stay_where_they_were_paid_when_nobody_claims_or_the_rules_have_no_window
- note: Governed by `heir_claim_window_epochs` (2 years; active from genesis on Mainnet and from `PRACTICE_RULES_V2_EPOCH` on testnet). Applies to native XCR balances; custom tokens and deeds settle in a single pass.

## CLAIM-SAFE-20: Vault withdrawal cancellations and inheritance vetoes accept stateless hybrid post-quantum guardian keys

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **20** | Guardian keys |" | "Active"
- test: crates/xcr-ledger-executor/src/inheritance/stateless_guardian_tests.rs::a_stateless_guardian_key_cancels_a_vault_withdrawal_and_a_wrong_key_or_replay_does_not
- test: crates/xcr-ledger-executor/src/inheritance/stateless_guardian_tests.rs::a_stateless_guardian_key_vetoes_a_legacy_claim_and_a_wrong_key_or_replay_does_not

## CLAIM-SAFE-21: Zero-knowledge proving rewards and committee weight are capped at 30% on Mainnet so CPU miners retain majority control

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **21** | Work balance |"
- test: crates/xcr-epoch-kernel/tests/rules_in_force.rs::mainnet_caps_proving_work_at_thirty_percent_from_genesis
- note: Active from Mainnet genesis alongside `ProtocolRules::recursive_zk_fold_enabled = true` under the permanently frozen protocol rules, bounding `RecursiveZkState` proving rewards and committee weight to 30% (`max_zk_work_share_bps = 3_000`) from Epoch 0.

## CLAIM-SAFE-22: Embedded RAID-6 parity blocks detect and self-heal dual-sector storage bit rot inside the write-ahead log

- status: 🟢 active
- launch: 🔶 required
- proof: ⬜ unit
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **22** | Log bit rot |"
- test: crates/xcr-wal-store/src/wal_raid6_ecc.rs::raid6_wal_parity_scrub_detects_and_heals_dual_sector_ssd_bit_rot

## CLAIM-SAFE-23: Post-quantum public-key bundles of dormant Accounts evict alongside archival state and restore seamlessly upon revival

- status: 🟡 planned
- launch: 🔹 not required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **23** | Key bundles |"
- note: Paired with CLAIM-SAFE-02; state archival remains intentionally disabled at launch while keeping foundational structures tested.

## CLAIM-SAFE-24: The sealed work-per-credit rate steps by at most 1% in one epoch

- status: 🟢 active
- launch: 🔹 not required
- proof: ⬜ unit
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **24** | Work-rate spike |" | "active"
- test: crates/xcr-node/src/mesh_node/work_credit_tests.rs::work_per_credit_ema_updates_on_real_seals_persists_and_bounds_volatility
- note: Wired live alongside CLAIM-SAFE-06 (`WorkPerCreditEma::observe_epoch`, `WalRecord::SetWorkRate`, `ProtocolRules::records_work_rate`), bounding every sealed epoch step to at most `max(1, prev / 100)` (`<= 1%`). The nine-pillar basket and reserve vault remain withdrawn.

## CLAIM-SAFE-25: Stale Account daily spending limits never trap funds—owners can always sweep full balances into their own Safety Vault

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **25** | Daily-limit trap |"
- test: crates/xcr-node/src/mesh_node/stale_limit_rescue_tests.rs::a_stale_daily_limit_sweeps_to_the_owners_own_vault_and_nowhere_else

## CLAIM-SAFE-26: Extended network partitions reconcile deterministically upon healing by merging bounded offline payment allowances

- status: 🟢 active
- launch: 🔶 required
- proof: 🟦 wiring
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **26** | Network partition |" | "active"
- test: crates/xcr-node/src/offline_partition_heal_tests.rs::divergent_offline_allowances_merge_when_the_ledger_applies_them
- note: Ledger-side commutative CRDT merging (`LedgerState::apply_offline_allowance` / `merge_partitioned_allowances`) is active and proven; P2P-level `PartitionModeController` remains library-only.

## CLAIM-SAFE-27: Hybrid signature generation mixes fresh OS entropy with deterministic secret hedging so VM snapshot rollbacks never reuse nonces

- status: 🟢 active
- launch: 🔶 required
- proof: ⬜ unit
- doc: docs/LONG_TERM_SUSTAINABILITY.md | "| **27** | Randomness and VM replay |"
- test: crates/xcr-crypto/tests/hybrid_signatures.rs::hedged_signing_differs_per_call_but_always_verifies

## CLAIM-SAFE-28: Mid-log WAL corruption halts node startup loudly rather than silently truncating subsequent committed records

- status: 🟢 active
- launch: 🔶 required
- proof: ⬜ unit
- doc: docs/SECURITY.md | "| **Power loss or torn WAL writes** |"
- test: crates/xcr-wal-store/src/wal_damage_tests.rs::every_damaged_byte_of_a_middle_record_stops_the_node_and_cuts_nothing
- test: crates/xcr-wal-store/src/wal_damage_tests.rs::cut_wal_at_damage_keeps_a_copy_and_cuts_at_the_damage

# Genesis

## CLAIM-GEN-01: Relay rewards are active from Mainnet genesis

- status: 🟢 active
- launch: 🔶 required
- proof: ⬜ unit
- doc: docs/TESTING.md | "Relay rewards are active from Mainnet genesis" | "by design"
- test: crates/xcr-sim/src/genesis_behavior.rs::relay_rewards_are_active_at_genesis

## CLAIM-GEN-02: The live state commitment at genesis is 256 bits

- status: 🟢 active
- launch: 🔶 required
- proof: ⬜ unit
- doc: docs/TESTING.md | "The live state commitment at genesis is 256 bits" | "by design"
- test: crates/xcr-sim/src/genesis_behavior.rs::the_live_state_commitment_at_genesis_is_256_bits

## CLAIM-GEN-03: The genesis minimum base fee stays above the one-bit floor

- status: 🟢 active
- launch: 🔶 required
- proof: ⬜ unit
- doc: docs/TESTING.md | "The genesis minimum base fee stays above the one-bit floor" | "by design"
- test: crates/xcr-sim/src/genesis_behavior.rs::the_genesis_minimum_base_fee_stays_above_one_bit
