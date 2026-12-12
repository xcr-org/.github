<p align="center">
  <img src="https://raw.githubusercontent.com/xcr-org/xcr-core/main/assets/brand/doc-banner.jpg" alt="Credits (XCR) — shield mark over vertical ∀ cryptographic and mathematical streams" width="100%" />
</p>

<h1 align="center">
  <img src="https://raw.githubusercontent.com/xcr-org/xcr-core/main/assets/brand/credits-mark.svg" width="30" height="30" align="top" alt="Credits crest" />
  Credits (<code>XCR</code> · <code>∀</code>)
</h1>

<p align="center">
  <strong>Instant, private, quantum-safe electronic cash—earned by ordinary computers, with zero premine.</strong>
</p>

<p align="center">
  <a href="https://xcr-credits.com"><strong>xcr-credits.com</strong></a> ·
  <a href="https://xcr-credits.net">Live Testnet Explorer</a> ·
  <a href="https://github.com/xcr-org/.github/blob/main/docs/GETTING_STARTED.md">Getting Started</a> ·
  <a href="https://github.com/xcr-org/.github/blob/main/docs/WHITEPAPER.md">Whitepaper</a> ·
  <a href="https://github.com/xcr-org/.github/blob/main/docs/SECURITY.md">Security</a>
</p>

---

## Why Credits?

Most digital currencies force a compromise: fast networks rely on central coordinators or freeze keys, private coins struggle with regulatory acceptance, and legacy blockchains remain vulnerable to quantum computers and mining-pool centralisation. **Credits (`XCR`)** is engineered from the ground up in zero-dependency Rust to solve all four at once:

* **150–250 ms Settlement & Sub-Cent Fees:** Single-owner payments settle in one network round trip with no public mempool to front-run, plus **3 free transfers every day**.
* **Everyday Privacy, Compliant When Needed:** Stealth addresses and a STARK-powered shielded pool keep balances and payments private—while optional zero-knowledge **Proofs of Innocence** and encrypted **ISO 20022** receipts let users satisfy regulated merchants without exposing their wallet history.
* **Fair Launch for Ordinary Hardware:** Zero premine, zero venture allocation, and zero token sale. Laptops and desktops earn XCR directly every 60 seconds via memory-hard CPU compute—no mining pools required. **Mainnet launches 1 January 2027 at 00:00 UTC** (`xcr-mainnet-2027`).
* **Post-Quantum from Genesis:** Accounts, validator votes, multisig, stealth addresses, and P2P encryption combine classical primitives with NIST-standardised post-quantum cryptography (`ML-DSA-65` and `ML-KEM-768`).
* **Auditable Zero-Dependency Core:** All 27 core protocol crates compile with **zero third-party Rust crates**, `#![forbid(unsafe_code)]` across all consensus and application logic, and permissive `Apache-2.0` licensing.

---

## Start Here

| What do you want to do? | Where to go |
| :--- | :--- |
| **Use a wallet & try Testnet** | Download [**Credits Desktop**](https://github.com/xcr-org/xcr-desktop) (Windows & Linux) or follow the [**Getting Started Guide**](https://github.com/xcr-org/.github/blob/main/docs/GETTING_STARTED.md) |
| **Run a node & earn XCR** | Install `xcr-node` from [**`xcr-core` Releases**](https://github.com/xcr-org/xcr-core/releases) and join `xcr-testnet-beta-2027` |
| **Watch the live network** | View real-time epochs, validators, and throughput on [**xcr-credits.net**](https://xcr-credits.net) |
| **Accept XCR as a merchant** | Deploy the self-hosted POS & JSON-RPC gateway in [**`xcr-gateway`**](https://github.com/xcr-org/xcr-gateway) |
| **Audit the protocol & maths** | Read the [**Whitepaper**](https://github.com/xcr-org/.github/blob/main/docs/WHITEPAPER.md), [**Formal Specification**](https://github.com/xcr-org/.github/blob/main/docs/FORMAL_SPECIFICATION.md), and [**Security Model**](https://github.com/xcr-org/.github/blob/main/docs/SECURITY.md) |

---

## Repository Architecture

Credits is maintained across **seven modular repositories** with strict cryptographic release signing and reproducible builds. The protocol documents live in [`docs/`](https://github.com/xcr-org/.github/tree/main/docs) in this repository.

| Repository | Role | Status |
| :--- | :--- | :--- |
| **[`xcr-core`](https://github.com/xcr-org/xcr-core)** | Zero-dependency Rust protocol (27 crates), `xcr-node`, `xcr-cli` and wallet SDK | **Testnet Beta** |
| **[`xcr-desktop`](https://github.com/xcr-org/xcr-desktop)** | Native desktop wallet, vault, DEX client, and node runner (Windows & Linux; macOS soon) | **Testnet Beta** |
| **[`xcr-gateway`](https://github.com/xcr-org/xcr-gateway)** | Self-hosted merchant HTTP/JSON-RPC point-of-sale, web wallet, explorer feed, and EVM HTLC swaps | **Testnet Beta** |
| **[`xcr-ui`](https://github.com/xcr-org/xcr-ui)** | Shared `#![forbid(unsafe_code)]` design system and light-client core (`xcr-mobile`) | **Active** |
| **[`xcr-ios`](https://github.com/xcr-org/xcr-ios)** | Native iPhone & iPad wallet (UIKit, Secure Enclave / Face ID, AVFoundation QR signer) | *In Development* |
| **[`xcr-android`](https://github.com/xcr-org/xcr-android)** | Native Android wallet (NativeActivity, Android Keystore JNI, NDK Camera2) | *In Development* |
| **[`xcr-web`](https://github.com/xcr-org/xcr-web)** | Official websites, documentation renderer, shared design tokens, and brand assets | **Live** |

---

## Official Web Domains

* **[xcr-credits.com](https://xcr-credits.com)** — Main overview, wallets, and everyday user onboarding
* **[xcr-credits.org](https://xcr-credits.org)** — Governance, open-source stewardship, and monetary sustainability
* **[xcr-credits.dev](https://xcr-credits.dev)** — Developer documentation, RPC reference, and formal specifications
* **[xcr-credits.net](https://xcr-credits.net)** — Live network explorer, epoch monitor, and practice-network telemetry

---

## Security & Licensing

* **Vulnerability Disclosure:** Never post security bugs in public issues. Report vulnerabilities privately via [**GitHub Security Advisories**](https://github.com/xcr-org/xcr-core/security/advisories/new) (see [`SECURITY.md`](https://github.com/xcr-org/.github/blob/main/docs/SECURITY.md)).
* **Open-Source Licence:** All source code is licensed under [**Apache-2.0**](https://github.com/xcr-org/xcr-core/blob/main/LICENSING.md) (including an explicit patent grant and zero CLA hurdles). Use of the **Credits**, **XCR**, and **`∀`** marks is governed by the [**Trademark Policy**](https://github.com/xcr-org/xcr-core/blob/main/TRADEMARK.md).
