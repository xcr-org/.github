<p align="center"><img src="../assets/brand/doc-banner.jpg" alt="Credits (XCR) — shield mark over vertical ∀ cryptographic and mathematical streams" width="100%" /></p>

# Credits (`XCR`) consensus specification

**Applies to:** `core-0.5.7` (December 2026) · **Crates:** `xcr-ponc`, `xcr-consensus`, `xcr-epoch-kernel` (in `xcr-protocol`), `xcr-node` (in `xcr-core`), and `xcr-console` (in `xcr-org/xcr-console`)

This specification covers Proof of Network Compute (PoNC), the Epoch Share-DAG that pays participants, the committees that confirm payments, and how new XCR is issued.

The rules differ between networks in a few places. Where they do, this document names the value for Mainnet and for the practice network (`TestnetBeta`); both come from the rule tables in `xcr-consensus` (`crates/consensus/xcr-consensus/src/rules.rs` in `xcr-protocol`).

> [!IMPORTANT]
> **Executive Summary — Two-Speed Consensus**
> - **Fair, zero-premine participation (Layer A — 60-second epochs):** Supply starts at zero on `2027-01-01T00:00:00Z` (`MAINNET_GENESIS_UNIX = 1_798_761_600`). Every epoch, ordinary CPUs (`CpuVm`), STARK provers (`RecursiveZkState`, capped at 30%), and verified traffic relayers (`EdgeRelay`) submit shares to an **Epoch Share-DAG** and earn proportional payouts—no mining pools or pre-allocated stake required.
> - **Sub-second finality (Layer B — 21-member committees):** Each closed epoch elects up to 21 verified contributors via a weighted lottery (with a single-machine weight cap of `<= 1/3`, strictly `< 1/3` with 4+ members). Single-owner and shielded-pool payments finalize in **1 round trip (~150–250 ms)**; shared multi-party contract state is ordered in **3 pipelined BFT DAG rounds (~450 ms)** and executed deterministically at epoch seals.
> - **Permanently frozen Mainnet rules:** Once Mainnet starts at Epoch 0, `xcr-protocol` consensus rules freeze permanently (`check_frozen_mainnet_constitution_report`), with self-adjusting difficulty (`Q8.8`), forwarding thermostat, and a 70 / 15 / 15 fee split anchored by the on-chain supply line.

### At-a-Glance Guide

| Audience | What you need to know | Start here |
| :--- | :--- | :--- |
| **Non-technical & financial readers** | Fair launch rules, sub-second confirmation model, issuance schedule, and fee economics | [Two-Speed Parameters](#two-speed-parameters) · [§1 Goals](#1-goals) · [§5 Issuance & burning](#5-issuance-the-security-endurance-pool-and-burning) |
| **Node operators & miners** | Accepted work classes, CPU/GPU/relay rewards, reward-bound shares, and autonomous difficulty scaling | [§2 Proof of Network Compute](#2-layer-a-proof-of-network-compute) · [§3 Epoch Share-DAG](#3-the-epoch-share-dag) · [§6 Autonomous difficulty scaling](#6-autonomous-difficulty-scaling) |
| **Protocol & security engineers** | Committee BFT sealing, Epoch 0 convergence, payment/contract guards, checkpoint handovers, pool fast path, and BFT DAG ordering | [§4 Committees and settlement](#4-layer-b-committees-and-settlement) · [§4.2 Sealing an epoch](#42-sealing-an-epoch) · [§4.3–4.4 Fast paths & BFT DAG](#43-path-1-the-single-owner-fast-path-about-150250-ms) |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/two-speed-consensus-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/two-speed-consensus-light.svg" />
    <img src="../assets/diagrams/two-speed-consensus-dark.svg" alt="Credits (XCR) two-speed consensus architecture: Layer A 60-second Proof of Network Compute Epoch Share-DAG feeding Layer B 21-member weighted-lottery committees for 150–250 ms fast-path payment finality and 450 ms BFT DAG shared-state ordering" width="100%" />
  </picture>
</p>

### Two-Speed Parameters

| Parameter | Mainnet Value | Practice Network (`TestnetBeta`) | Reference |
| :--- | :--- | :--- | :--- |
| **Epoch length** | 60 seconds | 60 seconds | [§2](#2-layer-a-proof-of-network-compute), [§4.2.5](#425-seal-time-a-floor-and-a-cap-per-seal) |
| **Committee size & quorum** | ≤ 21 weighted-lottery members; quorum $\lfloor 2W/3 \rfloor + 1$ | Same | [§4.1](#41-electing-the-committee) |
| **Single-machine weight cap** | `<= 1/3` (`< 1/3` when ≥ 4 members) | Same | [§4.1](#41-electing-the-committee) |
| **Fast-path finality (Path 1)** | ~150–250 ms (1 round trip; public & shielded pool) | Same (pool fast path at epoch 1,000,000) | [§4.3](#43-path-1-the-single-owner-fast-path-about-150250-ms), [§4.3.1](#431-private-payments-the-pool-fast-path) |
| **Shared-state ordering (Path 2)** | ~450 ms (3-round certified BFT DAG) | Active on Testnet v2 | [§4.4](#44-path-2-active-the-quorum-certified-three-round-bft-dag) |
| **CPU PoNC scratchpad & floor** | 2 MiB (262,144 words), 4,096 rounds; 13-bit floor (`Q8.8` dynamic, target 192 shares/epoch) | 4,096 words, 256 rounds; 3-bit static floor | [§2.1](#21-cpu-work-cpuvm), [§3](#3-the-epoch-share-dag), [§6](#6-autonomous-difficulty-scaling) |
| **Proving (`RecursiveZkState`) cap** | Enabled at genesis; capped at 30% (`max_zk_work_share_bps = 3_000`) | Off at genesis (opt-in; no cap) | [§2.2](#22-proving-recursivezkstate), [§6](#6-autonomous-difficulty-scaling) |
| **Forwarding (`EdgeRelay`) pool** | Enabled at genesis; 5% (`500` bps) genesis, 50% (`5_000` bps) hard cap | Off at genesis (opt-in) | [§2.3](#23-forwarding-traffic-edgerelay) |
| **Issuance & fee split** | 100 XCR/epoch Year 1, halving above 5 XCR tail every 525,600 epochs; 70% workers / 15% Endurance Pool / 15% burn (with supply line) | Supply line activates at epoch 1,000,000 | [§5](#5-issuance-the-security-endurance-pool-and-burning) |

---

## 1. Goals

1. **A fair launch.** Supply starts at zero. Every unit is earned through verifiable participation, with no pre-allocated stake.
2. **Open, useful participation.** Ordinary CPUs earn steady rewards without joining pools. The share format also has a class for proving work on GPUs and servers (§2.2).
3. **Sub-second finality (about 150–250 ms).** Payment confirmation doesn't wait for 60-second epoch boundaries.
4. **Low, balanced fees.** Fees stay low (after three free transfers a day per account), while 30% of every fee is an immediate cost that discourages spam, and a reserve smooths security funding over years.

---

## 2. Layer A: Proof of Network Compute

PoNC separates **Sybil-resistant participation** from **real-time transaction ordering**. In each 60-second epoch $E_k$, nodes submit verifiable work. The share format defines four classes of work. Which of them a network accepts is set by its rule table:

| Work class | Mainnet at genesis | Practice network |
| :--- | :--- | :--- |
| CPU work (`CpuVm`, §2.1) | Accepted | Accepted |
| Proving (`RecursiveZkState`, §2.2) | Accepted (`recursive_zk_fold_enabled: true`, Suite `0x02` DEEP-ALI/FRI STARK, capped at 30%) | Off at genesis (opt-in; `recursive_zk_fold_enabled: false`) |
| Forwarding traffic (`EdgeRelay`, §2.3) | Accepted (`edge_relay_rewards: true`, verified receipt proofs) | Off at genesis (opt-in; `edge_relay_rewards: false`) |
| Earn-only CPU work (`EarnOnlyCpu`, §2.4) | Not accepted (retired) | Not accepted (retired) |

On Mainnet, `xcr-protocol` rules freeze permanently at Epoch 0 (`check_frozen_mainnet_constitution_report` rejects post-launch `RuleSchedule` mutations and `PauseModule` entries on Mainnet; `Activation::Fixed` is unconditionally forbidden on Mainnet and applies only to testnet/devnet). On test and development networks, work-class switches are governed by rule schedules ([UPGRADES.md](UPGRADES.md) §3). Earn-only work is retired on every network and has no switch (§2.4).

### 2.1 CPU work (`CpuVm`)
- **Hardware:** laptops, desktops and standard servers.
- **Scratchpad:** from the epoch seed $S_k \in \{0,1\}^{256}$ and the participant's worker address $A$ (its own address, or one derived from it and its reward address; see §3, item 5), the VM fills an array $M[0..W-1]$ of 64-bit words, sized for L2/L3 cache. A domain-separated SHA-256 hash (`XCR.PONC.SCRATCH.V2`) seeds the fill, and a multiply, rotate and XOR recurrence expands it. Mainnet uses 262,144 words (2 MiB) and 4,096 rounds; the practice network uses 4,096 words and 256 rounds ([FORMAL_SPECIFICATION.md](FORMAL_SPECIFICATION.md) §4.1).
- **Loop:** $R$ data-dependent rounds of 64-bit multiplication, rotate-and-XOR mixing, and pseudo-random read-modify-write access to the scratchpad. This suits general-purpose CPU caches and integer units.

### 2.2 Proving (`RecursiveZkState`)
- **Linux and Windows OpenCL** (`xcr-gpu-sys`, used by `xcr-console`): probes `libOpenCL.so.1` on Linux and `OpenCL.dll` on Windows at run time (NVIDIA, AMD and Intel drivers, with no display server needed), behind a safe interface. Without a GPU, it falls back to the CPU. `xcr-node` itself forbids `unsafe` code.
- **Process isolation for OpenCL:** vendor OpenCL compilers and drivers are untrusted native code, so the node never loads them in-process.
  - Instead, it spawns a copy of itself as `xcr-console gpu-worker` and passes only a 32-byte context hash, a nonce range, and a difficulty over a pipe (`xcr_gpu_sys::worker`).
  - The worker runs with an empty environment, `/` as its working directory, no extra open files, and on Linux sets `PR_SET_NO_NEW_PRIVS` and terminates with the parent node. It never sees a key, wallet, or node data.
  - A crashing, hung, or out-of-range worker is restarted at most three times, a minute apart, while CPU work never waits for it. Every reported nonce is recomputed on the CPU before forming a share, so a faulty or lying worker cannot stall the node or earn invalid credit. Credits Desktop uses `wgpu` and does not start an OpenCL worker.
- **Desktops** (`wgpu` in Credits Desktop): a WGSL compute shader on DirectX 12, Metal or Vulkan.
- **Verified Suite `0x02` DEEP-ALI/FRI STARKs, only when needed:** proving shares run when the epoch has verified transactions (`verified_tx_count > 0`), verified with Suite `0x02` DEEP-ALI/FRI STARKs (`xcr-stark`) alongside the state-fold witness (`MIN_ZK_ZERO_BITS = 6`). Proving weight (`canonical_zk_share_weight`) grows with the number of verified transactions (counted up to 10,000) and is capped at 30% of epoch rewards and committee weight (`max_zk_work_share_bps = 3_000`) while CPU miners are present.
- **Where it is accepted:** Mainnet from genesis (`recursive_zk_fold_enabled: true`) and local development networks; on the practice network (`TestnetBeta`), it starts off at genesis (`recursive_zk_fold_enabled: false`, opt-in) (§2).

### 2.3 Forwarding traffic (`EdgeRelay`)
- **Status:** active in the node and protocol (`crates/consensus/xcr-ponc/src/forwarding_pay.rs`, `crates/xcr-node/src/mesh_node/relay_rewards.rs`) with 1,000-year economic simulations, adversarial forgery/collusion/throttling tests, and live multi-process network tests green; enabled at Mainnet genesis via `ProtocolRules::edge_relay_rewards: true` (`CLAIM-GEN-01`).
- **Isolation & fallback:** signed `SignedRelayReceipt` bundles settle a separate forwarding pool bounded by anti-collusion limits, $\lfloor\sqrt{\mathrm{credit}}\rfloor$ weights, and the 50% hard cap without inflating committee election weight. On any custom schedule where `edge_relay_rewards` is disabled, nodes forward traffic and earn through CPU work (§2.1) while refusing `EdgeRelay` shares (`ShareError::EdgeRelayDisabled`).

**Locked integer formula** (joins [UPGRADES.md](UPGRADES.md) §5 on the first accepting seal):

1. **What earns.** A node earns forwarding credit only for packets it forwarded that the receiving peer acknowledges with a signed receipt, and only for traffic the sender had its own reason to send: its payments, votes, seal messages and committee traffic. Receipts are checked by the committee when the epoch is sealed; anything not checkable earns nothing.
2. **Collusion limits.** Credit between any one pair of nodes is limited per epoch, and receipts must come from distinct peers that themselves did verified CPU work in recent epochs. Splitting one operator into many nodes must not earn more than running one.
3. **Diminishing returns.** Within the forwarding pool, a node's weight is $\lfloor\sqrt{\mathrm{credit}}\rfloor$ (`forwarding_weight` / `isqrt_u128`), so a data centre earns more than a home computer but not in proportion to its bandwidth.
4. **The forwarding pool.** Each epoch, $\phi$ of the epoch's rewards (issuance + workers' fees + endurance release) goes to forwarding as $\lfloor R\cdot\phi_{\mathrm{bps}}/10\,000\rfloor$; work takes the remainder. Genesis $\phi = 500$ bps (5%).
5. **The thermostat.** Once per day (`1\,440` epochs), $\phi$ steps by at most $\max(1,\lfloor\phi/100\rfloor)$ bps (≤1%/day) from confirmation samples versus the target. Slow days raise $\phi$; fast days lower it. A 5% deadband (`CONFIRM_DEADBAND_PPT = 50`) ignores chatter.
6. **The target adjusts itself.** Confirmation-time target (ms) is a trailing-year average EMS over $Y = 525\,600$ epochs: $T' = \lfloor((Y-1)\cdot T + sample)/Y\rfloor$, genesis $T = 1\,000$ ms, capped at one day (`TARGET_MAX_MS`).
7. **The floor and ceiling adjust themselves.** Genesis floor $100$ bps, ceiling $2\,000$ bps. Sitting on a bound for $43\,200$ epochs moves that bound by $10$ bps. Floor never below $1$ bps; ceiling never above $5\,000$ bps.
8. **Fixed safety limit.** $\phi$ never exceeds one half (`PHI_HARD_CAP_BPS = 5\,000`), including when a caller passes a larger bps into `split_reward_pools`.
9. **Nobody can change it.** Once active, the formula, its self-adjusting target and bounds, and the one-half limit are permanent rules ([UPGRADES.md](UPGRADES.md) §5).
10. **Built to last.** Integer arithmetic only; 1,000-year sims cover steady, collapse, slow-raise attack, and oscillating latency (`thousand_year_forwarding_sims_stay_inside_bounds`).

### 2.4 Earn-only CPU work (`EarnOnlyCpu`): retired
- **Status:** retired. This class was once for phones, which mined without running a node. Phones don't mine: only nodes do (`xcr-console` and Credits Desktop), so only work done by a node counts.
- **Refusal and reserved tags:** no network accepts this class. Every node refuses it in gossip, catch-up sync, and seals (`ShareError::EarnOnlyRefused`, `crates/consensus/xcr-ponc/src/epoch_dag.rs`), and rejects the retired wallet requests `GetMiningJob` (tag 160) and `SubmitEarnOnlyShare` (tag 161) with an error. The class and tags remain defined only so they still decode and are never reused.

---

## 3. The Epoch Share-DAG

In protocols with one winner per block, rare rewards push solo miners into custodial pools. Credits instead records shares on-chain, in an **Epoch Share-DAG**, so everyone earns smoothly in proportion to their work.

1. **Continuous difficulty weighting** (`canonical_cpu_share_weight`). A share $s$ counts if its `execute_ponc_vm` digest $H(s)$ has at least the network's minimum number of leading zero bits (`min_cpu_zero_bits`: `13` on Mainnet from genesis via `MAINNET_GENESIS_CPU_ZERO_BITS`, `3` on the practice network; §6 describes how Mainnet scales it dynamically under load). Its weight uses the leading-zero count $z$ and the next eight bits as a mantissa $d \in [256, 511]$:

$$w(s) = \left\lfloor \frac{100 \cdot 256 \cdot 2^{\min(z, 36)}}{d} \right\rfloor$$

   This static form holds while the minimum is at most 10 bits (e.g. practice/devnet). Above 10 bits—including Mainnet from its 13-bit genesis floor onward—`canonical_cpu_share_weight_at_q8` counts $z$ from a moving baseline ([FORMAL_SPECIFICATION.md](FORMAL_SPECIFICATION.md) §4.2).

2. **Many cores, two shares each** (`upsert_best_cpu_share`). Background threads (`--threads N`, or Eco, Balanced or Max in Credits Desktop) run continuously without delaying payments. The DAG keeps each worker's two highest-weight shares per epoch (`MAX_CPU_SHARES_PER_WORKER = 2`), which reduces variance and keeps epoch seals small.
3. **Proportional payouts.** When epoch $E_k$ closes, issuance $M(E_k)$, the workers' 70% of fees $F_{\text{worker}}(E_k)$ and the Security Endurance Pool's release $D_{\text{endurance}}(E_k)$ (`release_for_epoch_with_inflow`: $\max(\lfloor P_{\text{pool}} / 525{,}600 \rfloor, 1\text{ bit})$, stretching to $1 / 1{,}576{,}800$ during severe fee droughts, or zero when the pool is empty) are shared out:

$$R_i(E_k) = \left( M(E_k) + F_{\text{worker}}(E_k) + D_{\text{endurance}}(E_k) \right) \cdot \frac{\sum_{s \in S_i} w(s)}{\sum_{s \in S_{\text{all}}} w(s)}$$

4. **Solo-friendly and split-neutral.** The minimum difficulty is low enough for one laptop thread to find a share in every epoch, so a solo miner is paid every epoch without a pool. More cores earn proportionally more, and splitting one machine across several identities earns nothing extra.
5. **Rewards go where the node chose** (rule `reward_bound_shares`, in force from genesis on every network). A share travels with two keys: its author's node key and the key whose Spending Account is paid. The node keeps these apart, paying into `node.wallet` or a person's wallet rather than the node identity key. Since any peer that relays a share, and the coordinator that seals the epoch, passes the reward key on, the work itself fixes it:
   - A share may name a **reward address** $P$ (`ComputeShare::reward`). Its `CpuVm` or `RecursiveZkState` work is then computed for the worker address $A = H(\texttt{XCR.PONC.REWARD\textunderscore{}BOUND\textunderscore{}WORKER.V1} \,\|\, A_{\text{author}} \,\|\, P)$ instead of the author's own, so naming another reward address means redoing the work. The address travels with the share under work tags 6 (`CpuVm`) and 7 (`RecursiveZkState`). `EdgeRelay` work can't commit to one, and an `EdgeRelay` share that names one is refused.
   - Validators pay a share that names $P$ only to a key whose address is $P$, and a share that names none only to its author's own key.
   - Every share an author has in one epoch names the same reward key. Gossip and catch-up sync refuse a share that breaks either rule, so a copy with a swapped key leaves the miner's own entry untouched. A seal (§4.2) that pays any share elsewhere, or splits one author's shares between keys, is refused as a whole.

---

## 4. Layer B: committees and settlement

### 4.1 Electing the committee
When epoch $E_k$ closes, contributors with verified Share-DAG weight become candidates for the next committee $Q_{k+1}$. Every contributor runs a node (§2.4), so every one can vote if drawn.

- **Size and cohort rotation.** With 21 or fewer candidates, all serve. Otherwise **21 are drawn by a weighted lottery** without replacement, seeded by the epoch seed, with smooth cohort rotation across epoch boundaries (`SELF_REGULATION.md` §3.1). The cap keeps quorum certificates of hybrid (post-quantum) votes small enough for one network packet.
- **Weight cap.** When three or more members serve, no single machine's voting weight may exceed one third of the total (`<= total / 3`, and strictly `< total / 3` when four or more serve). Reward payouts are not capped.
- **Keys.** Each member's hybrid key bundle is attached to the committee, so every node can check votes.

With total voting weight $W_{\text{total}}$, the quorum threshold is:

$$W_{\text{quorum}} = \left\lfloor \frac{2 W_{\text{total}}}{3} \right\rfloor + 1$$

### 4.2 Sealing an epoch
An epoch closes when its **seal** is applied. The seal carries the time the epoch closes, the contract operations it runs, the fees it settles and every share it pays; applying it runs those operations, pays the rewards, elects the next committee (§4.1) and derives the next epoch's seed. Every node applies exactly the same seal, so every node reaches the same state.

**Every epoch after the first is sealed only by its committee** (`crates/consensus/xcr-consensus/src/seal_bft.rs` and `seal_bft/`, the rules in `crates/consensus/xcr-epoch-kernel/src/seal.rs` and `seal_shares.rs`, and the node's side in `crates/xcr-node/src/mesh_node/seal_agreement.rs` and `seal_agreement/`):

1. **Propose.** When the epoch's time is up, one committee member (its turn fixed by the epoch seed) builds a seal from the shares it holds and signs a proposal for it.
2. **Prevote.** Each member checks the proposal and prevotes for it, or prevotes nil if it fails a check or doesn't arrive in time. A member votes for a seal only if:
   - every share in it verifies for this epoch and pays the key its miner chose (§3, item 5), with no more shares per author than a node keeps;
   - its time moves past the previous seal's by at least a second and by at most three epochs, and is close to the member's own clock (at most 30 seconds behind it or 10 seconds ahead), unless it is dated exactly three epochs after the previous seal (§4.2.5);
   - it credits every miner the member has itself known of for a short while (up to two seconds) with at least the work the member knows of. A miner may be left out only when the seal is full, and then only the lightest. So a proposer cannot drop miners to tilt the rewards or the next committee;
   - it settles no more fees than the member has itself seen paid;
   - the member holds every contract operation it lists (§4.2.1).
3. **Precommit.** A member that sees prevotes for one seal worth at least $W_{\text{quorum}}$ locks on that seal and precommits it.
4. **Decide.** Precommits for one seal worth at least $W_{\text{quorum}}$ are the seal's **certificate**. A node applies a seal only with its certificate, and passes both on.

If a round fails (the proposer is offline, or the votes split), the next member proposes in a new round. A member locked on a seal keeps voting for it in later rounds, which is what makes two different seals for one epoch impossible while members holding less than a third of the weight misbehave. A validator writes each vote to disk before sending it (`seal_votes.bin`), so a restart cannot make it vote twice.

**There is no fallback.** If members holding more than a third of the committee's weight are offline, the epoch stays open until enough of them return. There is never an uncertified seal, and no node outside the committee can seal in its place.

- **Prolonged silence (`SR-20`):** under prolonged silence (`>= 72 hours` / `4,320` intervals) with at least `64` verified CPU shares (`quorum_threshold_after_silence`), the required certificate weight steps down gradually while enforcing a strict majority floor (`floor(W / 2) + 1`) so two disjoint groups can never both certify.
- **Safety during stalls:** payments already final stay final; no epoch closes and nothing is minted while the committee is short. Because each seal elects the next committee from the miners it pays, an absent member drops out at the next seal as long as the rest still hold a quorum.

**Epoch 0** is the one epoch with no committee before it. It is valid by work alone: its seal needs shares from at least the configured number of distinct node authors (`min_quorum_peers`, never fewer however long a node waits), and it settles no fees. Its authors become the first committee.

**Nodes that start together seal one Epoch 0** (`crates/xcr-node/src/mesh_node/seal_agreement/genesis.rs`). Mainnet's nodes leave standby at the same moment, and any of them could seal an Epoch 0 from the miners it happens to have heard. Three rules keep them on one:

1. **Epoch 0 runs its full open window (`[LB-2]`).** No node seals Epoch 0 before the network's minimum open window has elapsed (`MAINNET_MIN_GENESIS_OPEN_SECS = 1_800` — a 30-minute Mainnet Epoch 0 open window; `120 s` on `TestnetBeta`) so worldwide zero-seed peers finish LAN + Mainline DHT discovery before sealing, nor while a newly heard miner is still within the short grace window of item 2 above.
   - Authors then take turns in address order, 12 seconds apart: the first seals, and the next seals only if no seal has reached it. A node that already received an Epoch 0 seal from a peer does not seal its own.
   - A standalone development node (`xcr-console daemon`, needing only its own work with no peers or seeds) has nobody to agree with and seals Epoch 0 at once.
2. **Epoch 0 is judged like any seal.** A node still in Epoch 0 follows a peer's Epoch 0 seal only if it is dated close to the node's own clock and credits every miner the node has known of for a short while with at least the work it knows of (the same check as item 2 above).
   - A seal made before the node's own Epoch 0 opened is history: the node joined a network already under way and takes it by its work (§4.2.3). A node that refuses a seal catches up through certified seals instead.
3. **Provisional Epoch 0 and bounded launch convergence (`[LB-1]`).** If two Epoch 0 seals are made anyway, a node holding an uncertified provisional Epoch 0 may leave it for another chain (§4.2.3) when members of its own Epoch 1 committee holding more than a third of that committee's weight have signed the other chain.
   - During the bounded initial launch convergence window (`MAINNET_GENESIS_CONVERGENCE_EPOCHS = 60` epochs on Mainnet, `10` on `TestnetBeta`, persisted in `convergence_witnesses.bin` / `XCRCWW01`), disjoint zero-seed islands that never discovered each other during Epoch 0 converge deterministically onto the branch with greater verified cumulative physical PoNC work before certified finality governs exclusively.

**What a seal commits to.** The committee votes on a seal's id, the hash of its **header** (`XCR.MESH.SEAL.V6`, bound to the network's `chain_id` and genesis hash; `crates/consensus/xcr-epoch-kernel/src/seal.rs`):

- the epoch it closes and that epoch's seed;
- the id of the seal before it (zero for Epoch 0), so seals form a chain;
- its time;
- the digest of its body: the operations it runs, the reserves, the fees it settles, every share it pays and (on networks with the supply line) the updated trailing fee year (`XCR.MESH.SEAL_BODY.V3`, extending `V2` / `V1`);
- consensus-committed `XCRR` structured TLV extensions (`RPO_COMMITTEE_ROOT_EXT_MAGIC`, `40 B` in `SealHeader.extensions`, `xcr-wire-protocol/src/p2p/sync_envelopes.rs`) anchoring Suite-`0x04` `XCRRCA01` checkpoints;
- what applying it leads to: the next epoch's seed, the root of the committee it elects (`XCR.MESH.COMMITTEE.V1`: each member's address, key and weight) and the Security Endurance Pool afterwards.

A member computes that outcome itself from the seal's shares before it votes, and votes only if the proposal names the same one. Proposals and votes are signed for the network and its genesis (`XCR.CONSENSUS.SEAL_PROPOSAL.V2`, `XCR.CONSENSUS.SEAL_VOTE.V3` and legacy `V2`), so a certificate from another network or another run proves nothing here.

**The ledger's state root is attested, not committed.** Payments (§4.3) are not ordered by seals, so two honest nodes may hold different ledgers at the moment a seal applies, and the seal id cannot name a ledger root.

Instead, each precommit carries and signs the root of the state its signer held right after applying the previous seal (`XCR.NODE.SNAPSHOT_ROOT.V1`: the ledger's state root plus unsettled fees, finalized transaction ids, reward tallies, and the seal's contents), so nothing a joiner adopts is left unproven. Every node keeps each seal header with its certificate in its data directory (`seal_chain.bin`), and on restart resumes from the latest one it holds.

A node that falls behind catches up through the chain of certified seals (§4.2.3).

#### 4.2.1 Contract operations run in the seal's order, at the seal's time
A **contract operation** is any request that changes contract state: an HTLC, a payment channel, a pool swap, an order, a handle, a vault withdrawal, a cancellable send, opening an Account, or claiming a stealth output into an Account.

Because an operation's result often depends on ordering (two swaps on one pool, two claims on one drop) and time (an expiry or deadline), running operations locally upon arrival would diverge across nodes. Therefore **no node runs a contract operation when it arrives** (`crates/xcr-node/src/mesh_node/contract_ops.rs`):

1. **Submit.** A wallet sends the operation to any node, which dry-runs it against the current ledger without mutating state. An operation that would change nothing (bad signature, expired lock, already done) is answered immediately with the reason; any other is held, relayed to peers, and reported as pending.
2. **List.** The seal proposer re-checks held operations and selects valid ones (`select_ops_for_seal`, at most 256 per seal; the rest wait for the next), reserving up to 64 priority slots for urgent safety actions (vault cancellations, inheritance vetoes, co-pilot cancellations) and ordering general operations by fee density (`LaneFeeMarket`).
   - Together with the operations, the proposer lists what the seal **reserves** for them (§4.2.2). The list, its order, and its reserves are part of what the committee votes on, and members vote only if they hold every listed operation—ensuring any decided seal's operations can be fetched from its signers.
3. **Run.** Every node applying the seal executes the listed operations in exact order at the seal's timestamp, then pays out matured obligations (cancellable sends past their window, matured vault withdrawals, due tranches and refunds of milestone pledges). Nothing depends on the node's local clock or arrival order; an operation invalidated by an earlier one in the list changes nothing on every node alike.
4. **Answer.** Each node keeps the newest 8,192 operation results in memory and in a local file (`contract_receipts.bin`) so restarts still answer prior wallet queries. The SDK automatically polls with the same request until the seal runs it. This file is a local cache, not consensus state: losing it costs only a ledger check, never funds.

An operation therefore confirms when its epoch is sealed: within a minute on public networks, and within a second on a development node (`xcr-console daemon`). Payments (§4.3) stay final in a fraction of a second. Epoch 0's seal lists no operations because no committee exists yet to order them.

#### 4.2.2 An operation and an instant payment never take the same money
Payments (§4.3) are not ordered by seals: a payment is final the moment a quorum votes for it, and each node applies it when heard. Without coordination, an Account's owner could send a payment to a shop and simultaneously submit a contract operation locking the same balance, causing nodes to diverge depending on arrival order.

Three rules prevent this (`crates/xcr-node/src/mesh_node/payment_guards.rs`, `crates/xcr-wal-store/src/ledger.rs`):

1. **A seal reserves what its operations spend.** For each operation, the proposer records which Accounts it debits alongside each Account's current payment nonce (at most 192 Accounts per seal), and for stealth claims records the output and held amount (at most 64 outputs).
   - **Wait-for-nonce & spend fence:** a node runs the seal's operations only once every reserved Account reaches that exact payment nonce and every reserved output holds at least that amount (fetching missing payments from peers first). While operations run, the ledger rejects any record that debits or alters spending rules for an unreserved Account, on every node alike.
   - **Credits, claims, and estates:** crediting *into* any Account is always allowed (credits commute with payments). A claim takes exactly the reserved amount (leaving later credits for a future claim). Estate payouts (expired Heartbeat Legacy Splits or finalized estates with new inflows) empty the owner's Account, so they are reserved the same way; unreserved estates wait for a later seal on every node alike.
2. **A payment vote binds the seal vote.** While a validator has voted for a payment it has not yet seen applied, it refuses any seal reserving the payer's Account at or before that payment's nonce. A proposer defers such operations to a later seal, and the validator actively collects the missing payment votes from the committee so an unfinished payment cannot stall an Account for long.
3. **A seal vote binds payment votes.** From the moment a validator accepts a seal as valid until the epoch closes, it votes for no payment from any Account that seal reserves. A wallet paying from a reserved Account during that brief window is told to retry.

Because a final payment and a decided seal each require more than two thirds of the committee's weight, they share at least one honest validator. Whichever vote that validator cast first (rule 2 or rule 3) prevented it from casting the other, so every node applies an Account's history in one deterministic order: its first *n* payments, the seal reserving it at *n*, then its later payments.

**Crash safety.** Both rules survive restarts: before signing, a validator durably writes each payment vote and each reserved Account to `payment_guards.bin` (format `XCRPGRD2`, paired with `payment_guard_slots.bin` / `XCRPGSL1`, 4,096-entry payload cap). If the journal cannot be written, the validator does not vote.

**Scope limits.** For a payment sent in the final moments of an epoch, safety relies on the outgoing and incoming committees sharing honest members holding more than a third of the weight (which holds under smooth cohort rotation). An Account owner who signs two conflicting payments with the same nonce can still freeze their own Account without affecting anyone else.

#### 4.2.3 Catching up through the chain of certified seals
A node that falls behind, or joins late, never takes a peer's word for the epoch, its seed, its committee or its ledger (`crates/consensus/xcr-epoch-kernel/src/seal_chain.rs`, `crates/xcr-node/src/mesh_node/sync_handlers.rs`):

1. **Snapshots at seal boundaries.** Right after applying a seal, a node pins a copy of its ledger with the header (keeping the last two) and serves it only once the *next* seal's certificate attests that pinned root; until then it replies not-ready so joiners retry without blaming the peer.
   - Each pinned snapshot is also persisted by a background thread (`seal_snapshots/<epoch>.bin`, with check hash, keeping the last two; `crates/xcr-node/src/mesh_node/seal_snapshot_store.rs`), so restarted nodes can serve joiners immediately—vital after coordinated upgrades or committee stalls.
2. **The chain.** Alongside a snapshot, the peer sends a chain of seal headers from Epoch 0 to the seal after the snapshot, each with its proof, elected committee, and required signer key bundles: Epoch 0's seal, one link per handed-over checkpoint (below), and every seal since the last checkpoint.
3. **Checks.** The joiner starts from its latest trusted point (its latest certified seal, latest checkpoint seal, or Epoch 0), which must appear with the exact same id (any mismatch is a fork).
   - Every subsequent seal must link cleanly (epoch, previous id, seed, time), elect a well-formed committee matching its header root, and carry a certificate verifying against the prior seal's committee.
   - Checkpoint links follow the previous checkpoint and verify via their handover certificate; Epoch 0 is checked by its PoNC work and recomputed outcome. Any gap, broken link, fork, or invalid certificate refuses the entire snapshot.

   **The one exception: a provisional Epoch 0.** A node whose only seal is an uncertified Epoch 0 (in Epoch 1, with no Epoch 1 certificate yet) may switch to a chain from a *different* Epoch 0 only when members of **its own** Epoch 1 committee holding **more than a third** of that committee's weight have signed the rival chain (via a precommit or handover checked against their keys in the node's own committee, `xcr_epoch_kernel::seal_chain::backs_rival_genesis`).
   - Within the bounded initial launch convergence window (`[LB-1]`: `MAINNET_GENESIS_CONVERGENCE_EPOCHS = 60` epochs on Mainnet, `10` on `TestnetBeta`, persisted in `convergence_witnesses.bin` / `XCRCWW01`), disjoint zero-seed islands that never met during Epoch 0 reconcile deterministically to the branch with greater verified cumulative physical PoNC work before certified finality governs exclusively.
   - The adopted chain is still checked from Epoch 0 and attested by its next seal's certificate (step 4). Once past the bounded convergence window, a node that has applied any certified seal never accepts a chain that forks from it.
   - **Why the own-committee check is safe:** any minority group can mine its own Epoch 0 and self-certify seals, so certificates alone cannot pull a node off its Epoch 0. Requiring more than a third of the *node's own* Epoch 1 committee ensures at least one honest member moved over—meaning the old committee can no longer certify its chain without double-signing. A provisional node requests a rival chain only upon seeing a signature from its own committee (never on bare shares), counting the third across the full supplied chain.
4. **The state root.** The joiner imports the ledger into a staging file, computes its state root, and digests all remaining snapshot items in arrival order (excluding the certificate-proven chain and self-verifying account key bundles). It adopts the snapshot only if precommits in the next seal's certificate holding **more than a third** of that committee's weight attest that exact combined root—guaranteeing at least one honest signer held that ledger. Otherwise the snapshot is refused and the peer is set aside.

**Checkpoints and handovers.** Because each certificate carries up to 21 hybrid signatures (~50 KB) and committees rotate every epoch, storing every seal from Epoch 0 would grow by tens of gigabytes per year.
- **Daily checkpoints:** every 1,440th epoch (~1 day; every 8th on devnet, `checkpoint_interval`) is a **checkpoint**. When applying a checkpoint seal, each member of the *previous* checkpoint's committee signs a handover (`XCR.CONSENSUS.SEAL_HANDOVER.V1`, covering both checkpoint epochs and ids, network-bound) until a quorum forms a **handover certificate** (`crates/consensus/xcr-consensus/src/seal_bft/handover.rs`, `crates/xcr-node/src/mesh_node/handovers.rs`), recorded in `seal_chain.bin` and gossiped.
- **Compact sync (~40 MB/year):** a joiner trusting a checkpoint verifies one handover link per day plus the seals since the last handed-over checkpoint—about 40 MB per year instead of tens of gigabytes.
- **Security and graceful degradation:** two conflicting handovers from one checkpoint require >1/3 of that checkpoint committee to sign falsely (same bound as seal BFT), assuming >2/3 of a checkpoint committee remains honest for one checkpoint interval; later key leaks cannot overwrite the first recorded handover. If a checkpoint committee never gathers a handover quorum, nodes simply retain and serve every seal after the last handed-over checkpoint.

**What a node keeps.** A node keeps Epoch 0's seal, segmented checkpoint links (recent checkpoints plus logarithmic milestone anchors, with handovers replacing full certificates once formed), every seal after the latest handed-over checkpoint at least three seals back, and a bounded `SealChainStore::bundles` hot cache (4,096 entries in RAM backed by a sharded `validator_bundles/` disk archive) (`crates/xcr-node/src/mesh_node/seal_chain_store.rs`). Memory and disk stay bounded over centuries.

**No uncertified sync triggers.** "More work wins" is gone: snapshots are adopted solely on certificates, never on work claims, and future-epoch share plausibility checks are gone. A future share only prompts a cheap, rate-limited query (at most twice per second per peer) for the missing seal; full state sync begins only after a peer proves the network sealed that epoch with a valid certificate or `SealLinkProof` (seal or checkpoint handover) chaining from the node's last seal or checkpoint. A flood of fake future shares triggers zero syncs.

**Scope limits:** a brand-new node relies on peers for which Epoch 0 is real (weak subjectivity) until a genesis seal is pinned in the release; served checkpoint chains grow by one link per day; and under heavy continuous payments a joiner may wait a few epochs for a snapshot root attested by enough members.

#### 4.2.4 Opening an Account, and what an Account may spend
**Only an Account's own key opens it.** A registration (`RegisterAccount`) is signed by the Account's key over the address, daily limit, starting grant (test networks only; zero on Mainnet), and network (`XCR.POCKET.REGISTER.V1`, `crates/contracts/xcr-contracts/src/account_registration.rs`). Invalid signatures are refused, so nobody can open an Account for someone else's key or set their daily limit, and registrations cannot replay across networks. Re-registering an existing Account changes nothing.

- **Why explicit registration exists:** it lets owners set their daily limit before funds arrive, lets wallets open destination Accounts, and distributes test grants—while remaining signed and capped at 256 operations per seal so third parties cannot create free state.
- **Claim-triggered creation:** an Account can also open atomically when its owner signs to claim a stealth output, held payment, drop, or cheque (e.g., `SettleCheck`), or when a miner's reward Account first receives payouts. Such Accounts always receive the protocol default daily limit (`DEFAULT_ACCOUNT_DAILY_LIMIT`, 250 XCR) and are created in the same WAL record that credits them, preventing half-written operations.

**Every spend counts against the daily limit, on the seal's day.** An Account's daily limit caps combined UTC-day spending from payments and contract operations (`crates/ledger/xcr-state/src/account_spending.rs`):
- Before executing a seal's operations, the node logs the seal's epoch and timestamp (`OpenSeal`, WAL tag 54); every balance-lowering record charges the Account's daily spend on the seal's UTC day (`seal_time / 86,400`), resetting on new days.
- Any record exceeding the remaining daily limit is refused whole before writing, on every node alike—no handler can bypass it.
- **Exemptions & free transfers:** moving funds into the owner's own Safety Vault (`UpsertVaultState`) or clearing a distributing estate is exempt so owners can always rescue funds above their daily limit ([LONG_TERM_SUSTAINABILITY.md](LONG_TERM_SUSTAINABILITY.md) #25). Free daily transfers must name the exact seal UTC day, preventing a sender from stacking adjacent days' allowances (nine in one day).

**Liveness for inheritance plans.** A spend proves owner liveness (Heartbeat Legacy Splits) at a consensus epoch every node agrees on: the seal's epoch for operations, and the certification epoch recorded in the log for payments—never the local epoch at arrival. A payment applied after a seal starts an estate claim cancels that claim only if the claim could not have started had the payment been known, keeping all nodes identical regardless of arrival order.

**The state root commits to the limit.** An Account's state-root leaf (`XCR.STATE.POCKET_LEAF.V5`, `account_leaf_hash`) commits to its address, active `public_key` (`[scheme], merkle_root`), `LE_128` balance, nonce, `LE_128` daily limit, `LE_128` daily spend, current day, `last_touched_epoch`, and `aux_commitment` (`key_record_commitment`). Nodes disagreeing on spending limits or active keys cannot certify the same seal, and light-client proofs (`LightAccountProof`, leaf `XCR.LIGHT.ACCOUNT_LEAF.V4`) prove all of these fields together ([KEY_ROTATION_PLAN.md](KEY_ROTATION_PLAN.md)).

**Free transfers.** Three transfers a day from an Account pay no fee (`FreeDailyTransfer`), provided each leaves at least 1 XCR in the Account (`FREE_TRANSFER_MIN_BALANCE_BITS`, measured after the transfer). An Account's balance is already its unlocked money; funds locked in contracts are not counted.

#### 4.2.5 Seal time: a floor and a cap per seal
A seal's time is consensus time: the epoch and the UTC day its operations run at, daily limits, and every timelock, expiry and estate window measured in seconds. A member checks it against the previous seal's time and its own clock (`judge_seal`, `crates/consensus/xcr-epoch-kernel/src/seal.rs`):

- **Floor:** at least one second later than the previous seal, the resolution of seal times, so seal times strictly increase. Test networks whose epochs are shorter than a second keep only "not earlier", since each seal taking a new second would run ahead of every clock.
- **Cap:** at most three epoch lengths later (`SEAL_TIME_CAP_EPOCHS`, `seal_time_cap_secs`, rounded up to whole seconds; 180 seconds with 60-second epochs). One epoch is the seal's own; the second covers rounds that fail and a seal slow to spread; the third lets consensus time that has fallen behind catch up at twice the speed clocks run. So even a quorum whose host clocks were all moved (spoofed NTP or GNSS) moves consensus time by at most three epochs per seal, and no single seal makes every timelock expire at once.
- **Clock:** at most 10 seconds ahead of the member's clock, and, when first proposed, at most 30 seconds behind it, except for a seal dated exactly at the cap: that is consensus time catching up (after a halt, say), and it may be any distance behind.

A proposer dates its seal by its clock kept between the floor and the cap (`proposed_seal_time`), so after a halt the network seals at the cap until consensus time has caught up with the clocks. Epoch 0's seal has no previous seal, and only the clock checks apply. The epoch length is the network's (60 seconds on Mainnet and the practice network); every node of a network runs the same one.

**The median clock (active under `median_seal_clock`).** [LONG_TERM_SUSTAINABILITY.md](LONG_TERM_SUSTAINABILITY.md) #10 specifies a compute-weighted median-time-past clock (`ConsensusClock`, `crates/consensus/xcr-consensus/src/bft_median_clock.rs`) fed by signed validator clock readings.

Active from genesis on Mainnet and devnets (and Testnet v2): each committee member persists its `reported_unix` in `SealSafetyState` V3 before signing precommits (`SealVoteV2`, `XCR.CONSENSUS.SEAL_VOTE.V3`). `SealCertificate::weighted_median_unix` computes the compute-weighted median across quorum precommits (resisting `< 1/3` Byzantine clock outliers), and `judge_seal` anchors the next seal's timestamp to that median clamped to the `[+1s, +3 epochs]` floor and cap (`CLAIM-SAFE-10` and `CLAIM-SAFE-10b`).

### 4.3 Path 1: the single-owner fast path (about 150–250 ms)
A single-owner payment changes only the sender's own state, so it needs protection against equivocation rather than a global ordering of unrelated accounts:

1. **Send (half a round trip).** The sender sends a signed `FastTransfer` to the shard's committee.
2. **Lock and vote (half a round trip).** Each validator checks the signature, the daily Account limit, the fee, that `(from, nonce)` is unused and that it has accepted no seal this epoch that reserves the sender's Account (§4.2.2), then locks `(from, nonce)`, records the vote on disk and votes. Votes are **batched**: the validator signs one Merkle root over every transaction it is voting on, and each transaction gets an inclusion proof.
3. **Finality (one round trip in total).** Once votes worth at least $W_{\text{quorum}}$ arrive, they form a `QuorumCertificate` and the payment is final. Peers check the certificate before treating it as final.

**Durability, daily limits, and commit retention:**
- **Never dropped:** a node that cannot apply a final payment yet (waiting for an earlier nonce or the seal opening the sender's Account) holds it and applies it as soon as dependencies arrive.
- **Consensus day for daily limits:** each payment counts against the sender's daily limit on the UTC day its epoch opened (by that opening seal's timestamp, matching §4.2.4), so all nodes reset daily limits identically regardless of local clocks.
- **Peer gossip and disk persistence:** nodes advertise applied payments and fetch missing ones by id or `(sender, nonce)`. Every applied certified payment is kept in memory and persisted in `certified_commits.bin` until the sender's nonce has passed it in both sealed states served to syncing peers (replacing the older 512-entry cap; bounded at 16,384 if seals stall). This is node-local and changes no consensus rule.

#### 4.3.1 Private payments: the pool fast path

**Status: active** in the node, under `fast_pool_spends` (enabled on development networks and in Mainnet's genesis rules; activates on the practice network at rule version 2, epoch 1,000,000 alongside the supply line of §5, requiring upgrade beforehand). Where disabled, pool spends run as contract operations (§4.2.1); deposits into the pool always remain contract operations.

A pool spend hides its sender, recipient, and amount, exposing only its **nullifiers** (one per spent note), note-tree anchor root, fee, encrypted outputs, and any withdrawal Account. Because nullifier sets commute while the note tree is append-only and ordered, a shielded-pool spend ([ZK_COMPLIANCE.md](ZK_COMPLIANCE.md) §3) is **final** after one round trip and **settles** into the note tree when the epoch is sealed:

1. **Send (half a round trip).** The wallet makes the spend proof on the device first (§3 of ZK_COMPLIANCE.md; proving time is extra and comes before sending), then sends the transaction (`PqPoolTransact`) to any node. The node checks it (below) and sends a vote request carrying the whole transaction (`PoolSpendVoteRequest`) to the committee.
2. **Lock and vote (half a round trip).** Each member checks, against its ledger as the seal that opened the epoch left it:
   - the transaction is for this network and genesis, carries no deposit (a deposit takes money from an Account and stays a contract operation), spends at least one note, and pays at least `min_base_fee_bits`;
   - the STARK proof verifies;
   - the root it proves against is an **anchor**: the note-tree root after one of the last 32 seals (`POOL_ANCHOR_WINDOW`). A root from before that window, or one the network never had, is refused;
   - no nullifier is spent, frozen (item 5) or locked by this member to another transaction, and the transaction does not name one nullifier twice;
   - the pool holds what the transaction takes out (the turnstile);
   - the member has not begun voting on this epoch's seal, and has voted for fewer than `MAX_SEAL_POOL_SPENDS / max_committee_members` spends this epoch (146 with a committee of 21).

   It then locks each nullifier to the transaction, writes the lock to disk (`pool_spend_votes.bin`), and votes inside the same signed batch as payment votes over `H("XCR.POOL.SPEND_VOTE.V1", network, genesis, tx id)`, preventing cross-type or cross-network replay.
3. **Finality (one round trip in total).** Votes worth at least $W_{\text{quorum}}$ form the spend's `QuorumCertificate`. The coordinating node answers the wallet and broadcasts the transaction with its certificate (`PoolSpendCommit`). A certified spend is final.

**The conflict rule.** A member votes for at most one transaction per nullifier in an epoch, and only before it begins voting on that epoch's seal. Two conflicting certificates in one epoch would share >1/3 of the committee's weight—at least one honest member—so conflicting spends never both certify while `< 1/3` of weight is Byzantine.

**What the seal does:**

4. **Every voted spend is listed.** The proposer lists all valid pool spends for the epoch in `SealPoolSpends` (at most `MAX_SEAL_POOL_SPENDS` = 3,072 entries), with the seal's reserves committing to the list's digest and length.
   - A member prevotes for a seal only if the list includes **every spend it voted for this epoch** and it holds every listed transaction.
   - Because a certified spend and the seal's prevotes each require a quorum, they share at least one honest member who voted for the spend before voting on the seal. **A decided seal therefore lists every certified spend of its epoch, regardless of proposer behavior.** Per-member vote caps guarantee the union always fits within `MAX_SEAL_POOL_SPENDS`.
5. **Applying the list.** Every node applies the listed spends in order before the seal's contract operations, re-verifying each proof, anchor root, unspent/unfrozen nullifiers, and turnstile.
   - Passing spends apply via `UpsertPqPool` (spending nullifiers, appending outputs, crediting withdrawals, charging fees).
   - **Conflicting spends freeze nullifiers:** if two listed spends share a nullifier (only possible if the sender signed both), neither applies and those nullifiers are **frozen** with the competing transactions recorded. A frozen nullifier is released only by a later seal listing one competitor with its certification from the freezing epoch (at most one can exist). Invalid spends change nothing on every node alike.
6. **Anchors.** After applying the seal, the node records the new note-tree root as the newest anchor and drops the one 32 seals back. Anchors and frozen nullifiers commit to the state root (`XCR.STATE.POOL_FAST.V1`) and persist in the WAL via `SetPqPoolFastState` (tag `61`) plus `AppendPqPoolFastFrozen` (tag `100`, for chunked frozen-nullifier snapshot continuation), so joiners receive them with snapshots (§4.2.3).

**Operational details:**
- **Fees:** paid from inside the pool (the proof's public value balance equals fee plus withdrawal). Charged at the seal—burning the burned share and adding the rest to unsettled fees for the next seal (§5)—conserving supply to the bit. Free daily allowances do not apply to pool spends; fees stay at the network minimum.
- **Recipient visibility:** final in ~150–250 ms via the sender's receipt ([ZK_COMPLIANCE.md](ZK_COMPLIANCE.md) §5.1) or by querying a node (`GetPoolSpendStatus`, returning `voting`, `final` with epoch and encrypted outputs, `settled`, `frozen`, or `refused`). The recipient decrypts its output immediately with its incoming viewing key and can spend it once settled at the next seal.
- **Crash safety:** pool-spend votes and the seal-voting flag persist to `pool_spend_votes.bin` before signing, surviving restarts until the epoch closes.
- **Limits & genesis posture:** capped at 3,072 pool spends per seal (146 votes per member with a 21-member committee; each proof verifies in ~1.4 ms). All pool invariants stay enforced: turnstile, chain binding, 60-bit range checks, native-only `asset_id == ZERO`, unknown-root refusal, and Account daily limits on deposits. Mainnet launches with `shielded_pool_deposits: true` from Epoch 0 ([ZK_COMPLIANCE.md](ZK_COMPLIANCE.md) §3), protected by Suite `0x02` SHA3-384 STARKs, the turnstile, and `CleanSet` (`XCS3`); custom schedules with `shielded_pool_deposits: false` refuse deposits while keeping spends and withdrawals open.
- **Scope limits:** anonymity set is bounded by the chosen anchor (wallets should use the newest anchor); double-signing freezes the note until one spend is certified; pool spends and Account payments do not interact.

### 4.4 Path 2 (active): the quorum-certified three-round BFT DAG
`BftDagEngine` (`crates/consensus/xcr-consensus/src/bft_dag.rs`) and `BftDagCoordinator` (`crates/xcr-node/src/mesh_node/bft_dag_ordering.rs`) order operations on shared, multi-party state—such as order-book and AMM liquidity-pool positions—in three pipelined message rounds (~450 ms) backed by `>= 2f+1` hybrid-signed `DagOrderCertificate`s and durable `dag_votes.bin` anti-equivocation guards.

- **Status: active** in `xcr-consensus` and `xcr-node` under `ProtocolRules::certified_bft_dag_ordering` (active from Mainnet and devnet genesis, and Testnet v2).
- **On-demand execution:** when shared contract operations arrive, the committee advances three DAG rounds (staying completely idle with zero overhead when no contract ops are queued), deterministically linearizes the wave leader's causal cone, and issues a quorum `DagOrderCertificate`.
- **Seal integration (`XCR-02`):** the epoch seal places every certified DAG wave first in exact `(wave, position)` order (`SealReserves.dag_batches`); honest validators reject any seal omitting or reordering a certified wave, and all nodes execute the batch atomically under `OpenSeal`, `SealReserves`, and `PaymentGuards` (§4.2.1 and §4.2.2). Single-owner payments continue to use the 1-RTT fast path in §4.3. (`ShardedFastPathCluster` remains a standalone library component; per-epoch lifecycle state and seals are driven by `xcr-epoch-kernel`'s `EpochShareDag` and `SealChain`.)

---

## 5. Issuance, the Security Endurance Pool and burning

- **At launch:** supply is exactly zero. Mainnet stays locked until its **genesis time** (`MAINNET_GENESIS_UNIX = 1_798_761_600`, `2027-01-01T00:00:00Z`) and takes its Epoch 0 seed from the first Bitcoin block dated at or after that time. Every node works the Bitcoin block out for itself from Bitcoin headers and must reach the same answer, whichever peer supplied them (`crates/consensus/xcr-consensus/src/btc_genesis.rs`):
  - **Anchored chain.** The launch release pins one deeply buried Bitcoin block, the checkpoint (`MAINNET_BTC_GENESIS_CHECKPOINT`). A proof is every 80-byte header after it, in order, each naming the one before it as its parent. When `MAINNET_BTC_GENESIS_CHECKPOINT` is `None`, the verifier fails closed and `mainnet_bitcoin_genesis_checkpoint_is_pinned` fails; before cutting the launch release, operators confirm the final genesis timestamp and matching checkpoint together ([RELEASE_AND_OPERATIONS.md](RELEASE_AND_OPERATIONS.md) §5).
  - **Real difficulty.** Every header must carry exactly the `nBits` target Bitcoin's rules require at its height, including the 2,016-block retarget if the proof crosses one, and must meet it. A header mined at a target its author chose is refused.
  - **One crossing block.** The seed comes from the lowest-height block after the checkpoint whose time is at or after the genesis time. Bitcoin block times are not sorted, so "a block before the genesis time followed by one after" can occur more than once on the same chain; "the lowest height" occurs once.
  - **Six confirmations.** At least six valid headers must follow the crossing block (`GENESIS_CROSSING_CONFIRMATIONS`). A block that lost a race at that height never collects them. Epoch 0 therefore starts about an hour after the genesis time.
  - **Same answer from any proof.** A longer chain, or one with a different tip, selects the same block. Changing the answer would take a competing branch of seven blocks at Bitcoin's full difficulty. A node that has started Epoch 0 ignores any later proof.
  - Nodes fetch the headers themselves from public Bitcoin peers and pass the proof to each other (`AnnounceGenesisProof`). An operator can also supply it with `xcr-cli unlock-genesis-headers`. A bare block hash unlocks nothing.
- **Issuance** (`phase1_epoch_emission`), one schedule from epoch 0:
  - 100 XCR per epoch in year 1. The part above a 5 XCR tail halves every 525,600 epochs (about a year).
  - That is about 52.56 M XCR in year 1 and 126.1 M after ten years.
  - The tail then adds 2.628 M XCR a year before burns, about 2.1% of supply in year 10, falling slowly as supply grows.
- **The 70 / 15 / 15 fee split:**
  - **70% to workers,** paid to the epoch's Share-DAG contributors.
  - **15% to the `SecurityEndurancePool`,** an on-chain reserve that releases 1/525,600 of its balance per one-minute epoch (stretching to 1/1,576,800 during severe fee droughts via `release_for_epoch_with_inflow`), supporting quiet periods.
  - **15% burned,** removed from circulating supply (`burned = fee - worker - endurance`), except where live supply has come down to the supply line, where the part of it beyond the seal's issuance goes to the `SecurityEndurancePool` instead (`FeeSplit::compute_with_supply_line`; [SUPPLY_MANAGEMENT.md](SUPPLY_MANAGEMENT.md)).
- **The supply line** (`supply_line` in the rule table; [SUPPLY_MANAGEMENT.md](SUPPLY_MANAGEMENT.md)). The 15% burn never shrinks live supply below one year of the fees the network pays (`L = A`, with no tunable parameter—derived purely from settled fees and the one-year clock):
  - **Trailing fee year:** the ledger maintains $A$, updated at each seal by $A' = A - \lfloor A / 525{,}600 \rfloor + U$ (settled fees $U$), reaching steady value $f \cdot 525{,}600$ under constant epoch fees $f$.
  - **Proportional burn & overflow:** the seal splits $U$ `70 / 15 / 15` via `FeeSplit::compute_with_supply_line` (workers keep 70%, pool 15%). Of the burn share $B$, the portion $O = \min(B, M)$ offsets the seal's issuance $M$ (with bounded archival replenishment relief when live supply $S_{\text{live}} < L$ and unreplenished archived coins exist); above $L$, the remainder burns proportionally: $\text{burned} = O + \lfloor (B - O)\max(0, S_{\text{live}} - L)/S_{\text{live}} \rfloor$, while any unburned remainder flows into the `SecurityEndurancePool`.
  - **Anti-spam invariant:** live supply approaches $L$ from above and never crosses it via fee burns; spam cannot halt issuance-offsetting burns, and a self-spamming validator still loses 30%. See [SUPPLY_MANAGEMENT.md](SUPPLY_MANAGEMENT.md) and [SELF_REGULATION.md](SELF_REGULATION.md) for proofs and 1,000-year simulations.
  - **Where it applies:** Mainnet from Epoch 0; the practice network from epoch 1,000,000 (`PRACTICE_RULES_V2_EPOCH`, rule version 2); disabled on local devnets.
  - **Deferred seal-time burning:** on supply-line networks, fees do not burn when charged (`charge_split`, `crates/contracts/xcr-state-transition/src/lib.rs`)—they accumulate in unsettled fees and burn only at the seal (comparing `SupplyBeforeSeal`, `crates/consensus/xcr-epoch-kernel/src/seal.rs`), so every node applying the same seals computes the exact same supply-line split regardless of local payment arrival order.
  - **Committed in the seal:** each seal body appends $A'$ as 16 little-endian bytes (`XCR.MESH.SEAL_BODY.V2`). Validators recompute $A'$ before voting, nodes log it via `SetTrailingFeeEms` (WAL tag 58), and syncing nodes verify it against the seal body.
- **Networks without the supply line** (practice network before rule version 2, and local devnets):
  - Each payment or operation immediately lowers circulating supply by `FeeSplit::compute(fee).burned`, while the unburned remainder (`worker + endurance`) accumulates via `add_unsettled_fee`.
  - The seal settles that sum (`settle_epoch_unburned`) in a `70 : 15` ratio (`FeeSplit::settle_unburned`, workers rounded down, remainder to the pool) with no further burn. An epoch with no work deposits all unburned fees and its own release back into the pool, conserving supply to the bit. (This replaced an older split that double-split unsettled fees; all nodes upgrade together.)

---

## 6. Autonomous difficulty scaling

On networks whose rules set `dynamic_ponc_difficulty` (Mainnet, from Epoch 0; not the practice network), the minimum share difficulty moves with demand. Difficulty is measured in `Q8.8` units: 256 units are one leading zero bit.

- **Raising and smoothing it.** Each epoch's minimum is derived from the previous seal (`derive_epoch_difficulty_q8`, `crates/consensus/xcr-epoch-kernel/src/epoch.rs` in `xcr-protocol`), targeting 192 CPU shares per epoch (`DEFAULT_TARGET_EPOCH_SHARES`) above the floor `min_cpu_zero_bits` (`13` bits on Mainnet genesis) with bounded step clamping (`+1.0 bit/epoch` max upward step, `SR-16`) so single-epoch hash-rate spikes cannot stall the next epoch. The value depends only on the sealed chain, so a node that catches up computes the same one.
- **Share weight above 36 bits.** `canonical_cpu_share_weight_at_q8` counts leading zero bits from a baseline ten bits below the minimum, so weights keep their resolution however high the minimum rises.
- **Lowering it after silence.** While an epoch holds shares from fewer voting authors than the node's quorum setting (`min_quorum_peers`) and has run past its normal length, the node lowers the minimum by one bit for each further interval that passes, down to an emergency floor of three bits (`crates/xcr-node/src/mesh_node/compute.rs`). The remaining miners can then still produce shares.
- **Proving-work cap.** `max_zk_work_share_bps` limits the part of an epoch's settlement and committee weight that `RecursiveZkState` shares may claim while CPU miners are present: 30% on Mainnet (`3_000`), no limit on the practice network. Because Mainnet accepts `RecursiveZkState` shares from Epoch 0 (`recursive_zk_fold_enabled: true`, §2), the 30% cap is enforced from Mainnet genesis so CPU miners retain majority control.

Every node computes each epoch's Q8.8 difficulty purely from the sealed chain via `xcr-epoch-kernel` (`derive_epoch_difficulty_q8` in `crates/consensus/xcr-epoch-kernel/src/epoch.rs`), keeping difficulty derivation deterministic across online and syncing nodes. [LONG_TERM_SUSTAINABILITY.md](LONG_TERM_SUSTAINABILITY.md) covers the long-term analysis.
