<p align="center"><img src="../assets/brand/doc-banner.jpg" alt="Credits (XCR) — shield mark over vertical ∀ cryptographic and mathematical streams" width="100%" /></p>

# Credits (`XCR`): technical whitepaper

**Author:** Sam Keightley
**Version:** 0.5.7 (December 2026) · **Mainnet launch:** `2027-01-01T00:00:00Z` (`MAINNET_GENESIS_UNIX = 1_798_761_600`)

> [!IMPORTANT]
> **Executive Summary**
>
> Credits (`XCR`, symbol `∀`) is a fair-launch, post-quantum digital cash protocol engineered to combine the properties of physical cash with global internet settlement:
> - **Fair distribution from zero:** 0% premine; every credit is earned from Epoch 0 through Proof of Network Compute (`PoNC`) on everyday hardware and on-demand zero-knowledge provers.
> - **Sub-second finality:** Single-owner and shielded payments settle in one network round trip (~150–250 ms over WAN; 15–50 ms median in localhost benchmarks), while shared-state contracts finalize in deterministic 60-second epoch seals.
> - **Private by default, auditable at the edge:** Stealth addresses and a STARK shielded pool protect everyday privacy; optional **Proofs of Innocence** and encrypted **ISO 20022** receipts let counterparties verify compliance without exposing balances or history.
> - **Frozen, self-sustaining monetary rules:** Post-quantum hybrid cryptography (`ML-DSA-65`, `ML-KEM-768`), a `70 / 15 / 15` fee split with a network-set supply line, and immutable Epoch 0 protocol rules (`xcr-protocol`) with no coin-weighted governance or freeze keys.

### Protocol At-a-Glance

| Property | Mainnet Specification |
| :--- | :--- |
| **Mainnet Genesis** | `2027-01-01T00:00:00Z` (`MAINNET_GENESIS_UNIX = 1_798_761_600`, chain ID `xcr-mainnet-2027`) |
| **Initial Supply & Issuance** | `0` premine; starts at `100 XCR`/epoch, bonus above `5 XCR` tail halves every year (`525,600` epochs) |
| **Unit & Precision** | `1 XCR = 100 Chips = 10^12 bits` (`Amount(u128)` exact integer math; `10^-18 XCR` off-chain sub-bits) |
| **Consensus & Finality** | Proof of Network Compute (`PoNC`) 60 s Epoch Share-DAG + compute-elected committees (≤21); ~150–250 ms target (1 RTT) |
| **Cryptography** | Hybrid classical + post-quantum from genesis: Schnorr (`edwards25519`) + `ML-DSA-65`, `X25519` + `ML-KEM-768`, DEEP-ALI/FRI STARKs |
| **Privacy & Compliance** | Default private payments (stealth + STARK shielded pool with turnstile); optional `CleanOriginProof` & encrypted ISO 20022 receipts |
| **Fee Split** | `70%` active workers · `15%` Security Endurance Pool (1–3 yr rationed drip) · `15%` burned (tapered at 1-year fee supply line) |
| **Governance & Immutability** | `xcr-protocol` rules freeze permanently at Epoch 0; post-handover software updates require ≥85% compute support + 30-day review; zero freeze keys |

---

## Abstract

Cash settles instantly, costs nothing to hand over, keeps everyday purchases private, and needs no intermediary—but it cannot travel over the internet. Existing digital alternatives each retain only part of these qualities:

- **Card and bank payments** settle over days and depend on account custodians.
- **Proof-of-work coins** launched fairly, but confirm in minutes on public ledgers.
- **Proof-of-stake chains** require an initial token distribution.
- **Fully opaque coins** create friction for regulated merchants.
- **Stablecoins** depend on central custodians and a single state's monetary policy.

Credits (`XCR`, symbol `∀`) brings these qualities together in one protocol:

1. **A fair launch.** Nothing is premined. Every unit is earned from the first epoch through **Proof of Network Compute (PoNC)**. A protocol-level reward ledger, the **Epoch Share-DAG**, pays solo computers every 60 seconds without mining pools, and scales to dedicated proving servers.
2. **Sub-second finality.**
   - A single-owner payment targets **one network round trip (~150–250 ms over WAN; localhost multi-node benchmarks measure 15–50 ms median)**, confirmed by a committee elected from compute work.
   - Shared-state operations execute in one agreed order when the committee seals the 60-second epoch.
   - Private payments through the shielded pool reach finality in the same single round trip once the device generates its proof; ordinary payments are private by default from Mainnet genesis ([ZK_COMPLIANCE.md](ZK_COMPLIANCE.md) §2).
3. **Privacy by default, with disclosure at the edge.**
   - Payments go to one-time stealth addresses or shielded notes, with no protocol-level freeze keys.
   - Plaintext-amount fast transfers use compact 0-byte range proofs under `IFR-11` (bound to a deterministic plaintext commitment and checked 128-bit `Amount(u128)` arithmetic), while confidential amounts use Curve25519 Pedersen commitments with 672-byte Bulletproof range proofs.
   - An optional shielded pool hides sender, recipient, and amount using hash-based zero-knowledge proofs (STARKs).
   - When a counterparty requires assurance, the wallet can attach a **Proof of Innocence**—a zero-knowledge proof that the private notes spent come from a published clean set, revealing neither which notes nor their amounts—alongside an encrypted **ISO 20022** receipt. Clean sets can also include outputs of payments whose inputs all proved clean, so received funds and change can prove clean again without exposing balances or history.
4. **Quantum resistance from launch.** Accounts, validator votes, multisig, the network handshake, and stealth addresses combine classical and post-quantum cryptography (ML-DSA-65, ML-KEM-768). See [QUANTUM_READINESS.md](QUANTUM_READINESS.md).
5. **Long-term sustainability.**
   - Fees are split 70% to active workers, 15% to a **Security Endurance Pool** (rationed over one to three years), and 15% burned.
   - Inactive accounts are archived into compact Merkle proofs and never expire.
   - `xcr-protocol` Mainnet rules freeze permanently at Epoch 0 (`check_frozen_mainnet_constitution_report` rejects post-launch `RuleSchedule` mutations, `PauseModule` entries, and `Activation::Fixed` on Mainnet); post-handover software upgrades need at least 85% of compute support, with no coin-weighted voting on mainnet. See [UPGRADES.md](UPGRADES.md).
   - A sealed **work rate** records how much verified compute one credit paid for. It moves no credits between people, and there is no basket of prices.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/layered-architecture-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/layered-architecture-light.svg" />
    <img src="../assets/diagrams/layered-architecture-dark.svg" alt="Credits (XCR) layered protocol, runtime, and application architecture" width="100%" />
  </picture>
</p>

---

## 1. Unit, symbol and precision

- **Symbol.** The Double-Bar V (`assets/brand/credit-symbol.svg`) combines `∀` ("for all") and "V" ("verified value") with the parallel bars used in currency signs such as € and ¥.
- **Ticker.** `XCR` follows the ISO 4217 convention of an `X` prefix for currencies not issued by a single state (`XAU`, `XDR`).
- **Precision.** All on-chain values use exact `Amount(u128)` integer arithmetic with twelve decimal places (`10^12` bits per Credit), supplemented by off-chain payment-channel sub-bits:

| Unit | Value in `XCR` | Value in `bits` | Scope |
| :--- | :--- | :--- | :--- |
| **Credit (`XCR`)** | `1.000000000000` | `1,000,000,000,000` (`10^12`) | Primary display & accounting unit |
| **Chip** | `0.010000000000` | `10,000,000,000` (`10^10`) | Everyday retail subdivision (`100` Chips = `1 XCR`) |
| **bit** | `0.000000000001` | `1` (`10^-12 XCR`) | Smallest on-chain `Amount(u128)` unit |
| **sub-bit** | `10^-18 XCR` | `10^-6` bits | Off-chain payment-channel micro-settlement |

---

## 2. Consensus: separating fair participation from fast finality

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/two-speed-consensus-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/two-speed-consensus-light.svg" />
    <img src="../assets/diagrams/two-speed-consensus-dark.svg" alt="Two-speed consensus: Layer A 60-second Proof of Network Compute Share-DAG and Layer B sub-second committee fast path and epoch seals" width="100%" />
  </picture>
</p>

### 2.1 A verifiable fair launch

Mainnet epoch 0 (`xcr-mainnet-2027`) begins at **`2027-01-01T00:00:00Z`** (`MAINNET_GENESIS_UNIX = 1_798_761_600`), anchored to a real, deeply buried Bitcoin checkpoint (`MAINNET_BTC_GENESIS_CHECKPOINT`) pinned 12–72 hours before launch.

- **Before launch:** Mainnet nodes wait in a standby state (`xcr-console genesis-status` reports this), ensuring no work can be performed ahead of time.
- **At launch:** Every node selects the **first Bitcoin block dated at or after the genesis time**—the lowest such block on the chain of Bitcoin headers following the pinned checkpoint, each header verified against Bitcoin's real difficulty, once six more blocks are built on top of it (about an hour later).
- **Fail-closed anchoring:** Whenever `MAINNET_BTC_GENESIS_CHECKPOINT` is `None`, the genesis check fails closed and mainnet cannot start. No server or data source is trusted, and every node arrives at the same block ([CONSENSUS_PONC.md](CONSENSUS_PONC.md)). Its hash seeds the first epoch (`XCR.GENESIS.FAIR_LAUNCH_BEACON.V2`), with circulating supply at exactly zero.

### 2.2 Proof of Network Compute and the Epoch Share-DAG

In each 60-second epoch $E_k$, nodes contribute verifiable work across three workloads:

- **CPU work (laptops, desktops, and servers).** `CpuVm` runs data-dependent 64-bit multiply, rotate, and XOR loops over a scratchpad sized for L2/L3 cache on background threads (Eco, Balanced, or Max in Credits Desktop, or `--threads N`). Rewards scale smoothly with work done, weighted by $w(s) = \lfloor (100 \cdot 256 \cdot 2^z) / d \rfloor$; splitting one machine into many identities earns nothing extra.
- **Proving (GPUs and servers).** `RecursiveZkState` produces epoch state-folding proofs weighted by verified transaction throughput, remaining idle when there are no transactions.
- **Forwarding traffic (active from Mainnet genesis).** Nodes earn verified forwarding rewards backed by hybrid-signed peer receipts, anti-collusion peer caps, $\lfloor\sqrt{\mathrm{credit}}\rfloor$ diminishing returns, and a self-adjusting reward share capped at one half (`PHI_HARD_CAP_BPS = 5,000`). Active from Mainnet genesis under `ProtocolRules::edge_relay_rewards: true` (`CLAIM-GEN-01`), this formula is permanent ([CONSENSUS_PONC.md](CONSENSUS_PONC.md) §2.3).

Phones do not mine—only nodes do. The former `EarnOnlyCpu` share type for phones is retired, and every network rejects it.

Shares meeting the share target $T_{\text{share}}$ enter the `EpochShareDag` directly. When the epoch closes, new issuance $M(E_k)$, the workers' 70% of fees $F_{\text{worker}}(E_k)$, and the Security Endurance Pool's release $D_{\text{endurance}}(E_k)$ are distributed in proportion to each contributor's weight:

$$R_i(E_k) = \left( M(E_k) + F_{\text{worker}}(E_k) + D_{\text{endurance}}(E_k) \right) \cdot \frac{W_i}{\sum_j W_j}$$

### 2.3 Committees, the one-round-trip fast path and epoch seals

- **Committees.** Each epoch's committee (up to 21 members) is drawn by a weighted lottery with cohort rotation, seeded by the epoch seed, from contributors in the recent Share-DAG window.
  - When three or more validators serve, no single machine's voting weight may exceed one third (`<= total / 3`, and strictly `< total / 3` when four or more serve).
  - `xcr-consensus` supports assigning validators to $S = 2^b$ shards by address prefix (`ShardedFastPathCluster`); the node does not shard validators today.
- **Fast path.** A single-owner `FastTransfer` changes only the sender's own state and needs no global ordering. Each validator:
  1. locks `(from, nonce)`;
  2. checks the signature, the plaintext commitment (or optional 672-byte Bulletproof), the daily limit, and the fee;
  3. records the transaction in its write-ahead log;
  4. returns a vote.

  Votes are **batched**: a validator signs one Merkle root covering every transaction it votes on, and each transaction receives an inclusion proof. A quorum of votes forms a `QuorumCertificate`, targeting **one network round trip (~150–250 ms over WAN; 15–50 ms median in localhost benchmarks)**.
- **Private payments.** A shielded-pool spend uses the same one-round-trip vote: each validator locks the spend's nullifiers instead of `(from, nonce)`, checks its STARK proof and anchor, and votes in the same batch.
  - The certified spend is final immediately; the epoch seal must list every spend the committee voted for and places its outputs in the note tree.
  - Proof generation runs on the user's device before sending and is not part of the network round trip. Ordinary payments are private by default from Mainnet genesis (`shielded_pool_deposits: true`, `fast_pool_spends: true`); see [CONSENSUS_PONC.md](CONSENSUS_PONC.md) §4.3.1.
- **Epoch seals.** An epoch closes when its committee agrees on a **seal** via propose, prevote, and precommit rounds with a quorum of more than two thirds of committee weight.
  - Contract operations (orders, pool swaps, vault withdrawals, cancellable sends, and so on), opening an Account, and claiming a stealth output do not execute on arrival. Instead, the seal lists them and every node executes them in that exact order at the seal's timestamp—confirming within one minute on public networks.
  - The seal also reserves the Accounts its operations spend from, preventing an operation and an instant payment from spending the same funds ([CONSENSUS_PONC.md](CONSENSUS_PONC.md), sections 4.2 to 4.2.2).
- **BFT DAG.** A quorum-certified three-round pipelined BFT DAG (`BftDagEngine` / `BftDagCoordinator`, ~450 ms) is active in `xcr-node` (`certified_bft_dag_ordering`), fixing deterministic quorum-certified order over shared contract operations (`DagOrderCertificate`) before atomic execution under the epoch seal's `OpenSeal` and `PaymentGuards`.

---

## 3. Cryptography and edge compliance

1. **Accounts and signatures.**
   - Accounts and validators use hybrid **Schnorr (edwards25519) + ML-DSA-65** signatures; a signature is valid only if both halves verify. An address is a hash of the account's key bundle, published once on first spend.
   - Multisig accounts (`HybridMultisig`) require `k` separate hybrid signatures. Vault guardian keys support both hash-based WOTS+ one-time signatures and stateless post-quantum guardian keys—including hybrid `Schnorr + ML-DSA-65`/`87` and hash-based `SLH-DSA-256s` (`stateless_guardian_keys: true`).
   - Key rotation ships **active from Mainnet genesis (`KeyRotationRules::DEPLOYMENT`)**: accounts can rotate spend keys in place (or register/replace a durable hash-based FORS escape key via `RegisterEscapeKey` / `ReplaceEscapeKey`) without changing their address, committing each `KeyRecord` in `AccountState::aux_commitment` ([KEY_ROTATION_PLAN.md](KEY_ROTATION_PLAN.md)).
2. **Stealth addresses.**
   - The sender combines an X25519 key exchange **and** an ML-KEM-768 encapsulation into a shared secret, deriving a one-time address, a one-byte view tag (a quick check once the wallet recomputes the secret via one ML-KEM decapsulation per output), and an encrypted memo key.
   - Addresses are shared as `address/private:…`, or as a short `xcrsid1_…` code that wallets resolve and verify against its hash.
3. **Pedersen commitments, Bulletproofs and compact plaintext mode (`IFR-11`).**
   - For confidential-amount proofs, amounts commit on Curve25519 as $C = vB + \gamma H$, `BulletproofRange64` proves $v \in [0, 2^{64})$ in **672 bytes** (six inner-product folding rounds), and `ConfidentialTransferProof` checks $\sum C_{\text{in}} - \sum C_{\text{out}} - \text{fee}\cdot B = r_{\text{excess}} H$. Commitment hiding is safe against quantum computers; binding is not ([QUANTUM_READINESS.md](QUANTUM_READINESS.md), section 4).
   - Under `IFR-11`, ordinary plaintext-amount `FastTransfer`, `BatchFastTransfer`, and `DirectStealthTransfer` payments default to a compact **0-byte** range proof bound to a deterministic plaintext commitment and checked 128-bit `Amount(u128)` arithmetic, while optional legacy 672-byte `FastTransfer` Bulletproofs remain accepted ([ZK_COMPLIANCE.md](ZK_COMPLIANCE.md) §2.2).
4. **Shielded pool.**
   - **Zero-knowledge proofs (`xcr-stark`, `xcr-stark-circuits`):** Uses Suite `0x02` DEEP-ALI/FRI STARKs with RPO and SHA3-384 commitments (≥109 bits proven soundness), 60-bit note range checks, and native-only `asset_id == ZERO`. Spends are authorised by the proof itself, so no public key is revealed.
   - **Encrypted notes & viewing keys:** Notes are encrypted to recipients with ML-KEM-768 (paired with a 1-byte view tag on tagged addresses). Incoming (`xcrivk1_`) and full (`xcrfvk1_`) viewing keys let auditors inspect activity without spend authority.
   - **Turnstile & genesis activation:** A protocol-level turnstile guarantees the pool can never pay out more than its public balance. Both shielded-pool deposits and stealth payments ship **open on Mainnet from genesis (`shielded_pool_deposits: true`)**, protected by the turnstile and `CleanSet` (`XCS3`) ([ZK_COMPLIANCE.md](ZK_COMPLIANCE.md) §3).
5. **Proofs of Innocence and receipts.**
   - For a shielded-pool payment, wallets attach a zero-knowledge STARK proof (`CleanOriginProof`) for each spent note, proving membership in an edge-published clean set without revealing which note; the recipient verifies it directly.
   - Clean sets can include the outputs of payments whose inputs all proved clean, so received funds and change can prove clean again. Wallets can also attach an encrypted ISO 20022 receipt readable only by sender and recipient.
6. **Light clients.** An `EpochStateHeader` (204 bytes) plus $O(\log_2 N)$ Merkle branches allow a phone to verify a balance with 204 bytes of header state.
7. **Network transport.**
   - Peers connect via a hybrid handshake (four X25519 exchanges plus ML-KEM-768), and each side proves its hybrid validator key by signing the entire handshake so sessions are established only with authenticated nodes.
   - Sessions are encrypted with ChaCha20-Poly1305 under 256-bit keys. Shared-state changes (new accounts, contract operations, private-pool transactions, and stealth announcements) are acknowledged by each peer and retried until delivered.

---

## 4. Self-custody and the built-in exchange

- **Spending Account.** Everyday funds, protected by the account's hybrid key and a configurable daily limit. Each registered Account receives three fee-free transfers per day.
- **Safety Vault and backups.**
  - **Delayed vault withdrawals:** Vault withdrawals wait 24 hours by default and can be cancelled with `emergency_cancel`.
  - **Cancellable sends:** A sender may attach a 10-minute to 24-hour cancellation window to a payment. Funds leave the sender immediately but cannot be claimed early by the recipient.
    - A cancellation runs at the time of the seal that lists it and must be dated before the window ends; only the sender (or a pre-registered co-pilot) can cancel, returning funds strictly to the sender.
    - Every node settles the payment at the first seal dated 5 minutes or more after the window closes, ensuring deterministic agreement across all nodes. Ordinary payments remain final in one round trip.
  - **Keystore (`XCRENC06`):** Every wallet file—with or without a duress PIN—uses the two-slot `XCRENC06` format with Argon2id (RFC 9106, 64 MiB, 3 passes) per slot and ChaCha20-Poly1305 sealing, making a file with a decoy indistinguishable from one without. Older `XCRENC01`–`XCRENC05` files still open and upgrade automatically on unlock.
  - **Recovery & offline signing:** Shamir backup shares (over GF(256)) protect recovery phrases. `k`-of-`n` multisig accounts, offline QR signing (`xcrsigned2_`, displaying a full hybrid signature across a short QR sequence), and pre-signed transfers (`xcrpresigned1_`, which remain valid while the account continues spending) are built in.
- **Further payment forms.** Each is a contract operation in `xcr-contracts` or a wallet feature built on those operations:
  - **Payment lanes & channels:** Lanes keep pre-signed transfers valid alongside ongoing spending; channels support high-frequency micro-payments to one payee.
  - **Metered cheques:** A payer signs a ceiling and a running total; the payee cashes the latest total once.
  - **Milestone pledges:** Group pledges paid in two to four tranches, with veto power for backers holding more than half the pledged amount.
  - **Cash links:** Payments sent as a link (optionally PIN-protected) that return to the sender if unclaimed.
  - **Wallet safeguards:** A new-recipient shield converting risky transfers into cancellable sends, co-pilots who can cancel sends, guardians who can cancel duress vault withdrawals, group tabs for splitting costs, and an estate seal splitting an inheritance kit among guardians.
- **Exchange and assets.**
  - Fixed-supply tokens and `CredScript` two-of-three escrows for cash trades.
  - Constant-product liquidity pools and an on-chain limit order book, with swaps routed automatically to whichever yields the better price.
  - Trade-only restricted keys for market makers, scoped to one token and owner-defined price, volume, and fee limits.
  - Atomic swaps (SHA-256 hash time-locks) with Bitcoin, Lightning, and Litecoin (open on Mainnet), plus EVM chains (practice network pending external contract audit). See [BITCOIN_ETHEREUM_XRP.md](BITCOIN_ETHEREUM_XRP.md) for how swaps keep the project out of custody.

---

## 5. Sustainability and phased stability

### 5.1 The 70 / 15 / 15 fee split

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/fee-split-and-supply-line-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/fee-split-and-supply-line-light.svg" />
    <img src="../assets/diagrams/fee-split-and-supply-line-dark.svg" alt="70/15/15 fee split, Security Endurance Pool rationing, and the network-set 1-year fee supply line" width="100%" />
  </picture>
</p>

Every fee is divided by `FeeSplit` and `SecurityEndurancePool`:

- **70% to workers:** Paid to that epoch's Share-DAG contributors.
- **15% to the Security Endurance Pool:** An on-chain reserve releasing `1/525,600` of its balance each minute—stretching to `1/1,576,800` (a three-year horizon) during severe fee droughts via `release_for_epoch_with_inflow`—to smooth rewards through quiet periods.
- **15% burned (with supply-line protection):** Removed from circulating supply. Together with the endurance share, 30% of every fee is an immediate cost, discouraging circular spam.
  - Once live supply (excluding unreplenished archived balances) reaches one year of settled fees (the **supply line**), any burn beyond each epoch's issuance redirects to the Security Endurance Pool instead, tapering smoothly as live supply nears the line (with bounded archival replenishment relief below the line).
  - Fees can never shrink live supply below what a year of network use requires; the line derives solely from settled fees with no parameter to tune ([SUPPLY_MANAGEMENT.md](SUPPLY_MANAGEMENT.md)).

### 5.2 Archiving and governance

- **Dormant accounts.** Accounts inactive for at least two years on test networks or 25 years on Mainnet are never taxed or forfeited. When state archival is enabled, they move out of validators' active memory into a 32-byte `ArchiveRoot` and revive in one round trip with a compact inclusion proof (under 1 KB).
- **Immutable Epoch 0 rules.** Once Mainnet launches at Epoch 0 (`2027-01-01T00:00:00Z`), `xcr-protocol` Mainnet rules freeze permanently:
  - `check_frozen_mainnet_constitution_report` rejects any post-launch `RuleSchedule` mutation or `PauseModule` entry on Mainnet, and `Activation::Fixed` is unconditionally forbidden on Mainnet (applicable only to testnet and devnet).
  - Post-handover software and runtime upgrades require at least **85% of compute** support over a 30-day signalling window, followed by a 30-day review period for users.
  - The emission schedule, 0% premine, and absence of freeze or clawback can never change, and Mainnet has no coin-weighted parameter voting ([UPGRADES.md](UPGRADES.md)).
- **Upgrades cannot touch the money.** Whoever signs or votes for an update decides only which release is offered, never what it may do to monetary rules. All five safeguards—including two-sided holder consent alongside the open shielded pool—ship active from Mainnet genesis:
  1. Every running node verifies each candidate against the money rules (emission, seal-only issuance, no premine, balances, pool turnstile) and rejects violations.
  2. Each node runs the candidate beside itself on live traffic for a day and refuses it on any divergence.
  3. Nodes automatically roll back to the previous version if network performance degrades.
  4. Nothing installs without a public notice period.
  5. Holders consent privately via zero-knowledge proofs over coins held before the proposal: they can veto a change but never initiate one ([UPGRADES.md](UPGRADES.md) §12).

### 5.3 Issuance and the work rate

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/emission-and-supply-curve-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/emission-and-supply-curve-light.svg" />
    <img src="../assets/diagrams/emission-and-supply-curve-dark.svg" alt="Credits (XCR) emission schedule and cumulative supply curve from Epoch 0 through tail issuance" width="100%" />
  </picture>
</p>

There is one monetary phase, starting at Epoch 0:

- **Declining issuance + perpetual tail.** Issuance begins at `100 XCR` per epoch, and the bonus above a `5 XCR` tail halves every year (`525,600` epochs):
  - **Year 1:** ~52.56 M XCR · **Year 2:** ~80.15 M XCR · **Year 5:** ~109.9 M XCR · **Year 10:** ~126.1 M XCR.
  - **Tail era:** After year 10, the tail adds `2.628 M XCR` per year before fee burns (~2.1% of supply in year 10, falling to ~1% around year 60 and ~0.5% after ~160 years). Fee burns can offset this tail but never reduce supply below the supply line (§5.1).
- **Work rate (`WorkPerCreditEma`).** Each seal publishes how much verified work one credit paid for that epoch, smoothed and stepping by at most 1% per seal (`xcr-consensus` in `xcr-protocol`). The lifecycle engine folds each seal into that rate. People do not lend credits to each other, and the nine-pillar price basket is withdrawn.
- **Software release handover.** Release keys govern when an update can be offered; there is no second monetary phase.
  - While the compute a node has observed is too small or too concentrated for one author to be unable to block a vote, the node installs a signed release once the shadow run agrees, and compute cannot veto.
  - Once the node observes a full window where every author holds 15% or less, it installs only when 85% have signalled for a reproducible build of one source with one toolchain and the grace period has passed.
  - The trial process inherits no secrets: a shadow run that opens a socket, accesses the node identity, or prints anything other than a checkpoint is refused. Nodes follow the keyholders' signed replacement policies ([UPGRADES.md](UPGRADES.md) §11).

The work rate is not a promise that a credit will buy the same goods next year—it is simply a measurement of the compute the network proved. See [FINANCIAL_REGULATION.md](FINANCIAL_REGULATION.md) section 2.6.
