<p align="center"><img src="assets/brand/doc-banner.jpg" alt="Credits (XCR) — shield mark over vertical ∀ cryptographic and mathematical streams" width="100%" /></p>

# Security Policy — Credits (`XCR`)

This is the organisation-wide security policy for all repositories under [`github.com/xcr-org`](https://github.com/xcr-org). For the full technical security model, threat mitigations, `unsafe` code boundaries, and verification commands, read [**`docs/SECURITY.md`**](docs/SECURITY.md).

## Reporting a Vulnerability

**Never post security vulnerabilities in public GitHub issues, discussions, or pull requests.**

Please report potential vulnerabilities in the cryptography, consensus rules, P2P transport, node runtime, release tooling, gateway, or wallets **privately** through:

- **GitHub Security Advisories (preferred):** [**Report a vulnerability (`xcr-org/xcr-core`)**](https://github.com/xcr-org/xcr-core/security/advisories/new) — or the Security Advisories tab of the specific affected `xcr-org` repository. (Org-wide Private Vulnerability Reporting is enforced via GitHub Code Security Configuration and activates automatically on each public repository.)
- **Encrypted security email:** `security@xcr-credits.org` — encrypt reports with the Credits Security OpenPGP key ([`https://xcr-credits.org/.well-known/pgp-key.txt`](https://xcr-credits.org/.well-known/pgp-key.txt)):
  - **OpenPGP Fingerprint:** `36A2 0ACB C02C 0A92 9C7E 05B9 1489 52FA 169D DFA4` (Ed25519/Cv25519)
- **Published security metadata:** Every official Credits web domain publishes the current private disclosure channel at `/.well-known/security.txt` (RFC 9116), for example [`https://xcr-credits.org/.well-known/security.txt`](https://xcr-credits.org/.well-known/security.txt).

## Disclosure & Response Process

The full vulnerability handling procedure is defined in [**`docs/GOVERNANCE.md` §9**](docs/GOVERNANCE.md#9-security-fixes):

1. **Acknowledgement:** Within **3 days** of receiving a private report, maintainers acknowledge receipt and align on severity with the reporter.
2. **Private remediation:** Fixes are developed and reviewed inside the GitHub Security Advisory's private temporary fork — never on a public branch. Rules-layer (`xcr-protocol`) vulnerabilities include review by a consensus reviewer and an outside reviewer where available.
3. **Coordinated rollout:** Fixes ship via the fastest applicable tier ([`docs/UPGRADES.md` §10](docs/UPGRADES.md#10-multi-repository-update-tiers-and-rapid-security-fixes)): direct release for clients/gateway (Tier 1) or signed node-binary update in `xcr-core`/`xcr-console` (Tier 2). Under the **Frozen Mainnet Protocol Invariant**, `xcr-protocol` is permanently read-only after Mainnet Epoch 0 and `Activation::Fixed` is forbidden on Mainnet; Tier 3 fixed-epoch consensus bug fixes apply only to pre-launch or non-Mainnet test schedules.
4. **Public disclosure:** Advisories are published with credit to the reporter once users and nodes are protected (typically within 14 days of a Tier 1 or Tier 2 release, or after activation epoch *N* for a non-Mainnet fixed-epoch schedule fix), and details are never withheld beyond **90 days** without the reporter's agreement.

## Audit Status & Pre-Launch Disclosures

- **Independent external audits have not yet been completed** for `xcr-protocol`, `xcr-core`, `xcr-console`, `xcr-keys`, `xcr-gateway`, `xcr-evm-swaps`, or client wallets ([`docs/SECURITY.md` §4](docs/SECURITY.md#4-verifying-the-code)).
- **Mainnet shielded-pool deposits ship enabled at genesis** (`shielded_pool_deposits: true`), protected by Suite `0x02` SHA3-384 DEEP-ALI/FRI STARKs (≥109 bits proven Johnson-regime soundness), 60-bit note range checks, native-only `asset_id == ZERO`, on-chain turnstile conservation checks, and `CleanSet` `XCS3` Proofs of Innocence ([`docs/ZK_COMPLIANCE.md` §3](docs/ZK_COMPLIANCE.md#3-the-shielded-pool-xcr-stark-and-xcr-stark-circuits)).
- **Mainnet EVM atomic-swap offers** requiring `CreditAtomicSwap.sol` remain gated off until an independent external Solidity audit completes ([`docs/BITCOIN_ETHEREUM_XRP.md`](docs/BITCOIN_ETHEREUM_XRP.md)).
- **Pre-launch operator gates:** Before a canonical Mainnet release can be published, `OFFICIAL_RELEASE_AUTHORITY_KEY_HEX` (`xcr-protocol/crates/messages/xcr-wire-protocol/src/release_wire/authority.rs`, re-exported by `xcr-release`) must be pinned (replacing the empty `""` placeholder with either a solo pinned hybrid launch key `04...` or a `k`-of-`n` policy `05...`), and the Bitcoin genesis checkpoint for `2027-01-01T00:00:00Z` (`MAINNET_GENESIS_UNIX = 1_798_761_600`) must be pinned 12–72 hours before genesis. Reproducible-builder verification enforces the fault-tolerant quorum `K(N) = min(3, floor((N + 1) / 2))` over `contrib/repro/builders/allowed_signers` (solo launch already passes `K(1) = 1` with `octokeights`, scaling automatically to `3-of-N` at `N >= 5` as additional independent builders are onboarded).
