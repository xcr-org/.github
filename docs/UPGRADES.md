<p align="center"><img src="../assets/brand/doc-banner.jpg" alt="Credits (XCR) — shield mark over vertical ∀ cryptographic and mathematical streams" width="100%" /></p>

# Upgrades

**Applies to:** `core-0.5.7` · **Last updated:** 20 December 2026

> [!IMPORTANT]
> **Executive summary — Frozen Mainnet Protocol Invariant:** Mainnet (`xcr-mainnet-2027`, launching **`2027-01-01T00:00:00Z`**, `MAINNET_GENESIS_UNIX = 1_798_761_600`) ships with all protocol features enabled at Epoch 0, and `xcr-protocol` locks permanently read-only before launch. `Activation::Fixed`, `Activation::PauseModule`, Mainnet `RuleSchedule` mutations, and Mainnet `protocol_version` changes are forbidden on Mainnet (`check_frozen_mainnet_constitution_report` in `xcr-epoch-kernel` and `check_frozen_mainnet_release` in `xcr-wire-protocol`). Post-launch Mainnet releases are strictly **Tier 1** client/gateway releases or **Tier 2** signed node-binary updates (`xcr-core` / `xcr-console`) carrying identical consensus rules. The `RuleSchedule` activation mechanics in §1–§4 apply to pre-launch development and non-Mainnet schedules (`TestnetBeta`, `LocalDevnet`, or custom test schedules).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/governance-upgrade-pipeline-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/governance-upgrade-pipeline-light.svg" />
    <img src="../assets/diagrams/governance-upgrade-pipeline-dark.svg" alt="Credits (XCR) governance and self-update pipeline showing frozen Mainnet consensus, reproducible builds, Phase 1 to Phase 2 handover, and five-gate node verification" width="100%" />
  </picture>
</p>

### 5-gate self-update safeguards at a glance

Every running node enforces these five autonomous gates before and after installing a node-binary update (§12). No signature or compute vote can bypass them:

| Gate | Mechanism | What it verifies or enforces |
| :--- | :--- | :--- |
| **1. Constitutional money-rule check** | `--constitution-report` + sealed money guard | Verifies emission across 4,096 epochs, 64 fee splits, money-creation refusals, pool turnstile, and Frozen Mainnet invariance; refuses any violation before install |
| **2. Live shadow replay** | `--shadow-replay` (low-priority isolated process) | Replays the node's own WAL read-only for **1,440 consecutive agreeing seals** (1 day of live traffic; 60–1,440 with `required_by_epoch`); rejects on any state-root or money-total mismatch, socket open, or 10-minute silence |
| **3. Two-sided holder consent** | `holder_signal` STARK + `SetHolderTally` | Private ZK proofs over shielded notes unspent 30 days before signalling; holders can veto a signalled change (`no > yes` and `no >= 10%` of snapshot pool value) without revealing identity, never initiate one |
| **4. Automatic rollback** | Health watch (`xcr-console.prev` + `update_boot_guard.txt`) | Restores `xcr-console.prev` automatically if the new binary fails to start twice, seals slow by >1.5× and +30 s, confirmations slow by >2× and +0.5 s, or no seal arrives for 10 minutes |
| **5. Public notice & rollout waves** | Canary waves (1% → 9% → 90%) + countdown | Enforces shadow-run wait, rollout wave spacing, 30-day grace (or 24-hour unanimous `n`-of-`n` emergency grace), and public countdown via `xcr-cli node-update-status` |

### Status and launch anchor

- **Implementation status:** The rule schedule, compute signalling (`SetSignalTally`), two-sided holder consent (`holder_signal` / `SetHolderTally`), and the peer-to-peer node updater are implemented and tested. The release authority (`OFFICIAL_RELEASE_AUTHORITY_KEY_HEX` — currently empty `""`, accepting either a solo pinned hybrid launch key `04...` until custodians are added or a `k`-of-`n` policy `05...`) must be pinned before Mainnet self-updates activate (§7, §11). §9 details exactly what works today.
- **Mainnet launch anchor:** Mainnet (`xcr-mainnet-2027`) launches at **`2027-01-01T00:00:00Z`** (`MAINNET_GENESIS_UNIX = 1_798_761_600`), anchored to a Bitcoin genesis checkpoint pinned 12–72 hours before launch. Where this document shows calendar dates, they are worked examples counted from 1 January 2027.
- **File-level boundary map:** For the complete map of what freezes at launch across all 13 repositories — including consensus-critical code outside `xcr-protocol`, wire/upgrade/custody boundaries, and the six standardized source-comment tags — see [POST_LAUNCH_CHANGE_BOUNDARIES.md](POST_LAUNCH_CHANGE_BOUNDARIES.md).

### In brief

- **Mainnet consensus rules freeze permanently at Epoch 0.** `xcr-protocol` is read-only after launch, `Activation::Fixed` and Mainnet `RuleSchedule` mutations are forbidden on Mainnet, and post-launch Mainnet updates are Tier 1 client/gateway releases or Tier 2 signed node-binary updates.
- **Non-Mainnet signalled activation.** On non-Mainnet schedules, nobody holds an upgrade key: a rule changes only when a release defines it **and** at least **85% of compute** signals for it over **30 days**, followed by **30 days** of grace (with fixed-epoch activation restricted strictly to non-Mainnet consensus-bug fixes).
- **Constitutional floor.** The emission schedule, the 0% premine, and the absence of any freeze or clawback can never change.
- **No coin-weighted parameter voting on Mainnet.** Mainnet has no coin-weighted voting on parameters. The practice network keeps advisory **polls**, which record opinion and change no rule.
- **Fail-closed forward compatibility.** Software that is too old says so and refuses what it doesn't understand. It never quietly drops or misreads newer data.
- **Upgrades can't touch the money (§12).** The running node checks every updated version against the money rules (`--constitution-report`, enforcing `check_frozen_mainnet_constitution_report` on Mainnet) and refuses one that changes them, whoever signed it and however the vote went; runs it in a shadow on live traffic before switching (`--shadow-replay`); returns to the previous updated version by itself if the network gets slower; and installs nothing without a public notice period. Coin holders can refuse a rule change privately, never start one (two-sided holder consent ships active from Mainnet genesis alongside the open shielded pool, and the node safeguards run today).

---

## 1. Principles

1. **Every rule belongs to an epoch (and Mainnet's schedule freezes at Epoch 0).** Each network
   (mainnet, the practice network, local devnet) has its own rule schedule. Every check asks for
   the rules in force at a given epoch. On **Mainnet**, the genesis rule entry is permanent and
   immutable (`xcr-protocol` is read-only; no post-launch `RuleSchedule` additions, mutations,
   `Activation::Fixed`, or `Activation::PauseModule` entries are allowed). On non-Mainnet
   schedules, new rules start at an epoch and old data is always checked against the rules of
   its own epoch.
2. **Two ways for a rule to start on non-Mainnet schedules.**
   - **Signalled** (the normal way): compute signals for it, it locks in, then it waits out a
     grace period (§3).
   - **Fixed epoch** (non-Mainnet emergencies only; **forbidden on Mainnet**): a consensus-bug
     fix starts at an epoch written into the release (§4).
3. **No one can change the rules for you.** A change reaches your node only when you install a
   release that contains it. On Mainnet, consensus rules cannot change at all; for Tier 2 node
   updates, §11 and §12 govern installability.
4. **Fail loudly.** A node that meets data from a newer protocol version refuses it with an error
   that says so. It never drops the unknown part or cuts the data short and carries on.

---

## 2. Epochs and dates

An epoch lasts 60 seconds when its seal arrives on time. An epoch closes only when its committee
seals it ([CONSENSUS_PONC.md](CONSENSUS_PONC.md) §4.2), so a late seal makes every later epoch
late by the same amount. Epoch 0 starts when the Mainnet genesis proof verifies, about an hour
after the genesis time. Epoch *N* therefore starts no earlier than *N* minutes after Epoch 0.

| Span | Epochs |
| :--- | ---: |
| 1 day | 1,440 |
| 30 days (one signalling window or one grace period) | 43,200 |
| 1 year (365 days) | 525,600 |

The examples in this document count epochs from the genesis time
(`MAINNET_GENESIS_UNIX`, `2027-01-01T00:00:00Z`) and assume that every epoch seals on time:

| Epoch | Earliest start (UTC) |
| ---: | :--- |
| 0 | 1 January 2027, 00:00 |
| 84,960 | 1 March 2027, 00:00 |
| 129,600 | 1 April 2027, 00:00 |
| 172,800 | 1 May 2027, 00:00 |
| 216,000 | 31 May 2027, 00:00 |
| 525,600 | 1 January 2028, 00:00 |

---

## 3. How a signalled upgrade happens *(non-Mainnet schedules)*

*(On Mainnet, `RuleSchedule` and `xcr-protocol` freeze permanently at Epoch 0; the five-stage
`RuleSchedule` signalling mechanism below applies to non-Mainnet schedules such as `TestnetBeta`
and `LocalDevnet`.)*

### The five stages

1. **Deployment in a release.** A release defines a *deployment*: a short name, a **signal bit**,
   a **start epoch**, and the new rule-table entries it switches on. The release notes publish
   the specification. The start epoch is set far enough after the release for miners to install
   it.
2. **Signalling.** From the start epoch, miners running the release set the deployment's bit in
   their compute shares. The bit is bound into the share itself, so a peer relaying the share
   can't add or remove it. Deployments use bits 0 to 23; the top byte of the same field carries
   the highest protocol version the miner's release knows. Releases that don't know the deployment never set the bit, so **only
   compute from upgraded nodes counts** towards the threshold. A miner who doesn't want the
   change doesn't signal for it.
3. **Lock-in.** The signalling window is the 43,200 epochs (30 days) that begin at the start
   epoch. When it closes, nodes compare the verified Share-DAG weight that carried the bit with
   all verified weight in the window. At **85% or more**, the deployment is *locked in*.
   Otherwise it has *failed*: it never takes effect, and trying again needs a new release with a
   new deployment and a new window.
   A share from a release more than three protocol versions behind the version in force counts
   at half its weight for each further version, so compute left unattended on an old release
   cannot block an upgrade for ever. Its rewards are unchanged.
4. **Grace.** A locked-in deployment waits another 43,200 epochs (30 days). No rule changes
   during this time. It exists so that every operator, wallet and exchange can upgrade, and so
   that users can read the change before it applies to them. Nodes that are behind warn during
   this period (§7).
5. **Activation.** From the first epoch after the grace period, the new rules apply. Every
   upgraded node switches at exactly that epoch, because each computes the tally from
   the same sealed shares and persists it in the ledger state root (`SetSignalTally`, §9).

### A worked example

The dates assume a launch at the genesis time and on-time seals (§2).

| Stage | Epochs | Dates (UTC) |
| :--- | :--- | :--- |
| Release published | around 84,960 | 1 March 2027 |
| Signalling window | 129,600 to 172,799 | 1 April to 30 April 2027 |
| Locked in (if 85% or more signalled) | from 172,800 | 1 May 2027, 00:00 |
| Grace period | 172,800 to 215,999 | 1 May to 30 May 2027 |
| **Active** | from **216,000** | **31 May 2027, 00:00** |

From the start of signalling to activation always takes at least 60 days, plus the time between
the release and its start epoch.

### Why compute, and why 85%

- **Compute is what secures Credits.** It elects the committees that finalise payments and
  earns every new coin. The people providing it are the ones who must run the new rules.
- **85% is a broad majority, not a narrow one.** Miners who haven't upgraded count against the
  change, so it can't start while a large part of the network is still on old software.
- **Coins don't vote** (§6).

---

## 4. Emergency fixes at a fixed epoch *(non-Mainnet schedules only; forbidden on Mainnet)*

**`Activation::Fixed` is forbidden on Mainnet.** Under the Frozen Mainnet Protocol Invariant,
`check_frozen_mainnet_constitution_report` and `check_frozen_mainnet_release` reject any Mainnet
`RuleSchedule` mutation, `Activation::Fixed`, or `Activation::PauseModule` entry; post-launch
Mainnet security fixes ship as Tier 1 client/gateway releases or Tier 2 signed node-binary
updates (including unanimous `n`-of-`n` `EMERGENCY_PATCH_GRACE_EPOCHS = 1_440` — 24-hour —
emergency patches, §11).

On non-Mainnet schedules, a release may switch on a rule at a fixed epoch, without signalling,
**only to fix a consensus bug** (never for a feature, a fee, issuance, or any other economic
change, which go through §3).

Before Mainnet launches there is one exception. When a safeguard is added to Mainnet's genesis
rules, the practice network receives the same rule through a fixed-epoch entry well ahead of its
current epoch, so that it keeps running without a restart and every practice node can upgrade
first. No release defines a signalled deployment yet (§9), and the practice
network carries no real value. The first such entry is version 2, at epoch 1,000,000
(`PRACTICE_RULES_V2_EPOCH`).

### What counts as a consensus bug

A consensus bug is a flaw in the node software that makes it break the rules as published (in
the [whitepaper](WHITEPAPER.md) and the specifications of deployments that have activated), or
that lets honest nodes disagree about the state. For example:

- **Money from nothing:** accepting a transaction, proof or reward that creates coins the rules
  don't allow, or lets a shielded pool pay out more than went in.
- **Spending without permission:** accepting a spend that lacks a valid signature or proof, or
  a double spend.
- **Disagreement:** two honest nodes reaching different state roots from the same history, for
  example through behaviour that depends on the platform, the timing or the order of arrival.
- **Halting:** valid data that crashes or stalls honest nodes, so that the network can't
  finalise.

**Not consensus bugs:** slow code, a missing feature, a fee or limit that someone thinks is
wrong, a wallet or interface bug, or a transaction someone regrets. A bug outside consensus is
fixed in an ordinary release, with no activation epoch at all.

### What a fix may and may not do

- It makes the code enforce the published rules again, with the smallest change that does so.
  The release notes name the rule that was broken.
- It takes effect from its activation epoch onward. **It doesn't rewrite history, reverse
  transactions, or take, freeze or move anyone's coins**, even coins that came from the bug.
- It never touches anything in §5.

### How a fix is announced

- **Release notes** give the activation epoch and its date, and the class of bug. If publishing
  the details would help someone exploit the bug before most nodes have upgraded, the full
  details follow after activation.
- **The signed desktop update manifest** carries the protocol version and a **required-by
  epoch**, so Credits Desktop can tell its user that the update must be installed before that
  epoch.
- **Node warnings.** Peers tell each other which protocol version they run. When a third or
  more of a node's peers know a newer protocol version than it does, the node logs
  `[upgrade] UPGRADE REQUIRED` with the versions and build numbers, at most every ten minutes.

The activation epoch gives operators as much time as the danger allows. For example, a fix
released at epoch 230,400 might activate at epoch 241,920, which is 11,520 epochs (eight days)
later.

---

## 5. What can never change

These are constitutional. Neither a signalled deployment nor an emergency fix may change them:

1. **The emission schedule.** 100 XCR per epoch at launch; the part above a 5 XCR tail halves
   every 525,600 epochs (about a year); after that the tail adds 2.628 M XCR a year ([WHITEPAPER.md](WHITEPAPER.md) §5.3).
   No upgrade may raise, lower, redirect or add to it.
2. **No premine.** Every coin is earned through Proof of Network Compute. No upgrade may allocate
   coins to anyone: not the project, a foundation, developers or early holders.
3. **No freeze, blacklist, seizure or clawback.** No upgrade may add a way to freeze an account,
   block an address, take coins or reverse a settled payment.
4. **The forwarding-pay formula (active from Mainnet genesis).** How the share of rewards paid
   for forwarding traffic is set, including its self-adjusting target, floor and ceiling and the
   rule that it never exceeds one half ([CONSENSUS_PONC.md](CONSENSUS_PONC.md) §2.3). Active from
   Mainnet Epoch 0 (`edge_relay_rewards: true`) and permanently fixed on this list.
5. **Who may send a release, and who may install one.** In **Phase 1**
   (`ReleaseAuthorityPhase::Keyholders`), the release authority (solo launch key `04...` before
   custodians are enrolled, or `k`-of-`n` policy `05...` with the founder in spot 0) decides when
   an update can be sent. While a node's compute window is too small or too concentrated, it
   installs a signed release after the shadow run agrees; once the window is full and broad, it
   also waits for 85% compute signalling and the grace period (30 days normally, or
   `EMERGENCY_PATCH_GRACE_EPOCHS = 1_440` — 24 hours — for a unanimous `n`-of-`n`, `n >= 2`,
   emergency patch). Once ledger handover (`CLAIM-REL-02`) or 5 years of custodian inactivity
   (`CUSTODIAN_INACTIVITY_SUNSET_EPOCHS = 2,628,000` epochs) triggers permanent keyholder-free
   **Phase 2** (`ReleaseAuthorityPhase::Network`), keyholders retire permanently and nodes
   install strictly upon a full broad compute window with >= 85% reproducible-build signalling
   plus grace and a passing shadow run (§11).
6. **The pool turnstile.** The shielded pool never pays out more than went into it.
7. **The safeguards of §12.** The check of every release against the money rules, the shadow
   run, automatic rollback and the notice period. No release may remove or weaken them.

**How this is enforced, honestly.** No protocol can stop people from running different software.
What this section means is: no Credits release will ever define a deployment that changes these
rules, the rule schedule has no place for one, and a chain that changes them is not Credits.
Holders and nodes running Credits software keep the original rules. The software already refuses
polls about them (`check_poll_parameter` in `xcr-contracts`). Beyond that, every running node
checks each new release against the money rules before installing it and refuses one that
changes them, whoever signed it and however compute signalled (§12).

---

## 6. What mainnet doesn't have: coin-weighted parameter voting

The code includes **polls**: coin holders can open a poll about a parameter such as the minimum
relay fee, vote in proportion to balance, or delegate their vote (`poll-create`, `poll-vote`,
`poll-delegate`, `poll-list`). A poll records opinion. **Its result is never applied**, on any
network.

**Mainnet has no polls** (`polls_enabled: false`). **The practice network keeps them** for experiments. On every network,
parameters such as the minimum relay fee, the CredScript operation limit and the dormancy
threshold change only through a signalled deployment in a release (§3).

**Why:**
- **Coins can be bought or borrowed.** In 2022 Beanstalk lost $182 million when a flash loan
  bought enough votes to pass a proposal paying the attacker ([HARD_LESSONS.md](HARD_LESSONS.md)).
  Compute can't be borrowed for one transaction.
- **A vote shouldn't change your node's rules without you.** An on-chain vote that changes
  parameters changes consensus even for operators who never installed anything and disagree.
  With signalling, a change needs a release that each operator chooses to install.
- **A lever that exists gets pulled.** On-chain control over parameters is exactly what a large
  holder, or anyone able to pressure large holders, would try to use. With no such lever, there
  is nothing to demand ([FINANCIAL_REGULATION.md](FINANCIAL_REGULATION.md)).
- **One route, not two.** Two mechanisms able to change the same rules could disagree, and
  operators would have to follow both.
- **A fair launch should stay fair.** Coins are earned through compute. Letting the largest
  balances steer the rules would hand early holders a power the launch was designed to avoid.

---

## 7. For node operators

### How to tell an upgrade is coming

- **Release notes** on GitHub list every deployment, with its signal bit, start epoch and
  specification, and every emergency fix, with its activation epoch.
- **Credits Desktop** offers signed updates. The manifest says when an update is required by a
  given epoch, and the app then shows "Required before epoch *N*".
- **Your node's log** warns when a third or more of its peers know a newer protocol version
  (`[upgrade] UPGRADE REQUIRED`).
- **`xcr-cli node-update-status --node <ip:port>`** reports the node's build and protocol
  version, the newest updated version it has seen, its update mode and rollout wave, how many peers are
  ahead, and the progress of each signalled deployment. Convert an epoch to a date with §2.
- **Signalling is public.** `RuleSchedule` adds up the `signal_bits` of every sealed share,
  weighted by verified work, and locks a deployment in at 85% or more (§3).

### How to update

**Before a node release is signed.** `xcr-cli node-release-sign` runs `xcr-console --release-suite` on each binary it is about to sign, and signs nothing if that fails. The binary recomputes every pinned message, log record, state leaf, fee split and named refusal, and it runs an accept and a refuse through each crate and each node module compiled into it. The kernel is checked through every decision it makes: each public rule and both sides of each branch, every epoch of the first two years of issuance and every halving boundary after that, and the seal chain's forged, broken, and minority cases. Those results must match the pins compiled into it (`crates/xcr-node/src/self_update/release_suite.rs`). The modules that only run once a socket is open are named and are not started here. A case with no pin is not covered. This is earlier than the shadow run: the shadow run still happens on each node's own ledger after the release is sent.

**Before a node update can install.** The node updater accepts only a node binary signed under
the release authority compiled into it (in Phase 1): the pinned authentication key and the release key
(`xcr-protocol/crates/messages/xcr-wire-protocol/src/release_wire/authority.rs`, re-exported by `crates/xcr-release/src/release_authority.rs`). A screen change does not use that path (§10).
The release key, `OFFICIAL_RELEASE_AUTHORITY_KEY_HEX`, is still an empty `""` placeholder. Until it is
pinned, no node release verifies under the official authority, so the node updater installs
nothing on the public networks, and the readiness test `official_release_authority_is_pinned` fails
([RELEASE_AND_OPERATIONS.md](RELEASE_AND_OPERATIONS.md) §5). A private network can name its own
authority in `XCR_RELEASE_AUTHORITY`. Until the key is pinned, operators update with the scripts
in item 3.

**How a node hears a release.** A node does not look one up. It hears a release when a peer
sends the signed manifest. That starts when someone seeds the signed release into any node.
That node can still be running the old binary. Every node that holds the manifest tells each
new peer as they connect, and passes a newly accepted one on once. A neighbor's build number
only says which binary that neighbor is running. If no peer serves the file, and the manifest
names an HTTPS address, the node tries that address once and checks the bytes the same way.
After the checks in this section have passed, `xcr-console peer` replaces its own binary and
restarts. Its place in the rollout waves is the wait that remains.

1. **The node updates itself over the peer-to-peer network** (`--auto-update=canary`, the
   default for `xcr-console peer`).
   - **Manifests.** Nodes pass on signed manifests for updated versions, for every platform
     (`XCR_NODE_RELEASE_V1`). A manifest needs both a classical Curve25519 Schnorr signature and
     a quantum-safe signature under the pinned key: one `HybridSchnorr25519MlDsa65` key, or a
     `k`-of-`n` `HybridMultisig` policy.
   - **Download.** Peers fetch the binary in `32 KiB` chunks over the encrypted transport
     (`RequestReleaseChunk`, `ReleaseChunkData`) and check each chunk's Merkle proof before
     writing it or passing it on. If no peer answers and the manifest names an HTTPS address,
     the node tries that once; the result is checked the same way.
   - **Self-check.** A downloaded binary must pass `<staged_bin> --self-check` in a separate
     process before it is staged. The check verifies an ML-DSA-65 and Schnorr signature, runs a
     CPU PoNC share and verifies a 64-bit Bulletproof. The binary is installed only if its
     self-check reports the build number that its signed manifest names.
   - **Money-rule check and shadow run** (§12). The node then checks the binary
     against the money rules (`--constitution-report`) and runs it for a day beside itself on
     its own live ledger (`--shadow-replay`). An updated version that fails either is never installed.
   - **Never older, checked again when installed.** A node takes an updated version only for a build
     number higher than the one compiled into the running binary, so a replayed older manifest
     is refused, before and after a restart. When the update is applied, the node reads the
     staged file again in full, checks its length, SHA-256 and chunk root against the manifest's
     entry for this OS and CPU, and writes exactly those checked bytes over the executable
     (`verified_staged_binary`). Manifests carry no expiry date: a node that is cut off from
     newer manifests stays on its build, and the `required_by_epoch` of a needed upgrade, not a
     manifest's age, is what stops an outdated node. **No signed expiry, decided December
     2026:** an expiry could strand a node that was offline longer than it, because the
     manifest of the upgrade it needs to follow a `required_by_epoch` would have expired, and
     a node offline for years (or past the 5-year custodian-inactivity sunset
     `CUSTODIAN_INACTIVITY_SUNSET_EPOCHS` = 2,628,000 epochs, `SR-13`, or the 10-year single-founder-key
     sunset `FOUNDER_RELEASE_KEY_SUNSET_EPOCHS` = 5,256,000 epochs) could not ask retired or absent
     signers for a fresh manifest. A replayed manifest
     can only offer a build the node already has or has passed, which it refuses.
   - **Mainnet trusts a pinned launch key until keyholders are added.** A Mainnet node trusts only the release
     authority compiled into its build (`ReleaseAuthority::is_mainnet_ready()`): either a single pinned hybrid
     launch key (`04...`, paired with the classical key) or, once additional custodians are enrolled, a `k`-of-`n`
     `HybridMultisig` policy (`05...`) (§11). While `OFFICIAL_RELEASE_AUTHORITY_KEY_HEX` holds the all-zero
     placeholder, its updater is off and refuses every updated version, with no fallback to an unsigned
     hash, and an `XCR_RELEASE_AUTHORITY` setting is an error on Mainnet. Once a `k`-of-`n` policy is compiled
     in or rotated into force, a single launch-key signature is refused; any single founder key also sunsets
     hard after 10 years (`FOUNDER_RELEASE_KEY_SUNSET_EPOCHS`). Test networks may use a key named in
     `XCR_RELEASE_AUTHORITY`.
   - **Rollout waves.** Each node derives a slot from its address and the build number. Nodes
     in the first 1% install as soon as the updated version has passed its shadow run (§12); the next 9%
     install after a quarter of the rollout window that the manifest sets; the remaining 90% are
     spread over the rest of it. A node outside
     the first 1% installs only after at least one epoch has sealed since it first saw the
     updated version.
   - **Rollback.** The previous binary is kept as `xcr-console.prev`. If the new build fails to
     start twice before it reaches its normal running loop, the next start restores
     `xcr-console.prev` and sets the failed binary aside (`update_boot_guard.txt` in the data
     directory keeps the count). It also goes back by itself if seals or confirmations get
     clearly slower in the day after the switch (§12 item 4).
   - **Modes** (`--auto-update=<mode>` or `XCR_AUTO_UPDATE`):
     - `canary` (default): the waves above.
     - `locked-in`: as `canary`, but an updated version with a newer protocol version installs only once
       its deployment has locked in, the manifest sets a required-by epoch, or a third of the
       node's peers already know that version.
     - `stage`: downloads, verifies, self-checks and passes chunks on, then waits for the
       operator to restart.
     - `eager`: installs as soon as the self-check, the money-rule check and the shadow run
       (§12) have passed, without waiting for a rollout wave.
     - `off`: never downloads or replaces the binary. Protocol version warnings stay on.
     - Any other value stops the node at start with an error, in the flag and in the variable
       alike, so a mistyped `off` never leaves a node on `canary`.
2. **Credits Desktop** runs a node in the background so the wallet can follow the network and
   mine. That copy does not replace itself, and a node release is not installed inside the app.
   The screens and the wallet are §10. A button or a layout ships without the release keys, for
   people to download. The app can still offer **Update now** for a desktop build signed with
   the pinned keys: it checks a few seconds after launch and every 30 minutes, and installs
   nothing until the person chooses it. That check is not the shadow run and not the compute
   vote. The node program inside the app changes when the person installs a new desktop build.
   Desktop binaries are published on GitHub with build-provenance attestations
   ([RELEASE_AND_OPERATIONS.md](RELEASE_AND_OPERATIONS.md) §1).
3. **Manual or scripted installs.** `scripts/install.sh` and `scripts/install.ps1` install
   `xcr-cli` from an updated version published on GitHub, and `scripts/redeploy-testnet-node.sh` updates
   a running practice-network validator. Each checks that updated version's signed archive manifest
   (`XCR_ARCHIVES_V1`) and the download with `xcr-release-verify` under the pinned authentication key and the release key.
   Until the release key is pinned they warn and check only the SHA-256 file published with that
   updated version, which catches a damaged download but is not an authorisation key, and only for a testnet
   updated version: a Mainnet install or update without a verified authorisation key is refused (exit status 1)
   ([RELEASE_AND_OPERATIONS.md](RELEASE_AND_OPERATIONS.md) §1).
4. **Keep your data directory.** Upgrading never needs a fresh sync. On the practice network, a
   node that receives a signed updated version with a newer `PRACTICE_NETWORK_RUN` sets the old run's
   ledger aside and keeps `node_identity.bin`, `node.wallet`, and an earlier `miner.wallet`.
5. **Install during the grace period, not on the last day.** Thirty days is there so that nobody
   has to rush.

### What happens to a node that doesn't upgrade

- **Before activation:** nothing changes, apart from the warnings.
- **From the activation epoch:** the node no longer follows the network. Upgraded peers send it
  data from the newer protocol version, which it refuses with an error naming that version, so
  its state stops matching theirs. A mining node stops earning, because shares and votes made
  under the old rules no longer count. A wallet connected to an old node sees an out-of-date
  balance.
- **Recovery:** install the current release and restart. The node catches up from its peers.

**Never downgrade.** A data directory written by a newer release may contain records an older
release doesn't understand. The older release refuses to open it rather than skip those records.

### Restarting the practice network

Mainnet is never restarted: after genesis every change is additive (§8) and activates as above.
The practice network can instead start again from epoch 0 when a release changes too much to
upgrade it in place. It has done so four times: for the release that introduced the rule
schedule (run 2), the release that removed the original RingCT shielded pool (run 3), the
release in which epochs are sealed only by committee certificate (run 4), and the release in
which contract operations run only in the order a seal lists them, on Accounts the seal reserves
(run 5, the current run). A restart leaves the old chain and its test coins behind.

- **Runs.** `PRACTICE_NETWORK_RUN` (`xcr-protocol/crates/consensus/xcr-consensus/src/genesis_beacon.rs`) names the protocol-layer default run, while post-launch operational resets advance `OPERATIONAL_PRACTICE_NETWORK_RUN` in `xcr-core/crates/xcr-release/src/operational_pins.rs` (`MainnetOperationalPins`) so `xcr-protocol` stays permanently read-only after Mainnet launch. A
  node writes its network and run into `network.txt` in its data directory, and refuses a data
  directory from another network or an earlier run, before reading or changing anything in it.
- **Validators** run `XCR_RESET=1 scripts/redeploy-testnet-node.sh`. It backs up the data
  directory, stops the node, moves the directory aside, and starts the new build in a fresh one
  that keeps the node's identity (`node_identity.bin`), `node.wallet`, and an earlier `miner.wallet`. All validators do this
  within a few minutes of each other, so the new run's first epochs have a quorum.
- **Credits Desktop** moves its own practice-network node folder aside by itself.
- **Wallets** keep their recovery words. Practice balances start from zero; wallets
  earn or ask the faucet again.

A restart is also the only way to make an incompatible change before genesis on the practice
network. It never replaces the activation rules above for mainnet.

---

## 8. For upgrade authors: add, don't redefine

**The rule:** a consensus change adds new things. It doesn't change the meaning of existing
ones.

- **New message, transaction or record?** Give it a **new tag**. Don't reuse or reinterpret an
  existing tag's bytes.
- **New limit or check?** Add a **new entry to the rule table** that starts at the activation
  epoch. Don't edit the value an existing entry had for past epochs.
- **Retiring an old format?** Do it in a **separate, later deployment**, once wallets have
  stopped producing it.

**Why:**

1. **Old nodes must fail loudly, not misread.** A node that doesn't know a tag refuses it and
   says why. A node that knows a tag but reads it the old way silently computes a different
   state.
2. **History must stay valid.** Nodes replay their write-ahead log on restart and late joiners
   import history through catch-up sync. Each record is checked against the rules of its own
   epoch. If an existing format changed meaning, old records would be read wrongly.
3. **The minute around activation is a boundary.** A contract operation is checked under the
   rules of the epoch whose seal runs it ([CONSENSUS_PONC.md](CONSENSUS_PONC.md) §4.2.1), which
   is the same epoch on every node. But an operation built in the last seconds of epoch *N − 1*
   may be run by the seal of epoch *N*, and payments and announcements are still checked by
   each node as they arrive. With an added tag, every node treats the message the same way on
   both sides of the boundary: refused everywhere before *N*, accepted by upgraded nodes from
   *N*, and an old-format message means the same thing throughout. If an existing format changed
   meaning at *N*, the same bytes could mean two things in that minute.

### The same rule for wallets: keys and wallet files

A client update must never change which keys a recovery phrase gives, or how a wallet file
already on someone's disk is read. Most funds lost to wallet updates in other projects were lost
this way: a patch changed a derivation string, or rewrote an unversioned file format, and people
who had not kept their recovery words could not get back in. Decided December 2026:

- **Derivation is frozen.** The domain strings and paths that turn the 24 words into the XCR keys
  and the keys for the seven other chains (Bitcoin, Litecoin, Ethereum, Base, Arbitrum, Solana and
  XRPL) never change. The shipping `xcr-multichain` crate and apps offer Bitcoin and Litecoin; the other five chains live outside the shipping crate until reviewed, while their frozen derivation vectors remain pinned. A new key type gets a new domain string.
- **Golden vectors guard it.** A fixed test phrase must give the same addresses on all eight
  chains in every release, and a release whose tests give anything else does not ship. The
  phrase is public test data (the seed `01 02 … 20`): `amberborn april grainborn …`. In
  `xcr-core`, `crates/xcr-wallet/tests/frozen_seed_derivation.rs` pins, for Mainnet and the
  practice network, the network seed, the Account address and key commitment, the legacy Account
  address, the stealth meta-address and view key, the guardian and escape keys and the
  shielded-pool keys, plus the word list and every `XCR.WALLET.*` domain string and network id.
  In `xcr-ui`, `crates/xcr-multichain/tests/frozen_seed_derivation.rs` pins the same phrase's
  Bitcoin, Litecoin, Ethereum, Base, Arbitrum, Solana and XRPL addresses on both networks, the
  exported keys, and every BIP-32 / SLIP-0010 path and HMAC key. A failing test says "this would
  lose users' funds; add a new versioned derivation instead". The XCR Account and stealth values
  and every other-chain address were also computed by independent code (Python with hashlib,
  `cryptography`, dilithium-py, kyber-py, bip_utils and xrpl-py), not only by this code.
- **Every wallet file says its format.** Each `.wallet` format starts with its own 8-byte header
  (`XCRSEED1` for a plain file, `XCRENC01` to `XCRENC06` for the encrypted ones), and a new format
  gets a new header instead of changing an old one. An app keeps reading every format it ever
  wrote, and never rewrites a file in an older app's format. It moves an older file to the
  current format only after the file has opened, keeping the old file beside it as
  `<name>.v<old>.bak` until the next open, and it refuses a file from a newer version, asking
  the user to upgrade, instead of opening or overwriting it. One file of every format is kept as
  a test fixture, and a test fails if the current format's bytes change
  ([SECURITY.md](SECURITY.md), "Wallet file versions").

**Checklist for a consensus change:**

- [ ] Uses new tags and new rule-table entries only, and changes no existing meaning.
- [ ] Every check reads the rules for the epoch of the data being checked, not "the current
      rules".
- [ ] Old records, messages and proofs still validate after activation, in tests that replay a
      log across the activation epoch.
- [ ] A node without the change refuses the new data with a clear error and doesn't crash.
- [ ] Wallets don't send the new kind of message until at least one full epoch after activation.
- [ ] Touches nothing in §5.
- [ ] Release notes give the deployment's name, signal bit, start epoch and specification.

---

## 9. Status

This table is the authority on what works now.

| Part | Status |
| :--- | :--- |
| Per-network rule schedule (`RuleSchedule`, `crates/consensus/xcr-consensus/src/rules.rs`) | **Built and enforced (frozen on Mainnet).** Every check reads the rules of the epoch it concerns. Mainnet's table holds one immutable genesis entry (enforced by `check_frozen_mainnet_constitution_report` and `check_frozen_mainnet_release`), which includes recording the release handover (`records_release_handover`, §11 item 4) and all Genesis features enabled at Epoch 0. The practice network's adds a second (version 2, fixed at epoch 1,000,000, `PRACTICE_RULES_V2_EPOCH`) with safeguards Mainnet has from genesis: the supply line of [SUPPLY_MANAGEMENT.md](SUPPLY_MANAGEMENT.md), the pool fast path of [CONSENSUS_PONC.md](CONSENSUS_PONC.md) §4.3.1, handle release and expiry, stateless guardian keys, the heirs' claim window, pool note eras and the seal-time cap ([LONG_TERM_SUSTAINABILITY.md](LONG_TERM_SUSTAINABILITY.md) §3). |
| Mainnet shielded-pool deposits | **Active from Mainnet genesis.** Mainnet launches with `shielded_pool_deposits: true`, opening private-by-default shielded payments from Epoch 0 protected by Suite `0x02` SHA3-384 STARKs, 60-bit note range checks, native-only `asset_id == ZERO`, on-chain turnstile conservation, and `CleanSet` (`XCS3`) ([ZK_COMPLIANCE.md](ZK_COMPLIANCE.md) §3). The practice network and local devnets also have deposits open from genesis; any custom schedule with `shielded_pool_deposits: false` refuses deposits without gating spends or withdrawals. |
| Fixed-epoch activation (§4) | **Forbidden on Mainnet; built and tested on non-Mainnet schedules.** Used once, on the practice network only, for `PRACTICE_RULES_V2_EPOCH`; Mainnet forbids `Activation::Fixed` and any `RuleSchedule` mutation (`check_frozen_mainnet_constitution_report` / `check_frozen_mainnet_release`). |
| Signalled activation: 85% over 30 days, then 30 days of grace (§3) | **Built and tested (non-Mainnet schedules only; Mainnet rules frozen at Epoch 0).** Miners set `signal_bits` in their shares, and the node adds them up at every seal (`record_epoch_share_signals`), locks in at 8,500 basis points and activates after `grace_epochs`. From the first seal of a window the tally is a ledger record (`SetSignalTally`, tag 62) and a leaf of the state root, so a restart, a compaction and a catch-up all keep it, and a node that has not seen the window cannot invent one. Before any window the record is absent and the state root is unchanged. |
| Stale-version weighting (`effective_governance_weight`, `crates/consensus/xcr-consensus/src/governance.rs`) | **Built and enforced.** Shares carry their release's highest known protocol version in the top byte of `signal_bits`; the tally counts a share more than three versions behind the version in force at half its weight for each further version (`record_seal_signals`). Shares that name no version (relay and proving work, and releases before this rule) count in full. `UpgradeGovernanceEngine` is library code the node does not use. |
| Update status (`GetNodeUpdateStatus`, request tag 192; `NodeUpdateStatus`, reply tag 113) and peer version tracking in the `Hello` message | **Built.** |
| Advisory polls (`poll-create`, `poll-delegate`, `poll-vote`, `poll-list`) | **Practice network and local devnet only.** Mainnet's rules (`polls_enabled: false`) refuse polls, votes, delegation and votes by restricted key, with a message pointing here. Results are never applied on any network. |
| Check on poll parameters (`check_poll_parameter`) | **Built and enforced.** Refuses polls about changing emission, adding a premine, or adding freeze or clawback powers. |
| Signed update manifests (`XCR_UPDATE_V1` for Credits Desktop, `XCR_NODE_RELEASE_V1` for the node) | **Built; waiting for the release key.** Both need a classical Curve25519 Schnorr signature and a quantum-safe signature (`HybridSchnorr25519MlDsa65` launch key `04...`, or a `k`-of-`n` `HybridMultisig` `05...` of `n = 2..8`, at most 6 signatures) under the pinned authority. `OFFICIAL_RELEASE_AUTHORITY_KEY_HEX` is an empty `""` placeholder until pinned (§7). |
| Peer-to-peer node updater (`AnnounceNodeRelease`, P2P tag 31; `RequestReleaseChunk`, tag 32; `ReleaseChunkData`, tag 33; `SeedNodeReleaseChunk`, request tag 191) | **Built and tested** (`crates/xcr-self-update`; end-to-end test `crates/xcr-cli/tests/p2p_self_update_swarm.rs`), with rollout waves, `--self-check` and rollback to `.prev`. It installs nothing under the official authority until the release key is pinned. |
| Who may publish releases (§11): Phase 1 (`Keyholders`) to permanent keyholder-free Phase 2 (`Network`) | **Built and enforced** by the node updater (`crates/xcr-self-update/src/handover.rs` + `xcr-wire-protocol/src/release_wire/node_manifest.rs`). In Phase 1, the keys are for a node binary only (§10), a concentrated window cannot veto a signed release whose shadow run passed, and a broad window requires 85% compute signalling plus grace (30 days, or `EMERGENCY_PATCH_GRACE_EPOCHS = 1_440` for unanimous `n`-of-`n` emergency patches). Once the ledger records that the size thresholds of §11 item 4 were met (`crates/ledger/xcr-state/src/release_handover.rs`, active from genesis on Mainnet and local devnet under `records_release_handover`) OR 5 years of custodian inactivity (`CUSTODIAN_INACTIVITY_SUNSET_EPOCHS = 2,628,000` epochs) elapse, governance transitions permanently into keyholder-free Phase 2 (`ReleaseAuthorityPhase::Network`), where keyholder signatures retire permanently and installs require a full broad compute window with >= 85% signalling plus grace. |
| Forward-version safety: framed catch-up sync items, and a write-ahead log that refuses records it doesn't know | **Built and tested.** |
| Upgrades that can't touch the money (§12): the money-rule check before install, the money guard on every seal, the shadow run, automatic rollback, and the notice period with its countdown | **Built** (Sam's decision, 4 December 2026). Every node's updater runs them. |
| Two-sided consent (§12 item 3): private holder signals over coins held at the snapshot | **Active from Mainnet genesis.** Refusal rule `10% / 43_200 epochs / silence=consent / unspent-at-snapshot / nullifier-once`, STARK `holder_signal`, sealed-op bytes (`XCR.HOLDER.SIGNAL.OP.V1`) and `SetHolderTally` WAL are frozen and live alongside the open shielded pool (`shielded_pool_deposits: true`) from Mainnet Epoch 0. |

---

## 10. Multi-repository update tiers and rapid security fixes

### What needs the release keys

The release keys do two jobs: they allow a **node** binary to be sent, and a node checks that signature before it will run it. Changing who the keyholders are uses the same keys. Nothing else does.

| What is changing | Release keys | Shadow run and the compute vote |
| :--- | :--- | :--- |
| A button, a label, a colour, a layout, help text, a website, a phone screen, or a gateway page | **No.** Publish it. | **No.** No node restarts. |
| Credits Desktop, the wallet, and the CLI, when the change is what a person sees or does on their own machine | **No.** People install it when they choose. It is not a node release. | **No.** |
| A new `xcr-console` server binary, including a small fix inside that binary | **Yes.** The keys sign the manifest. | **Yes.** The shadow run always. The 85% vote and the grace period only once that node's window is wide enough (§11). |
| What every node must compute the same way: a state root, a share, a contract, a proof, or the meaning of a stored record | **Yes,** because it ships in a node binary. | **Yes,** and it also waits for its epoch (§3 or §4). |
| Who the keyholders are | **Yes.** The current keys sign the replacement. | No. This is not a software install. |

A button does not go through the node path. The node cannot see that a new binary only changed a log line, so the way to avoid the keys, the shadow run, and the vote is to keep screen-only changes out of `xcr-node` / server releases. Credits Desktop still checks the pinned keys before it offers **Update now**; a screen change that should not wait on the custodians is published for people to download, and is not pushed out as a node release.

Credits is split across dedicated repositories ([RELEASE_AND_OPERATIONS.md](RELEASE_AND_OPERATIONS.md)), so most updates and security patches ship without a chain reset and without the 60-day signalling cycle:

| Tier | Repositories and scope | Network coordination needed |
| :--- | :--- | :--- |
| **Tier 1: screens and a person's own tools** | `xcr-websites`, `xcr-ui`, `xcr-mobile` (`android/`, `ios/`), `xcr-gateway`, `xcr-web-wallet`, `xcr-explorer`, `xcr-evm-swaps`, `xcr-desktop`, `xcr-console` (TUI views and wallet tools), `xcr-keys`, and the CLI, wallet, and SDK when the change does not alter what a node computes | **None.** No release keys. Publish or redeploy at any time. No node restarts. |
| **Tier 2: a new node binary that does not change consensus** | `xcr-core` / `xcr-console` changes outside the rules layer (P2P and RPC denial-of-service guards, catch-up validation, performance, added client RPC tags, operational pins) | **Release authority (Phase 1), shadow run, and 85% compute vote when required (§11; keyholder-free in Phase 2).** Patched and unpatched nodes still compute identical state roots. The node is updated in place and keeps its data directory. |
| **Tier 3: consensus and wire rule additions** *(non-Mainnet / pre-launch only)* | `xcr-protocol` (the 14 rules crates) and `xcr-core` seal-ordering changes affecting `state_merkle_root()`, PoNC share validity, what a contract operation does, ZK or STARK verifiers, or the meaning of a WAL record | **Forbidden on Mainnet after Epoch 0** (`xcr-protocol` locked permanently read-only; `Activation::Fixed` and Mainnet `RuleSchedule` mutations rejected). On non-Mainnet schedules, gated by epoch in `RuleSchedule`: §3 signalling for features, §4 fixed epoch for consensus bug fixes. Mainnet never resets. |

### Where each tier's code lives across `xcr-protocol` and `xcr-core`

The codebase is kept in three layers across `xcr-protocol` (rules) and `xcr-core` (node and client). A crate may use the layers above it in this table and never one below; `xcr-protocol/crates/contracts/xcr-contracts/tests/layers.rs` enforces that every crate in `xcr-protocol` stays on the rules layer, while `xcr-core/crates/xcr-claims/tests/workspace.rs` checks the `xcr-core` workspace.

| Layer | Crates | What a change here means |
| :--- | :--- | :--- |
| **Rules** (`xcr-protocol`) | `xcr-primitives`, `xcr-codec`, `xcr-crypto` (with `xcr-csprng`), `xcr-ponc`, `xcr-bulletproofs`, `xcr-stark`, `xcr-stark-circuits`, `xcr-consensus`, `xcr-epoch-kernel`, `xcr-state`, `xcr-wire-protocol`, `xcr-contracts`, `xcr-state-transition` | What every node must compute identically, including how an epoch is sealed (`xcr-epoch-kernel`), the ledger state, its records and its root (`xcr-state`), what each contract request writes to the ledger (`xcr-state-transition`), and every message nodes and wallets exchange (`xcr-wire-protocol`). A change to what these compute, or to an existing message, is **Tier 3**; a new message is additive. `xcr-codec`, `xcr-contracts`, `xcr-wire-protocol`, `xcr-epoch-kernel`, `xcr-state` and `xcr-state-transition` are sealed: `xcr-protocol/crates/contracts/xcr-contracts/tests/firewall.rs` fails if one names a file, socket, clock, thread or random-number API outside its tests (`xcr-wire-protocol` may carry an IP address as a value, never open a socket). `xcr-state-transition` also uses `xcr-stark` and `xcr-stark-circuits`, which are not sealed, to verify the shielded pool's proofs (`xcr-protocol/crates/contracts/xcr-state-transition/src/pq_pool.rs`). The firewall lets `xcr-stark` and `xcr-stark-circuits` name such an API only on the lines it lists: the scoped threads in `par.rs`, whose results do not depend on the number of threads, and the solvency prover's random seed, which verifying never reads. |
| **Node** (`xcr-core`) | `xcr-net-socket`, `xcr-p2p`, `xcr-durable-fs`, `xcr-wal-store`, `xcr-node`, `xcr-ledger-executor`, `xcr-self-update`, `xcr-release`, `xcr-secrets`, `xcr-gpu-sys`, `xcr-crypto-simd` | How a node talks, stores, accelerates crypto (`CryptoBackend`), and updates itself: dual-stack UDP sockets (`xcr-net-socket`), the encrypted transport, the DHT and the RPC client (`xcr-p2p`), the requests a seal applies (`xcr-ledger-executor`), the release swarm and rollback (`xcr-self-update`), and the server runtime (`xcr-node`, run by `xcr-console`). Most changes are **Tier 2**. One thing in this layer is still Tier 3, because nodes must agree on it: the order in which the node applies the rules at a seal (`xcr-node`). |
| **Client & Verification** (`xcr-core`) | `xcr-sdk`, `xcr-wallet`, `xcr-cli`, `xcr-bench-fuzz`, `xcr-claims`, `xcr-sim`, `xcr-testnet` | Wallets, tools, and verification suites. No node links them (`xcr-node` uses `xcr-sdk` only in its tests), so they change with **no** release keys and **no** network coordination. |

Every byte that nodes exchange or store is written as one table line per message or record and pinned by a file of examples: signing digests (`xcr-core/crates/xcr-sdk/tests/vectors/signing_digests.txt`), node requests and replies (`xcr-protocol/crates/messages/xcr-wire-protocol/tests/vectors/rpc_wire.txt`), peer messages (`p2p_wire.txt` beside it), log records (`xcr-protocol/crates/ledger/xcr-state/tests/vectors/wal_records.txt`) and the state leaves they produce (`wal_leaf_hashes.txt` beside it). A change that leaves these files untouched cannot have changed a format. A change that needs one re-written (`XCR_BLESS_VECTORS=1`) is a format change, and the diff of the file shows exactly which messages it touches: an added line is a new message or record, and a changed line alters one that nodes already exchange or store, which is always Tier 3.

### Four ways to ship a security fix between wider upgrades

1. **A screen, a wallet, or the gateway (Tier 1).** Publish it. No release keys and no node release. Phone apps go out through their stores. A desktop build is there for people to install; it is not put through the node updater.
2. **Node P2P, RPC or denial-of-service fixes (Tier 2).** Sign an `XCR_NODE_RELEASE_V1` manifest (`xcr-cli node-release-sign`) and hand the binary to any node with `xcr-cli node-release-seed`. Peers verify each `32 KiB` chunk's Merkle proof, run `<staged_bin> --self-check`, install in waves and restore `xcr-console.prev` if the new binary fails to start twice (§7). This path needs the release key to be pinned.
3. **Payment checks contained by the quorum.** Each validator checks a payment before it votes for it (`validate_fast_transfer_state`, `check_fast_transfer_signature`), and a payment is final only with votes from more than two thirds of the committee's weight. A patch that makes validators refuse a malformed payment therefore stops such payments from becoming final as soon as members holding more than one third of the weight run it. This does not extend to contract operations: every node runs the operations a seal lists ([CONSENSUS_PONC.md](CONSENSUS_PONC.md) §4.2.1), so a fix that changes what an operation does is a consensus change and takes lane 4.
4. **Bugs that split consensus or create coins *(non-Mainnet schedules only)*.** Under the Frozen Mainnet Protocol Invariant, `xcr-protocol` locks permanently read-only before Mainnet Epoch 0 and `Activation::Fixed` is forbidden on Mainnet (`check_frozen_mainnet_constitution_report` / `check_frozen_mainnet_release`), so post-launch Mainnet fixes ship via lanes 1–3 (including unanimous `n`-of-`n` `EMERGENCY_PATCH_GRACE_EPOCHS` = 24-hour Tier 2 patches where applicable). On non-Mainnet schedules only, gate the smallest rule repair at an epoch *N* in `RuleSchedule`, set `required_by_epoch = N` in the manifests, and disclose exploit details after epoch *N*.

[LONG_TERM_SUSTAINABILITY.md](LONG_TERM_SUSTAINABILITY.md) covers the long-horizon risks, including miners that never upgrade and releases after the founding signers are gone.

---

## 11. Who can publish releases: from key custodians to the network

**Status:** active in the node updater and in the ledger. In **Phase 1**
(`ReleaseAuthorityPhase::Keyholders`), the release keys decide when an update can be sent, and a
node checks that signature against the current release authority: the one pinned in its build
(§7), followed through each replacement policy the previous one signed (`ReleaseAuthorityChain`,
`crates/xcr-release/src/release_succession.rs`). While the window a node has seen is too small
or too concentrated for an 85% vote to represent the network, the keys and the shadow run are
the install rule, and compute cannot veto. Once the window is full, every author holds at most
15%, and it takes at least 7 authors to make half the compute, a node installs only when 85%
have signalled for one rebuilt source and the grace period has passed (30 days normally, or
`EMERGENCY_PATCH_GRACE_EPOCHS = 1_440` — 24 hours — for a unanimous `n`-of-`n`, `n >= 2`,
emergency patch), and only after its shadow run has agreed (§12). A signal with no source tree
or no toolchain is not counted. Once the ledger records that the Phase 2 size thresholds were
met (item 4, `crates/ledger/xcr-state/src/release_handover.rs`, recorded from genesis on Mainnet
and local devnet under `records_release_handover`) OR 5 years of custodian inactivity elapse
(`CUSTODIAN_INACTIVITY_SUNSET_EPOCHS = 2,628,000` epochs), governance transitions permanently
into keyholder-free **Phase 2** (`ReleaseAuthorityPhase::Network`): keyholders retire
permanently, keyholder signatures are no longer required, and a node installs strictly when a
full broad compute window has >= 85% reproducible-build signalling plus grace and a passing
shadow run (`crates/xcr-self-update/src/handover.rs`).

One part is still to come: Credits Desktop's updater checks releases against its pinned
authority only; following replacement policies and the handover there is planned.

The network itself does not depend on a release key: payments, mining, seals and rewards keep
working without one. In Phase 1, the keys decide when an updated version can be sent and the
network decides when a node installs it; in permanent keyholder-free Phase 2, 85% of compute
governs releases directly from the seals each node has seen ([WHITEPAPER.md](WHITEPAPER.md) §5.3).

### Phase 1: the keys, from epoch 0

1. Compiled `ReleaseAuthority::is_mainnet_ready()` accepts either a solo pinned hybrid launch
   key (`04...`, paired with the classical key and sunsetting hard after 10 years under
   `FOUNDER_RELEASE_KEY_SUNSET_EPOCHS`) until custodians are enrolled, or a `k`-of-`n`
   `HybridMultisig` release key (`05...`, `xcr-cli release-policy`) made by `n = 2..8` key
   custodians (`MAX_RELEASE_POLICY_SIGNERS = 8`, `MAX_RELEASE_POLICY_THRESHOLD = 6`). More than
   half of the current group approve an updated version: 2 of 2, 2 of 3, 3 of 4, 3 of 5, 4 of 6,
   4 of 7, or 5 of 8. Unanimous `n`-of-`n` (`n >= 2`) threshold signatures qualify for the
   shortened emergency-patch grace window (`EMERGENCY_PATCH_GRACE_EPOCHS = 1_440`, 24 hours)
   instead of the normal 30-day grace when compute signalling applies. Keys are held by
   different people on separate offline machines in different places. The founder is spot 0 on
   that list and has the same vote. There is one founder; when the founder leaves, spot 0 stays
   empty and is not counted or filled, and the core maintainers steer. In Phase 1, the keys
   decide when an updated version can be sent: a node installs it by the rule at the top of this
   section (keys + shadow run while the window is too small or concentrated; keys + 85% compute +
   grace + shadow run once full and broad) until permanent handover into keyholder-free Phase 2.
2. Each authentication key is also split into Shamir shares held by people that the
   key custodian trusts (`xcr-cli split-backup`), so their place can be taken over if they die or
   become unable to act, without anyone holding the key whole in the meantime: the share holders
   rebuild the key (`combine-backup`) only to approve the replacement that names a successor.
3. Add, remove, and update of a core maintainer use the same functions as an updated version.
   `release-policy --replaces` writes the new list, each key custodian produces an authorisation key
   with `release-cosign`, and `release-combine` puts those keys on the new release key. It takes
   one more authorisation key than an updated version: all of a
   group of 2, 3, or 4, then 4 of 5, 5 of 6, 5 of 7, or 6 of 8. The people who can approve an
   updated version cannot change the group by themselves. The new release key approves later
   updated versions with more than half of the new group, and it is a release key never used
   before. The combiner waits 30 days and leaves out a signature whose owner takes it back
   during that wait; a node accepts the change once those signatures are on it. In a group of
   2, 3, or 4 the change needs every key, so an empty seat is signed with that key's shares.
   From 5 people upward the others can replace one seat without that person's signature.
   Every node checks the chain of replacements from the keys pinned in its build, and refuses a
   second, different replacement from a release key already replaced. Each updated version pins
   the keys current when it was built. No single person or machine can publish an updated
   version or block one once a `k`-of-`n` policy is active. A single founder key (`04...`), if
   pinned at launch, is refused for updated versions and for handing over after ten years
   (`FOUNDER_RELEASE_KEY_SUNSET_EPOCHS`), and any silent custodian set sunsets permanently into
   keyholder-free Phase 2 after five years of inactivity (`CUSTODIAN_INACTIVITY_SUNSET_EPOCHS` =
   2,628,000 epochs).

### Making the keys: solo launch key or offline key ceremony

Before Mainnet launch, pin either a solo hybrid launch key (`04...`, paired with the classical
key) or a `k`-of-`n` (`n = 2..8`, target 3 of 5) hybrid threshold policy (`05...`) made on a
computer that has never been online so no private key ever touches a networked machine.
[KEY_CEREMONY.md](KEY_CEREMONY.md) is the step-by-step script and checklist for the ceremony,
and the list of what must be pinned is in [RELEASE_AND_OPERATIONS.md](RELEASE_AND_OPERATIONS.md)
§1, *Turning it on*.

1. **Prepare.** Boot a spare computer from a freshly written Linux USB stick, with networking
   off, and copy in an `xcr-cli` binary whose hash matches the updated version.
2. **Make each key.** For each key custodian (`n = 2..8`, e.g. five), run `xcr-cli release-keygen`
   with a new encrypted release wallet saved to its own USB stick, and back that wallet up as
   Shamir shares (`xcr-cli split-backup`, item 2 above). Write down the public key it prints.
3. **Make the policy.** Run `xcr-cli release-policy --threshold <k> --members <the n public keys>
   --pubkey <the pinned authentication key>` (with `k = floor(n/2) + 1`, e.g. `--threshold 3`
   for 5 members). The authentication key comes from the launch wallet; it adds its
   authorisation key to each updated version but is not a member, so it can't approve one alone.
   Only public keys and the policy's commitment leave the room.
4. **Store the keys apart.** Each USB stick goes to a different place, and some to people the
   founder trusts. No one place or person holds a threshold quorum.
5. **Wipe the computer.** Then pin the chosen key (`04...` solo launch key or `05...` policy) in
   `OFFICIAL_RELEASE_AUTHORITY_KEY_HEX` ([RELEASE_AND_OPERATIONS.md](RELEASE_AND_OPERATIONS.md)
   §5), so the node and Credits Desktop updaters accept nothing without the required signatures.

Until a real authority is pinned, `OFFICIAL_RELEASE_AUTHORITY_KEY_HEX` is an empty `""`
placeholder, which no signature matches: no updated version installs, and the release workflow
refuses to publish a Mainnet updated version (`official_release_authority_is_pinned`). Each
later updated version follows [KEY_CEREMONY.md](KEY_CEREMONY.md) §7: the publish script checks
that a fault-tolerant quorum `K(N) = min(3, floor((N + 1) / 2))` of listed builders in
`contrib/repro/builders/allowed_signers` reproduced the files (`1-of-1` at solo launch, scaling
automatically to `3-of-N` at `N >= 5`), approves with the pinned launch key (or gathers `k`
offline `xcrmsigshare1_…` custodian shares for a `k`-of-`n` policy), and attaches the signed
manifest and detached signatures to the release.

### Phase 2: permanent keyholder-free handover

4. **When it starts.** Automatically, when the network's own seals show that it is broadly held
   and used (or automatically after 5 years of custodian inactivity under
   `CUSTODIAN_INACTIVITY_SUNSET_EPOCHS` = 2,628,000 epochs). Nobody switches it on by hand, and
   no node decides it alone: each seal records in the ledger the compute it credits to each
   share author and the fees it settled (`RecordSealCompute`, WAL tag 59), and the ledger
   records the epoch the Phase 2 thresholds were met at (`xcr_state::release_handover`). Every
   node reaches the same answer from the same seals, the answer is in the state root, and a node
   that joins from a snapshot learns it with the rest of the state (`RestoreReleaseHandover`, WAL
   tag 60).

   These measures replace "10,000 independent compute
   nodes across 500 autonomous systems, and 43,200 epochs of deep liquidity": seals carry no
   network addresses and nothing on chain defines liquidity, so two of those three could never
   be measured. The measures are read day by day (a day is 1,440 epochs, a thirtieth of the
   window of §3), and a day counts only if the ledger applied every one of its seals. At the
   last seal of a day when all three hold, the ledger records the handover epoch and governance
   transitions permanently into keyholder-free **Phase 2** (`ReleaseAuthorityPhase::Network`),
   retiring keyholder authority permanently:

   - **Compute nodes.** On each of the last 30 days, it took at least 10,000 share authors,
     counted from the largest down, to make up more than half of that day's compute. There is
     no set minimum share: an author counts only if it holds as much compute as the smallest
     author still needed to reach half, so the bar follows the measured distribution of compute
     as the network grows or shrinks. Work split across many small addresses adds nothing to the
     count, and an address large enough to count costs as much compute as the real node it
     stands beside.
   - **Concentration.** On each of those days, no single author held more than 15% of the day's
     compute: more than that could block every release alone once releases need 85%.
   - **Use.** Every one of the last 43,200 sealed epochs settled fees, and the fees settled in
     the last 30 days are at least those of the 30 days before. Fee volume is judged against the
     network's own history, never against an amount, so it means the same in any century and at
     any price.

   **The values that are fixed, and why.** Every quantity above is measured from seals except
   these. *10,000* is the number in [WHITEPAPER.md](WHITEPAPER.md) §5.3, kept by Sam's
   decision; it is a count of shares of compute, not an amount, so it keeps its meaning at any
   network size. Counted to half the compute, it means at least 20,000 nodes of even size.
   *One half* is the majority line: an operator holding a majority of compute could inflate any
   count by splitting its work, and no measure on chain can tell its addresses from real nodes,
   so the count is taken where an honest majority still decides it. *15%* is `100% - 85%`, the
   release rule's own complement, not a separate choice. *30 days*, *43,200 epochs* and *85%*
   are §3's window and supermajority. A cap on the largest author judged against the
   distribution (a multiple of the median author's share, say) was considered and not adopted:
   the multiple would be a number picked by hand. Concentration is judged against the measured
   distribution by the count itself, which is a concentration measure: how many of the largest
   authors it takes to make up half of the compute. The 15% line adds the one bound the count
   can't give, on a single author large enough to veto releases.

   **What the measures can't see.** An address is not an operator: nothing on chain tells one
   operator running many nodes from many operators. The tests bound what splitting buys rather
   than rule it out: every counted address costs real compute, and only an operator with a
   majority of compute, which could already outvote the network, could pass them alone. Anyone
   can pay fees, so the use tests show sustained use, and the compute tests carry the security
   weight. A node that missed seals measures nothing new itself; it takes the ledger's answer.
5. **How Phase 2 works.** Once `ReleaseAuthorityPhase::Network` activates (via item 4's ledger
   handover OR 5 years of custodian inactivity under `CUSTODIAN_INACTIVITY_SUNSET_EPOCHS`),
   keyholders are permanently retired and keyholder signatures are no longer required. A node
   never fails open on an empty or incomplete compute window in Phase 2: it installs a new
   release strictly when its sealed compute window is full and broad AND 85% or more of the
   compute in its window has signalled for one rebuilt source, identified by the hash of its
   reproducible build (`reproducible_build_hash`: the version, build number and every binary's
   hash, not who signed the manifest), followed by the grace period and a passing shadow run
   (§12). Miners signal as in §3, with the same weight: each signs the build with the key its
   shares are authored with (`ReleaseBuildSignal`, `XCR_RELEASE_SIGNAL_V1`; `xcr-cli
   node-release-signal`, handed to its node with `xcr-cli node-release-seed --manifest <signal>`),
   and counts for the compute that the seals of the last 30 days credit it with. Signals travel
   between nodes like manifests; they are not carried in shares, so they change no consensus
   rule.
6. **Safeguards.** A release must be reproducible from its published source, so anyone can
   check that the binary matches the code. When compute signalling applies (broad window in
   Phase 1, and always in Phase 2), nodes wait a grace period after the build reaches 85% before
   installing it, so operators and users can inspect it first: 43,200 epochs (30 days), counted
   from the epoch the node first saw the build reach 85% (shortened to
   `EMERGENCY_PATCH_GRACE_EPOCHS = 1_440` — 24 hours — only in Phase 1 when a unanimous
   `n`-of-`n`, `n >= 2`, threshold authority signs an emergency patch). A build that falls below
   85% starts its grace again, and no update mode skips that wait. Operators can still turn
   automatic installation off and install by hand.
7. **One way only.** Once the ledger records handover (or 5 years of custodian inactivity
   triggers `ReleaseAuthorityPhase::Network`), Phase 2 is permanent and irreversible: keyholder
   authority can never be reinstated. A node persists the handover epoch in
   `releases/handover.txt` across restarts, and the ledger never re-measures the handover
   thresholds once recorded: a node that joins from a snapshot takes the handover epoch from its
   certified ledger state when it starts.

The handover rule, its thresholds and its one-way nature are permanent rules (§5).

### Why not do it Bitcoin's way

Bitcoin Core has no self-updater and no release key in its software: each operator downloads a
new version by hand and decides whether to run it. Several developers rebuild every release from
the same source (with Gitian, and now Guix), check that they get identical files, and each signs
the list of hashes, so users can check a release against several known keys. The one master key
Bitcoin did have, the alert key that could send a message to every node, was a single point of
failure: it was retired in 2016 and later published.

Credits keeps what works there and avoids what doesn't:

- **Bounded launch key, custodian threshold & permanent Phase 2 retirement.** Compiled code
  accepts a solo pinned hybrid launch key (`04...`, sunsetting hard after 10 years under
  `FOUNDER_RELEASE_KEY_SUNSET_EPOCHS`) until additional key custodians are enrolled into a
  `k`-of-`n` policy (`05...`, `n = 2..8`, target 3 of 5 keys held apart). In Phase 1, those keys
  decide when an update can be sent (with a 24-hour `EMERGENCY_PATCH_GRACE_EPOCHS = 1_440` path
  for unanimous `n`-of-`n` patches), and once ledger handover (`CLAIM-REL-02`) or 5 years of
  custodian inactivity (`CUSTODIAN_INACTIVITY_SUNSET_EPOCHS` = 2,628,000 epochs, `SR-13`)
  occurs, keyholder authority retires permanently into keyholder-free Phase 2
  (`ReleaseAuthorityPhase::Network`) governed strictly by 85% compute signalling.
- **Reproducible builds with fault-tolerant builder quorum.** Releases are built reproducibly
  and attested by a fault-tolerant quorum `K(N) = min(3, floor((N + 1) / 2))` of listed builders
  before signing ([GOVERNANCE.md](GOVERNANCE.md) §7, [REPRODUCIBLE_BUILDS.md](REPRODUCIBLE_BUILDS.md)).
- **Automatic updates for nodes.** Credits nodes update themselves, so that ordinary people who
  connect a computer and leave it running are not left on old software — bounded by the Frozen
  Mainnet Protocol Invariant and §12 safeguards so no update can alter Mainnet consensus rules
  or money rules.

### Why two permanent phases (Phase 1 to Phase 2)

During early network bootstrap (Phase 1: `ReleaseAuthorityPhase::Keyholders`), a small compute
set could be captured by an attacker to push malicious binaries, so the pinned release authority
gates which binaries can be sent while a broad compute set already gains veto power via 85%
signalling + grace. Once the network's own sealed history proves broad, un-concentrated compute
and sustained fee use (`CLAIM-REL-02`) — or if custodians ever go silent for 5 years
(`CUSTODIAN_INACTIVITY_SUNSET_EPOCHS`) — keyholder authority retires permanently into Phase 2
(`ReleaseAuthorityPhase::Network`), removing every human keyholder from the update path for the
rest of the network's life while Mainnet's consensus rules remain permanently frozen at Epoch 0.

---

## 12. Upgrades that can't touch the money

In most networks whoever controls upgrades controls the
money: a release that the vote or the key custodians accept can rewrite supply, fees or balances,
and the nodes run it. Credits closes that gap with five safeguards. Each one is enforced by the
node that is **already running**, against the release that wants to replace it, so a bad release
cannot switch the safeguards off before they have judged it. Together they mean that a release
can neither change the money rules nor cripple the network: it is refused before it installs,
or it rolls itself back after.

**Where each stands.** Safeguards 1, 2, 4 and 5 run in every node's updater
(`crates/xcr-self-update`), and the money guard of item 1 in the sealed rules layer.
Safeguard 3, holder consent, ships active from Mainnet genesis alongside the open shielded pool:
its private proof (`xcr_stark_circuits::holder_signal`), refusal rule
(`xcr_consensus::holder_consent`), sealed-op bytes (`XCR.HOLDER.SIGNAL.OP.V1`) and
`SetHolderTally` WAL are active from Epoch 0 (see item 3). The claims ledger tracks
each safeguard ([CLAIMS.md](CLAIMS.md), `CLAIM-UPG-01` to `CLAIM-UPG-06`).

### 1. The money rules can't be changed by any vote

The **money rules** are these, and they are constitutional (§5):

- **The emission schedule:** exactly the amount of [WHITEPAPER.md](WHITEPAPER.md) §5.3 for every
  epoch, for ever.
- **Issuance only at seals:** new coins appear only in a seal's settlement, never more than that
  epoch's emission, and once per epoch. Fees and payments only move or burn coins.
- **No premine:** nothing exists before Epoch 0.
- **Balances:** no coin moves without its owner's signature or proof; no freeze, blacklist,
  seizure or clawback (§5 item 3).
- **The pool turnstile:** the shielded pool never pays out more than went into it.
- **History:** a rule that applied to an epoch keeps applying to it (§8).

**What every node checks before it installs a release.** After the release's self-check
(§7) the node runs the downloaded binary once more, in a separate process, with
`--constitution-report` and a random challenge, and compares the answer line by line with its
own report for the same challenge (`xcr_epoch_kernel::constitution`). It refuses the release, whoever
signed it and however compute signalled, if:

- the release computes a different emission, or a different total issued, for any of 4,096
  epochs: every halving boundary over the first thousand years and epochs drawn from the
  challenge;
- it splits a fee differently between workers, the Security Endurance Pool and burning, for 64
  fees and supplies drawn from the challenge, or a split does not add up to the fee;
- it no longer refuses records that break the money rules: settlements, built from the
  challenge, that mint one bit more than the epoch's emission, mint twice for one epoch or go
  one bit above the schedule, and a shielded-pool record that would create money or pay out more
  than the pool holds. It must refuse every one and accept the exact settlement;
- any entry of the running node's rule tables, on any network, is missing or changed. On **Mainnet**, `check_frozen_mainnet_constitution_report` and `check_frozen_mainnet_release` additionally reject any added/mutated `RuleSchedule` entry, any `Activation::Fixed` or `Activation::PauseModule` entry, or any `protocol_version` change (Mainnet rules are permanently frozen at Epoch 0). On non-Mainnet schedules, new entries may only be added after existing ones (§8), and a new entry must be signalled or at a fixed epoch, never a second genesis;
- on non-Mainnet schedules, a new fixed-epoch entry activates less than 1,440 epochs (one day) after the node first saw the release (item 5).

A refused build is written to `releases/build-<N>/rejected.txt` with the reason and logged as
`[upgrade] RELEASE REJECTED`; the node never installs it.

**Every node guards the money while it runs.** A seal whose settlement would mint more than its
epoch's emission, or mint for an epoch the ledger has already settled, is refused instead of
applied, and on Mainnet a node whose ledger holds more than the schedule has issued up to its
latest epoch will not start (a test network grants new accounts a little money outside seals,
so there only the per-epoch rules apply). This works the same way as the turnstile that already
refuses a record that would create money in the shielded pool. The check is in the sealed rules
layer (`xcr_epoch_kernel::money`), which every release carries, and item 1 makes sure no release
drops it.

**Honest limits.** A node cannot prove what arbitrary code will do in the future. The check
catches a release that changes the money rules in what it computes today, by mistake or on
purpose, and the shadow run (item 2) catches one that behaves differently on real traffic. A
release written to hide a change until later is caught by review and reproducible builds
([GOVERNANCE.md](GOVERNANCE.md) §7). The release keys must have allowed it to be sent, and 85%
of compute must still back it (§11). The safeguards make sure that no vote and no signature can **legitimately** change the
money rules: any release that tries is refused by the nodes already running.

### 2. Shadow run before switching

A release that passes item 1 does not install yet. The node starts it in a **shadow run**: the
new binary runs beside the old one, in its own low-priority process with
`--shadow-replay`, and replays this node's own write-ahead log read-only from the start, then
follows it as live payments and seals arrive. It is never in charge. The node starts it with a cleared environment, so it does not inherit
the parent's secrets, and the only path it is given is the log. The node refuses the release
if that process opens a socket, if on Linux it opens `node_identity.bin`, `node.wallet`, or an earlier `miner.wallet`,
or if it prints anything other than a checkpoint, an alive line, or a failure
(`crates/xcr-self-update/src/shadow.rs`, `trial.rs`).

Just before every seal opens it reports the ledger's state root and its money totals: supply
in circulation, everything burned, the shielded pool, Accounts, stealth outputs and archived
balances (contracts are covered by the root). The running node takes the same checkpoint of its
own ledger at the same point and compares. Until a release's new rules activate it may change
nothing that nodes compute (§8), so every report must match exactly. The shadow also applies the
money guard of item 1 to every record it replays. When the log is compacted (every 50 epochs)
the shadow notices and replays the new log from its start.

- **Passed:** 1,440 seals in a row agree (one day of live traffic). The release then installs in
  its rollout wave (§7). A release whose manifest sets a required-by epoch shadows for half the
  time left before that epoch, at least 60 seals and at most 1,440.
- **Rejected:** a report that differs, a record the release cannot read, a money rule it says
  is broken, a crash, or ten minutes without a report. The node never installs that build, writes the reason to
  `releases/build-<N>/rejected.txt` and logs `[upgrade] SHADOW RUN REJECTED`.

The shadow run holds a second copy of the ledger in memory while it runs. It checks how the new
code reads, applies and adds up the ledger on real traffic; how the new code behaves as a
validator is covered by the rollout waves (§7) and rollback (item 4).

### 3. Two-sided consent

A signalled rule change (§3) needs both sides of the network. A release (§11) needs the shadow run before a node installs it, and the 85% compute vote once that vote is wide enough to count.

- **Compute:** 85% of verified compute signals for it, as §3 and §11 describe.
- **Holders:** coin holders signal too, **privately**. A holder signal is a zero-knowledge proof
  (`xcr-stark-circuits`, `holder_signal`) that the signer owns a shielded-pool note that existed, and
  was still **unspent**, at the **snapshot**, 43,200 epochs (30 days) before the signalling
  window opens. It reveals the note's value, which is its weight, the proposal, yes or no, and
  a signal nullifier, and nothing else: not the note, its owner, its position or its spend
  nullifier. A note signals once per proposal (its nullifier repeats), and the nullifier is
  unlinkable to the note's later spends.
- **Why unspent matters** (chosen over locking coins before the
  snapshot, so coins stay usable and any holder can signal without planning ahead). Without it, someone could send coins to themselves before the
  snapshot and signal with both the old note and the new one, multiplying their weight. The
  proof computes the note's spend nullifier privately and shows that its first element lies
  strictly between two neighbouring keys of the **spent-key gap tree**: a Merkle tree, which
  every node builds the same way at the snapshot, over the sorted first elements of every
  nullifier spent by then (with fixed sentinel keys so no gap is wider than 2^61), one leaf per
  gap. The statement names that tree's root, and the node checks it against its own.
  Coins bought or borrowed after the snapshot, or lent for one transaction, have no weight, so
  flash loans and vote buying after the fact don't work, and because no one can see who
  signalled, large holders can't be pressured into signalling one way.

Holders can **refuse** a change but never start one: only a release that compute backs reaches
them. A deployment fails if, over its window, holder weight signalling **no** is more than the
weight signalling **yes** and at least 10% (1,000 basis points) of the value the pool held at the
snapshot. Silence is consent, so low turnout can't block an upgrade, and the notice period (item
5) gives everyone time to object. Holder signals travel as sealed operations, so every node
counts the same ones.

Because Mainnet launches with `shielded_pool_deposits: true` from Epoch 0
([ZK_COMPLIANCE.md](ZK_COMPLIANCE.md) §3), shielded notes exist from the start of Mainnet and
private holder consent is active from the very first signalled deployment.

### 4. Automatic rollback

For a day after a node switches to a new release, it watches its own health against the day
before the switch:

- **Seal rate:** the median time between seals over the last 60 seals.
- **Confirmation speed:** the median time this node's payments took to reach a quorum.

If seals come more than 1.5 times slower and at least 30 seconds slower than before, if
confirmations take more than twice as long and at least half a second longer, or if no seal
arrives for ten minutes, the node goes back to its previous release (`xcr-console.prev`) by itself,
records the build in `releases/rolled_back.txt` so it never installs it again on its own, and
logs `[upgrade] ROLLED BACK`. The watch ends after 1,440 seals or when the first rule the
previous release doesn't know activates, whichever comes first.

Going back is always safe in that window: until the new rules activate, the shadow run (item 2)
proved both releases compute the same ledger. A slowdown that is not the release's fault also
rolls nodes back, which costs nothing but a retry with the next release.

### 5. A notice period with a public countdown

Nothing changes without warning:

- **Releases:** no node installs a release before its shadow run has passed, in any update
  mode, so ordinarily not until a day after it first sees it; a release with a required-by
  epoch shadows for at least 60 seals (item 2), and a new practice-network run, which starts a
  new chain with no ledger to compare, passes at once. The rollout waves (§7) count from the
  end of the shadow run. `xcr-cli node-update-status` shows where each release stands: checked
  and waiting, the shadow run with the number of seals agreed, rejected with the reason, and
  the soonest epoch it may install.
- **Countdown:** the same status lists every rule change scheduled ahead, fixed or signalled
  and locked in, with its activation epoch and the epochs left.
- **Rule changes *(non-Mainnet schedules only)*:** a signalled change takes at least 60 days
  from the start of signalling (§3), shown in the same status. On Mainnet, `RuleSchedule` and
  `xcr-protocol` freeze permanently at Epoch 0.
- **Fixed-epoch fixes (§4, *non-Mainnet schedules only; forbidden on Mainnet*):** Mainnet
  forbids `Activation::Fixed` (`check_frozen_mainnet_constitution_report` /
  `check_frozen_mainnet_release`). On non-Mainnet schedules, a node refuses a release whose new
  fixed entry activates less than 1,440 epochs after it first saw that release. A node that was
  offline past that point is updated by its operator (§7 item 3).

### Values chosen

The specification above sets these; they were chosen with the design and can change only by a
release that keeps them at least as strict:

| Value | Setting |
| :--- | :--- |
| Emission epochs checked | 4,096 (every halving boundary for 1,000 years, the rest drawn at random) |
| Shadow run | 1,440 agreeing seals; with a required-by epoch, half the time left, from 60 to 1,440 |
| Shadow silence that rejects | 10 minutes |
| Holder snapshot | 43,200 epochs before the signalling window opens |
| Holder refusal | no > yes, and no at least 10% of the pool's value at the snapshot |
| Rollback watch | 1,440 seals, or until the first new rule activates |
| Rollback triggers | seals 1.5 times slower and +30 s; confirmations 2 times slower and +0.5 s; no seal for 10 minutes |
| Minimum notice for a fixed-epoch fix | 1,440 epochs after the node first sees the release |
