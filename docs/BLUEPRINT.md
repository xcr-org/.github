<p align="center"><img src="../assets/brand/doc-banner.jpg" alt="Credits (XCR) — shield mark over vertical ∀ cryptographic and mathematical streams" width="100%" /></p>

# Credits (`XCR`) — Architecture Blueprint

> **Version:** 0.5.8 (December 2026) · **Target Mainnet Launch:** 1 January 2027 at 00:00 UTC (`1,798,761,600`), or earlier once readiness gates pass *(current source holds freeze Wave D early-launch constants `2026-12-09T20:51:22Z` / BTC checkpoint `979_261` pending final launch lock)*

This blueprint provides a high-level architectural overview of **Credits (`XCR`)**: its core design commitments, how it compares with existing payment rails, how its two-layer consensus separates Sybil-resistant participation from sub-second finality, and how the multi-repository codebase is organised.

Related specifications: [Whitepaper](WHITEPAPER.md) · [Consensus (`PoNC`)](CONSENSUS_PONC.md) · [Long-Term Sustainability](LONG_TERM_SUSTAINABILITY.md) · [Upgrades](UPGRADES.md)

---

## Core Design Commitments

1. **Verifiable Fair Launch:** Zero premine, venture allocation, or founder reserve. Mainnet epoch 0 (`xcr-mainnet-2027`) anchors deterministically to the first Bitcoin block timestamped at or after genesis (`2027-01-01T00:00:00Z`, Unix `1,798,761,600`—or an earlier readiness timestamp) once buried under six subsequent Bitcoin confirmations.
2. **One issuance schedule:** From epoch 0, XCR is issued on a fixed, declining schedule with no price oracle, no basket, and no loan between people. Each seal publishes verified compute per credit. That rate is a measure. It does not move credits.
3. **Participation from Everyday Hardware:** Consumer laptops and desktops participate from genesis via a memory-hard CPU workload, while GPUs and dedicated servers supply zero-knowledge proving capacity strictly when transaction demand requires it.
4. **Post-Quantum Security from Genesis:** Accounts, validator votes, multisig, P2P transport encryption, and stealth addresses combine battle-tested classical primitives with NIST-standardised post-quantum cryptography (`ML-DSA-65` and `ML-KEM-768`).

---

## 1. Payment Rail Comparison

| Dimension | Physical Cash | Cards & Banks | Bitcoin (+ Lightning) | PoS Smart Chains | Monero | Fiat Stablecoins | **Credits (`XCR`)** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Initial supply** | N/A | N/A | Earned from block 0 | Premined / presold | Earned from block 0 | Minted by issuer | **Earned from epoch 0** |
| **Finality** | Instant *(in person)* | 1–3 business days | ~60m L1 / instant LN | ~0.4–13 s *(or min)* | ~20 min | Chain-dependent | **~150–250 ms target (1 RTT; 15–50 ms localhost)** |
| **Typical fee** | Zero | 1.5–3.5% + $0.30 | Variable (cents–dollars) | ~$0.001–$0.02+ | ~$0.02 | Chain-dependent | **3 free/day, then ~0.05–0.1¢** |
| **Validators / miners** | N/A | Licensed banks | Industrial ASICs | Staked capital + servers | CPUs *(mostly pooled)* | Issuer custodian | **Laptops & provers; no pools** |
| **Custody & censorship** | Bearer | Custodial | Self-custody | Self-custody | Self-custody | Issuer freeze keys | **Self-custody; zero freeze keys** |
| **Privacy** | Private in person | Identity-linked | Public ledger | Public ledger | Opaque by default | Public ledger | **Stealth + STARK pool + selective compliance proofs** |
| **Quantum safety** | N/A | Institution-dependent | Draft (`BIP-360`) | Roadmapped | None | Chain-dependent | **Hybrid PQ from genesis** |
| **Purchasing power** | Local fiat | Local fiat | Fixed 21 M cap | Variable issuance | Tail emission | Pegged to 1 fiat | **Declining schedule; work per credit** |

For granular evaluations against top networks and DeFi infrastructure, see [Coin Comparison](CRYPTO_COIN_COMPARISON.md) and [Protocol Comparison](CRYPTO_PROTOCOL_COMPARISON.md).

---

## 2. Two-Layer Consensus Architecture

Proof of Stake requires pre-existing token distribution at genesis, whereas traditional Proof of Work couples payment latency to slow block intervals. Credits decouples these responsibilities into two distinct layers: **Layer A** handles fair, pool-free hardware participation on a 60-second cadence, while **Layer B** delivers sub-second payment finality via compute-elected committees.

```mermaid
flowchart TD
    subgraph LayerA["Layer A — Sybil-Resistant Participation (60-Second Epochs)"]
        CPU["Laptops & Desktops: Memory-hard CPU VM (CpuVm)"]
        GPU["GPUs & Servers: On-demand ZK Proving (RecursiveZkState)"]
        DAG["On-Chain Epoch Share-DAG: Direct solo payouts (top 2 shares/worker)"]
        CPU --> DAG
        GPU --> DAG
    end

    subgraph LayerB["Layer B — Compute-Elected Committee (Real-Time Settlement)"]
        DAG -->|"Difficulty-weighted lottery over recent compute"| Committee["Epoch Committee (up to 21 validators)"]
        Committee -->|"Single-owner transfers (1 network RTT)"| FastPath["Fast Path (~150–250 ms target)"]
        Committee -->|"Shared-state contracts, new accounts & claims"| EpochSeal["Epoch Seal (deterministic batch every 60 s)"]
    end

    FastPath --> Header["Compact Epoch Header (188 bytes for light clients)"]
    EpochSeal --> Header
```

### How it works

1. **CPU work and on-demand proving.**
   - **Ordinary computers** run a cache-hard virtual machine (`CpuVm`) on background threads (Eco, Balanced or Max, or `--threads N`), earning rewards weighted by difficulty.
   - **GPUs and servers** earn by producing proofs (`RecursiveZkState`), but only while there are transactions to prove.
2. **The Share-DAG pays solo machines.** Shares go straight into an on-chain record, which keeps each worker's two best shares per epoch, so a single computer receives steady payouts every 60 seconds without a pool.
3. **One round trip to finality.** A single-owner payment locks `(sender, nonce)` and collects committee votes in one round trip. Votes are batched under one hybrid signature per validator.
4. **Shared state changes at the epoch seal.** A contract operation (an order, a pool swap, a vault withdrawal, a cancellable send), opening an Account and claiming a stealth output do not run when they arrive. The committee lists them in the epoch's seal, and every node runs them in that order at the seal's time. They confirm within a minute on the public networks ([Consensus](CONSENSUS_PONC.md), sections 4.2.1 and 4.2.2). A three-round BFT DAG (`BftDagEngine`, about 450 ms) is implemented and tested in `xcr-consensus`; the node does not route operations through it today.
5. **The 70 / 15 / 15 fee split.** 70% of each fee pays the epoch's workers, 15% goes to the Security Endurance Pool (which pays out gradually, rationed over up to three years when fee income is quiet), and 15% is burned (redirected to the Security Endurance Pool once live supply reaches the one-year fee floor).
6. **Archiving and governance.** Accounts inactive for two years or more on test networks (25 years on Mainnet) move out of validators' active memory into a 32-byte Merkle root and revive in one round trip with a compact inclusion proof; balances never expire. Upgrades need at least 85% of compute support for 30 days, then a 30-day review period. Only consensus-bug fixes may activate at a fixed epoch, under a published policy, and mainnet has no coin-weighted parameter voting (see [Upgrades](UPGRADES.md)).

---

## 3. Symbol, ticker and units

- **Double-Bar V.** Combines `∀` (U+2200, "for all") and "V" ("verified value") with parallel currency bars. It can be written by hand in three strokes.
- **Why `XCR`.** Under ISO 4217 conventions, an `X` prefix marks a currency not issued by a single state (`XAU`, `XAG`, `XDR`).
- **Units (exact `u64` integers).**
  - `1.000000 XCR` is one Credit (1,000,000 bits).
  - `0.010000 XCR` is one Chip (10,000 bits).
  - `0.000001 XCR` is one bit, the smallest unit.

---

## 4. Ecosystem and repository layout

Credits is organised across [`github.com/xcr-org`](https://github.com/xcr-org) (see [Release and operations](RELEASE_AND_OPERATIONS.md) for the release order and update tiers):

- **`xcr-protocol`**: 14 deterministic protocol-rules crates (`xcr-primitives`, `xcr-codec`, `xcr-csprng`, `xcr-crypto`, `xcr-ponc`, `xcr-bulletproofs`, `xcr-stark`, `xcr-stark-circuits`, `xcr-consensus`, `xcr-epoch-kernel`, `xcr-state`, `xcr-wire-protocol`, `xcr-contracts`, `xcr-state-transition`) with **zero external dependencies** and zero network sockets.
- **`xcr-core`**: 17 Rust crates with **zero external dependencies**, core runtime/node library, wallet SDK, `xcr-cli`, and CLI/validator installers. *(Canonical protocol documentation lives in `xcr-org/.github/docs/`.)*
- **`xcr-console`**: Unified zero-third-party-dependency 40-FPS terminal application (`xcr-console`, 6 crates) combining the Wallet tab, Compute / Node (`Miner & Node`) tab, background node lifecycle, and full headless server mode (`peer`, `daemon`, `genesis-status`, `compact-wal`, `repair-wal`, `self-check`), with `install.sh` and `install.ps1` source installers.
- **`xcr-keys`**: Air-gapped phrase-derived key-ceremony utility (`crates/xcr-operator-keys`, providing `xcr-operator-keys` and `xcr-keys`, zero third-party Rust crates).
- **`xcr-gateway`**, **`xcr-web-wallet`**, **`xcr-explorer`**, **`xcr-evm-swaps`**: Zero-dependency headless HTTP/JSON-RPC payment gateway workspace (5 crates: `xcr-http-kit`, `xcr-tx-broadcaster`, `xcr-merchant-pos`, `xcr-http402`, `xcr-gateway`), plus dedicated repositories for the loopback browser wallet (`xcr-web-wallet`), public status snapshotter (`xcr-explorer`), and immutable Solidity EVM atomic-swap contract (`xcr-evm-swaps/CreditAtomicSwap.sol`).
- **`xcr-ui`**: Shared `#![forbid(unsafe_code)]` `egui` design system (`xcr-ui`) and unified feature-gated multi-chain library (`xcr-multichain`).
- **`xcr-mobile`**: Unified mobile wallet engine (`xcr-mobile`) with native `android/` (`NativeActivity`, Hardware Keystore JNI, NDK Camera2 QR scanner, 16 KB ELF page alignment) and `ios/` (`UIKit`, Keychain + Face ID/Touch ID, AVFoundation QR scanner) apps, consolidating the retired standalone `xcr-android` and `xcr-ios` repositories.
- **`xcr-desktop`**: Credits Desktop for Linux and Windows (published after the Day-1 `xcr-console` launch; macOS later), with `wgpu` prover, embedded background node, Safety Vault, built-in exchange, Bitcoin & Litecoin swaps, and signed updater.
- **`xcr-websites`**: Static websites (`xcr-credits.com`, `.org`, `.dev`, `.net`), brand kit, and source-generated reference checkers (`scripts/dev-site.rs`).

### `xcr-core` workspace layout (zero external crates)

The crates are kept in three layers: rules (`xcr-protocol`), node and client (`xcr-core`). A crate may depend on the layers above it and never on one below ([Upgrades](UPGRADES.md), section 10).

```text
xcr-core/
├── assets/brand/                   Shield mark, Double-Bar V symbol and PNG exports
├── docs/README.md                  Pointer to canonical protocol docs in xcr-org/.github/docs/
├── scripts/
│   ├── enable-local-patch.{sh,ps1} Point Cargo at a sibling ../xcr-protocol checkout for offline work
│   ├── install.sh, install.ps1     Installers for xcr-cli (signed archive manifest)
│   ├── mainnet-genesis-watcher.py  Optional Bitcoin genesis header-chain helper
│   ├── pin-release-authority.sh    Pins the release authority commitment after the ceremony
│   ├── pin-revs.sh, pin-revs.ps1   Updates pinned xcr-protocol / xcr-core commit revs across repos
│   ├── publish-node-release.sh     Signs and publishes a release's archive manifest (key machine)
│   ├── redeploy-testnet-node.sh    Installs or updates a practice-network Linux validator
│   └── test-install-scripts.sh     CI check of install.sh against a release made locally
├── crates/
│   │                               Node: how a node talks, stores and updates itself
│   ├── xcr-net-socket/             Dual-stack IPv4/IPv6 UDP socket configuration (dual_stack_udp)
│   ├── xcr-p2p/                    XQ02 UDP datagram transport, Kademlia DHT, NAT traversal, mesh handshake and RPC client
│   ├── xcr-durable-fs/             Crash-safe file replacement (temporary file, fsync, rename, folder fsync)
│   ├── xcr-wal-store/              Crash-safe write-ahead log (wal_frame_io, wal_raid6_ecc), replay, compaction and snapshots
│   ├── xcr-release/                Release manifests for nodes and apps, and who may sign them
│   ├── xcr-secrets/                Master seed, per-network seed and the node's admin token
│   ├── xcr-gpu-sys/                Optional OpenCL bridge for headless Linux servers
│   ├── xcr-ledger-executor/        In-memory ledger executor and shielded-pool execution for the node
│   ├── xcr-self-update/            Canary rollout, chunk verification and P2P swarm self-updater
│   ├── xcr-node/                   Pure node library: fast-path coordinator, batched votes, gossip, Dandelion++ relay and sync
│   │                               Client: wallets and tools
│   ├── xcr-sdk/                    Self-custody wallet SDK: two-slot Argon2id XCRENC06 keystore (duress PIN), QR codes, swaps
│   ├── xcr-wallet/                 Wallet library shared by the apps, the gateway and xcr-cli
│   ├── xcr-cli/                    Command-line wallet, exchange, atomic swaps, release signing and seeding, and audit tools
│   ├── xcr-bench-fuzz/             Wire, cryptography and zero-knowledge fuzzers, and Byzantine-fault simulations
│   ├── xcr-claims/                 Claims ledger check: documented claims tied to their tests
│   ├── xcr-sim/                    Deterministic 1,000-year simulations of the economic and permanent rules
│   └── xcr-testnet/                Multi-process live-node network and adversarial harnesses
├── BUILD_NUMBER
└── Cargo.toml
```
