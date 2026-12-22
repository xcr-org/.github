<p align="center">
  <img src="https://raw.githubusercontent.com/xcr-org/.github/main/assets/brand/doc-banner.jpg" alt="Credits (XCR) — shield mark over vertical ∀ cryptographic and mathematical streams" width="100%" />
</p>

<h1 align="center">
  <img src="https://raw.githubusercontent.com/xcr-org/.github/main/assets/brand/credits-mark.svg" width="30" height="30" align="top" alt="Credits crest" />
  Credits (<code>XCR</code> · <code>∀</code>)
</h1>

<p align="center">
  <strong>Fast, private, quantum-safe electronic cash—earned by ordinary computers, with zero premine.</strong>
</p>

<p align="center">
  <a href="https://xcr-credits.com"><strong>xcr-credits.com</strong></a> ·
  <a href="https://xcr-credits.org"><strong>xcr-credits.org</strong></a> ·
  <a href="https://xcr-credits.dev"><strong>xcr-credits.dev</strong></a> ·
  <a href="https://xcr-credits.net"><strong>xcr-credits.net</strong></a>
</p>

<p align="center">
  <a href="https://xcr-credits.dev/maps/">Codebase Maps</a> ·
  <a href="https://xcr-credits.dev/rustdoc/">Rustdoc API</a> ·
  <a href="https://github.com/xcr-org/.github/blob/main/docs/GETTING_STARTED.md">Getting Started</a> ·
  <a href="https://github.com/xcr-org/.github/blob/main/docs/WHITEPAPER.md">Whitepaper</a> ·
  <a href="https://github.com/xcr-org/.github/blob/main/docs/SECURITY.md">Security</a>
</p>

---

## Why Credits?

Most digital currencies force a compromise: fast networks rely on central coordinators or freeze keys, private coins struggle with regulatory acceptance, and legacy blockchains remain vulnerable to quantum computers and mining-pool centralisation. **Credits (`XCR`)** is engineered from the ground up in zero-dependency Rust to address all four:

* **1-RTT Fast Settlement & Sub-Cent Fees:** Single-owner payments target **~150–250 ms** wide-area finality in one network round trip (localhost multi-node benchmarks measure **15–50 ms** median) with no public mempool to front-run, plus **3 free transfers every day** per funded Account.
* **Day-1 Stealth Privacy & Shielded Pool:** Post-quantum stealth addresses (`ML-KEM-768` + `X25519`), the STARK-powered shielded pool (`shielded_pool_deposits`, `fast_pool_spends`, `recursive_zk_fold_enabled`), and zero-knowledge **Proofs of Innocence** all ship **enabled at Mainnet Epoch 0** alongside key rotation, elastic fee rooms, and certified BFT-DAG ordering.
* **Fair Launch for Ordinary Hardware:** Zero premine, zero venture allocation, and zero token sale. Laptops and desktops earn XCR directly every 60 seconds via memory-hard CPU compute—no mining pools required. Target Mainnet launch: **1 January 2027 at 00:00 UTC** (`xcr-mainnet-2027`, subject to pre-launch readiness gates below).
* **Post-Quantum from Genesis:** Accounts, validator votes, multisig, stealth addresses, and P2P sessions combine classical primitives with NIST-standardised post-quantum cryptography (`ML-DSA-65` and `ML-KEM-768`).
* **Auditable Zero-Dependency Core:** All **14** rules crates in `xcr-protocol`, **18** runtime/wallet/CLI crates in `xcr-core`, **6** terminal crates in `xcr-console`, **5** gateway crates in `xcr-gateway`, plus `xcr-keys`, `xcr-explorer`, and `xcr-web-wallet` compile with **zero third-party Rust crates** and permissive `Apache-2.0` licensing. (Windowed GUI and mobile apps—`xcr-desktop`, `xcr-ui`, and `xcr-mobile`—use OS/UI crates such as `egui`, `wgpu`, `winit`, and `rqrr`.)

> **Pre-launch & Audit Disclosure:** No independent third-party security audit has yet been completed ([`docs/SECURITY.md` §4](https://github.com/xcr-org/.github/blob/main/docs/SECURITY.md#4-verifying-the-code)). Before a canonical Mainnet launch release can be published, two hard pre-launch pins remain: pinning `OFFICIAL_RELEASE_AUTHORITY_KEY_HEX` (currently empty `""`, accepting either a solo pinned hybrid launch key `04...` or a `k`-of-`n` policy `05...`) and pinning `MAINNET_BTC_GENESIS_CHECKPOINT` 12–72 hours before launch (`MAINNET_GENESIS_UNIX = 1_798_761_600` / `2027-01-01T00:00:00Z` is already locked in compiled source). Reproducible-builder signing uses the fault-tolerant quorum `K(N) = min(3, floor((N + 1) / 2))`, scaling automatically from `1-of-1` at solo launch (`octokeights`) to `3-of-N` at `N >= 5` as independent builders join ([`docs/RELEASE_AND_OPERATIONS.md` §5](https://github.com/xcr-org/.github/blob/main/docs/RELEASE_AND_OPERATIONS.md#steps-that-remain-before-mainnet-can-launch)).

---

## Start Here (Day-1 Launch Path)

At launch, Credits publishes **Credits Console** (`xcr-console`, built from source alongside prebuilt archives for Linux `x86_64`/`aarch64`, Windows `x86_64`, and macOS `arm64`) and **`xcr-cli`**. Windowed **Credits Desktop** and **Credits Mobile** follow in subsequent staged releases.

| What do you want to do? | Where to go |
| :--- | :--- |
| **Use a wallet, earn XCR & run a node (Day 1)** | Build [**Credits Console (`xcr-console`)**](https://github.com/xcr-org/xcr-console) from source (`install.sh` / `install.ps1`) or follow the [**Getting Started Guide**](https://github.com/xcr-org/.github/blob/main/docs/GETTING_STARTED.md) |
| **Use the CLI wallet & operator tools** | Build or install `xcr-cli` from [**`xcr-core`**](https://github.com/xcr-org/xcr-core) (note: `xcr-node` inside `xcr-core` is a library linked by `xcr-console`, not a standalone binary) |
| **Watch the live practice network** | View real-time epochs, validators, and throughput on [**xcr-credits.net**](https://xcr-credits.net) |
| **Accept XCR as a merchant or paid API** | Deploy the self-hosted POS, HTTP-402 reverse proxy & JSON-RPC gateway in [**`xcr-gateway`**](https://github.com/xcr-org/xcr-gateway) |
| **Explore the codebase & API** | Browse the interactive [**Codebase Maps**](https://xcr-credits.dev/maps/), full-codebase [**Rustdoc API**](https://xcr-credits.dev/rustdoc/), and [**Developer Portal**](https://xcr-credits.dev) |
| **Audit the protocol & maths** | Read the [**Whitepaper**](https://github.com/xcr-org/.github/blob/main/docs/WHITEPAPER.md), [**Formal Specification**](https://github.com/xcr-org/.github/blob/main/docs/FORMAL_SPECIFICATION.md), [**Claims Ledger**](https://github.com/xcr-org/.github/blob/main/docs/CLAIMS.md), and [**Security Guide**](https://github.com/xcr-org/.github/blob/main/docs/SECURITY.md) |

---

## Repository Architecture

Credits is maintained across **12 active repositories** (plus this `.github` repository holding the canonical protocol documentation in [`docs/`](https://github.com/xcr-org/.github/tree/main/docs)), with cryptographic release signing and reproducible builds.

| Repository | Role | Third-Party Rust Crates | Status |
| :--- | :--- | :---: | :--- |
| **[`xcr-protocol`](https://github.com/xcr-org/xcr-protocol)** | 14 deterministic protocol-rules crates (crypto, PoNC, STARKs, consensus, kernel, state, contracts, wire codecs) | **Zero** | **Testnet Beta** |
| **[`xcr-core`](https://github.com/xcr-org/xcr-core)** | 18 runtime crates (`xcr-node` library, P2P, WAL, self-updater, release verifier, SDK, wallet, `xcr-cli`, test/sim suites) | **Zero** | **Testnet Beta** |
| **[`xcr-console`](https://github.com/xcr-org/xcr-console)** | 6 crates: Day-1 unified 40-FPS terminal Wallet, Compute/Node runner & headless server (`xcr-console`) | **Zero** | **Day-1 Launch App** |
| **[`xcr-keys`](https://github.com/xcr-org/xcr-keys)** | Air-gapped phrase-derived operator & key-custodian utility (`xcr-operator-keys` / `xcr-keys`) | **Zero** | **Active** |
| **[`xcr-gateway`](https://github.com/xcr-org/xcr-gateway)** | 5 crates: self-hosted merchant HTTP/JSON-RPC POS, HTTP-402 reverse proxy & transaction broadcaster | **Zero** | **Testnet Beta** |
| **[`xcr-explorer`](https://github.com/xcr-org/xcr-explorer)** | Keyless read-only public network status & validator snapshotter | **Zero** | **Testnet Beta** |
| **[`xcr-web-wallet`](https://github.com/xcr-org/xcr-web-wallet)** | Loopback-only browser wallet UI & standalone sandbox | **Zero** | **Testnet Beta** |
| **[`xcr-evm-swaps`](https://github.com/xcr-org/xcr-evm-swaps)** | Immutable Solidity `CreditAtomicSwap.sol` contract & Hardhat test suite *(Mainnet offers gated pending audit)* | N/A *(Solidity)* | **Testnet Beta** |
| **[`xcr-ui`](https://github.com/xcr-org/xcr-ui)** | Shared `#![forbid(unsafe_code)]` `egui` design system (`xcr-ui`) and multi-chain wallet library (`xcr-multichain`) | UI/crypto crates | **Active** |
| **[`xcr-mobile`](https://github.com/xcr-org/xcr-mobile)** | Unified mobile wallet engine (`xcr-mobile`) with native `android/` and `ios/` apps *(consolidating retired `xcr-android` / `xcr-ios`)* | UI/OS crates | *Post-Desktop* |
| **[`xcr-desktop`](https://github.com/xcr-org/xcr-desktop)** | Native windowed desktop wallet, Safety Vault, DEX client & node runner (Linux & Windows; macOS later) | UI/GPU crates | *Post-Console* |
| **[`xcr-websites`](https://github.com/xcr-org/xcr-websites)** | Official static websites (`xcr-credits.{com,org,dev,net}`), brand assets & source-generated developer reference | None *(static/build tools)* | **Live** |

---

## Official Web Domains

* **[xcr-credits.com](https://xcr-credits.com)** — Main overview, wallets, and everyday user onboarding
* **[xcr-credits.org](https://xcr-credits.org)** — Governance, open-source stewardship, and monetary sustainability
* **[xcr-credits.dev](https://xcr-credits.dev)** — Developer documentation, SDK/RPC/CLI reference, [interactive codebase maps](https://xcr-credits.dev/maps/), and [full Rustdoc API](https://xcr-credits.dev/rustdoc/)
* **[xcr-credits.net](https://xcr-credits.net)** — Live network explorer, epoch monitor, and practice-network telemetry

---

## Security & Licensing

* **Vulnerability Disclosure:** Never post security bugs in public issues. Report vulnerabilities privately via [**GitHub Security Advisories**](https://github.com/xcr-org/xcr-core/security/advisories/new) (see [`SECURITY.md`](https://github.com/xcr-org/.github/blob/main/SECURITY.md) and [`docs/SECURITY.md`](https://github.com/xcr-org/.github/blob/main/docs/SECURITY.md)).
* **Open-Source Licence:** All source code is licensed under [**Apache-2.0**](https://github.com/xcr-org/xcr-core/blob/main/LICENSING.md) (including an explicit patent grant and zero CLA hurdles). Use of the **Credits**, **XCR**, and **`∀`** marks is governed by the [**Trademark Policy**](https://github.com/xcr-org/xcr-core/blob/main/TRADEMARK.md).
