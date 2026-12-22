<p align="center"><img src="../assets/brand/doc-banner.jpg" alt="Credits (XCR) — shield mark over vertical ∀ cryptographic and mathematical streams" width="100%" /></p>

# Governance and release process

**Applies to:** `core-0.5.7` and all `xcr-org` repositories · **Last updated:** 20 December 2026

> [!IMPORTANT]
> **Executive summary:** Under the **Frozen Mainnet Protocol Invariant**, `xcr-protocol` locks permanently read-only before Mainnet Epoch 0 (`Activation::Fixed` and Mainnet `RuleSchedule` mutations are forbidden on Mainnet). Post-launch Mainnet updates are strictly **Tier 1** client/gateway releases or **Tier 2** signed node-binary updates verified by five autonomous node safeguards (§8, [UPGRADES.md](UPGRADES.md) §12). Release authority progresses one-way from **Phase 1 (`Keyholders`)** to permanent, keyholder-free **Phase 2 (`Network`)** governed by 85% reproducible-build compute signalling.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/governance-upgrade-pipeline-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/governance-upgrade-pipeline-light.svg" />
    <img src="../assets/diagrams/governance-upgrade-pipeline-dark.svg" alt="Credits (XCR) governance and release upgrade pipeline from proposal and reproducible build to Phase 1 keyholders, Phase 2 network handover, and five-gate node verification" width="100%" />
  </picture>
</p>

### Constitutional floor at a glance

No proposal, custodian signature, or compute vote may weaken these permanent rules ([UPGRADES.md](UPGRADES.md) §5, §12):

| Invariant / safeguard | What it guarantees | Enforced by |
| :--- | :--- | :--- |
| **Frozen Mainnet rules** | `xcr-protocol` locks read-only before Mainnet Epoch 0; `Activation::Fixed` and Mainnet `RuleSchedule` edits are refused | `check_frozen_mainnet_constitution_report`, `check_frozen_mainnet_release` |
| **Emission & 0% premine** | Exact emission schedule; every coin earned via PoNC; zero pre-allocated coins | `--constitution-report` + sealed money guard |
| **No freeze or clawback** | No account freezing, address blacklisting, seizure, or transaction reversal | Sealed rules layer + `check_poll_parameter` |
| **Shielded-pool turnstile** | The shielded pool never pays out more than went into it | On-chain turnstile invariant + `--constitution-report` |
| **Five §12 node safeguards** | Money-rule check, 1,440-seal shadow run, private holder consent, automatic rollback, public notice period | Running node updater (`xcr-self-update`) |
| **One-way Phase 2 handover** | Permanent retirement of human keyholders upon ledger handover or 5-year custodian inactivity (`2,628,000` epochs) | `ReleaseAuthorityPhase::Network` (`release_handover.rs`) |

### Current operational status

This document sets out who decides what, how a change travels from an idea to a running network, and which branches and tags carry it. Parts of the process are in force today and parts activate when outside pull requests open:

- **In force today:** improvement proposals (§3), branch and tag names (§5), the release order in [RELEASE_AND_OPERATIONS.md](RELEASE_AND_OPERATIONS.md), and the private security route (§9), which every website also publishes in its `security.txt`.
- **In force since December 2026 (builds & release rule):** reproducible builds checked by listed builders (§7, [REPRODUCIBLE_BUILDS.md](REPRODUCIBLE_BUILDS.md)), and the Phase 1 → Phase 2 release rule (§8, [UPGRADES.md](UPGRADES.md) §11). In Phase 1 (`ReleaseAuthorityPhase::Keyholders`), the keys decide when an update can be sent — while a node's window is too small or too concentrated, it installs after the shadow run and compute cannot veto, and once full and broad it installs only with 85% of compute, grace, and a passing shadow run; upon ledger handover or 5-year custodian inactivity sunset, governance transitions permanently into keyholder-free Phase 2 (`ReleaseAuthorityPhase::Network`).
- **In force since December 2026 (five money safeguards):** all five safeguards that keep any upgrade away from the money (§8, [UPGRADES.md](UPGRADES.md) §12): the money-rule check (`--constitution-report`), the shadow run (`--shadow-replay`), private holder consent (`holder_signal` / `SetHolderTally`, active from Mainnet genesis alongside the open shielded pool), automatic rollback, and the notice period.
- **Not active yet:** branch protection on `main` and `release/*` (signed commits, green CI, two approvals, code-owner review). Until it is switched on, the maintainer commits directly to `main`. §10 lists the exact GitHub settings that switch it on.

For opening your first pull request, see [CONTRIBUTING.md](https://github.com/xcr-org/xcr-core/blob/main/CONTRIBUTING.md). For the Frozen Mainnet Protocol Invariant, node release verification, and non-Mainnet rule activation mechanics, see [UPGRADES.md](UPGRADES.md).

### Release lifecycle in brief

1. **Frozen Mainnet & proposals:** Under the **Frozen Mainnet Protocol Invariant**, `xcr-protocol` is permanently read-only after Mainnet Epoch 0; post-launch Mainnet updates are Tier 1 client/gateway releases or Tier 2 signed node-binary updates. Interoperability, process, or non-Mainnet protocol changes start as a public **improvement proposal** (`docs/proposals/`).
2. **Reviewed pull requests:** Code arrives as a **pull request from a fork**. Once protection is on, `main` takes only signed commits with green CI and two approvals, and consensus-adjacent code needs a consensus reviewer as well.
3. **Release branches:** **Release branches** (`release/X.Y`) are cut from `main` on a rhythm: apps about monthly, the node more slowly. Each release candidate runs on the practice network before it ships.
4. **Outside review & reproducible builds:** Pre-launch or non-Mainnet rules-layer changes get an **outside review**, and every node release is **rebuilt reproducibly**, with listed builders attesting identical bytes.
5. **Signing & network handover:** In Phase 1, releases are **signed** by more than half of the key custodians (or a solo pinned launch key before custodians are enrolled), and a change to the core maintainers takes one more authorisation key than that. The founder stays in spot 0. A node installs a signed release after the shadow run agrees (plus 85% compute signalling and grace once its compute window is full and broad); once ledger handover or 5-year custodian inactivity triggers permanent keyholder-free Phase 2 (`ReleaseAuthorityPhase::Network`), 85% compute signalling governs installs directly ([UPGRADES.md](UPGRADES.md) §11). On non-Mainnet schedules, a rule change activates only at an epoch; on Mainnet, `RuleSchedule` and `xcr-protocol` stay frozen at Epoch 0.
6. **Coordinated security fixes:** **Security fixes** are prepared in private and disclosed once users are protected.

---

## 1. Principles

1. **Nobody can change the rules for you.** Merging code changes nothing on the network. On
   Mainnet, protocol rules freeze permanently at Epoch 0 (`xcr-protocol` read-only;
   `Activation::Fixed` and `RuleSchedule` mutations forbidden). On non-Mainnet schedules, a rule
   change reaches a node only through a release its operator installs and activates only through
   signalling or a fixed epoch ([UPGRADES.md](UPGRADES.md) §1).
2. **Open by default.** Proposals, review and release candidates happen in public. The one
   exception is an unfixed vulnerability (§9), and that is disclosed afterwards.
3. **The more nodes must agree on it, the slower it moves.** A website fix can ship the same day.
   A rule change takes months.
4. **Multi-custodian target, bounded launch key.** The steady-state release governance model requires more
   than half of the key custodians (`k`-of-`n` policy `05...`, with the founder holding one vote in spot 0, §8).
   Compiled `ReleaseAuthority::is_mainnet_ready()` accepts either a single pinned hybrid launch key (`04...`,
   refusing the all-zero placeholder and sunsetting hard after 10 years) until additional custodians are enrolled,
   or a `k`-of-`n` policy directly; choosing between launching on the single pinned launch key versus a ceremony-built
   `k`-of-`n` policy is a pending pre-launch operator gate ([RELEASE_AND_OPERATIONS.md](RELEASE_AND_OPERATIONS.md) §5).
5. **The code is the specification only after review.** Documents, the claims ledger
   ([CLAIMS.md](CLAIMS.md)) and the tests are updated in the same change as the code.

---

## 2. Roles

| Role | Who | What they do |
| :--- | :--- | :--- |
| **Maintainer** | Anyone working on the project | Writes code, reviews changes, and proposes what the project should do. |
| **Core maintainer** | The people who steer the project with the founder. There can be many. | Decide the quality, the direction, and the features. A core maintainer may also be a key custodian. |
| **Key custodian** | A person who holds an authentication key. The group is 2 to 8 people. | Produces an authorisation key. More than half of the custodians approve an updated version. One more than that adds, removes, or updates a core maintainer. A key custodian may also be a core maintainer. |
| **Trusted community representative** | People from the broader technical community. There can be many. | Represent the broader technical community. |
| **Founder** | The one person who started the project. Spot 0 on the list. | Steers with the core maintainers and the trusted community representatives. There is no second founder. The founder still sits in spot 0. When the founder leaves, spot 0 stays empty. It is not filled. |
| **Consensus reviewer** | Maintainers named in `.github/CODEOWNERS` for the rules layer | Must approve every change to the rules layer and to the formats nodes exchange or store (§4). |
| **Outside reviewer** | Someone with no commit access, chosen per release | Reviews rules-layer changes before a release that contains them ships (§7). |
| **Builder** | Listed builders on separate machines (starts with founder at launch; scales to 5+ for a 3-of-N quorum) | Rebuild each node and desktop release from source and publish signed `SHA256SUMS` (§7). |
| **Contributor** | Anyone | Opens issues, proposals and pull requests from their own fork. |
| **Node operator** | Anyone running `xcr-console` | Decides whether to run an updated version, and signals for or against a rule change with compute. |

The founder, the core maintainers, and the trusted community representatives steer the project together. No one has all the answers. Every contribution counts, however small.

The founder is spot 0. There is one founder. There are many core maintainers. The founder still sits in spot 0. When the founder leaves, spot 0 stays empty and is not filled, and the core maintainers steer. A core maintainer may also be a key custodian. A key custodian holds an authentication key and may also be a core maintainer. Trusted community representatives represent the broader technical community.

A node release, and an add, remove, or update of a core maintainer, each need authorisation keys from the key custodians. A screen change does not: a button, a website, a phone screen, or the desktop app ships without those keys ([UPGRADES.md](UPGRADES.md) §10). One person may hold several roles. The author of a change never counts as one of its approvers.

---

## 3. Improvement proposals

### When a proposal is needed

Under the **Frozen Mainnet Protocol Invariant**, `xcr-protocol` locks permanently read-only before Mainnet Epoch 0, so no post-launch proposal may mutate Mainnet consensus rules, `Activation::Fixed`, or Mainnet's `RuleSchedule`. Proposals cover post-launch interoperability/process/Tier-2 governance changes as well as pre-launch or non-Mainnet experimental schedules:

| Change | Proposal? |
| :--- | :--- |
| Anything that is **Tier 3** in [UPGRADES.md](UPGRADES.md) §10 *(pre-launch or non-Mainnet schedules only; forbidden on Mainnet after Epoch 0)*: state root, share validity, what a contract operation does, a ZK or STARK verifier, the meaning of a log record, or a changed line in a `crates/*/tests/vectors/` (or `xcr-protocol/crates/*/*/tests/vectors/`) file | **Required** *(forbidden on Mainnet after launch)* |
| A new Tier 2 RPC tag, operational format, or interop standard that other implementations must understand | **Required** |
| A change to the release rule, governance process, or this document (or a non-Mainnet schedule parameter) | **Required** |
| A screen change, Tier 1 in [UPGRADES.md](UPGRADES.md) §10: a button, a website, a phone screen, the gateway, the desktop app, the CLI, or the SDK | Not needed. An issue or the pull request itself is enough. No release keys. |
| A node binary that does not change consensus, Tier 2 | Not needed as a proposal unless changing public interop/RPC contracts. Still needs release authority (Phase 1) and the shadow run / compute vote. |
| A fix for a security bug that is still secret | Written privately and published with the disclosure (§9). |

### How a proposal works

1. **Draft.** Copy [proposals/TEMPLATE.md](proposals/TEMPLATE.md) to
   `docs/proposals/xip-draft-<short-name>.md` and open a pull request. Discussion happens on that
   pull request.
2. **Numbered.** A maintainer gives it the next number (`XIP-0001`, `XIP-0002`, …) and renames
   the file to `xip-NNNN-<short-name>.md`. A number means the proposal is complete enough to
   discuss, not that it is accepted.
3. **Review.** At least 30 days of public review. Node operators, wallet authors and other
   implementers are asked directly.
4. **Accepted or rejected.** Maintainers record the decision and the reasons in the proposal.
   Acceptance means "we will build and release it". For non-Mainnet rule schedules, it does not
   activate anything: the network still decides by signalling.
5. **Implemented.** For Tier 1/Tier 2/process proposals, the implementation merges into `xcr-core`
   or downstream repos without touching read-only `xcr-protocol`. For pre-launch or non-Mainnet
   rule schedules, the code merges behind a new entry in `RuleSchedule`, inactive, with the
   proposal's test vectors, naming the release that carries it and its deployment (signal bit,
   start epoch).
6. **Final state.** **Active** once shipped (or from its activation epoch on a non-Mainnet
   schedule), **Failed** if signalling ends below 85%, or **Withdrawn** by its author. A failed
   non-Mainnet schedule proposal can come back only as a new release with a new deployment
   ([UPGRADES.md](UPGRADES.md) §3).

A proposal may never weaken the Frozen Mainnet Protocol Invariant or change what
[UPGRADES.md](UPGRADES.md) §5 says can never change: the emission schedule, the 0% premine, the
absence of any freeze or clawback, the pool turnstile, and the safeguards that check every
release against these money rules (§12 there). A release that tried would be refused by the
nodes already running.

---

## 4. Pull requests

### From a fork

Contributors work in their own fork and open a pull request against `main`. Maintainers do the
same for anything beyond a typo, so that every change is reviewed the same way. A fix that must
also reach a released version is merged to `main` first and then copied to the release branch
(§5).

### What a pull request must have

1. **Signed commits.** Every commit carries a verified GPG, SSH or S/MIME signature.
2. **Green CI.** All checks pass on all three operating systems. The two Mainnet readiness
   warnings in [RELEASE_AND_OPERATIONS.md](RELEASE_AND_OPERATIONS.md) are warnings, not failures.
3. **Two approvals** from maintainers, neither of them the author. A new push after an approval
   needs a fresh approval.
4. **Code-owner approval** for the paths listed in `.github/CODEOWNERS`. Across `xcr-protocol` and `xcr-core` these are
   the rules-layer crates, the vector files that pin every wire and storage format, the Tier 3
   parts of the node layer (the state root and how a node applies a seal), release signing, this
   process and the workflows.
5. **Documents in the same change.** If a sentence in `docs/` stops being true, the pull request
   fixes it, and updates [CLAIMS.md](CLAIMS.md) if the sentence is a claim. `cargo test` fails
   otherwise.
6. **Linear history.** Pull requests are rebased or squashed onto `main`; there are no merge
   commits.

The pull request template in `.github/` asks for each of these.

### Extra rules for the rules layer (`xcr-protocol`, frozen read-only after Mainnet Epoch 0)

`xcr-protocol` (`xcr-primitives`, `xcr-codec`, `xcr-csprng`, `xcr-crypto`, `xcr-ponc`,
`xcr-bulletproofs`, `xcr-stark`, `xcr-stark-circuits`, `xcr-consensus`, `xcr-epoch-kernel`,
`xcr-state`, `xcr-wire-protocol`, `xcr-contracts`, `xcr-state-transition`) locks permanently
read-only before Mainnet launch (zero post-launch Mainnet edits). Prior to launch — or for
seal-ordering code in `xcr-core` (`xcr-node` / `xcr-console`) and non-Mainnet schedules — any
change to a rules-layer crate, a vector file, or how a node applies a seal also needs:

- an accepted proposal, if it changes what nodes compute (§3);
- for non-Mainnet schedules, a new `RuleSchedule` entry rather than an edit to an existing rule
  ([UPGRADES.md](UPGRADES.md) §8);
- approval from a consensus reviewer, in addition to the two approvals;
- an outside review before it ships (§7).

A pure refactor of consensus-adjacent code in `xcr-core` still needs a consensus reviewer, and
must leave every vector file and `state_merkle_root()` output unchanged.

---

## 5. Branches and tags

### Branches

| Branch | Repositories | What it holds | Who writes to it |
| :--- | :--- | :--- | :--- |
| `main` | Every repository | The next release. Every change lands here first. | Pull requests (today: the maintainer directly) |
| `release/X.Y` | `xcr-protocol`, `xcr-core`, `xcr-console`, `xcr-keys`, `xcr-gateway`, `xcr-ui`, `xcr-mobile`, `xcr-desktop` | One release series (`0.5`, `0.6`, …): its release candidates, its point releases and fixes copied from `main`. Never merged back. | Maintainers, by copying commits from `main` |

`xcr-websites` has no release branch: the websites publish from `main` (Tier 1), and their reference
pages follow the newest `xcr-core` release.

Branches outside this table are short-lived work branches and are deleted once their work
reaches `main`.

`release/0.5` was introduced as the initial release-series branch for the versioned repositories from
4 December 2026. It starts at the same commit as `main` and has no other purpose until the first fix
needs to reach a 0.5 release without the rest of `main`.

### Tags

Tags follow [RELEASE_AND_OPERATIONS.md](RELEASE_AND_OPERATIONS.md) §1: `protocol-X.Y.Z`, `core-X.Y.Z`,
`ui-X.Y.Z`, `desktop-X.Y.N`, and `v*` for published node/CLI binaries. A release candidate adds
`-rc.N`, for example `core-0.6.0-rc.1`. Tags are always made on a `release/X.Y` branch once that
series has one.

### How a release series moves

1. **Cut.** When `main` holds what the next series should contain, a maintainer creates
   `release/X.Y` from `main` and sets `version = "X.Y.0"` on it. `main` moves to the next minor
   version.
2. **Stabilise.** Only fixes reach the branch from now on. Each fix merges to `main` first and is
   copied with `git cherry-pick -x <commit>`, so the branch records where it came from.
3. **Candidate.** Tag `…-X.Y.0-rc.1` and run it on the practice network (§6). Each further fix
   makes a new candidate.
4. **Release.** The last candidate that passed is tagged again without `-rc`, built by several
   builders and signed (§7, §8).
5. **Maintain.** Point releases (`X.Y.1`, `X.Y.2`) come from the same branch. A series is
   maintained until the series after it has been out for 90 days, or longer if a large part of
   the network still runs it.

---

## 6. Release rhythm and release candidates

| What | Typical rhythm | Release candidate |
| :--- | :--- | :--- |
| Websites (`xcr-websites`) | Whenever ready | None; CI checks the reference pages |
| Apps (`xcr-console`, `xcr-ui`, `xcr-desktop`, `xcr-mobile`) and the gateway (`xcr-gateway`) | About monthly | At least 1 week with testers, against the practice network |
| Node, Tier 2 (`xcr-core` outside consensus) | About every two months | At least 2 weeks on practice-network nodes |
| Node, Tier 3 (non-Mainnet rule schedules only; Mainnet rules are permanently frozen at Epoch 0) | Pre-launch / experimental networks only | At least 4 weeks on the practice network with the deployment active there |
| Security fixes | As needed (§9) | As short as the risk allows |

The rhythm is a guide, not a promise: a series ships when its candidate has passed, not on a
date. Post-launch Mainnet releases are strictly Tier 1 or Tier 2; `xcr-protocol` and Mainnet's
`RuleSchedule` remain permanently frozen at Epoch 0.

---

## 7. Outside review and reproducible builds

- **Outside review.** Before a release that changes the rules layer ships, someone without commit access reviews the diff of the rules layer since the last release and the proposals it implements. Their findings and the answers go in the release notes. The project aims for an independent audit before Mainnet carries significant value ([SECURITY.md](SECURITY.md) §4).
- **Deterministic build environment.** Every node and desktop release is built in a locked environment (`contrib/repro/`) that gives the same bytes on any machine, and CI builds every binary twice on separate runners and fails on any difference.
- **Fault-tolerant builder quorum.** Listed builders (`contrib/repro/builders/allowed_signers`) independently rebuild the tagged source and sign `SHA256SUMS` with their SSH keys. `scripts/publish-node-release.sh` and `publish-desktop-release.ps1` sign nothing until a fault-tolerant quorum of listed builders — `K(N) = min(3, floor((N + 1) / 2))`: `1-of-1` at solo launch, `1-of-2`, `2-of-3`, `2-of-4`, and `3-of-N` once `N >= 5` — agree on the majority hash and every published release file matches (Windows executables compared before Authenticode signing).
- **Dissent and emergency handling.** Any disagreement halts the release by default unless a broken or compromised builder is explicitly excluded with `--ignore-dissent`. An explicit, loudly logged `--emergency-single-builder` escape hatch prevents deadlock during an emergency hotfix while still requiring at least one listed builder's local rebuild to match CI's files byte-for-byte.

[REPRODUCIBLE_BUILDS.md](REPRODUCIBLE_BUILDS.md) has the details and steps for builders and users. Reproducible builds are a condition of every release ([UPGRADES.md](UPGRADES.md) §11).

---

## 8. Signing and activation

**From launch.** An updated version is sent only when the pinned authentication
key and the release key have both approved it ([KEY_CEREMONY.md](KEY_CEREMONY.md) §7). The
publish script checks the builders' hashes and stops if they disagree. More than half of the
key custodians then each approve it on their own offline machine. The ceremony starts with five, so
that is three. The founder is spot 0 and keeps that vote. The keys are made once in an offline key ceremony and stored apart, with Shamir
backups ([UPGRADES.md](UPGRADES.md) §11, *Making the keys*). The ceremony has not been
held yet, so the release authority is still a placeholder that no update can match
([RELEASE_AND_OPERATIONS.md](RELEASE_AND_OPERATIONS.md) §5).

In **Phase 1** (`ReleaseAuthorityPhase::Keyholders`), while the compute a node has seen is too
small or too concentrated, it installs a signed update after the shadow run agrees, and compute
cannot veto. Once that window is full, every author holds at most 15%, and at least 7 authors
make half the compute, a node installs only when 85% of that compute has signalled for one
rebuilt source, the grace period has passed (30 days normally, or
`EMERGENCY_PATCH_GRACE_EPOCHS = 1_440` — 24 hours — for a unanimous `n`-of-`n`, `n >= 2`,
emergency patch), and the shadow run agrees ([UPGRADES.md](UPGRADES.md) §11). Once the ledger
records that the size thresholds were met (at least 10,000 authors counted to half of each
day's compute, no author above 15% of it, and fees settled in every epoch at a level that is
not fading, for 30 days) — OR after 5 years of custodian inactivity
(`CUSTODIAN_INACTIVITY_SUNSET_EPOCHS = 2,628,000` epochs) — governance transitions permanently
into keyholder-free **Phase 2** (`ReleaseAuthorityPhase::Network`). In Phase 2, keyholders
retire permanently, keyholder signatures are no longer required, and a node installs strictly
when a full broad compute window has >= 85% reproducible-build signalling plus grace and a
passing shadow run. Miners signal for a build with `xcr-cli node-release-signal`.

**Upgrades that can't touch the money** ([UPGRADES.md](UPGRADES.md) §12; all five safeguards are active from Mainnet genesis). Signatures and signalling decide which updated version is
offered, never what it may do to the money. Every running node:

1. checks each updated version against the money rules (emission, issuance only at seals, no premine,
   balances, the pool turnstile, unchanged history) and refuses one that breaks them, whoever
   signed it and however the vote went;
2. runs it in a shadow beside itself on its own live ledger for a day, and refuses it on any
   difference before its new rules activate;
3. for every signalled rule change, needs holders' consent as well as 85% of
   compute: holders signal privately with zero-knowledge proofs over coins they already held 30
   days before signalling opened, and can refuse a change but never start one;
4. goes back to its previous updated version by itself if seals or confirmations get clearly slower
   after the switch;
5. installs and activates nothing without a public notice period and countdown.

**Replacing a signer.** The current policy's members sign a replacement policy
(`xcr-cli release-policy --replaces`), and every node checks the chain of replacements from the
authority pinned in its build ([UPGRADES.md](UPGRADES.md) §11, items 2 and 3).

**Activation.** Installing a release never changes a rule by itself. On **Mainnet**, consensus
rules and `xcr-protocol` freeze permanently at Epoch 0 (`Activation::Fixed` and `RuleSchedule`
mutations are forbidden; post-launch Mainnet releases are Tier 1/Tier 2 binary and runtime
updates only). On non-Mainnet schedules, a rule change activates at an epoch: after 85% compute
signalling and 30 days of grace for a feature ([UPGRADES.md](UPGRADES.md) §3), or at a fixed
epoch announced in advance for a consensus-bug fix (§4 there).

---

## 9. Security fixes

Vulnerabilities are reported privately through
[GitHub Security Advisories](https://github.com/xcr-org/xcr-core/security/advisories/new), as
[SECURITY.md](SECURITY.md) §5 describes, never in a public issue or pull request. Each of the
four websites names the same channel in `/.well-known/security.txt` (RFC 9116), for example
`https://xcr-credits.org/.well-known/security.txt`.

1. **Acknowledge** within 3 days, and agree a severity with the reporter.
2. **Fix in private.** The fix is written in the advisory's temporary private fork, not on a
   public branch, because a public commit discloses the bug. A maintainer and a consensus
   reviewer review it there; for pre-launch rules-layer or consensus-adjacent bugs, an outside
   reviewer is brought into the advisory as well.
3. **Ship** by the fastest route that fits ([UPGRADES.md](UPGRADES.md) §10): on Mainnet, a Tier
   1 point release for apps and the gateway, or a Tier 2 signed node binary release (including
   quorum-contained payment filters and unanimous `n`-of-`n` `EMERGENCY_PATCH_GRACE_EPOCHS` =
   24-hour emergency patches where applicable; `xcr-protocol` is frozen read-only and
   `Activation::Fixed` is forbidden on Mainnet). Fixed-epoch rule fixes apply only to pre-launch
   or non-Mainnet schedules. The release notes say only that it is a security update.
4. **Merge** the fix to `main` and to every maintained `release/X.Y` branch when the release goes
   out (for a non-Mainnet fixed-epoch fix, after epoch *N*).
5. **Disclose** by publishing the advisory, with credit to the reporter: once most nodes run the
   fix (usually within 14 days), or after epoch *N* for a non-Mainnet fixed-epoch fix. The
   details are never held back for more than 90 days from the report without the reporter's
   agreement.

---

## 10. Switching on branch protection

**Branch protection is off before launch.** Nothing in this section is switched on today: one
maintainer pushes straight to `main` in every repository, there is no code freeze, and CI
reports problems after a push instead of blocking it. These settings are switched on when the
project starts taking outside pull requests, for each versioned repository (for
`xcr-websites`, use only `main`). Names are those used by GitHub in December 2026.

**Organisation (`github.com/xcr-org` → Settings).**
1. Authentication security: require two-factor authentication for everyone.
2. Teams: create `maintainers` and `consensus-reviewers`, then replace `@OctoKeights` in each
   repository's `.github/CODEOWNERS` with `@xcr-org/maintainers`, and in the rules-layer lines of
   `xcr-core` with `@xcr-org/consensus-reviewers`.

**Each repository → Settings → General → Pull Requests.** Allow squash merging and rebase
merging; turn off merge commits. Turn on "Always suggest updating pull request branches" and
"Automatically delete head branches".

**Each repository → Settings → Actions → General.** Fork pull request workflows: "Require
approval for all external contributors".

**Each repository → Settings → Code security.** Turn on private vulnerability reporting and
Dependabot alerts.

**Each repository → Settings → Rules → Rulesets → New branch ruleset.**
- Name `protect-main-and-releases`, enforcement **Active**, bypass list **empty**.
- Targets: include the default branch and the pattern `release/**`.
- Rules: Restrict deletions; Require linear history; Require signed commits; Block force pushes;
  Require a pull request before merging, with 2 required approvals, "Dismiss stale pull request
  approvals when new commits are pushed", "Require review from Code Owners", "Require approval of
  the most recent reviewable push" and "Require conversation resolution before merging";
  Require status checks to pass, with "Require branches to be up to date", listing every check of
  the repository's CI workflow that runs on pull requests (for example in `xcr-core`:
  `Build, Lint & Test (ubuntu-latest)`, `Build, Lint & Test (windows-latest)`,
  `Build, Lint & Test (macos-15)`, `Constant-time timing tests (Linux)`,
  `Differential tests against reference crates (Linux)`,
  `Install and redeploy scripts (Linux)`, and `Dependency audit (cargo-deny)`;
  `Network and attack tests (Linux)` runs only after a push to `main`, so it can't be required).

**Each repository → Settings → Rules → Rulesets → New tag ruleset.**
- Name `protect-release-tags`, enforcement **Active**, bypass list: the `maintainers` team.
- Targets: `protocol-*`, `core-*`, `ui-*`, `desktop-*` and `v*` (whichever the repository uses; legacy `immutable-*` and `client-shared-*` tags remain protected where present).
- Rules: Restrict creations, Restrict updates, Restrict deletions.

**Before switching on "Require signed commits",** each maintainer adds a signing key under their
own GitHub Settings → SSH and GPG keys and sets `git config commit.gpgsign true`. Commits pushed
without a signature are refused from then on.
