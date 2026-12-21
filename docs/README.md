# Credits documents

These are the protocol, economics, governance and security notes for Credits (`XCR`). They are the copies other repositories read. `xcr-core` and `xcr-console` keep only the notes that describe those repositories.

| Document | What it covers |
| :--- | :--- |
| [Getting started](GETTING_STARTED.md) | Installing and using Credits wallets, exchange, Safety Vault and earning |
| [Whitepaper](WHITEPAPER.md) | The technical design: money, consensus, cryptography and self-custody |
| [Blueprint](BLUEPRINT.md) | Architecture, comparison with other payment systems, and the code layout |
| [Consensus](CONSENSUS_PONC.md) | Proof of Network Compute, the reward ledger, committees and settlement |
| [Privacy and compliance](ZK_COMPLIANCE.md) | Stealth addresses, confidential amounts, the shielded pool, Proofs of Innocence and receipts |
| [Security](SECURITY.md) | Memory safety, constant-time cryptography, the threat model and how to verify it |
| [Coding standards and hardening](CODING_STANDARDS_AND_HARDENING.md) | Non-negotiable defensive Rust, cryptographic, OS-security, wiring, and boundary checklist |
| [Upgrades](UPGRADES.md) | How the rules change after launch |
| [Post-launch change boundaries](POST_LAUNCH_CHANGE_BOUNDARIES.md) | What freezes at launch across all 13 repositories, source-comment impact tags, and safe change paths |
| [Key rotation plan](KEY_ROTATION_PLAN.md) | Key rotation active from Mainnet genesis (`KeyRotationRules::DEPLOYMENT`), escape keys, and handler inventory |
| [Release and operations](RELEASE_AND_OPERATIONS.md) | Multi-repository release order, CI invariants and the security runbook |
| [Naming migration](NAMING_MIGRATION.md) | Repository, crate and identifier names across the organisation |
| [Key ceremony](KEY_CEREMONY.md) | Making the 3-of-5 release keys offline, and pinning them afterwards |
| [Reproducible builds](REPRODUCIBLE_BUILDS.md) | Rebuilding a release byte for byte, and how builders sign their hashes |
| [Governance](GOVERNANCE.md) | Improvement proposals, review, release branches and the private security-fix route |
| [Proposals](proposals/README.md) | The improvement-proposal folder and its template |
| [Testing](TESTING.md) | How the project proves the code does what the documents say |
| [Claims](CLAIMS.md) | The claims ledger: each promise, its status, and the tests that prove it |
| [Supply management](SUPPLY_MANAGEMENT.md) | The supply line |
| [Self-regulation](SELF_REGULATION.md) | Rules that adapt from quantities every node already agrees on |
| [Long-term sustainability](LONG_TERM_SUSTAINABILITY.md) | Long-horizon risks and the safeguard for each |
| [Formal specification](FORMAL_SPECIFICATION.md) | Language-independent specification and pinned test vectors |
| [Offline payments](OFFLINE.md) | In-person offline payments, pre-funded allowances and mesh relay |
| [Quantum readiness](QUANTUM_READINESS.md) | Which parts are quantum-safe, and the status of each item |
| [Code efficiency and quality](CODE_EFFICIENCY_AND_QUALITY.md) | Measured performance and code-quality findings |
| [Financial regulation](FINANCIAL_REGULATION.md) | The rules a network like Credits meets |
| [Hard lessons](HARD_LESSONS.md) | Crypto's hacks, frauds and failures, and what Credits takes from them |
| [Coin comparison](CRYPTO_COIN_COMPARISON.md) | The 50 largest cryptocurrencies compared with Credits |
| [Protocol comparison](CRYPTO_PROTOCOL_COMPARISON.md) | The 50 largest DeFi and infrastructure protocols |
| [Bitcoin, Ethereum and XRP](BITCOIN_ETHEREUM_XRP.md) | A closer comparison |
| [Imminent feature requirements](IMMINENT_FEATURE_REQUIREMENTS.md) | Pre-launch and day-one integration requirements |
