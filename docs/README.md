<p align="center"><img src="../assets/brand/doc-banner.jpg" alt="Credits (XCR) — shield mark over vertical ∀ cryptographic and mathematical streams" width="100%" /></p>

# Credits (`XCR`) documentation hub

These are the canonical protocol, economics, governance, and security documents for Credits (`XCR`). They are the authoritative copies other repositories read; `xcr-core` and `xcr-console` keep only the notes that describe those repositories.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/layered-architecture-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/layered-architecture-light.svg" />
    <img src="../assets/diagrams/layered-architecture-dark.svg" alt="Credits (XCR) layered architecture from deterministic xcr-protocol rules to xcr-core runtime and client apps" width="100%" />
  </picture>
</p>

> [!TIP]
> **How to navigate:** This hub is organized by progressive depth. Start in **Track 1** for everyday usage and high-level comparisons, then move to **Track 2** for economics and compliance, **Track 3** for operations and upgrades, or **Track 4** for formal specifications, security verification, and source boundaries.

---

## 1. Everyday readers and executives

Start here to install Credits, understand the core design, and compare Credits against existing payment systems and cryptocurrencies.

| Document | What it covers |
| :--- | :--- |
| [Getting started](GETTING_STARTED.md) | Installing and using Credits wallets, exchange, Safety Vault and earning |
| [Whitepaper](WHITEPAPER.md) | The technical design: money, consensus, cryptography and self-custody |
| [Blueprint](BLUEPRINT.md) | Architecture, comparison with other payment systems, and the code layout |
| [Offline payments](OFFLINE.md) | In-person offline payments, pre-funded allowances and mesh relay |
| [Hard lessons](HARD_LESSONS.md) | Crypto's hacks, frauds and failures, and what Credits takes from them |
| [Bitcoin, Ethereum and XRP](BITCOIN_ETHEREUM_XRP.md) | A closer comparison |
| [Coin comparison](CRYPTO_COIN_COMPARISON.md) | The 50 largest cryptocurrencies compared with Credits |
| [Protocol comparison](CRYPTO_PROTOCOL_COMPARISON.md) | The 50 largest DeFi and infrastructure protocols |

---

## 2. Financial executives and regulators

Economics, monetary stability, privacy-preserving compliance, long-horizon safeguards, and transparent governance.

| Document | What it covers |
| :--- | :--- |
| [Financial regulation](FINANCIAL_REGULATION.md) | The rules a network like Credits meets |
| [Privacy and compliance](ZK_COMPLIANCE.md) | Stealth addresses, confidential amounts, the shielded pool, Proofs of Innocence and receipts |
| [Supply management](SUPPLY_MANAGEMENT.md) | The supply line |
| [Self-regulation](SELF_REGULATION.md) | Rules that adapt from quantities every node already agrees on |
| [Long-term sustainability](LONG_TERM_SUSTAINABILITY.md) | Long-horizon risks and the safeguard for each |
| [Governance](GOVERNANCE.md) | Improvement proposals, review, release branches and the private security-fix route |
| [Proposals](proposals/README.md) | The improvement-proposal folder and its template |

---

## 3. Operators, merchants and developers

Running nodes, shipping and verifying reproducible releases, managing release and account keys, and integrating before launch.

| Document | What it covers |
| :--- | :--- |
| [Upgrades](UPGRADES.md) | Frozen Mainnet consensus rules, signed node/runtime updates, release handover, and non-Mainnet rule schedules |
| [Release and operations](RELEASE_AND_OPERATIONS.md) | Multi-repository release order, CI invariants and the security runbook |
| [Reproducible builds](REPRODUCIBLE_BUILDS.md) | Rebuilding a release byte for byte, and how builders sign their hashes |
| [Key ceremony](KEY_CEREMONY.md) | Making `k`-of-`n` (`2..8`) release keys offline (or pinning a solo `04...` launch key), and approving releases |
| [Key rotation plan](KEY_ROTATION_PLAN.md) | Key rotation active from Mainnet genesis (`KeyRotationRules::DEPLOYMENT`), escape keys, and handler inventory |
| [Naming migration](NAMING_MIGRATION.md) | Repository, crate and identifier names across the organisation |
| [Imminent feature requirements](IMMINENT_FEATURE_REQUIREMENTS.md) | Pre-launch and day-one integration requirements |

---

## 4. Security auditors and protocol engineers

Consensus mechanics, formal wire and state specifications, post-quantum cryptography, defensive Rust standards, and automated claim verification.

| Document | What it covers |
| :--- | :--- |
| [Security](SECURITY.md) | Memory safety, constant-time cryptography, the threat model and how to verify it |
| [Protocol specification](PROTOCOL_SPEC.md) | Concise auditor-ready reference: architecture, wire/WAL framing, DSTs, crypto suites, consensus & threat model |
| [Consensus](CONSENSUS_PONC.md) | Proof of Network Compute, the reward ledger, committees and settlement |
| [Formal specification](FORMAL_SPECIFICATION.md) | Language-independent specification and pinned test vectors |
| [Quantum readiness](QUANTUM_READINESS.md) | Which parts are quantum-safe, and the status of each item |
| [Post-launch change boundaries](POST_LAUNCH_CHANGE_BOUNDARIES.md) | What freezes at launch across all 13 repositories, source-comment impact tags, and safe change paths |
| [Coding standards and hardening](CODING_STANDARDS_AND_HARDENING.md) | Non-negotiable defensive Rust, cryptographic, OS-security, wiring, and boundary checklist |
| [Testing](TESTING.md) | How the project proves the code does what the documents say |
| [Claims](CLAIMS.md) | The claims ledger: each promise, its status, and the tests that prove it |
| [Code efficiency and quality](CODE_EFFICIENCY_AND_QUALITY.md) | Measured performance and code-quality findings |
