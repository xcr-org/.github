<p align="center"><img src="../assets/brand/doc-banner.jpg" alt="Credits (XCR) — shield mark over vertical ∀ cryptographic and mathematical streams" width="100%" /></p>

# Self-regulation, launch stability and 1,000-year simulations

**Applies to:** `core-0.5.7` / `protocol-0.5.7` · **Last updated:** 6 December 2026 · **Living specification:** update §6 and re-run `crates/xcr-sim/examples/self_regulation.rs` whenever an item below is wired in, tuned or superseded

> [!IMPORTANT]
> **Executive Summary**
>
> Because Credits (`XCR`) has no parameter council, price oracle, or coin-weighted governance, every adaptive rule must derive strictly from on-chain consensus state. This specification documents **21 self-regulating safeguards (`SR-01`–`SR-21`)** verified across **29.43 billion bit-exact simulated epochs** (`56 × 1,000 years`), cutting blackout halts from 8 days to 4 minutes, launch-day quorum stalls by 99.4%, 1,000-year validator RAM by `73.8×` (`111.9 GB → 1.5 GB`), and preserving `93.9%` of live liquidity under century-scale key loss—all without altering whitepaper issuance or the `70 / 15 / 15` fee split.

### Self-Regulation At-a-Glance

| Domain | Before (`v0.5.6` Audit) | Active `0.5.7` (`P5-Full` / `SR-01`–`SR-21`) |
| :--- | :--- | :--- |
| **99.9% Miner Blackout Halt** | `11,547 min` (~8 days) | **`4 min`** (Q8 direct target + consensus silence decay) |
| **Day-1 Launch Quorum Stalls** | `1,087` stalls / 24 h (`1.1%` overlap) | **`6` stalls** (`-99.4%`, `66.8%` mean overlap) |
| **1,000-Year Seal-Chain Storage** | `26.7 TB` (head-of-line Day-1 gap) | **`33.2 GB`** (`803×` smaller; `18.5 GB` with STARK gap proof) |
| **Safety Op Confirmation (Under Flood)** | `1.7%` within 5 min | **`100.0%`** (`SAFETY_SEAL_SLOTS = 64` + fee-density + 3-lane pricing) |
| **1,000-Year Live Liquidity (`0.30%/yr` loss)** | `1.9 M XCR` (`-95.2%` collapse) | **`37.0 M XCR`** (`93.9%` preserved via bounded archival replenishment) |
| **1,000-Year Validator RAM** | `111,873 MB` (`111.9 GB`) | **`1,516 MB`** (`73.8×` reduction via storage bonds + archival) |
| **Simulation Scope** | — | `56 × 525,600,000 = 29.43 billion` bit-exact `u64`/`u128` epochs |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/self-regulation-control-loops-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/self-regulation-control-loops-light.svg" />
    <img src="../assets/diagrams/self-regulation-control-loops-dark.svg" alt="Credits (XCR) four autonomous closed-loop self-regulation controllers: PoNC difficulty and silence decay, 3-cohort committee rotation, 3-lane elastic fee rooms, and supply-line with bounded archival replenishment" width="100%" />
  </picture>
</p>

Credits (`XCR`) has no parameter council, price feed, central-bank committee, or coin-weighted governance ([WHITEPAPER.md](WHITEPAPER.md) §5, [UPGRADES.md](UPGRADES.md) §6). Every number that adapts after launch must come from quantities every node already agrees on when an epoch is sealed: settled fees, sealed Proof of Network Compute (PoNC) shares, consensus timestamps, committee certificates, and ledger state.

This document records:
1. the remaining fixed thresholds and control-loop gaps across consensus, launch liveness, checkpoint handovers, fee rooms, monetary conservation, state size and self-updates;
2. the self-regulating rules designed to close them without adding external inputs or breaking whitepaper issuance (`100 XCR` decaying toward a `5 XCR` tail) or the `70 / 15 / 15` fee split;
3. the deterministic **launch-to-1,000-year (`525,600,000`-epoch)** simulation outcomes across `29.43 billion` bit-exact epochs (`crates/xcr-sim/examples/self_regulation.rs`);
4. three plausible designs that **failed** under 1,000-year simulation and are kept here as regression controls so they are never reintroduced; and
5. a living implementation tracker (§6) recording each rule's active consensus and node modules.

To reproduce every table in this document (zero external dependencies, bit-exact `u64` / `u128` arithmetic, CSV written to `target/sim-self-regulation/millennium_matrix.csv`):

```bash
cargo run --release -p xcr-sim --example self_regulation
```

**Status terms used below** match [LONG_TERM_SUSTAINABILITY.md](LONG_TERM_SUSTAINABILITY.md): **Active** (enforced by the node today), **Library only** (implemented and unit-tested in workspace crates, not yet wired into the node), **Simulated** (verified in `crates/xcr-sim/examples/self_regulation.rs`, awaiting implementation), and **Rejected** (disproven by simulation and excluded).

---

## 1. Internally reviewed fixed thresholds and control-loop gaps (resolved in `0.5.7`)

An internal review of `xcr-protocol` and `xcr-core` identified twelve places where a static constant, stateless reset, or unguarded queue created fragility at launch, under adversarial load, or across centuries (all twelve are now resolved and active under `SR-01`..`SR-13` in §6):

| Area | Current behaviour in code | Failure mode at launch or over 1,000 years |
| :--- | :--- | :--- |
| **PoNC difficulty** (`xcr-epoch-kernel/src/epoch.rs`) | `derive_epoch_difficulty_q8` blends halfway from the fixed `10-bit` floor to the `192`nd share (`floor + (cutoff - floor)/2`), resets to `10 bits` whenever `<= 192` shares seal, and `verify_seal_shares` ignores local silence decay | Admits `427` mean shares (`487` P99) instead of `192` at scale; stalls **`11,547 minutes` (~8 days)** during a `99.9%` miner blackout because decayed shares are rejected by seal verification |
| **Committee rotation** (`xcr-consensus/src/committee.rs`) | 100% of the `21`-seat committee is redrawn independently every 60 seconds from single-epoch miners | Adjacent-epoch overlap averages **`1.1%`** (`0.0%` min), breaching [CONSENSUS_PONC.md](CONSENSUS_PONC.md) §4.2.2's `> 33.3%` overlap requirement in `1,000 / 1,000` steady epochs; transient launch-day desktop churn causes **`1,087` quorum stalls** in 24 hours |
| **Checkpoint handovers** (`xcr-node/src/mesh_node/seal_chain_store.rs`) | `handed_over_up_to()` advances only along an unbroken chain from Epoch `0` (`0 -> 1440 -> 2880`) | If >1/3 of Hour-1 launch tourists leave before the 24-hour handover at Epoch `1,440`, pruning halts at `0` forever: catch-up seal chains grow to **`26.7 GB` in Year 1** and **`26.7 TB` in Year 1,000** |
| **Contract seal queue** (`xcr-node/src/mesh_node/contract_ops.rs`) | `MAX_SEAL_OPS = 256` drains in arrival FIFO order; `MAX_HELD_CONTRACT_OPS = 4,096` evicts index `0` (`remove(0)`) | `1,000` spam ops/min at `10 bits` (`0.15 XCR/hour`) drops 5-minute confirmation of `VaultEmergencyCancel` and `CancelSend` to **`1.7%`** |
| **Static fee floor vs. supply line** (`xcr-consensus/src/rules.rs`, `xcr-primitives/src/fees.rs`) | Pre-elastic static floor (`MIN_BASE_FEE_BITS = 10_000_000` = `0.000010 XCR` at 12-decimal `10^12` precision; legacy 6-decimal audit value `10 bits`) vs. live `LaneFeeMarket` quiet floor `ELASTIC_FEE_FLOOR_BITS = 1_000_000` (`0.000001 XCR`) and `effective_sealed_min_fee_bits() = 1` bit (`10^-12 XCR`); `xcr-protocol` `v0.5.6` also held legacy `supply_floor_bps = 5_000` prior to `supply_line` ([SUPPLY_MANAGEMENT.md](SUPPLY_MANAGEMENT.md)) | At `12,000 tx/min` capacity, a fixed `0.000010 XCR` floor clears at most `0.12 XCR/epoch`: the supply line never engages, worker pay stays stuck at `5.10 XCR/epoch`, and a fixed floor grows prohibitive if `XCR` appreciates over centuries |
| **Archival & key loss** (`xcr-state/src/archival.rs`, `xcr-primitives/src/fees.rs`) | `archive_accounts` is library only; comparing `L = A` against total `S = minted - burned` counts permanently lost keys inside `S`, while `O = min(B, M)` burns all `5 XCR` of tail issuance at the line | Under `100 XCR/ep` demand and `0.30%/yr` permanent key loss, live spendable supply collapses by **`95%`** (`39.4 M -> 1.9 M XCR`) by Year 1,000 |
| **Endurance Pool drip** (`xcr-primitives/src/fees.rs`) | `SecurityEndurancePool` releases `1 / 525,600` per epoch unconditionally | A century-long zero-fee dark age exhausts `99%` of the pool within 4.6 years (`5.00 XCR/ep` by Year 105) |
| **Unbonded state & `.take(32)`** (`tokens.rs`, `orders.rs`, `amm_pools.rs`) | `10-bit` fees create permanent tokens and `1-bit` resting DEX orders with no refundable deposit; `GetTokenBalances` truncates at `.take(32)`; first LP mint burns no `MINIMUM_LIQUIDITY` | `111.9–128.1 GB` unpruned validator RAM over centuries; wallets with `> 32` tokens cannot see newer balances; first-depositor LP share inflation attack remains open |
| **Handle land rush & `1-bit` dust** (`handles.rs`, `handle_expiry.rs`) | All `46,656` 3-character `[a-z0-9]` `@name.xcr` handles cost `1 XCR` on Day 1 (`32%` of Day-1 issuance), and `wallet_holds_xcr` keeps any handle with `1 bit` of dust forever | `100%` of 3-character handles can be squatted in Week 1 and held permanently with `1 bit` (`10^-12 XCR`) |
| **Self-updater liveness** (`health.rs`, `handover.rs`) | A 10-minute stall after binary swap permanently blacklists the release hash locally; post-handover `30-day` grace applies equally to emergency security builds, and `k`-of-`n` custodian keys never sunset if all signers die simultaneously | Correlated network stall triggers mass rollback deadlock; urgent post-handover bugfixes wait 30 days; simultaneous loss of `n - k + 1` custodians bricks release signing permanently |

---

## 2. Consensus, launch-stability and queue controllers

### 2.1 Direct `192`-share Q8 target + consensus-verifiable silence decay

Instead of recomputing difficulty halfway from a hard `10-bit` floor, `derive_epoch_difficulty_q8` and `verify_seal_shares_with_decay` regulate difficulty directly without altering `SealHeader::ENCODED_LEN`:

- **Normal load (`sealed_shares >= 192`):** Target the `192`nd-best sealed CPU share directly (`cutoff_q8 - 0.25 bits`, floored at `rules.min_cpu_zero_bits * 256`).
- **Sparse & bootstrap band (`sealed_shares < 192`):** Step down by at most `-1.0 bit` per sparse epoch above the floor. When `sealed_shares < 16` with prior silence decay below `floor_q8`, preserve the emergency level down to `EMERGENCY_DIFFICULTY_FLOOR_Q8 = 3 bits` so small launch or post-blackout meshes seal without halting.
- **Consensus-verifiable silence decay:** `consensus_silence_intervals(last_seal_time_unix, seal_time_unix, epoch_interval_secs, proposal_round)` proves how many silent intervals elapsed. Both `compute.rs` (while the epoch's Share-DAG is empty) and `verify_seal_shares_with_decay` step `min_difficulty_q8` down by `-1.0 bit` per silent interval (down to `3 bits`) while enforcing a single uniform weight scale across every share in the seal.

| Rule | Scenario | Mean shares | P99 shares | Mean step | Max step | Evicted (`>512`) | Total halt |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Current (`derive_epoch_difficulty_q8`) | Launch ramp (`5 -> 10k` nodes / 24h) | 274.7 | 450 | 0.05 b | 0.42 b | 0.0% | 89 min |
| **Recommended (`SealHeader` Q8 + decay)** | Launch ramp (`5 -> 10k` nodes / 24h) | **174.8** | **228** | **0.03 b** | **0.25 b** | **0.0%** | **4 min** |
| Current (`derive_epoch_difficulty_q8`) | Steady scale (`10,000` laptops) | 427.4 | 487 | 0.05 b | 1.21 b | 0.1% | 0 min |
| **Recommended (`SealHeader` Q8 + decay)** | Steady scale (`10,000` laptops) | **195.6** | **236** | **0.03 b** | **0.81 b** | **0.2%** | **0 min** |
| Current (`derive_epoch_difficulty_q8`) | `99.9%` blackout (`10,000 -> 12` nodes) | 92.1 | 470 | 0.01 b | 1.21 b | 0.3% | **11,547 min** |
| **Recommended (`SealHeader` Q8 + decay)** | `99.9%` blackout (`10,000 -> 12` nodes) | **58.6** | **224** | **0.01 b** | **0.81 b** | **0.5%** | **4 min** |

### 2.2 Staggered 3-cohort committee rotation + warmup streak

[CONSENSUS_PONC.md](CONSENSUS_PONC.md) §4.2.2 notes that safety across epoch boundaries relies on adjacent committees sharing more than one third of their seats.

- **3-cohort retention:** Each epoch retains the `14` newest online incumbents who signed the outgoing certificate and draws `7` fresh seats, enforcing `>= 66.7%` overlap deterministically.
- **PoNC warmup filter:** Fresh seats are drawn from miners with a `2`- or `3`-epoch PoNC streak (falling back to all active miners only if fewer than `21` qualify), filtering out transient launch-day curiosity nodes before they enter quorum:

| Committee election rule | Mean overlap (`2k` miners) | Min overlap | Epochs `<= 33.3%` (`1,000` ep) | Day-1 launch quorum stalls (`1,440` ep) |
| :--- | ---: | ---: | ---: | ---: |
| Current (`100%` redraw, 1-ep eligibility) | 1.1% | 0.0% | 1,000 | 1,087 |
| 3-cohort rotation only (`14` kept + `7` new) | **66.8%** | **66.7%** | **0** | 104 |
| 2-epoch streak filter only (`100%` redraw) | 1.1% | 0.0% | 1,000 | 892 |
| **Combined (3-cohort + 2-epoch streak)** | **66.8%** | **66.7%** | **0** | **51** (`-95.3%`) |
| **Combined (3-cohort + 3-epoch streak)** | **66.8%** | **66.7%** | **0** | **6** (`-99.4%`) |

### 2.3 Segmented gap-tolerant checkpoint handovers

Replacing the monotonic `handed_over_up_to()` cursor in `SealChainStore` with per-interval compaction allows any checkpoint interval `[k·1440, (k+1)·1440]` with a valid `Handover` certificate to prune its `1,439` interior seals independently—even if an earlier interval (such as Launch Day `0 -> 1440`) missed its handover.

Optionally folding any missed interval into a single `xcr-stark` header-chain proof compresses every day to one ~45–52 KB link:

| Catch-up seal-chain compaction rule | Year 1 | Year 10 | Year 100 | Year 1,000 |
| :--- | ---: | ---: | ---: | ---: |
| Current (`handed_over_up_to` stops at Day-1 gap) | 26,690.6 MB | 266,906.2 MB | 2,669,062.5 MB | 26,690,625.0 MB (`26.7 TB`) |
| **Segmented gap-tolerant handovers** | **91.6 MB** | **404.6 MB** | **3,388.1 MB** | **33,223.1 MB** (`803×` smaller) |
| **Segmented + recursive STARK gap proof** | **18.5 MB** | **185.4 MB** | **1,853.5 MB** | **18,535.2 MB** (`1,440×` smaller) |

### 2.4 Safety-lane reservation + fee-density ordering + 3-room pricing

Time-critical protective operations (`VaultEmergencyCancel`, `CancelSend`, `VetoLegacyClaim`, `RotateKey`) protect users against theft within fixed grace windows (`5 minutes` for `CancelSend`, `24 hours` for `SafetyVault`). Three controls eliminate cross-lane denial of service:

- **Dedicated safety slots:** Reserve up to `SAFETY_SEAL_SLOTS = 64` of the `256` `MAX_SEAL_OPS` slots for protective operations (oldest deadline first).
- **Fee-density ordering & eviction:** Sort the remaining `192` slots by fee per byte, evicting the lowest-fee non-safety operations when `held == 4,096`.
- **Three orthogonal fee rooms:** Run independent `DynamicFeeController::new_elastic_1bit_floor()` controllers across fast-path payments, sealed contract ops, and shielded STARK pool spends:

| Contract seal queue rule (`1,000` spam ops/min for 60 min) | Safety ops confirmed `<= 5 min` | Legitimate DEX/contract ops confirmed | Spammer 60-min cost |
| :--- | ---: | ---: | ---: |
| Current (`ContractOps` FIFO + static `10-bit` floor) | 1.7% | 0.9% | 0.15 XCR |
| **Recommended (`16`-slot simulation run; live code uses `SAFETY_SEAL_SLOTS = 64` / `192` + fee-density + room fee)** | **100.0%** | **100.0%** | **13.17 XCR** (then priced out) |

---

## 3. 1,000-year monetary, fee-room and endurance simulations

### 3.1 The two century refinements on top of the supply line

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/fee-split-and-supply-line-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/fee-split-and-supply-line-light.svg" />
    <img src="../assets/diagrams/fee-split-and-supply-line-dark.svg" alt="70/15/15 fee split, Security Endurance Pool drought rationing, and supply line with bounded archival replenishment" width="100%" />
  </picture>
</p>

The network-set supply line ([SUPPLY_MANAGEMENT.md](SUPPLY_MANAGEMENT.md)) holds `L = A` (the 1-year exponential moving sum of settled fees) and tapers the burn above `O = min(B, M)`. Stepping every single minute for `1,000 years` (`525,600,000` epochs per run) with real seal-room capacity, century key loss, and century recessions exposes three interactions and yields two exact refinements (**Policy `P5-Full`**):

1. **Elastic `1-bit..Dynamic` seal rooms are mandatory for the supply line to function.**
   - At a fixed `0.000010 XCR` (`MIN_BASE_FEE_BITS = 10_000_000` bits at 12-decimal `10^12` precision) price across `12,000` tx/epoch (`P0` and `P1`), settled fees can never exceed `0.12 XCR/epoch` (`< 33.33 XCR/epoch`), so the supply line never engages and worker security pay stagnates at `5.10 XCR/epoch` even when users are willing to spend `100–1,000 XCR/epoch`.
   - Activating `LaneFeeMarket` / `DynamicFeeController::new_elastic_1bit_floor()` (`P2`..`P5-Full`) lets fees clear smoothly up to demand while stepping down to the `LaneFeeMarket` quiet floor (`ELASTIC_FEE_FLOOR_BITS = 1_000_000` = `0.000001 XCR`) and `effective_sealed_min_fee_bits() = 1` bit (`10^-12 XCR`) in quiet eras.

2. **Bounded archival replenishment (`unreplenished_archived`).**
   - When 25-year dormant accounts archive into 20-byte stubs (`archive_accounts`), comparing `L` against live non-archived supply $S_{\text{live}} = S - \text{archived}$ is necessary *but not sufficient* (`P4-naive`): `O = min(B, M)` still burns all `5 XCR` of tail issuance at the line (`net_mint = 0`), leaving live circulation to decay by `94.4%` (`39.4 M -> 2.2 M`) under `0.30%/yr` permanent key loss.
   - Tracking `unreplenished_archived` in the ledger (incremented on archival, decremented on relief or revival) and tapering `O` only when both `S_live < L` and `unreplenished_archived > 0`:

   $$\text{relief} = \min\!\left(O,\ \text{unreplenished\textunderscore{}archived},\ \left\lfloor \frac{O \cdot (L - S_{\text{live}})}{L} \right\rfloor\right), \qquad \text{burned} = O - \text{relief},$$

   routes `relief` into the `SecurityEndurancePool` (keeping the `70%` worker share and `30%` anti-self-spam haircut strictly unchanged). When `unreplenished_archived == 0`—including every spam scenario—`burned >= O` holds bit-for-bit as proven in [SUPPLY_MANAGEMENT.md](SUPPLY_MANAGEMENT.md) §4. Under `100 XCR/epoch` demand and `0.30%/yr` permanent key loss across 1,000 years, live spendable circulation holds at **`37.0 M XCR`** instead of collapsing to `1.9 M XCR` (`19.5×` higher liquidity).

3. **Hysteresis-guarded drought rationing (`3Y` divisor during `>50%` fee drops).**
   - Slowing the `SecurityEndurancePool` drip to `1 / (3Y)` (`Y = 525,600`) **only** when epoch pool deposits fall below half of the normal 1-year drip (`pool_deposit * 2 < pool_bal / Y`) leaves steady-state pool balances completely untouched (`13.1 M XCR` at `100 XCR/ep`).
   - This hysteresis margin avoids 1-bit boundary latching and stretches accumulated boom reserves across a full decade of zero-fee recession (`5.35 XCR/ep` at Year 110 vs `5.00 XCR/ep`).

### 3.2 Full 1,000-year policy matrix (`56 × 525,600,000 = 29.43B` epochs)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/emission-and-supply-curve-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/emission-and-supply-curve-light.svg" />
    <img src="../assets/diagrams/emission-and-supply-curve-dark.svg" alt="Credits (XCR) emission schedule and 1,000-year supply curve under self-regulation" width="100%" />
  </picture>
</p>

Every run below verified exact bit conservation (`minted == burned + pool + live_circ + archived_dead`) at all `525,600,000` epochs:

| Policy | Rule combination |
| :--- | :--- |
| **`P0`** | Legacy `50%` issued floor + fixed `10-bit` room (`12,000 tx/ep` cap) + `1y` drip |
| **`P0-ideal`** | Legacy `50%` issued floor + idealised uncapped fee spend + `1y` drip |
| **`P1`** | Active `Supply Line` (`L = A`) + fixed `10-bit` room (`12,000 tx/ep` cap) + `1y` drip |
| **`P2`** | `Supply Line` (`L = A` vs total `S`) + elastic `1-bit..dynamic` rooms + `1y` drip |
| **`P3-bad`** | **Rejected control:** `P2` + uncapped `4y` slow drip whenever `worker_fee >= avg_1y` |
| **`P4-naive`** | **Rejected control:** naive `S_live` line (unconditional `O = min(B, M)` burn) + state hygiene |
| **`P5-Full`** | **Recommended:** bounded archival `S_live` replenishment + elastic rooms + `3y` drought drip + state hygiene |

| Policy | Scenario | y30 (M) | y100 (M) | y1000 Total (M) | y1000 Live (M) | y1000 Pool (M) | Base fee (bits) | Worker pay y1000 | Min pay (`>y10`) | Max YoY% | Validator RAM (MB) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `P0` / `P1` | `silent` | 178.7 | 362.7 | 2,727.9 | 2,727.9 | 0.0 | 10 | 5.00 | 5.00 | 2.12% | 111,873 |
| `P0` / `P1` | `extreme-100` | 178.4 | 361.7 | 2,718.4 | 2,718.4 | 0.0 | 10 | **5.10** | 5.10 | 2.12% | 111,873 |
| `P0` / `P1` | `growth-to-1000` | 178.4 | 361.7 | 2,718.4 | 2,718.4 | 0.0 | 10 | **5.10** | 5.10 | 2.12% | 111,873 |
| `P2` | `silent` | 178.7 | 362.7 | 2,727.9 | 2,727.9 | 0.0 | **1** | 5.00 | 5.00 | 2.12% | 111,873 |
| `P2` | `steady-1xcr` | 176.3 | 354.8 | 2,649.0 | 2,648.9 | 0.1 | 182 | 5.85 | 5.85 | 2.07% | 111,873 |
| `P2` | `growth-to-1000` | 178.2 | 283.3 | 169.3 | 14.2 | 155.1 | 185,441 | 1,000.00 | 5.17 | 3.87% | 111,873 |
| `P2` | `boom-bust-50` | 103.9 | 176.3 | 802.4 | 802.4 | 0.0 | 1 | 5.00 | 5.00 | 3.05% | 111,873 |
| `P2` | `extreme-100` | 54.9 | 52.6 | 52.6 | 39.4 | 13.1 | 17,590 | 100.00 | 97.72 | 1.59% | 111,873 |
| `P2` | `extreme+0.3%loss` | 54.9 | 52.6 | 52.6 | **1.9** | 13.1 | 17,590 | 100.00 | 97.72 | 1.59% | 111,873 |
| `P3-bad` | `extreme-100` | 54.9 | 52.6 | 52.6 | **0.1** | **52.5** | 17,590 | 100.00 | 94.51 | 1.59% | 111,873 |
| `P3-bad` | `growth-to-1000` | 178.2 | 283.3 | 169.3 | **0.5** | **168.8** | 81,311 | **464.74** | 5.17 | 3.87% | 111,873 |
| `P4-naive` | `extreme+0.3%loss` | 57.8 | 57.5 | 57.5 | **2.2** | 13.1 | 17,590 | 100.00 | 97.87 | 1.45% | 1,516 |
| **`P5-Full`** | `silent` | 178.7 | 362.7 | 2,727.9 | 2,727.9 | 0.0 | **1** | 5.00 | 5.00 | 2.12% | **1,516** |
| **`P5-Full`** | `steady-1xcr` | 176.3 | 354.8 | 2,649.0 | 2,648.9 | 0.1 | 182 | 5.85 | 5.85 | 2.07% | **1,516** |
| **`P5-Full`** | `growth-to-1000` | 178.2 | 283.3 | 169.3 | 14.2 | 155.1 | 185,441 | **1,000.00** | 5.17 | 3.87% | **1,516** |
| **`P5-Full`** | `boom-bust-50` | 103.9 | 176.3 | 802.4 | 802.3 | 0.1 | **1** | **5.11** | **5.11** | 3.05% | **1,516** |
| **`P5-Full`** | `extreme-100` | 54.9 | 52.6 | 52.6 | **39.4** | **13.1** | 17,590 | **100.00** | **97.72** | 1.59% | **1,516** |
| **`P5-Full`** | `century-crash` | 54.9 | 52.6 | 52.6 | **39.4** | **13.1** | 17,590 | **100.00** | 5.00 | 5.00% | **1,516** |
| **`P5-Full`** | `extreme+0.3%loss` | 57.8 | 62.7 | 162.9 | **37.0** | **13.3** | 17,590 | **100.21** | **97.87** | **1.45%** | **1,516** |
| **`P5-Full`** | `spam+landrush` | 107.6 | 121.8 | 139.7 | **110.4** | **29.2** | 6,629 | **40.43** | **25.40** | 6.53% | **1,516** |

### 3.3 Spotlight A: Century-long demand collapse (`100 XCR/ep` -> `0 XCR/ep` for Years 100..200 -> `100 XCR/ep`)

| Policy | Worker pay Year 100 | Worker pay Year 101 (crash onset) | Worker pay Year 110 (10 years into zero-fee dark age) |
| :--- | ---: | ---: | ---: |
| `P0` / `P1` (fixed `10-bit` room) | 5.10 XCR | 5.01 XCR | 5.00 XCR |
| `P2` (`1y` unconditional drip) | 100.00 XCR | 20.80 XCR | 5.00 XCR (pool exhausted by Year 105) |
| **`P5-Full` (`3y` drought-rationed drip)** | **100.00 XCR** | **12.09 XCR** | **5.35 XCR** (still cushioning miners after 10 zero-fee years) |

### 3.4 Spotlight B: 1,000 years of `0.30%/yr` permanent key loss under `100 XCR/ep` demand

| Policy | Year 1,000 Total (`minted - burned`) | Archived / Lost Keys | Endurance Pool | **Live Circulating XCR** |
| :--- | ---: | ---: | ---: | ---: |
| `P2` (`Supply Line` on total `S`) | 52.6 M | 37.5 M | 13.1 M | **1.9 M** (`-95.2%` liquidity collapse) |
| `P3-bad` (uncapped `4y` boom drip) | 52.6 M | 2.1 M | 50.4 M | **0.1 M** (`-99.8%` pool lockup) |
| `P4-naive` (`S_live` without `O` replenishment) | 57.5 M | 42.2 M | 13.1 M | **2.2 M** (`-94.4%` tail-burn starvation) |
| **`P5-Full` (bounded archival `S_live` replenishment)** | **162.9 M** | **112.6 M** | **13.3 M** | **37.0 M** (`93.9%` of zero-loss equilibrium preserved) |

---

## 4. Designs rejected by the simulator

> [!WARNING]
> **Regression Controls — Do Not Reintroduce:** The three designs below look intuitive on paper but failed catastrophically under 1,000-year bit-exact simulation (locking up `99.8%` of supply, starving live liquidity by `94.4%`, or latching pool reserves `3×` higher). Keep them permanently excluded.

Keeping negative simulation findings explicit prevents intuitive but flawed controllers from reappearing in future proposals:

1. **Rejected (`P3-bad`): Slowing Endurance Pool drip during steady/boom fees (`divisor = 4Y` when `U_w >= avg_1y`).**
   - In steady state, `U_w == avg_1y` holds every epoch. At the supply line `S = f · Y`, only `O = M = 5 XCR` burns while `30% · f - M` (`25 XCR/ep` at `f = 100`) enters the pool.
   - Setting `divisor = 4Y` yields an equilibrium pool balance of $P^* = 4Y \cdot (0.30 f - M) \approx 1.00\,S$ (`52.5 M` of `52.6 M XCR`), **locking `99.8%` of the money supply inside the pool** (`Live = 0.1 M`) and cutting `growth-to-1000` fee clearing in half (`464.74 XCR/ep`).
   - *Rule learned:* Never slow pool outflow while `inflow >= normal_drip`; ration outflow (`3Y`) only during genuine droughts (`inflow * 2 < normal_drip`).

2. **Rejected (`P4-naive`): Measuring `S_live = S - archived` while keeping `O = min(B, M)` unconditional below `L`.**
   - Once `fees >= 33.33 XCR/ep`, `O = min(B, M) = M` burns 100% of new issuance (`net_mint = 0`). Subtracting `archived_dead` from `S` stops *extra* burn above `M`, but provides zero net issuance to replace ongoing key loss, so live spendable supply still decays exponentially (`39.4 M -> 2.2 M`).
   - *Rule learned:* Relieve `O` up to `unreplenished_archived` only when `S_live < L` and route that relief into the `SecurityEndurancePool`.

3. **Rejected: Zero-margin drought trigger (`inflow < normal_drip`).**
   - At `1Y` steady state (`inflow == normal_drip`), a `1-bit` upward perturbation in `pool_bal` makes `normal_drip > inflow`, flipping the divisor to `3Y`, reducing actual outflow to `normal_drip / 3`, and latching `pool_bal` `3×` higher (`39.5 M`).
   - Requiring `inflow * 2 < normal_drip` eliminates the latch completely (`Pool = 13.3 M`).

---

## 5. State hygiene, namespaces, DEX and self-update durability

To achieve the **`73.8×` validator RAM reduction** (`111,873 MB -> 1,516 MB`) and **Week-1 anti-squatting** measured in `P5-Full`:

1. **Refundable state storage bonds (`xcr-state-transition/src/{tokens,orders,script_vaults}.rs`).** Creating a persistent ledger object locks a refundable `storage_bond = bytes × state_byte_bond_bits` inside the object itself (`100%` refunded on `CancelOrder`, `ReleaseHandle`, `SettleEscrow`, or empty-account sweep), pricing state by RAM footprint rather than one-time `10-bit` burn.
2. **Cursor pagination & DEX minimum liquidity (`tokens.rs`, `amm_pools.rs`).** Add `start_after: Option<TokenId>` to `GetTokenBalances` (removing silent `.take(32)` balance hiding) and lock `MINIMUM_LIQUIDITY = 1,000` LP shares permanently to `Address::ZERO` on initial pool creation.
3. **Launch Dutch decay + 25-year dormancy check for `@name.xcr` (`handles.rs`, `handle_expiry.rs`).** Start 3–4 character handles at a `50×` launch multiplier decaying linearly over `43,200` epochs (30 days) into a registration-velocity thermostat (`4.2%` vs `100.0%` Week-1 3-character squatting), and expire handles whose wallet has had **zero signed activity for 25 years** (`MAINNET_GENERATIONAL`) even if `1 bit` of dust remains.
4. **Periodic seal-driven account archival (`xcr-ledger-executor`, `xcr-state/src/archival.rs`).** Invoke the existing `archive_accounts` + `evict_key_bundles = true` logic at daily checkpoint boundaries (`epoch % 1_440 == 0`) for accounts inactive longer than 25 years (and `30 days` for zero-balance accounts) with no active vault/legacy locks, updating `unreplenished_archived` deterministically.
5. **Quorum-aware rollback & custodian-extinction sunset (`xcr-self-update/src/{health,handover}.rs`).**
   - Distinguish local startup crashes (immediate rollback) from network-wide silence (never permanently blacklist a build hash when peers are unreachable).
   - Exempt emergency builds signed by all `n`-of-`n` release keys from the 30-day post-handover wait while keeping 85% compute signalling.
   - Sunset `k`-of-`n` custodian gating to pure 85% compute + 30-day shadow verification if no custodian-signed manifest appears on-chain for `5 years` (`2,628,000` epochs).

### 5.1 Wave-2 safeguards (`SR-14`..`SR-21` — `self_regulation.rs` `--wave2-only`)

A second audit against production Layer-1 failure modes closed eight remaining vectors across empty-account creation, payment-ID retention, transient compute bursts, single-pool congestion, two-sided trade reordering, rapid order-cancel churn, simultaneous validator loss, and peer-level origin privacy:

| Safeguard (`SR-14`..`SR-21`) | Unprotected behaviour | Active `0.5.7` behaviour |
| :--- | ---: | ---: |
| **`SR-14` + `SR-15`:** 100y hot RAM (`240/min` empty reg + `500/s` fast-pay IDs) | `88,188.9 GB` (`88.2 TB`) | **`193.3 MB`** (`467,110×` smaller) |
| **`SR-16`:** 1-min `256×` transient compute burst (`100 -> 25,600 -> 100` miners) | `18.84 bits` peak, `3.1 min` post-burst stall | **`11.84 bits` peak, `0.0 min` stall** (`0` launch-ramp regression) |
| **`SR-17`:** `500/min` Market-A flood vs `40/min` unrelated Vault/HTLC/Market-B ops | `5.0%` 1-ep confirm, `7,715 bits` base fee | **`100.0%` 1-ep confirm, `10 bits` base fee** (`200/min` Market-A spillover) |
| **`SR-18`:** `1,200` two-sided trade-reordering attempts (`1.00%` impact, `0.30%` pool fee/leg) | `100.0%` win, `+40.0 bps/attempt` | **`17.5%` win, `-60.0 bps/attempt`** (strictly negative return) |
| **`SR-19`:** `100,000` unfilled place/cancel cycles/day (`0.005 XCR` bond) & `20 KB` payload | `0.20 XCR/day` churn, `1 bit` `20 KB` floor | **`5.20 XCR/day` (`26×`, pooled), `80 bits` `20 KB` floor** (`100%` filled refund) |
| **`SR-20`:** Permanent `9/21` validator loss vs `24h` `50/50` network split | Permanent halt (`18` split conflicts if unheld `12h`) | **`0` split conflicts at `24h`, recovers after `72h`** *(hardened in code to `floor(W/2) + 1` `> 1/2` floor, e.g. `11/21` on 21 equal seats, so two disjoint groups can never both certify)* |
| **`SR-21`:** `10%` observer peer attribution, `1M`-note mobile scan & `7/21` clock skew | `51.4%` origin link, `42.00s` scan, `+1,200s` skew | **`9.2%` origin link (`dandelion_relay`), `1.96s` scan (`21.4×`, `compute_view_tag`), `65,536`-step Mainnet seed VDF (`4,096` testnet/devnet) active, and multi-validator `ConsensusClock` active from Mainnet genesis (`CLAIM-SAFE-10b`, `median_seal_clock: true`, `SealVoteV2` tag 67, `XCR.CONSENSUS.SEAL_VOTE.V3`, `SealCertificate::weighted_median_unix`, clamped to `[+1s, +3 ep]`)** |

---

## 6. Living implementation and verification tracker

Update this table whenever an item is implemented, wired into `xcr-node` / `xcr-protocol`, promoted to [CLAIMS.md](CLAIMS.md), or re-simulated:

| ID | Rule / safeguard | Primary crate / module | Wire / consensus scope | Status | Verification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `SR-01` | Sync `supply_line` (`SetTrailingFeeEms` tag `58`, `XCR.MESH.SEAL_BODY.V2`) across `xcr-protocol` and `xcr-core` | `xcr-primitives/src/fees.rs`, `xcr-state/src/wal_record.rs`, `xcr-epoch-kernel/src/seal.rs`, `xcr-node/src/mesh_node/seal_apply.rs` | Mainnet genesis & Testnet v2 | **Active** | `xcr-primitives::fees::tests`, `xcr-state::wal_vector_tests`, `xcr-sim` `P1`/`P2` |
| `SR-02` | Direct `192`-share Q8 target + consensus-verifiable silence decay (`verify_seal_shares_with_decay`) + `<16`-share emergency band (`3 bits`) | `xcr-epoch-kernel/src/{epoch,seal}.rs`, `xcr-node/src/mesh_node/compute.rs` | Mainnet genesis & Testnet | **Active** | `xcr-epoch-kernel::release_probe`, `self_regulation.rs` §1 |
| `SR-03` | Staggered 3-cohort committee rotation (`14` kept + `7` new) + settled-miner PoNC warmup (`elect_with_cohort_and_warmup`) | `xcr-consensus/src/committee.rs`, `xcr-epoch-kernel/src/seal.rs`, `xcr-node/src/mesh_node/seal_apply.rs` | Mainnet genesis & Testnet v2 | **Active** | `xcr-consensus::committee`, `self_regulation.rs` §2 |
| `SR-04` | Segmented per-interval checkpoint handovers (no head-of-line stop at missed Day-1 handover) | `xcr-node/src/mesh_node/{seal_chain_store,handovers}.rs` | Node storage & sync | **Active** | `seal_chain_store_tests::segmented_handovers_prune_later_intervals_even_when_an_earlier_checkpoint_missed_handover` |
| `SR-05` | `64`-slot protective safety-op seal reservation + fee-density `ContractOps` ordering & eviction + surge immunity | `xcr-node/src/mesh_node/contract_ops.rs` | Node seal proposer (consensus-compatible) | **Active** | `contract_ops::tests::safety_operations_and_high_fee_density_lead_commercial_flood` |
| `SR-06` | Orthogonal 3-lane `LaneFeeMarket` (`fast_pay`, `contract_seal`, `shielded_pool`): genesis `MIN_BASE_FEE_BITS = 10_000_000` (`0.000010 XCR`, `CLAIM-GEN-03`), `LaneFeeMarket` quiet floor `ELASTIC_FEE_FLOOR_BITS = 1_000_000` (`0.000001 XCR`), and `effective_sealed_min_fee_bits() = 1` bit (`10^-12 XCR`) | `xcr-primitives/src/fees.rs`, `xcr-node/src/mesh_node.rs`, `xcr-node/src/mesh_node/{fast_pay,contract_ops,pool_spend_handlers,seal_agreement}.rs` | Mainnet genesis & Testnet v2 (`elastic_fee_rooms`) | **Active** *(elastic rooms)* | `xcr-primitives::fees::tests::three_room_fee_controller_isolates_congestion_and_reaches_1bit`, `self_regulation.rs` §5 |
| `SR-07` | Bounded archival `S_live` replenishment (`unreplenished_archived_bits` relief on `O = min(B, M)` when `S_live < L`) | `xcr-primitives/src/fees.rs`, `xcr-state/src/ledger_state.rs`, `xcr-wal-store/src/ledger_ops.rs` | Mainnet genesis & Testnet v2 (`supply_line`) | **Active** | `xcr-primitives::fees::tests::supply_line_tapers_burn_above_o_and_relieves_archived_loss_below_line`, `self_regulation.rs` §5, §7 |
| `SR-08` | Hysteresis-guarded `3Y` Endurance Pool drought rationing (`release_for_epoch_with_inflow`, `inflow * 2 < normal_drip`) | `xcr-primitives/src/fees.rs`, `xcr-epoch-kernel/src/seal.rs` | Mainnet genesis & Testnet v2 (`supply_line`) | **Active** | `xcr-primitives::fees::tests::drought_rationed_drip_keeps_1y_in_steady_state_and_switches_to_3y_in_drought`, `self_regulation.rs` §6 |
| `SR-09` | Daily checkpoint invocation of `dormant_archivable_accounts` + `archive_plan` (`25y` inactivity, `evict_key_bundles = true`) | `xcr-epoch-kernel/src/{consensus_driver,seal_apply_plan}.rs`, `xcr-state/src/archival.rs`, `xcr-node/src/mesh_node/seal_apply.rs` | Mainnet genesis & Testnet v2 (`StateHygieneRules`) | **Wired** *(pending `CLAIM-SAFE-02`/`23` node wiring test)* | `xcr-state::archival`, `self_regulation.rs` §5 (`1.5 GB` RAM) |
| `SR-10` | Refundable `0.01 XCR` (`10,000,000,000` bits = `10^{10}`) order storage bonds (`orders`, `staged_ledger`, `smart_order_router`, `restricted_keys`) + `1.00 XCR` (`10^{12}` bits) token issue bond | `xcr-state-transition/src/{tokens,orders,staged_ledger,smart_order_router,restricted_keys}.rs` | Mainnet genesis & Testnet v2 (`StateHygieneRules::MAINNET`) | **Active** | `xcr-state-transition` conservation & DEX tests, `self_regulation.rs` §5 |
| `SR-11` | Owner-first `256`-entry `balances_page` cursor pagination + `MINIMUM_LIQUIDITY = 1,000` permanent LP share lock | `xcr-state-transition/src/{tokens,amm_pools}.rs` | Mainnet genesis & Testnet v2 (`StateHygieneRules`) | **Active** | `xcr-state-transition::amm_pools`, `xcr-state-transition::tokens` |
| `SR-12` | `@name.xcr` 30-day `50x -> 1x` launch Dutch decay + namespace density step + `25y` `<= 0.01 XCR` dust-handle expiry (cold-archive safe) | `xcr-contracts/src/handles.rs`, `xcr-state-transition/src/handles.rs`, `xcr-state/src/handle_expiry.rs`, `xcr-ledger-executor/src/exchange/handles.rs` | Mainnet genesis & Testnet v2 (`StateHygieneRules`) | **Active** | `xcr-ledger-executor::exchange::handle_expiry_tests`, `self_regulation.rs` §5 |
| `SR-13` | Peer-connectivity-gated rollback (`rollback_reason_with_peers`) + `24h` unanimous `n`-of-`n` emergency patch lane + `5y` custodian-extinction sunset (`CUSTODIAN_INACTIVITY_SUNSET_EPOCHS`) | `xcr-release/src/node_update.rs`, `xcr-self-update/src/{health,handover,swarm}.rs`, `xcr-node/src/mesh_node/tick.rs` | Node update daemon (non-consensus) | **Active** | `xcr-self-update::health::tests`, `xcr-self-update::release_authority_attack_tests` |
| `SR-14` | Mainnet standalone empty-account registration guard + `30-day` (`43,200`-epoch) zero-balance account archival (`dormant_archivable_accounts_with_empty_window`) | `xcr-state-transition/src/account_ops.rs`, `xcr-epoch-kernel/src/{consensus_driver,seal_apply_plan}.rs`, `xcr-state/src/archival.rs`, `xcr-node/src/mesh_node/seal_apply.rs` | Mainnet genesis & Testnet v2 (`StateHygieneRules`) | **Active** *(guard active; checkpoint sweep wired pending `CLAIM-SAFE-02` test)* | `account_ops::sr14_tests`, `archival::sr14_sr15_tests`, `self_regulation.rs` §8.1 |
| `SR-15` | Bounded `65,536`-entry recent non-nullifier payment-ID window (`prune_superseded_fast_tx_ids`) + `EpochNullifierArchive` | `xcr-state/src/archival.rs`, `xcr-node/src/mesh_node/seal_apply.rs` | Node memory hygiene (preserves `state_merkle_root` & `anchor_tx`) | **Active** | `archival::sr14_sr15_tests`, `self_regulation.rs` §8.1 |
| `SR-16` | Upward PoNC difficulty step cap (`MAX_UPWARD_EPOCH_STEP_Q8 = +1.0 bit/epoch`) against transient compute bursts | `xcr-epoch-kernel/src/epoch.rs`, `xcr-node/src/mesh_node/compute.rs` | Mainnet & Testnet (`dynamic_ponc_difficulty`) | **Active** | `epoch::tests`, `self_regulation.rs` §8.2 |
| `SR-17` | Per-pool seal slot share (`MAX_SINGLE_POOL_SEAL_SLOTS = 32` primary slots + work-conserving spillover) | `xcr-node/src/mesh_node/contract_ops.rs` | Node seal proposer (consensus-compatible) | **Active** | `contract_ops::tests::single_hot_asset_cannot_starve_unrelated_contracts_and_spills_into_spare_slots`, `self_regulation.rs` §8.3 |
| `SR-18` | Epoch-seeded intra-pool trade ordering (`XCR.DEX.EPOCH_ORDER.V1`) preventing two-sided trade reordering | `xcr-node/src/mesh_node/contract_ops.rs` | Node seal proposer (consensus-compatible) | **Active** | `contract_ops::tests::same_pool_trades_order_by_epoch_seed_instead_of_fee_bracketing`, `self_regulation.rs` §8.3 |
| `SR-19` | Weight-scaled minimum fees (`minimum_fee_for_weight`) + `1%` (`100 bps`) early-cancellation order bond retention | `xcr-state-transition/src/{lib,orders}.rs`, `xcr-node/src/mesh_node/contract_ops.rs` | Mainnet genesis & Testnet v2 (`StateHygieneRules` / `elastic_fee_rooms`) | **Active** | `xcr-state-transition` `minimum_fee_for_weight` & `orders` tests, `self_regulation.rs` §8.4 |
| `SR-20` | 72-hour PoNC-backed prolonged-silence quorum threshold (`quorum_threshold_after_silence`, `>= 64` CPU shares, strict `floor(W / 2) + 1` majority floor) | `xcr-consensus/src/committee.rs`, `xcr-epoch-kernel/src/seal_chain.rs` | Seal-chain recovery verification (`>= 4,320` silent intervals) | **Active** | `committee::prolonged_silence_tests`, `self_regulation.rs` §8.5 |
| `SR-21` | Single-hop outbound `PrivateRelay` (`dandelion_relay.rs`), 1-byte stealth `compute_view_tag`, `65,536`-step Mainnet seed VDF (`4,096` testnet/devnet, `CLAIM-SAFE-18`) & multi-validator `ConsensusClock` active from Mainnet genesis (`CLAIM-SAFE-10b`, `median_seal_clock: true`, `SealVoteV2` tag 67, `XCR.CONSENSUS.SEAL_VOTE.V3`, `SealCertificate::weighted_median_unix`) | `xcr-node/src/mesh_node/dandelion_relay.rs`, `xcr-crypto/src/stealth.rs`, `xcr-consensus/src/bft_median_clock.rs`, `xcr-epoch-kernel/src/seal.rs`, `xcr-node/src/mesh_node/seal_agreement/driving.rs` | Node relay, Mainnet/Testnet v2 seed VDF & `median_seal_clock` | **Active** | `dandelion_relay::tests`, `stealth::tests::recipient_scan_tag_*`, `seal::tests::supply_line_sequential_seed_delay_and_bounded_difficulty_verification`, `seal_agreement::tests::multi_validator_median_seal_clock_resists_outliers_forgeries_and_restarts`, `self_regulation.rs` §8.6 |

### Maintenance checklist when updating this document

1. Re-run `cargo run --release -p xcr-sim --example self_regulation` and confirm all `56 × 525,600,000` epoch conservation assertions pass with zero compiler warnings.
2. Update the affected rows in §2–§3 and flip the item's status in §6 (`Simulated` -> `Library only` -> `Active`).
3. When promoting an item to **Active**, add its claim entry and proof test to [CLAIMS.md](CLAIMS.md) and run `cargo test -p xcr-claims` so the claims ledger and workspace invariants stay green.
