<p align="center"><img src="../assets/brand/doc-banner.jpg" alt="Credits (XCR) — shield mark over vertical ∀ cryptographic and mathematical streams" width="100%" /></p>

# Credits (`XCR`) code efficiency and quality review

**Version:** 0.5.7 (December 2026) · **Scope:** the Credits ecosystem (`xcr-protocol`, `xcr-core`, `xcr-console`, `xcr-keys`, `xcr-gateway`, `xcr-web-wallet`, `xcr-explorer`, `xcr-evm-swaps`, `xcr-ui`, `xcr-mobile`, `xcr-desktop`, `xcr-websites`)

> [!IMPORTANT]
> **Executive Summary — Performance, Reliability & Code Quality**
> - **Throughput & sync breakthroughs:** Parallel signature/Bulletproof verification, a dedicated UDP receive thread, and ChaCha20-Poly1305 raised 3-node local mesh throughput from ~339 to **800–850 payments/s** with zero stalls, while pinned 48 KB sync pages cut catch-up round trips by ~350× (§4.1–§4.2).
> - **Post-quantum prover & scanner speedups:** Scoped-thread STARK proving (~3× faster, byte-identical), optimized RPO hashing (12.3 µs, 1.9× faster), incremental `NoteTree` caching, and parallel stealth scanning (9× faster on 16 cores) remove wallet and proving bottlenecks while staying quantum-safe (§4.3–§4.7).
> - **Structural hardening & test depth:** All 6 oversized functions were decomposed, standalone `daemon.rs` was retired into the mesh node, wire codecs self-verify via `wire_table!`, and unit tests expanded to 287 in `xcr-node` and 159 in `xcr-wal-store` (§5).

This review covers how fast the code runs, where it slows down as the network grows, and how easy it is to change safely. All measurements come from release builds on one 16-core Windows machine, including a three-node mesh on that machine. A real network over the internet will see longer round trips, so the network figures here are a best case.

Each finding is listed with its status. The measured figures are those recorded at the time of each review or fix; they have not been re-measured since. This document is updated as items are fixed, in the same way as [QUANTUM_READINESS.md](QUANTUM_READINESS.md).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/defensive-rust-hardening-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/defensive-rust-hardening-light.svg" />
    <img src="../assets/diagrams/defensive-rust-hardening-dark.svg" alt="Credits (XCR) Defensive Rust and Code Quality Hardening overview showing panic-free codecs, scoped unsafe boundaries, and parallel verification" width="100%" />
  </picture>
</p>

---

## 1. Summary

| # | Finding | Kind | Status |
| :--- | :--- | :--- | :--- |
| 1 | The standalone daemon let a new account choose its own starting balance | Security bug | Fixed (`dddc0d1`) |
| 2 | A node catching up under load could miss or repeat accounts | Correctness bug | Fixed (`53fe0b2`) |
| 3 | Nodes check signatures and apply changes on one thread | Bottleneck | Fixed (2.5 times the throughput) |
| 4 | Catch-up sync moves 900 bytes per round trip, one request at a time | Bottleneck | Fixed (about 350 times fewer round trips) |
| 5 | Private-pool wallets rebuild the whole note tree and download every note | Bottleneck | Fixed |
| 6 | Stealth scanning decrypts every payment before checking the view tag | Bottleneck | Improved (9 times faster on 16 cores, still quantum-safe; listings paged) |
| 7 | Mining uses every core by default and starves validation | Configuration | Fixed (half the cores by default) |
| 8 | The STARK prover uses one core | Bottleneck | Fixed (about 3 times faster on 16 cores, proofs unchanged) |
| 9 | The RPO hash does more work than it needs to | Efficiency | Fixed (1.9 times faster) |
| 10 | The daemon checks Bulletproofs one at a time and saves each payment to disk separately | Efficiency | Fixed (the daemon is now a one-node mesh) |
| 11 | Payment receipts report a configured latency as if it were measured | Misleading metric | Fixed |
| 12 | The private-pool mesh test is unreliable | Test reliability | Fixed (it found two real bugs: lost gossip and dropped nullifiers) |
| 13 | Very large functions, hand-written wire formats, two node implementations, thin unit tests | Code quality | Fixed (one node; all six large functions split; codecs self-checked; typed payment errors; more tests) |
| 14 | A restarted node issued an epoch's reward early, and lost the endurance pool and waiting fees | Supply bug | Fixed |
| 15 | Catch-up sync accepted missing/EdgeRelay `EpochProof`s and wrote `credit.wal` before checking `state_merkle_root()` | Security bug | Fixed (`0.5.1`, `2d8bafc` — `credit.sync_stage.wal` atomic staging + `last_seal_shares.bin`) |
| 16 | `handle_claim_htlc` did not check `expiry_unix`, and `CreditAtomicSwap.sol` accepted partial fee-on-transfer ERC-20 receipts | Security bug | Fixed (`0.5.1`, `2d8bafc` & `f3bcc40`) |
| 17 | Synced `StoredOrder` with `price == 0` could divide by zero on Bid matching, and uncertified `EpochSeal` lacked an elapsed floor | DoS / consensus | Fixed (`0.5.1`, `2d8bafc`) |
| 18 | Loopback operator RPCs lacked a per-node secret cookie, and HTTP gateway accepted `Transfer-Encoding` / conflicting `Content-Length` | Hardening | Fixed (`0.5.1`, `admin.cookie` with `WithAdminToken`, and `HttpReadOutcome` in `xcr-gateway`) |
| — | The benchmark and attack-audit tools couldn't sign with hybrid keys | Tooling bug | Fixed (`c0ed44b`) |

---

## 2. Measurements

### 2.1 Cryptography (one core)

| Operation | Time |
| :--- | ---: |
| SHA-256 | 333 MB/s |
| Schnorr sign / verify | 17 µs / 66 µs |
| Hybrid Schnorr + ML-DSA-65 sign (with key bundle) / verify | 670 µs / 225 µs |
| Hybrid key generation | 206 µs |
| ML-KEM-768 encapsulate / decapsulate | 67 µs / 79 µs |
| Bulletproof prove / verify | 10.9 ms / 1.84 ms (544 verifies a second) |
| PoNC share | 322 µs |
| RPO permutation | 23 µs (12.3 µs after §4.7) |
| Private-pool spend proof: prove / verify | 1.3 s / 1.4 ms (about three times faster after §4.6 and §4.7) |

### 2.2 Storage

| Operation | Time |
| :--- | ---: |
| Write-ahead log entry, saved to disk (`append`) | 630 µs |
| Write-ahead log entry, buffered (`append_nosync`) | 4.2 µs |
| Compacting or replaying the log, 20,000 accounts | about 27 ms |

The state root is cached, so reading it costs almost nothing.

### 2.3 Throughput and finality

| Setup | Payments a second | Finality |
| :--- | ---: | :--- |
| One standalone daemon | 332 | n/a (the daemon has no mesh) |
| Three-node mesh, 16 mining threads per node | 235 | 16 ms median, 190 ms at the 95th percentile, 1.2 s worst |
| Three-node mesh, one mining thread per node | 339–397 | 15 ms median, 31 ms at the 95th percentile, about 1 s worst |

These are the figures at the time of the review. Under load, each mesh node used about **1.8 of its 16 cores**. Every mesh run ended with identical state roots on every node. After the fixes in §4.1, the same three-node mesh handles **800–850 payments a second** with no stalls.

---

## 3. Bugs

### 3.1 The daemon could create money (fixed in `dddc0d1`)
`RegisterAccount` in the standalone `daemon.rs` module (since removed, §5.3) gave a new account whatever starting balance the wallet requested. `xcr-cli attack-audit` registered an account holding about 9.2 trillion XCR. The mesh node already capped the grant, but the daemon didn't.

**Fix:** one shared rule, `capped_starting_grant`, now used by every registration path (`xcr-state-transition/src/account_ops.rs`). Mainnet accounts start empty, and test networks are capped at 25 XCR. The attack audit passes all five checks.

**Still to consider:** the requested daily spending limit is accepted as sent. It can't create money, but a sensible upper bound would be tidier.

### 3.2 Catch-up sync could give a joiner inconsistent state (fixed in `53fe0b2`)
The source peer rebuilt its catch-up snapshot whenever its state changed. Under load, that meant between almost every page. A joiner asking for "item *k* onwards" then received it from a different snapshot, and could miss or repeat accounts. Each rebuild also copied the whole state on the main loop.

**Fix:** sync messages carry a snapshot id. The source keeps each snapshot pinned while joiners page through it, and a joiner whose snapshot has gone starts again from a new one. A mesh test now joins a node while payments keep finalising. Before the fix it failed 2 of 3 runs; after it, it passed 5 of 5.

### 3.3 The benchmark tools were broken (fixed in `c0ed44b`)
`xcr-cli bench` and `attack-audit` still signed with plain Schnorr keys after accounts moved to hybrid keys, so every payment they sent was rejected. They now sign with the wallet's hybrid key.

### 3.4 A restarted node issued rewards early and lost fees (fixed)
Found while retiring the daemon (§5.3). The write-ahead log doesn't hold the active epoch's seed and committee, the Security Endurance Pool, or the fees waiting for the next payout. After a restart a node therefore:

- had no committee, which the sealing rule treated as permission to seal the current epoch at once, issuing its reward early. A single node could mint an extra epoch's issuance on every restart;
- reset the endurance pool and the waiting fees to zero, so fees users had already paid were lost.

**Fix:** the node saves this state to `epoch_state.bin` (with a checksum, written atomically) right after each log flush, and restores it on startup when it matches the epoch the log resumes in. A peer that syncs from the network still replaces it with the network's state. The restart test now checks that supply is unchanged after a restart, which failed before the fix.

---

## 4. Bottlenecks

### 4.1 Nodes did their expensive work on one thread (fixed)
Only Bulletproof checks ran on worker threads. Payment signature checks ran on the main loop, twice per payment at every node. Profiling the main loop under load found three more costs:

- **Lost packets.** Bursts of 3–14 KB messages overflowed the operating system's socket buffer (64 KB by default on Windows) while the loop was busy. Each loss cost a 500 ms retry, and 4% of payments stalled for between 0.25 and 1.2 seconds.
- **A slow session cipher.** The P2P cipher used a SHA-256 keystream and a separate SHA-256 MAC, running at 73 MB/s. Encrypting a 14 KB finality commit took 190 µs, and every message is encrypted once and decrypted once on each hop.
- **Smaller costs.** Duplicate relayed commits were fully checked before being recognised, and the epoch-state file was written on the main loop.

**Fixes:**
- Signature checks run in the worker pool alongside the Bulletproof. The verified cache records the exact signature bytes, so a repeated request never needs a second check.
- A receive thread drains the socket into a queue as datagrams arrive (`DatagramEndpoint::spawn_receive_thread`). No payment has stalled since.
- The session cipher is now **ChaCha20-Poly1305** (RFC 8439), written in safe Rust and checked against the RFC test vectors. It runs at about 307 MB/s, four times faster, and stays quantum-safe with 256-bit keys. Nodes from before and after the change can't talk to each other, so every node needs the new build.
- Duplicate commits are skipped before their certificate is checked, and the epoch-state file is written on a background thread.

**Result** on three nodes on one machine, with one mining thread each:

| | Before | After |
| :--- | ---: | ---: |
| Payments a second (48 client streams) | 339 (24 streams) | 800–850 |
| Payments stalled over 250 ms | 4% | 0 |
| Client round trip, median and 95th percentile | 19 ms and 42 ms (24 streams) | 50 ms and 81 ms (48 streams) |

**Still on the main loop:** applying each payment, relaying its commit to peers, and signing each batch of votes (about 2.7 ms a batch, mostly sending the replies). Vote checks are already cached, one per validator per batch. ChaCha20, SHA-256, and Keccak-f[1600] now run with runtime-dispatched SIMD via `xcr-crypto-simd` (`install_simd_backend()`, bit-exact verified against `xcr-crypto`'s scalar backend at startup).

### 4.2 Catch-up sync was slow at scale (fixed)
Sync sent at most 900 bytes per reply, and the joiner asked for the next page only after the previous one arrived. A key bundle (about 2 KB) needed a page of its own, so most accounts cost at least one round trip.

**Fix:** each snapshot is split once into pages of up to 48 KB (`paginate_sync_items`), which the transport fragments. The joiner keeps eight pages in flight, applies them strictly in order, and asks again for any page that is more than 300 ms late. Pinned snapshots (§3.2) make this safe: every request for a page gets the same items.

| 10,000 accounts, half with key bundles (10.9 MB) | Before | After |
| :--- | ---: | ---: |
| Pages | 10,001 | 228 |
| Sequential round trips | 10,001 | about 29 |
| Over a 100 ms link | about 17 minutes | about 3 seconds, plus transfer time |

On one machine, where a round trip costs well under a millisecond, both versions catch up 3,000 accounts in about 0.6 s, mostly node start-up.

**A related bug, also fixed:**
- When a joiner synced more than once (for example, after hearing a peer was ahead), the import rewrote its log without reward tallies or contract records while keeping stale copies in memory, causing tallies to double-count in memory and vanish on restart.
- The import now reloads the ledger directly from the freshly written log and imports tallies as the delta from what the joiner already holds.
- The multi-epoch mesh test, which previously failed ~1 in 3 runs after paging made repeat syncs more likely, passed 8 runs in a row.

### 4.3 Private-pool wallets slowed down as the pool grew (fixed)
- **Tree rebuilds:** the wallet's `NoteTree` rebuilt the whole tree for every root and path: 246 ms per call with 10,000 notes, and building one spend made three or more calls.
- **Note downloads:** wallets downloaded every note in the pool on every scan, 24 per request.

**Fixes:**
- `NoteTree` caches its interior nodes and recomputes only the part above newly appended leaves. With 10,000 notes, the first root still costs one full build (261 ms, about 10,000 hashes; §4.7 makes each hash faster). After that, three paths and a root take **15 µs** instead of about a second, and appending a note costs 0.8 ms.
- **Encrypted scan cache (`<wallet>.poolcache`):** Wallets store note commitments and their own notes beside the wallet file so scans only download newly published notes. Because note ownership is private, the file is encrypted with ChaCha20-Poly1305 using a key derived from the incoming viewing key; every scan still checks the rebuilt tree against the node's root and restarts cleanly if they differ.
- Note pages hold up to 64 notes or 96 KB, instead of 24 notes.

The first scan of a large pool still downloads and trial-decrypts every note; §4.4 covers that cost.

### 4.4 Stealth scanning cost a full decryption per payment (improved, staying quantum-safe)
The one-byte view tag was meant to let a wallet skip 255 of every 256 unrelated payments cheaply. Since the move to ML-KEM, though, the tag is derived from the combined secret, so the wallet must decapsulate first (`scan_and_open`). Private-pool notes need a decapsulation too.

**Decision:** a pre-filter from the X25519 half alone would make scanning much cheaper, but a future quantum attacker could then use it to guess which payments go to a known address. We chose to keep scanning fully quantum-safe. Every check still costs one ML-KEM decapsulation, and a view tag on pool notes would save almost nothing, because it could only be checked after that decapsulation.

**Fixes:**
- **Parallel scanning.** `StealthKeypair::scan_and_open_many` checks outputs on every core. The CLI already did this for large batches, and the gateway wallet now does too. Private-pool scans decrypt each page of notes in parallel. On 16 cores, 2,000 stealth outputs take 43 ms instead of 384 ms (21 µs per output instead of 192 µs), with identical results.
- **Only new outputs are scanned.** Wallets already skip stealth outputs they've ruled out, and private-pool wallets now keep a scan cache (§4.3).
- **Every output can be found.** Nodes listed only the first 32 unclaimed stealth outputs, in address order. Once more than 32 were waiting, a payment that sorted later could never be found by its recipient. Listings are now paged, 64 outputs at a time (`GetStealthOutputsAfter`, `fetch_all_stealth_outputs`), and a test checks that 135 waiting outputs are each returned once.

### 4.5 Mining starved validation by default (fixed)
Each node mines on one thread per core by default. With three nodes on one machine, the wallet's proof generation fell from 634 to 158 proofs a second, and mesh throughput fell from about 380 to 235 payments a second.

**Fix:** nodes now mine on half the cores unless told otherwise (`--threads`, or the Eco, Balanced and Max settings in Credits Desktop).

### 4.6 The STARK prover used one core (fixed)
`xcr-stark` had no threading. Timing the prover's phases showed that grinding (the 20-bit proof of work) took over 60% of a spend proof, and the rest was split between extending the trace, evaluating constraints, committing rows, and the DEEP step.

**Fix:**
- A small scoped-thread module (`xcr-stark/src/par.rs`) parallelizes grinding, per-column extensions, row hashing, constraint evaluation, and the DEEP step across all cores.
- Grinding searches fixed blocks and selects the smallest valid nonce, keeping fixed-seed proofs **byte-identical** to the serial prover (verified by digest equality and helper-vs-serial tests).
- On 16 cores, pool proof tests drop from 1.02 s to **0.33 s**, and deposit proofs drop from 71 ms to **25 ms** (phones have fewer cores, so they gain less).

### 4.7 The RPO hash did more work than needed (fixed)
The MDS step reduced modulo the field prime 144 times per round where 12 would do, and the inverse S-box used generic exponentiation.

**Fix:**
- The base-field MDS step accumulates each row in 128 bits and reduces once, and the inverse S-box uses a fixed addition chain of 72 multiplications instead of 97 (the same chain as `miden-crypto`).
- Both optimizations are verified against the generic definitions on 24,000 values (including extremes), and all published RPO test vectors pass.
- A permutation now takes **12.3 µs** (down from 23 µs), and building a 10,000-note tree drops from 261 ms to **121 ms** (~2 ns per field multiplication, near the non-SIMD limit).

### 4.8 Daemon payments were checked and saved one at a time (fixed)
The daemon checked each Bulletproof (1.84 ms) individually, and saved every payment to disk separately (630 µs). The daemon is now a one-node mesh (§5.3), which batches both: on the same machine it handles 392 payments a second, against 332 before.

### 4.9 Large signatures use bandwidth
Hybrid signatures are 3.4–5.4 KB, so votes and payments are much larger than with Schnorr alone. Batched votes already reduce this. It's the main cost of quantum safety, and worth tracking as the network grows.

---

## 5. Code quality

### 5.1 Very large functions (all six split)
Functions this size were hard to review, and changing one branch risked unintended side effects elsewhere. Five were single `match` dispatchers with one arm per request or command, so they were split mechanically into per-arm functions binding the same fields and running the original bodies unchanged.

The mechanical splitter parses Rust strings, raw strings, character literals, and comments so braces inside them are never miscounted; every split compiled cleanly and passed all tests unchanged.

| Function | Before | After (dispatcher) | Largest piece now |
| :--- | ---: | ---: | ---: |
| `xcr-cli` `main` | 2,973 lines | 648 (470 of them argument parsing) | 52 |
| `xcr-desktop` `handle_command` | 1,867 | 454 | 125 |
| `execute_contract_rpc` | 1,636 | dispatcher + 16 handlers | 251 |
| `execute_pools_and_onboarding_rpc` (was `execute_wave11_rpc`) | 1,892 | dispatcher + 15 handlers | 308 |
| `execute_exchange_and_polls_rpc` (was `execute_wave9_rpc`) | 1,543 | dispatcher + 14 handlers | 196 |
| `run_mesh_peer_with_reward_pubkey` (the mesh node's event loop) | 2,678 | 310 (setup only) + a 29-line `NodeState::step` | 200 |

**The mesh event loop** needed one more step first, because it worked on 64 shared local variables (the ledger, sessions, committees, sync state and more):

1. **Node state.**
   - Those 64 local variables became fields of a `NodeState` struct using compiler-inferred types, and the loop body became `NodeState::step` (`self.field` access, top-level `continue` returning from the step, shutdown returning `Flow::Stop`).
   - Inner-loop `continue` statements retain their original meaning; an initial attempt misclassified an inner `while` loop preceded by a comment (caught by the mesh tests), so loops are now matched by keyword rather than pre-brace text.
2. **Sections.** `step` now calls `drain_verified_work`, `flush_log`, `maintenance` (itself five methods: `dial_peers`, `drive_sync`, `mine_and_seal`, `gossip_peers`, `reconcile_and_retry`), `sign_votes`, then one of `on_handshake`, `on_mesh_frame` or `on_client_rpc`.
3. **Handlers.** The peer-message and client-request matches were split as above, into 21 `on_*` and 14 `rpc_*` methods.

The mesh, daemon and pool integration tests pass unchanged.

### 5.2 Wire formats are checked against themselves (improved)
Originally, each message had a separate encoder, decoder and length function, and several earlier fixes were drift between them. Debug builds were first updated to check every encode so every test run verified the codecs, and the codecs were subsequently unified onto `wire_table!` declarative tables while retaining both debug round-trip checks and pinned golden vectors:

- **RPC, P2P and log records:** RPC requests and responses, P2P messages and log records decode what they've just encoded and compare it with the original. Deliberately invalid values, which tests encode to check that they're refused, are skipped.
- **Sync items:** these must report their length exactly, because paging budgets rely on it.

CI runs the tests in debug mode, so it runs these checks too. The whole suite passed with the checks on, so no drift exists today.

### 5.3 Two node implementations (fixed)
`daemon.rs` and `mesh_node.rs` (now `mesh_node.rs` and the `mesh_node/` folder) each handled the RPC requests in their own way, and had already diverged (§3.1). `run_node_daemon` (`xcr-console daemon`) now runs a mesh node with no seed peers and a quorum of one, and `daemon.rs` (about 600 lines) is gone. It passes the attack audit and the daemon tests, and reports measured finality times.

### 5.4 Thin unit tests where the risk is highest (improved)
- **Initial baseline & fix tests:** At the original review, `xcr-node` had 13 unit tests and `xcr-wal-store` had 7. Adding tests for the fixes above raised them to 25 (paged sync, snapshot pinning, gossip retries/duplicates, epoch-state files, tally imports, stealth paging, mining defaults, starting-grant cap) and 8 (catch-up import preserving nullifiers across restarts).
- **Current coverage (`core-0.5.7`):** Unit tests have grown to **287** `#[test]` functions under `crates/xcr-node/src` and **159** under `crates/xcr-wal-store/src` (up from 138 and 67 at `core-0.5.5`).
- **Proofs & codecs:** `xcr-stark` and `xcr-stark-circuits` gained tests for parallel helpers, the incremental note tree, and fast RPO rounds; debug codec checks (§5.2) also round-trip every message sent by the suite. Contract handlers remain mostly covered by end-to-end tests.

### 5.5 An unreliable test, which was finding two real bugs (fixed)
`quantum_safe_pool_across_a_mesh` (`xcr-cli/tests/pq_pool_mesh.rs`) timed out at different steps, and eventually in every run. The test was right: it was catching two real faults.

1. **Lost gossip was never repaired.**
   - Account registrations, contract operations (including ~50 KB / 45-datagram private-pool transactions), and stealth announcements were gossiped once with no acknowledgement; losing any single datagram dropped the entire message.
   - **Fix:** State gossip is now reliable (`GossipOutbox`, `P2pMessage::ReliableGossip`, `GossipAck`): each item carries an ID, receivers acknowledge and deduplicate, and senders retry every 400 ms (up to 6 attempts), re-sealing each attempt so the session cipher's replay window never rejects retransmissions.
2. **Catch-up import dropped spent nullifiers.**
   - Import rewrote the log with each nullifier attached to a payment record, silently omitting leftover nullifiers (e.g., private-pool spends without a payment record) from disk; after a restart, a joiner could accept double spends of those notes.
   - **Fix:** Leftover nullifiers are written in a new `RecordSpentNullifiers` log record, and a storage test verifies that 2,100 nullifiers survive import and restart.

The test now passes 8 runs out of 8, where before the fixes it failed 5 out of 5.

### 5.6 Smaller points
- **Misleading metric (fixed).** Receipts from the standalone daemon reported the committee's configured round-trip estimate as `finality_latency_ms`, a constant 180 ms. Every node is now a mesh node, which measures the real time from request to quorum (3 ms median on one machine). The consensus certificate's estimate is renamed `estimated_latency_ms` so it can't be mistaken for a measurement.
- **Module names (fixed).** `wave9_contracts` and `wave11_contracts` were renamed to `exchange_and_polls` (later split into `exchange/`, `polls.rs` and `deposit_filter.rs` in `xcr-ledger-executor`) and `pools_and_onboarding`, named for what they do.
- **Errors as strings (fixed for payments).** Payment validation now returns a typed `PaymentRejection` enum (duplicate, fee too low, equivocation lock, unknown sender, bad signature, missing key bundle, account error, bad Bulletproof, etc.). Its `Display` preserves the exact receipt text clients expect (pinned by tests), while contract handlers still report rejections in receipt text.
- **`unwrap` and `expect` (fixed where it matters).** All ten node lock calls now recover poisoned locks (`lock_or_recover`) rather than cascading a thread panic across the node. Contract handlers reject requests instead of panicking on arithmetic `unwrap`s over network-supplied amounts (defence in depth; remaining `unwrap`s are on constants or just-checked values).

---

## 6. What's working well

- The mesh node writes the log in batches, and the state root is cached.
- Compaction and replay are fast (about 27 ms with 20,000 accounts).
- Bulletproofs are checked in batches across threads on the mesh.
- Both apps cache their QR codes.
- Every node in every mesh run finished with an identical state root.
- **Scoped `unsafe` isolation:** `xcr-protocol`, `xcr-core`, and `xcr-console` set `unsafe_code = "forbid"` in their root `Cargo.toml` outside `xcr-csprng` (`xcr-protocol`), `xcr-gpu-sys` (`xcr-core`), and `xcr-console-sys` (`xcr-console`), plus scoped `unsafe_code = "deny"` modules in `xcr-core`:
  - `xcr-crypto-simd` (2 architecture modules: `x86_64`, `aarch64`), `xcr-net-socket` (3 dual-stack UDP socket modules), and `xcr-secrets` (1 Windows module: `owner_only::windows_acl`), with iOS and Android shells permitting `unsafe` only in scoped OS-boundary blocks.

---

## 7. What's left

1. SIMD for RPO, if `unsafe` code or a nightly compiler becomes acceptable in `xcr-stark` (§4.7) *(ChaCha20, SHA-256, and Keccak-f[1600] now run via `xcr-crypto-simd`'s bit-exact verified `install_simd_backend()`, §4.1)*.
2. Spread vote signing and commit relays off the main loop, if throughput needs to grow beyond about 850 payments a second on three local nodes (§4.1).
3. **Replace copied Miden RPO test vectors:** Our RPO implementation (`xcr-protocol/crates/proofs/xcr-stark/src/rpo.rs`) is written from scratch, but `xcr-protocol/crates/proofs/xcr-stark/tests/vectors/rpo/` still uses upstream Polygon Miden round constants, MDS matrix, and expected digests (MIT/Apache-2.0). Derive the constants, MDS matrix, and vectors independently from the RPO paper so the copied files and Miden licence text can be dropped.
