<p align="center"><img src="../assets/brand/doc-banner.jpg" alt="Credits (XCR) — shield mark over vertical ∀ cryptographic and mathematical streams" width="100%" /></p>

# Multi-repository release, operations and security runbook

**Applies to:** `core-0.5.7` (December 2026) · **Mainnet launch:** `2027-01-01T00:00:00Z` (`MAINNET_GENESIS_UNIX = 1_798_761_600`)

> [!IMPORTANT]
> **Executive Summary:** Credits ships across a strict downward dependency graph (`xcr-protocol` -> `xcr-core` -> `xcr-console`, `xcr-gateway`, `xcr-ui`, and platform apps) with zero third-party Rust crates in the rules, node, console, and gateway layers. Every release archive is verified by reproducible-build quorum `K(N) = min(3, floor((N + 1) / 2))` and signed under both a classical and a post-quantum release authority; Mainnet freezes `xcr-protocol` permanently read-only at Epoch 0.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/release-and-repro-quorum-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/release-and-repro-quorum-light.svg" />
    <img src="../assets/diagrams/release-and-repro-quorum-dark.svg" alt="Credits (XCR) multi-repository release pipeline, reproducible build quorum, and hybrid signing gates" width="100%" />
  </picture>
</p>

### At a glance: Release sequence & pre-launch gates

| Gate / stage | Current status | Details |
| :--- | :--- | :--- |
| **Launch release (Step 1)** | Ready to cut once pins are set | `xcr-cli` + **Credits Console** (`xcr-console` built from source + prebuilt Linux `x86_64`/`aarch64` `.tar.gz`, Windows `x86_64` `.zip`, macOS `arm64` `.tar.gz`) |
| **Staged client rollout (Steps 2–4)** | Held in repo until prior step is field-tested | Windowed desktop (Linux, then Windows) -> Android -> macOS, iPhone, and iPad together (`ci.yml` tests every platform; release workflows publish only the active step) |
| **Bitcoin genesis checkpoint** | `MAINNET_BTC_GENESIS_CHECKPOINT = None` (fail-closed) | Pin a deeply buried Bitcoin block dated 12–72 h before `2027-01-01T00:00:00Z` (`mainnet_bitcoin_genesis_checkpoint_is_pinned`, §5) |
| **Release authority key** | `OFFICIAL_RELEASE_AUTHORITY_KEY_HEX = ""` (placeholder) | Pin solo `04…` launch key or ceremony `05…` `k`-of-`n` policy in `release_wire/authority.rs` (`official_release_authority_is_pinned`, §1 & §5) |
| **Reproducible-build quorum** | `octokeights` listed (`K(1) = 1` passes solo launch) | `K(N) = min(3, floor((N + 1) / 2))` over `contrib/repro/builders/allowed_signers`, scaling automatically to `3-of-N` at `N >= 5` |

> [!WARNING]
> **Mainnet readiness gates fail closed:** `mainnet_bitcoin_genesis_checkpoint_is_pinned` and `official_release_authority_is_pinned` are marked `#[ignore]` for everyday local runs, and CI executes them on every push. Any non-testnet release tag refuses to package until both pins and `xcr-claims -- report --require-launch` pass (§5).

This runbook covers repository dependencies, non-coordinated vs. coordinated updates, release tagging order, CI invariants, security patch playbooks, and the remaining pre-Mainnet checklist. Release scope, `release/X.Y` branches, practice-network RCs, and private security disclosure live in [GOVERNANCE.md](GOVERNANCE.md).

---

## 1. Multi-repository dependency graph

Credits is split across dedicated repositories. The rules layer, the node and the gateway build without third-party Rust crates, shared interface code is written once, and the iOS and Android bindings are kept apart from each other and from the desktop code:

```text
xcr-org/xcr-protocol  (tag: protocol-X.Y.Z; 14 rules crates, no external crates in Cargo.lock)
 └──► xcr-org/xcr-core  (tag: core-X.Y.Z; 25 crates, no external third-party crates in Cargo.lock)
       ├──► xcr-org/xcr-console        (6 crates; unified 40-FPS terminal wallet, compute/node & server; install.sh / install.ps1)
       ├──► xcr-org/xcr-keys           (air-gapped custodian key utility: crates/xcr-operator-keys, no external crates)
       ├──► xcr-org/xcr-gateway        (pins xcr-protocol & xcr-core; 5 headless HTTP/POS/402/relay crates; no crates.io crates)
       │     ├──► xcr-org/xcr-web-wallet (loopback browser wallet UI & standalone sandbox; no crates.io crates)
       │     └──► xcr-org/xcr-explorer   (keyless public network status & validator snapshotter; no crates.io crates)
       ├──► xcr-org/xcr-evm-swaps      (immutable CreditAtomicSwap.sol & Hardhat test suite)
       ├──► xcr-org/xcr-ui             (pins xcr-protocol & xcr-core; tag: ui-X.Y.Z; xcr-ui, xcr-multichain)
       │     ├──► xcr-org/xcr-desktop  (pins xcr-protocol, xcr-core & xcr-ui; tag: desktop-X.Y.N)
       │     └──► xcr-org/xcr-mobile   (pins xcr-ui; shared xcr-mobile engine plus native android/ and ios/ apps)
       └──► xcr-org/xcr-websites       (checks its CLI, RPC, HTTP and SDK reference against xcr-protocol, xcr-core and xcr-gateway)
```

**How a repository pins another.** Downstream `Cargo.toml` manifests (and `contrib/repro/xcr-immutable.rev` in `xcr-core`, or `contrib/repro/xcr-protocol.rev` and `contrib/repro/xcr-core.rev` in `xcr-console`) pin exact upstream Git commit `rev` hashes (updated across repositories via `scripts/pin-revs.sh` or `scripts/pin-revs.ps1`), alongside release tags (`protocol-X.Y.Z`, `core-X.Y.Z`, `ui-X.Y.Z`). During offline multi-repo development, `scripts/enable-local-patch.sh` (or `.ps1`) points Cargo at sibling checkouts without mutating committed `Cargo.toml` files.

### Release tagging and push order

Follow these steps for a release `X.Y.Z` that crosses repositories.

0. **`xcr-protocol`** (pre-launch only; locked permanently read-only before Mainnet Epoch 0)
   1. Run `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings` and `cargo test --workspace`, confirming `Cargo.lock` contains no `source =` line.
   2. Commit, push `main`, tag `protocol-X.Y.Z`, and run `scripts/pin-revs.sh` in `xcr-core` (updating `Cargo.toml`, `Cargo.lock` and `contrib/repro/xcr-immutable.rev`) and in `xcr-console` (updating `contrib/repro/xcr-protocol.rev` and `contrib/repro/xcr-core.rev`).
1. **`xcr-core`**
   1. Set `[workspace.package] version = "X.Y.Z"` in `Cargo.toml` and add one to `BUILD_NUMBER`.
   2. Confirm that `Cargo.lock` contains no third-party crate (`grep '^source =' Cargo.lock | grep -v 'xcr-org/xcr-protocol'`).
   3. Run `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings` and `cargo test --workspace`. Until the two values above are pinned, expect the two ignored readiness tests to fail.
   4. Commit, push `main`, and push the tag `core-X.Y.Z`. Downstream repositories pin this tag.
   5. To publish CLI binaries, also push a tag that starts with `v`. `.github/workflows/release.yml` runs only on `v*` tags. For any tag that does **not** match the strict canonical testnet regex `^v[0-9]+\.[0-9]+\.[0-9]+-testnet([.-][0-9A-Za-z]+)?$`, it runs the Mainnet readiness tests (`mainnet_bitcoin_genesis_checkpoint_is_pinned` and `official_release_authority_is_pinned`) and `cargo run --locked --offline -q -p xcr-claims -- report --require-launch` as hard gates before packaging. It publishes `credits-<tag>-<platform>.tar.gz`/`.zip` (with `xcr-cli` and docs) to a GitHub Release, each with a `.sha256` file, and the verifier `xcr-release-verify-<platform>` the install scripts use.
   6. On the machine that holds the release keys, run `scripts/publish-node-release.sh [--core|--console] <tag>` to sign and attach `credits-archives.manifest` plus detached `<archive>.hybrid-sig` signatures to the GitHub Release (see *Signed release archives* below).
2. **`xcr-gateway`, `xcr-web-wallet`, `xcr-explorer`, `xcr-keys` and `xcr-ui`** (in parallel, once `core-X.Y.Z` is on GitHub)
   - **`xcr-gateway` (and `xcr-web-wallet`, `xcr-explorer`, `xcr-keys`):** set the version in `Cargo.toml` and update the pinned `xcr-protocol` / `xcr-core` revisions (`scripts/pin-revs.sh`). Run `cargo update`, confirm that `Cargo.lock` contains no `registry+` entry, run the tests, commit and push `main`.
   - **`xcr-ui`:** set the version in `Cargo.toml` and the tags in `crates/xcr-ui/Cargo.toml` and `crates/xcr-multichain/Cargo.toml` to `core-X.Y.Z`. Run `cargo fetch` (not `cargo update`; see §2, item 2), then `cargo clippy --workspace --all-targets --all-features -- -D warnings` and `cargo test --workspace`. Commit, push `main`, and push the tag `ui-X.Y.Z`.
3. **`xcr-desktop` and `xcr-mobile`** (in parallel, once `ui-X.Y.Z` is on GitHub)
   - **`xcr-desktop`:** add one to `BUILD_NUMBER`, set the version in `Cargo.toml`, and set the tags in `crates/xcr-desktop/Cargo.toml` (`core-X.Y.Z` and `ui-X.Y.Z`). Run `cargo fetch`, `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings` and `cargo test --workspace`, then commit and push `main`. Publish the app as described under "Publishing Credits Desktop" below.
   - **`xcr-mobile` (`crates/xcr-mobile`, `android/`, `ios/`):** set the version in `Cargo.toml` and the tags in `crates/*/Cargo.toml` to `ui-X.Y.Z`. Run `cargo fetch`, `cargo clippy --workspace --all-targets -- -D warnings` and `cargo test --workspace`, then commit and push `main`.
4. **`xcr-websites`**
   1. Rebuild the reference blocks in `web/dev/` (`scripts/dev-site.rs`) and, if `.github/docs/*.md` changed, rebuild `web/org/` (`web/org/tools/build.rs`):
      ```bash
      rustc --edition 2024 -O scripts/dev-site.rs -o target/dev-site
      ./target/dev-site build
      ./target/dev-site check
      rustc --edition 2021 -O web/org/tools/build.rs -o target/org-build
      ./target/org-build
      bash scripts/build-sites.sh
      ```
   2. Commit the regenerated HTML and JSON files and push `main`.

### Publishing Credits Desktop (post-launch desktop step)

Until the windowed desktop release step arrives (after the text-app launch), `xcr-desktop` is built from source and has no published binary workflow on `main`. When windowed desktop releases begin, CI builds binaries with no signing key in CI (`scripts/publish-desktop-release.ps1` and `scripts/install-desktop.{sh,ps1}` in `xcr-desktop`):

1. **Tag the build:** Increment `BUILD_NUMBER`, commit, and push `desktop-<major>.<minor>.<BUILD_NUMBER>` (for example `desktop-0.5.204`).
2. **Automated draft staging:** The release workflow verifies tag parity against `Cargo.toml` and `BUILD_NUMBER`, monotonic build-number growth, and a non-placeholder release authority. It builds `--locked` binaries for Windows and Linux (`x86_64`), Authenticode-signs the Windows executable, records build-provenance attestations, and stages an unpublished **draft** release (`SHA256SUMS.txt` + binaries + installers).
3. **Offline authority approval:** The holder of the pinned authentication key runs `scripts/publish-desktop-release.ps1 -ReleaseTag desktop-X.Y.N -Policy <xcrmsig1_...>` to approve the manifest and stop. Three keyholders each approve offline and return one line; re-running with `-AuthorisationKeys` verifies and publishes the release without committing executables to any branch ([KEY_CEREMONY.md](KEY_CEREMONY.md) §7).

> [!NOTE]
> **What each check proves.**
> - **Manifest & signature gate:** `install-desktop.sh` and `install-desktop.ps1` pin the release authority and `xcr-release-verify` SHA-256 from an `xcr-core` release, and install only if `xcr-release-verify --desktop-update --mainnet` accepts `desktop-update.manifest` (valid classical + quantum-safe `04…`/`05…` signatures, matching tag, and matching download SHA-256). There is no fallback to `SHA256SUMS.txt`.
> - **Provenance attestation:** Where `gh` is signed in, installers also verify the `xcr-org/xcr-desktop` release workflow attestation (`XCR_REQUIRE_ATTESTATION=1` / `-RequireAttestation` makes this mandatory).
> - **In-app updater:** An installed app accepts an update only under its compiled-in non-placeholder `update_release_authority` (`updater.rs`); while `OFFICIAL_RELEASE_AUTHORITY_KEY_HEX` is empty, it checks and installs nothing.

### Windows code signing

Release Windows binaries (`xcr-cli.exe` and `xcr-release-verify.exe` in `xcr-core`, `xcr-console.exe` in `xcr-console`, and `xcr-desktop-windows-x86_64.exe` in `xcr-desktop`) are signed with [Azure Artifact Signing](https://learn.microsoft.com/azure/artifact-signing/quickstart) (formerly Trusted Signing) so SmartScreen and antivirus tools show a named publisher.

- **Pipeline placement:** A separate `sign-windows` job signs executables after build and before checksums, attestations, and manifests are generated, logging into Azure via OIDC from the repository's `release-signing` environment (no stored Azure password or key).
- **Trust boundary:** Authenticode identifies the Windows publisher only—it never replaces the release authority's hybrid signature on the manifest.
- **Fail-closed Mainnet rule:** Until signing is configured, testnet tags publish unsigned Windows files with a warning, whereas a Mainnet tag of `xcr-core` fails rather than publish unsigned binaries.

To set up Windows code signing once:

1. **Azure.** Register `Microsoft.CodeSigning` on the subscription, create an Artifact Signing account, note its regional endpoint (`https://<region>.codesigning.azure.net/`), complete public-trust identity validation, and create a **Public Trust** certificate profile.
2. **Entra application.** Create an app registration (e.g. `xcr-release-signing`) with no client secret. Under **Certificates & secrets → Federated credentials**, add one credential per repository (`xcr-core`, `xcr-console`, `xcr-desktop`) for organisation `xcr-org`, scenario *GitHub Actions deploying Azure resources*, entity type *Environment*, environment `release-signing`.
3. **Role.** On the Artifact Signing account (**Access control (IAM)**), grant that application **Artifact Signing Certificate Profile Signer**.
4. **GitHub.** In `xcr-core`, `xcr-console`, and `xcr-desktop`, create environment `release-signing` under **Settings → Environments** restricted to tag rules `v*` (`xcr-core`/`xcr-console`) or `desktop-*` (`xcr-desktop`). Add secrets `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` and variables `ARTIFACT_SIGNING_ENDPOINT`, `ARTIFACT_SIGNING_ACCOUNT`, `ARTIFACT_SIGNING_PROFILE`.

The next release tag signs its Windows files and verifies each signature and timestamp with `Get-AuthenticodeSignature`, failing if either is missing.

### Installing and updating a node by script

- **`scripts/install.sh` (Linux) & `scripts/install.ps1` (Windows):** Install `xcr-cli` from an explicit, immutable release tag in `XCR_VERSION` matching `^v[0-9].*` (mutable refs like `main`, `master`, `HEAD`, or `latest` are refused).
- **`scripts/redeploy-testnet-node.sh`:** Updates a running validator from an explicit `^v[0-9].*` tag in `XCR_RELEASE` (downloading prebuilt `xcr-console` or building from source with `XCR_INSTALL=source`), backs up the data directory owner-only (`umask 077`, dir `0700`, files `0600`), walks node arguments individually to read `--data-dir`, and restarts the node as it was running.
- **No mutable channel lookups:** None of these scripts queries GitHub's `latest` (which skips pre-releases) or reads the mutable `release-channels` branch. Every install resolves `credits-archives.manifest` (and `<archive>.hybrid-sig` for non-testnet archives) directly from the immutable `^v[0-9].*` tag and downloads `xcr-release-verify` from the immutable tag pinned in `VERIFIER_TAG`.

### Signed release archives

Each release attaches `credits-archives.manifest` (`XCR_ARCHIVES_V1`, `crates/xcr-release/src/archive_manifest.rs`) and detached `<archive>.hybrid-sig` files directly to the GitHub Release, naming the tag, channel (`testnet` only for `^v[0-9]+\.[0-9]+\.[0-9]+-testnet([.-][0-9A-Za-z]+)?$`, `mainnet` otherwise), and per-target SHA-256 hashes:
- `--core` (`xcr-org/xcr-core`): `linux-x86_64`, `windows-x86_64` (checked by `scripts/install.sh` and `scripts/install.ps1`).
- `--console` (`xcr-org/xcr-console`): `node-linux-x86_64`, `node-linux-aarch64`, `node-windows-x86_64`, and `node-macos-arm64` (checked by `scripts/redeploy-testnet-node.sh`).

Both the pinned classical authentication key and the quantum-safe release key (solo hybrid launch key `04…` or `k`-of-`n` `HybridMultisig` policy `05…`) must sign the manifest.

- **Reproducible builds:** `xcr-core`'s `release.yml` builds `xcr-cli` and `xcr-release-verify` in `contrib/repro/` (byte-identical Linux archives and pre-Authenticode Windows binaries), and `xcr-console` builds deterministically via `.github/workflows/build.yml` with provenance attestations. Independent builders sign `SHA256SUMS` on `build-attestations`, and `.github/workflows/reproducible.yml` double-builds on every build change and nightly ([REPRODUCIBLE_BUILDS.md](REPRODUCIBLE_BUILDS.md)).
- **Quorum-gated signing:** `scripts/publish-node-release.sh [--core|--console] <tag>` verifies fault-tolerant builder quorum `K(N) = min(3, floor((N + 1) / 2))` over `contrib/repro/builders/allowed_signers` (`1-of-1` at solo launch with `octokeights`, scaling to `3-of-N` at `N >= 5`; dissent halts unless excluded via `--ignore-dissent <builder>`, with a loudly logged `--emergency-single-builder` fallback still requiring one matching local rebuild; `--console` also verifies `build.yml` attestations).
  - *Solo launch key (`04…`):* Omit `--policy` and pass `--wallet <launch-key wallet>` to sign and attach `credits-archives.manifest` and `<archive>.hybrid-sig` directly.
  - *Multi-custodian policy (`05…`):* Run with `--policy <xcrmsig1_…> --wallet <authentication-key wallet>` to sign classically and pause for `k` offline `xcr-cli release-cosign` shares (`xcrmsigshare1_…`), then re-run with `--manifest <file> --authorisation-keys <line,…>` (or `--authorisation-keys-file <file>`) to combine, verify, and publish ([KEY_CEREMONY.md](KEY_CEREMONY.md) §7).
- **Installer verification:** Install scripts fetch `xcr-release-verify` from `VERIFIER_TAG`, verify its pinned SHA-256 (`VERIFIER_SHA256…`), and verify the manifest's signatures (`RELEASE_CLASSICAL_KEY`, `RELEASE_AUTHORITY_KEY`), channel, exact tag, target SHA-256, and (on non-testnet) detached `<archive>.hybrid-sig`. Any mismatch aborts with nothing installed.
- **Placeholder vs. fail-closed Mainnet behavior:**
  - *Before pinning:* Canonical testnet tags (`^v[0-9]+\.[0-9]+\.[0-9]+-testnet([.-][0-9A-Za-z]+)?$`) warn and fall back to `.sha256`. **Mainnet fails closed:** any `mainnet` channel, non-testnet tag, or `--mainnet` / `--network mainnet` node in `redeploy-testnet-node.sh` exits `1` without installing or falling back to source builds (only `XCR_INSTALL=source` builds). Once a key is pinned, there is no fallback on any network.
  - **Mainnet trusts a pinned launch key until keyholders are added.** `--mainnet` refuses the placeholder and requires a pinned `04…` launch key (sunsetting hard after 10 years, `FOUNDER_RELEASE_KEY_SUNSET_EPOCHS`) or `05…` `HybridMultisig` policy. A Mainnet node updater enforces the same `ReleaseAuthority::is_mainnet_ready()` rule (`release_authority_for_network`, `NodeSwarmUpdater::open_refusing`), and rejects `XCR_RELEASE_AUTHORITY` overrides.
- **Script distribution & CI coverage:** Docs always fetch install scripts from an immutable `^v[0-9].*` tag to a local file for inspection rather than piping `main` into a shell. `crates/xcr-release` verifies manifest tampering, authority parity across scripts, and verifier behavior, while CI exercises `scripts/test-install-scripts.sh` and redeploy flows against a live job release.

**Turning it on.** Before Mainnet launch, pin either a solo hybrid launch key (`04...`, paired with the classical key) or a `k`-of-`n` (`n = 2..8`, e.g. 3-of-5) threshold policy (`05...`) produced at an offline key ceremony. [KEY_CEREMONY.md](KEY_CEREMONY.md) is the step-by-step script and checklist; [UPGRADES.md](UPGRADES.md) §11 (*Making the keys*) is the rule. Until then every file below pins the empty placeholder, and every updater and installer refuses Mainnet releases.

*What a 3-of-5 key ceremony produces (or, for solo launch, pin the single `04...` hybrid launch key directly):*

| What | Number and algorithm | Where it goes |
|---|---|---|
| Authentication keys | 2 to 8 (target 5) release wallets (`xcr-cli release-keygen`), one per keyholder. Each holds a `HybridSchnorr25519MlDsa65` key (Curve25519 Schnorr plus ML-DSA-65). Its public key is 66 hex characters starting `04` | Each wallet is passphrase-encrypted (`xcr-cli encrypt-wallet`) on its own labelled USB stick, kept by its keyholder in a different place. No person or place holds a threshold quorum |
| Release key | For solo launch: the single `04...` hybrid launch key (66 hex, sunsetting hard after 10 years). For a multi-custodian ceremony: `HybridMultisig` (`xcr-cli release-policy --threshold <k>`, `k = floor(n/2) + 1`), 66 hex characters starting `05` (at most `MAX_RELEASE_POLICY_THRESHOLD` = 6 signatures) | It goes into `OFFICIAL_RELEASE_AUTHORITY_KEY_HEX`. In a `k`-of-`n` policy, every keyholder gets the `xcrmsig1_` policy text, which they need to sign |
| Pinned authentication key | 1 launch authentication wallet. Its Curve25519 Schnorr key (64 hex characters) authenticates every updated version alongside the quantum-safe release key. An updated version needs both. This key cannot publish an updated version on its own | The key goes into `OFFICIAL_RELEASE_CLASSICAL_PUBKEY_HEX`. The wallet goes on its own stick to the person who holds it, who uses it with `publish-node-release.sh --wallet` and `publish-desktop-release.ps1 -ClassicalWallet` |
| Succession shares | Each wallet split 2 of 3 with `xcr-cli split-backup --threshold 2 --shares 3` (Shamir shares of the wallet's seed, as `xcrshare1_` URIs) | Copied by hand onto share cards and tested with `combine-backup` before the session ends. They are kept offline by three people the keyholder trusts, and each share holder holds shares of one keyholder only |
| Public record | The public keys, the policy text (if `k`-of-`n`), the release key, the pinned authentication key, and their SHA-256 | A separate "public" USB stick. Nothing secret is ever copied to it |

*Where the keys are pinned.* `scripts/pin-release-authority.sh keys <authentication key> <release key> --desktop <xcr-desktop checkout>` writes all of them, and a test fails until they agree:

- `xcr-protocol/crates/messages/xcr-wire-protocol/src/release_wire/authority.rs` (re-exported by `crates/xcr-release/src/release_authority.rs`): `OFFICIAL_RELEASE_CLASSICAL_PUBKEY_HEX` and `OFFICIAL_RELEASE_AUTHORITY_KEY_HEX`. The node and the CLI read them from here, and so does Credits Desktop, through the `core-X.Y.Z` tag it pins.
- `scripts/install.sh` and `scripts/redeploy-testnet-node.sh`: `RELEASE_CLASSICAL_KEY` and `RELEASE_AUTHORITY_KEY`.
- `scripts/install.ps1`: `$ReleaseClassicalKey` and `$ReleaseAuthorityKey`.
- In `xcr-desktop`, `scripts/install-desktop.sh`: `RELEASE_CLASSICAL_KEY` and `RELEASE_AUTHORITY_KEY`.
- In `xcr-desktop`, `scripts/install-desktop.ps1`: `$ReleaseClassicalKey` and `$ReleaseAuthorityKey`.

*Where the verifier's hashes are pinned.* `scripts/pin-release-authority.sh verifier <tag> --desktop <xcr-desktop checkout>` downloads `xcr-release-verify` from that release, checks each file's build-provenance attestation, and writes:

- `scripts/install.sh`: `VERIFIER_TAG` and `VERIFIER_SHA256` (Linux x86-64).
- `scripts/redeploy-testnet-node.sh`: `VERIFIER_TAG`, `VERIFIER_SHA256_X86_64` and `VERIFIER_SHA256_AARCH64`.
- `scripts/install.ps1`: `$VerifierTag` and `$VerifierSha256` (Windows).
- In `xcr-desktop`, `install-desktop.sh`: `VERIFIER_TAG` and `VERIFIER_SHA256`.
- In `xcr-desktop`, `install-desktop.ps1`: `$VerifierTag` and `$VerifierSha256`.

*The order.* The verifier takes its keys from the script that runs it. So any release made since `--desktop-update` and `--mainnet` were added (xcr-core `cadd131`) will do, including the testnet release whose `xcr-cli` the ceremony uses.

1. Before the ceremony, push a testnet release tag of `xcr-core` (`vX.Y.Z-testnet`). Its archive gives the ceremony its `xcr-cli`, and its assets give the verifier.
2. Hold the ceremony ([KEY_CEREMONY.md](KEY_CEREMONY.md)).
3. On a normal computer, run `scripts/pin-release-authority.sh keys …` and then `scripts/pin-release-authority.sh verifier <the tag from step 1> …`. Then run the tests, commits and pushes listed in [KEY_CEREMONY.md](KEY_CEREMONY.md), *After the ceremony*.
4. *(Optional / legacy)* The `release-channels` branch is no longer used by the installers (which verify immutable `^v[0-9].*` release tags directly); creating it is optional for legacy monitoring tools only.
5. Tag `core-X.Y.Z` and a `v` release (and the corresponding `v` release of `xcr-console`). Run `scripts/publish-node-release.sh [--core|--console] <tag>` — either with `--wallet <launch-key wallet>` for a solo launch key, or with `--policy <xcrmsig1_...> --wallet <classical wallet>` followed by custodian `release-cosign` shares for a `k`-of-`n` policy — to attach `credits-archives.manifest` and `<archive>.hybrid-sig` to the release.
6. Move `xcr-desktop` to the new `core-X.Y.Z` and publish it with `publish-desktop-release.ps1 -Policy`.

---

## 2. Repository and CI invariants

1. **No external crates in the rules, node or gateway.**
   - `xcr-protocol/Cargo.lock` must contain no `source =` line, `xcr-core/Cargo.lock` only `xcr-org/xcr-protocol`, and `xcr-gateway/Cargo.lock` no `registry+` entry (its only sources are `xcr-protocol` and `xcr-core`). For `xcr-core`, the CI job `supply-chain` runs `cargo deny check` with `deny.toml`, which refuses any crate from a registry or an unlisted Git repository and any workspace crate not under Apache-2.0. For `xcr-gateway` it is a release step (§1) and can be checked by hand (`rg "registry+" Cargo.lock`).
   - `xcr-protocol`, `xcr-core`, `xcr-console`, and `xcr-keys` all set `unsafe_code = "forbid"` at the workspace level (`[workspace.lints.rust]` in `Cargo.toml`). Six protocol/core/console crates opt out or scope `unsafe` to call OS or SIMD interfaces: `xcr-csprng` in `xcr-protocol` (`BCryptGenRandom` on Windows, `/dev/urandom` on Unix, and the volatile writes that wipe secrets from memory), `xcr-net-socket` in `xcr-core` (`unsafe_code = "deny"` with 3 scoped dual-stack UDP socket setup modules), `xcr-crypto-simd` in `xcr-core` (`unsafe_code = "deny"` with 2 scoped `x86_64` and `aarch64` `core::arch` SIMD intrinsic modules implementing `CryptoBackend`), `xcr-gpu-sys` in `xcr-core` (optional OpenCL via `libOpenCL.so.1` on Linux and `OpenCL.dll` on Windows), `xcr-secrets` in `xcr-core` (`unsafe_code = "deny"` and allowed on one module only, `owner_only::windows_acl`, for owner-only access-control lists on Windows; a test checks that no other file in the crate uses `unsafe`), and `xcr-console-sys` in `xcr-console` (`unsafe_code = "allow"`, Win32 console/process FFI and POSIX `termios`/`poll`/`ioctl`/`kill` behind safe APIs). Mobile platform bindings live in `xcr-mobile` (`ios/` UIKit, Keychain, AVFoundation; `android/` JNI, Keystore, NDK Camera2).
2. **Bundled open-source licence notices (`cargo fetch`, not `cargo update`).**
   - `xcr-mobile` (including `ios/` and `android/`) has `tests/licence_notices.rs` (`bundled_notices_match_*`), which checks `assets/licences.txt` against `Cargo.lock` on every `cargo test`.
   - When moving to a new `core-X.Y.Z` or `ui-X.Y.Z`, run `cargo fetch` so that third-party interface and graphics crates keep their versions. Run `cargo update` only when you mean to update third-party dependencies, and regenerate `assets/licences.txt` in the same change.
3. **Version format test (`xcr-primitives`).**
   - `xcr-protocol/crates/primitives/xcr-primitives/build.rs` (in read-only `xcr-protocol`) embeds the version series (`MAJOR.MINOR`, resolved from `XCR_SEMVER_VERSION` or the downstream workspace `Cargo.toml` via `XCR_CORE_ROOT` so `xcr-protocol` stays untouched after launch), the sequential `BUILD_NUMBER` (from `XCR_BUILD_NUMBER` or `<XCR_CORE_ROOT>/BUILD_NUMBER`), and the seven-character Git hash (for example `0.5.203.2d8bafc`). When `MAJOR.MINOR` changes pre-launch, update `build_number_and_short_git_hash_version_format` in `xcr-protocol/crates/primitives/xcr-primitives/src/tests.rs`.
4. **Developer reference generated from source (`xcr-websites/scripts/dev-site.rs`).** The `xcr-websites` CI checks out `xcr-core`, `xcr-gateway` and `xcr-web-wallet` and fails if a public surface is undocumented:
   - A new `pub mod <name>;` in `crates/xcr-sdk/src/lib.rs` needs an entry in `SDK_MODULES`.
   - A new CLI subcommand or flag in `crates/xcr-cli/src/main.rs` needs an entry in `CLI_DOCS` and, for a flag that takes a value, in `value_hint`.
   - A new JSON-RPC method (`crates/xcr-http-kit/src/jsonrpc.rs` in `xcr-gateway`) or HTTP route (`crates/xcr-web-wallet/src/live_wallet.rs` in `xcr-web-wallet`) needs an entry in `JSONRPC_DOCS` or `HTTP_DOCS`.
   - A new `NodeRpcRequest` or `NodeRpcResponse` variant is picked up automatically, with its tag read from `crates/messages/xcr-wire-protocol/src/rpc/request_table.rs` or `response_table.rs`.
   - Any "<number> crates" in `xcr-websites`'s README, `docs/` or `web/` must equal the number of crates in this workspace, and the `xcr-credits.org` pages generated from these documents (`web/org/tools/build.rs`) must match a rebuild from `main`. So a new crate, or a change to `WHITEPAPER.md`, `CONSENSUS_PONC.md`, `QUANTUM_READINESS.md`, `ZK_COMPLIANCE.md`, `UPGRADES.md`, `SECURITY.md`, `LICENSING.md` or `TRADEMARK.md`, turns `xcr-websites`'s CI red until the site is regenerated.
5. **Layers and pinned formats (`xcr-protocol` and `xcr-core`).** `crates/contracts/xcr-contracts/tests/layers.rs` in `xcr-protocol` fails if a rules crate depends on a lower layer or is unlisted, `crates/xcr-claims/tests/workspace.rs` checks `xcr-core`, and the vector files under `xcr-protocol/crates/*/*/tests/vectors/` and `xcr-core/crates/*/tests/vectors/` pin every wire and storage format ([UPGRADES.md](UPGRADES.md) §10).
6. **Workflows run pinned code with the least rights.** Every GitHub Action in every repository is named by a full commit SHA, with the release it came from in a comment (`uses: actions/checkout@fbc6…09 # v5.1.0`), so a moved tag can't change what runs. To update one, look up the new release's commit (`git ls-remote https://github.com/<owner>/<action> refs/tags/<tag>`, using the `^{}` line for an annotated tag) and change the SHA and the comment together. A workflow's top-level `permissions` is `contents: read`; only the jobs that publish a release ask for `contents: write`. CodeQL scans each repository's Rust and workflow files. For Rust, `build-mode: none` is the only mode CodeQL supports; it still compiles and runs build scripts and expands macros through rust-analyzer.

---

## 3. Update tiers (what can ship without a network upgrade)

**Mainnet never resets after it launches, and its consensus protocol rules freeze permanently at Epoch 0.** Under the **Frozen Mainnet Protocol Invariant**, `xcr-protocol` locks read-only before Mainnet launch and `Activation::Fixed` (as well as any Mainnet `RuleSchedule` mutation or `PauseModule`) is forbidden on Mainnet (`check_frozen_mainnet_constitution_report` / `check_frozen_mainnet_release`). Post-launch Mainnet updates are strictly **Tier 1** or **Tier 2**; Tier 3 applies only to pre-launch development or non-Mainnet test schedules:

| Tier | Scope | Coordination required |
| :--- | :--- | :--- |
| **Tier 1: screens and a person's own tools** | `xcr-websites`, `xcr-ui`, `xcr-mobile` (`android/`, `ios/`), `xcr-gateway`, `xcr-web-wallet`, `xcr-explorer`, `xcr-evm-swaps`, `xcr-desktop`, `xcr-console` (TUI views and wallet tools), `xcr-keys`, and the CLI, wallet, and SDK when a node computes the same things | **None.** No release keys. Ship at any time. No node restarts and no effect on the protocol. |
| **Tier 2: a new node binary that does not change consensus** | `xcr-core` / `xcr-console` changes outside consensus (P2P and RPC denial-of-service guards, sync checks, performance, added client RPC tags, post-launch operational pins) | **The release authority (in Phase 1), the shadow run, and the 85% compute vote when required** ([UPGRADES.md](UPGRADES.md) §10 and §11; keyholder-free in Phase 2). No epoch change. Nodes are updated in place and keep their data directory. |
| **Tier 3: consensus and wire rule additions *(non-Mainnet / pre-launch only)*** | `xcr-protocol` and `xcr-core` seal-ordering changes affecting `state_merkle_root()`, PoNC share rules, what a contract operation does, ZK or STARK verifiers, or the meaning of a WAL record | **Forbidden on Mainnet after Epoch 0** (frozen `xcr-protocol`, no `Activation::Fixed` or `RuleSchedule` mutations). On non-Mainnet schedules, gated by epoch in `RuleSchedule`: 85% compute signalling over 30 days + 30 days grace for features, or a fixed epoch for consensus bug fixes. New tags only ([UPGRADES.md](UPGRADES.md)). |

---

## 4. Security playbook (between wider upgrades)

1. **Client, wallet or gateway vulnerability.**
   - Patch the affected repository (`xcr-desktop`, `xcr-ui`, `xcr-mobile`, `xcr-gateway`, or the `xcr-sdk` crate in `xcr-core`) and publish it. No release keys. A desktop build is there for people to install. It is not a node release.
2. **Node denial-of-service, P2P, memory or RPC vulnerability (Tier 2).**
   1. Build `xcr-console` for each platform.
   2. Sign an `XCR_NODE_RELEASE_V1` manifest with `xcr-cli node-release-sign`.
   3. Hand the chunks to a node on the same machine with `xcr-cli node-release-seed --admin-cookie <dir>/admin.cookie`.
   - Nodes in `--auto-update=canary` mode (the default for `xcr-console peer`) fetch `32 KiB` chunks from each other, verify each chunk's Merkle proof, run `<staged_bin> --self-check` in a separate process, and install in waves (1%, then 9%, then the remaining 90%). If the new build fails to start twice before it reaches its normal running loop, the next start restores `xcr-console.prev` (`update_boot_guard.txt` keeps the count).
   - This path works only once the release key is pinned (§5). Until then, update nodes with the scripts in §1.
   - **Phase 1 (`ReleaseAuthorityPhase::Keyholders`):** Keys sign the release ([UPGRADES.md](UPGRADES.md) §11). While the compute window is too small or concentrated, keys plus the shadow run suffice and compute cannot veto. Once the window is full (no author above 15%, at least 7 authors to reach half compute), a node installs only after 85% signal for one rebuilt source and grace passes (30 days normally, or `EMERGENCY_PATCH_GRACE_EPOCHS = 1_440` — 24 hours — for a unanimous `n`-of-`n`, `n >= 2`, emergency patch).
   - **Phase 2 (`ReleaseAuthorityPhase::Network`):** Once ledger handover (`CLAIM-REL-02`) or 5 years of custodian inactivity (`CUSTODIAN_INACTIVITY_SUNSET_EPOCHS = 2,628,000` epochs) triggers permanent keyholder-free Phase 2, keyholders retire permanently and installs require a full broad compute window with >= 85% reproducible-build signalling plus grace and a passing shadow run.
   - **Seeding & signalling:** Seeding hands the release to a node (even on the old binary) so peers propagate it—nodes never look releases up externally. Each signalling miner rebuilds from published source, signs a build signal (`xcr-cli node-release-signal --data-dir <node folder> --manifest <file> --source-tree-root <hex> --toolchain-digest <hex> --out <signal>`), and seeds it locally (`xcr-cli node-release-seed --manifest <signal>`).
3. **Payments contained by the quorum.**
   - A validator checks a payment before it votes (`validate_fast_transfer_state`, `check_fast_transfer_signature`), and a payment needs votes from more than two thirds of the committee's weight. A patch that makes validators refuse a malformed payment therefore stops such payments from becoming final once members holding more than one third of the weight run it, while the other nodes are still updating.
   - This does not cover contract operations. Every node runs the operations a seal lists ([CONSENSUS_PONC.md](CONSENSUS_PONC.md) §4.2.1), so a fix that changes what an operation does is a consensus change (see item 4).
4. **Bug that splits consensus or creates coins.**
   - Under the **Frozen Mainnet Protocol Invariant**, `xcr-protocol` is locked permanently read-only after Mainnet Epoch 0 and `Activation::Fixed` is forbidden on Mainnet (`check_frozen_mainnet_constitution_report` / `check_frozen_mainnet_release`). Post-launch Mainnet vulnerabilities are remediated via Tier 1/Tier 2 releases (and quorum-contained validation or unanimous `n`-of-`n` `EMERGENCY_PATCH_GRACE_EPOCHS` = 24-hour Tier 2 node patches where applicable). On non-Mainnet test schedules only, a consensus-bug fix may add the smallest rule repair to `RuleSchedule` at a fixed epoch *N* ([UPGRADES.md](UPGRADES.md) §4), set `required_by_epoch = N` in the manifests, and disclose exploit details after epoch *N*. History is never rewritten.
5. **An account key is exposed (a user's, a node operator's reward wallet, a gateway's shop wallet, or a release signer's wallet).**
   - **Key rotation is active from Mainnet genesis.** An address starts as the hash of the key it was opened with, and Mainnet enables rotating to a new spend key (or a pre-registered hash-based escape key) from genesis under `KeyRotationRules::DEPLOYMENT` ([KEY_ROTATION_PLAN.md](KEY_ROTATION_PLAN.md)). On networks where rotation is disabled—or if an attacker already holds the active spend key with no escape key registered—rotate immediately or move the funds to a new wallet before the other holder does.
   - Move at once. Pay the Account balance to the new wallet's private address. Queue a Safety Vault withdrawal for the rest, and watch it through the 24-hour wait: the key's other holder can queue and cancel withdrawals too. Then point the node's reward address, the gateway's wallet (`xcr-gateway --wallet`), handles and published payment codes at the new wallet. For a release signer, replace the key in the signing policy ([UPGRADES.md](UPGRADES.md) §11); that part does not depend on account key rotation.
   - **What the move leaks, and how to reduce it.** The old Account emptying and the Vault withdrawal are public, and their timing tells observers that the key was probably exposed. A public payment also links the old and new addresses and shows the amount. Use private payments only. Do not move several wallets in the same epoch. Let the funds sit before spending them from a public Account, and in amounts that differ from the old balance. Do not re-register the same `@handle` unless the link does not matter. Users get the same advice in [GETTING_STARTED.md](GETTING_STARTED.md) §6.

---

## 5. Local operator administration and pre-Mainnet checklist

### Authenticated loopback IPC (`admin.cookie`)

A running `xcr-console` node keeps a 256-bit random token in `<data_dir>/admin.cookie` (`crates/xcr-secrets/src/admin_cookie.rs`). It creates the file at first start and replaces it if other users could read it. `ShutdownDaemon`, `UnlockMainnetGenesis`, `UnlockGenesisWithHeaders` and `SeedNodeReleaseChunk` are accepted only from `127.0.0.1` or `::1` and only inside `NodeRpcRequest::WithAdminToken` (tag 193) with that token.

The file is created owner-only: mode `0600` on Linux and macOS, a protected access-control list for the current user and `SYSTEM` on Windows. A cookie that is not owner-only, is a link or belongs to another user is never read; the node replaces it. The CLI never sends a cookie to a node on another port than the one in the `bound_port.txt` beside it ([SECURITY.md](SECURITY.md) §2).

```bash
# Same OS user on the host (finds the per-user runtime cookie, or .xcr-data/admin.cookie when
# .xcr-data/bound_port.txt names port 9500):
xcr-cli shutdown --node 127.0.0.1:9500

# A service account or a systemd data directory:
xcr-cli shutdown --node 127.0.0.1:9500 --admin-cookie /var/lib/xcr/admin.cookie

# Hand a Mainnet standby node the Bitcoin genesis header chain yourself. Only needed when the node
# cannot reach Bitcoin peers on :8333 (see "Mainnet genesis unlock" below):
xcr-cli unlock-genesis-headers --node 127.0.0.1:9500 --headers-file genesis_headers.hex --admin-cookie /var/lib/xcr/admin.cookie
```

### The Mainnet genesis time

The canonical Mainnet launch is **1 January 2027 at 00:00 UTC** (`MAINNET_GENESIS_UNIX = 1_798_761_600`, `MAINNET_GENESIS_ISO8601 = "2027-01-01T00:00:00Z"`), locked in `xcr-protocol/crates/consensus/xcr-consensus/src/genesis_beacon.rs` with chain ID `xcr-mainnet-2027`. `MAINNET_BTC_GENESIS_CHECKPOINT` starts as `None` (fail-closed) and must be pinned 12–72 hours before launch before tagging the final launch release and locking `xcr-protocol` read-only.

The genesis time and the Bitcoin checkpoint must be set **in the same release**. The checkpoint has to be dated 12 to 72 hours before the genesis time, and the test `mainnet_bitcoin_genesis_checkpoint_is_pinned` checks the two against each other. Below, *G* means the genesis time in the release an operator runs.

### Mainnet genesis unlock (Bitcoin header chain)

Mainnet's Epoch 0 seed is the hash of the first Bitcoin block dated at or after *G*. Every node has to pick the same block, so a node accepts only one kind of proof ([CONSENSUS_PONC.md](CONSENSUS_PONC.md) §5, `crates/consensus/xcr-consensus/src/btc_genesis.rs`):

- every 80-byte Bitcoin header after the **checkpoint pinned in the release**, in order and without gaps;
- each header at exactly the difficulty Bitcoin requires at its height;
- reaching at least **six blocks past** the lowest-height block dated at or after *G*.

A proof holds 7 to 1,024 headers (`MAX_GENESIS_CHAIN_HEADERS = 1_024`, at most 81,920 bytes). The earlier two-header proof (`--headers <320 hex>`, `--parent-header`, `--child-header`) and the block-hash beacon (`--genesis-beacon`, `xcr-cli unlock-genesis`) no longer unlock anything.

**What happens without operator action.** From *G* a standby node asks public Bitcoin peers (`:8333`) for the headers after the checkpoint. About an hour later, when the first block dated at or after *G* has six blocks on top of it, the node verifies the chain, starts Epoch 0, saves the proof as `<data_dir>/genesis_headers.bin` and sends it to its peers. Nodes still in standby also ask their peers for it. Most operators do nothing.

**Launch-day steps for an operator.**

1. Before *G*, install the launch release and run `xcr-console genesis-status`. It must print `Bitcoin Checkpoint : height <N> (<hash>)`. If it prints `NOT PINNED`, the build cannot unlock Mainnet.
2. Keep the node's clock right (NTP). A node refuses headers dated more than two hours ahead of its own clock, and refuses every proof before *G*.
3. After *G*, wait about an hour. When the proof verifies, the node logs `[GENESIS] Mainnet Epoch 0 unlocked: ...` with the Bitcoin block and the seed, writes `<data_dir>/genesis_headers.bin`, and `xcr-cli status` starts showing epochs. Every node logs the same block hash and seed.
4. Only if the node has no route to Bitcoin peers and no peer that has unlocked: build the header file on any machine with a Bitcoin full node and submit it.

   ```bash
   CHECKPOINT=<height printed by xcr-console genesis-status>
   TIP=$(bitcoin-cli getblockcount)        # must be at least 6 above the first block dated at or after G
   LAST=$(( TIP < CHECKPOINT + 1024 ? TIP : CHECKPOINT + 1024 ))   # a proof holds at most 1,024 headers (81,920 bytes)
   : > genesis_headers.hex
   for H in $(seq $((CHECKPOINT + 1)) $LAST); do
     bitcoin-cli getblockheader "$(bitcoin-cli getblockhash $H)" false >> genesis_headers.hex
   done
   xcr-cli unlock-genesis-headers --node 127.0.0.1:9500 --headers-file genesis_headers.hex
   ```

   The file may also be a copy of another node's `genesis_headers.bin`. `scripts/mainnet-genesis-watcher.py` does the same from a public block explorer API (`XCR_BTC_CHECKPOINT_HEIGHT=<N>`). In every case the node checks the whole chain itself; the source of the headers is not trusted. `xcr-cli` exits `0` only when the node reports Epoch 0 unlocked from that chain, and `3` when the node refuses it, printing the reason.

A node that has started Epoch 0 never changes its seed: a later proof is checked and reported, nothing more.

### Pinning the Bitcoin genesis checkpoint (launch release)

`MAINNET_BTC_GENESIS_CHECKPOINT` in `xcr-protocol/crates/consensus/xcr-consensus/src/btc_genesis.rs` fails closed when `None` (nobody can unlock Mainnet and `mainnet_bitcoin_genesis_checkpoint_is_pinned` fails; no flag, file or environment variable stands in for it). Before cutting the final Mainnet launch release and locking `xcr-protocol` read-only, operators pin `MAINNET_BTC_GENESIS_CHECKPOINT` to a real deeply buried Bitcoin block dated 12–72 hours before `2027-01-01T00:00:00Z` (`MAINNET_GENESIS_UNIX = 1_798_761_600`).

That test and `official_release_authority_is_pinned` are Mainnet readiness gates, marked `#[ignore]` so everyday `cargo test` stays meaningful. CI runs them on every push and shows a "Not ready for Mainnet" warning while they fail. `release.yml` runs them with `--ignored` — plus `cargo run --locked --offline -q -p xcr-claims -- report --require-launch` — before packaging any release whose tag does not match the strict canonical testnet regex `^v[0-9]+\.[0-9]+\.[0-9]+-testnet([.-][0-9A-Za-z]+)?$`, so a Mainnet release cannot be published until both pins and every launch-required claim pass. Run them yourself with:

```bash
cargo test -p xcr-consensus -p xcr-release --lib -- --ignored --exact \
  btc_genesis::tests::mainnet_bitcoin_genesis_checkpoint_is_pinned \
  release_authority::tests::official_release_authority_is_pinned
```

Pin the checkpoint in the release that sets the genesis time, one to two days before *G*. Choose a block that is:

- on Bitcoin's main chain and **at least 100 blocks deep** when the release is cut;
- dated **24 to 48 hours before** *G* (the test accepts 12 to 72 hours).

On a fully synced Bitcoin node:

```bash
HEIGHT=$(( $(bitcoin-cli getblockcount) - 100 ))
HASH=$(bitcoin-cli getblockhash $HEIGHT)
bitcoin-cli getblockheader $HASH false          # 1. the 160-character header
bitcoin-cli getblockheader $HASH                # check "height", "time", "confirmations"
START=$(( HEIGHT - HEIGHT % 2016 ))             # first block of the checkpoint's difficulty period
bitcoin-cli getblockheader "$(bitcoin-cli getblockhash $START)" | grep '"time"'   # 2. period start time
```

Then set the constant:

```rust
pub const MAINNET_BTC_GENESIS_CHECKPOINT: Option<BitcoinCheckpoint> =
    Some(BitcoinCheckpoint::from_header_hex(
        HEIGHT,                // the height
        "<160 hex characters>", // output 1
        PERIOD_START_TIME,     // output 2, the "time" number
    ));
```

The period start time is needed because Bitcoin changes its difficulty every 2,016 blocks from the time the last 2,016 took. If the proof runs past such a change, the node recomputes the new difficulty from this value and refuses any header that carries another.

Before tagging:

- [ ] `MAINNET_GENESIS_UNIX` and `MAINNET_GENESIS_ISO8601` hold the launch moment, in this same release.
- [ ] Repeat the commands on a second, independent Bitcoin node and compare with two block explorers.
- [ ] `cargo test --offline -p xcr-consensus btc_genesis` passes, including `mainnet_bitcoin_genesis_checkpoint_is_pinned`. It checks the header's own proof of work, so a mistyped header fails.
- [ ] `xcr-console genesis-status` prints the height and hash you chose.
- [ ] Ship the release to every node. A node on an earlier build stays in standby.

A wrong height or period start time cannot make nodes accept a wrong block: at worst every node refuses the real chain and stays in standby until a corrected release is installed.

**After launch.** Six confirmations make a second answer cost seven Bitcoin blocks of work, which is enough on launch day when the whole network unlocks within the hour. A node that joins much later has nothing to compare against if someone hands it a branch mined privately afterwards. Because `xcr-protocol` is locked permanently read-only before Mainnet launch, the post-launch crossing fast-skip hint lives exclusively in `xcr-core` (never mutating `xcr-protocol`) and is passed to `xcr_consensus::btc_genesis::verify_mainnet_genesis_chain_with_crossing(..., Some(crossing_hash))` using the block hash logged on the `[GENESIS]` line. From that `xcr-core` release on, a proof is accepted only if it selects that crossing block, while `xcr-protocol` stays untouched.

### Steps that remain before Mainnet can launch

- [ ] **Release authority key (`xcr-protocol/crates/messages/xcr-wire-protocol/src/release_wire/authority.rs`, re-exported by `crates/xcr-release/src/release_authority.rs`).** Decide whether Mainnet launches under a single pinned hybrid launch key (`04...`, sunsetting after 10 years, before adding custodians) or directly under a `k`-of-`n` policy (`05...`, e.g. 3-of-5) produced at an offline key ceremony ([KEY_CEREMONY.md](KEY_CEREMONY.md); [UPGRADES.md](UPGRADES.md) §11). Today `OFFICIAL_RELEASE_AUTHORITY_KEY_HEX` is empty (placeholder), so Mainnet updaters and installers refuse every release and `official_release_authority_is_pinned` fails until a real authority is pinned.
  1. Pin the chosen launch key or ceremony policy as described in §1, *Turning it on*.
  2. Approve each updated version as in [KEY_CEREMONY.md](KEY_CEREMONY.md) §7 (`octokeights` is registered in `contrib/repro/builders/allowed_signers` so solo launch works at `K(1) = 1`; quorum scales automatically via `K(N) = min(3, floor((N + 1) / 2))` as independent builders join).
- [ ] **Bitcoin genesis checkpoint (`xcr-protocol/crates/consensus/xcr-consensus/src/btc_genesis.rs`).** Pin `MAINNET_BTC_GENESIS_CHECKPOINT` to a deeply buried Bitcoin block dated 12–72 hours before `2027-01-01T00:00:00Z` (`MAINNET_GENESIS_UNIX = 1_798_761_600`) before locking `xcr-protocol` read-only and tagging the launch release.
- [ ] **Peer discovery and optional seed nodes (`xcr-p2p` / `--seed` / `XCR_SEED_PEERS`).** Verify serverless peer discovery over LAN UDP broadcast, the dual-stack BEP-5/BEP-32 sharded Mainline DHT (`dht_routers.bin`), Kademlia DHT, `peers.txt`, and `anchors.txt` (zero hardcoded seed-node IPs or DNS hostnames exist in `xcr-protocol` or `xcr-core`), and verify any operator-run standby nodes (`scripts/redeploy-testnet-node.sh` with optional `--seed <host:port>` / `XCR_SEED_PEERS`, default UDP port `9501` for both `TestnetBeta` and `Mainnet`, with automatic `TestnetBeta -> Mainnet` cutover at `MAINNET_GENESIS_UNIX` and `--stay-on-testnet` opt-out) under multi-region traffic before launch.
- [ ] **Windows code signing.** Set up Azure Artifact Signing as described under *Windows code signing* (§1) in `xcr-core`, `xcr-console`, and `xcr-desktop`. Mainnet tags refuse to publish unsigned Windows binaries. macOS (Developer ID, notarised), iOS and Android signing follow when those apps ship.
- [ ] **Websites (`xcr-websites`).** Confirm that `xcr-credits.{com,org,dev,net}` publish, either through Cloudflare Workers Builds or with the `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` repository secrets.
