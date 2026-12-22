<p align="center"><img src="../assets/brand/doc-banner.jpg" alt="Credits (XCR) — shield mark over vertical ∀ cryptographic and mathematical streams" width="100%" /></p>

# Credits (`XCR`) and financial regulation

**Version:** 0.2 (November 2026; Credits status checked against the code on 4 December 2026) · **Status:** working notes, not legal advice

This document looks at the financial rules a payment network like Credits is likely to meet, and at how to work with them without giving up what Credits is for: bearer ownership, everyday privacy, a fair launch, and no one who can freeze or take a user's money.

> [!IMPORTANT]
> **Executive Summary — Neutral Protocol, Compliant Edges**
> - **Three bright lines:** Layer 1 has **no freeze, blacklist, or seizure keys**; all disclosure is **voluntary and user-proved**; and the project **never custodies funds, arbitrates escrow, or takes a fee cut** (`70%` workers / `15%` Security Endurance Pool / `15%` burned).
> - **Built-in edge tools for regulated businesses:** Public accounts (`address:…`) for exchange deposits/withdrawals, offline post-quantum **address ownership proofs** (`xcrown1_`), end-to-end encrypted **IVMS101 Travel Rule receipts** (`xcrreceipt1_`), curve-free **Proof of Reserves** (`PqSolvencyProof`), **Proofs of Innocence** (`CleanOriginProof`), and device-local **CSV tax exports** (`xcr-cli tax-export`).
> - **Top legal priority before Mainnet (`2027-01-01T00:00:00Z`):** Confirming with EU counsel how **EU AMLR** (applying **10 July 2027**) treats a network that is private by default for peers but supports transparent public accounts at regulated exchanges.

### At-a-Glance Guide

| Audience | What you need to know | Start here |
| :--- | :--- | :--- |
| **Financial executives &amp; regulators** | Three-line separation of neutral Layer 1 from regulated edges, fair launch, and consumer-protection features | [§1 The principle](#1-the-principle) · [§3 What works in Credits' favour](#3-what-already-works-in-credits-favour) · [§5 Key dates](#5-key-dates) |
| **Crypto legal counsel** | EU AMLR (`10 Jul 2027`), FATF Travel Rule, US non-custodial liability, MiCA / GENIUS Act, GDPR handles, and open pre-mainnet questions | [§2 Hurdles &amp; responses](#2-hurdles-and-responses) · [§4 Questions for a lawyer](#4-questions-for-a-lawyer-before-mainnet) |
| **Exchanges, custodians &amp; merchants** | Public-account deposit flows, offline `xcrown1_` ownership proofs, `xcrreceipt1_` IVMS101 receipts, Proof of Reserves, and edge screening | [§2.1 EU AMLR](#21-eu-ban-on-anonymity-enhancing-coins) · [§2.2 Travel rule](#22-the-travel-rule-and-self-hosted-wallets) · [§2.5 Sanctions](#25-sanctions) |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/financial-regulation-architecture-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/financial-regulation-architecture-light.svg" />
    <img src="../assets/diagrams/financial-regulation-architecture-dark.svg" alt="Credits (XCR) financial regulation architecture separating neutral Layer 1 consensus from edge-level exchange, merchant, and user-proved compliance tools" width="100%" />
  </picture>
</p>

> [!NOTE]
> **Working notes, not legal advice.** This document is a map for planning and conversations with lawyers, not a legal opinion. It reflects the rules as they stood in late November 2026; several are still changing, so check the current position and take advice from a crypto-asset lawyer before mainnet. For the hacks, frauds and collapses that produced most of these rules, see [HARD_LESSONS.md](HARD_LESSONS.md).

---

## 1. The principle

Nearly every financial rule applies to a **person or business in the middle of a payment**: someone who holds customers' money, exchanges currencies for customers, or runs a payment service. Software that people run for themselves, to hold their own money, is generally not the target.

So Credits keeps three lines:

1. **The protocol stays neutral.** Layer 1 has no freeze, blacklist or seizure keys, and no compliance logic. Compliance lives at the edges, with the exchanges, merchants and services that the rules actually apply to.
2. **Disclosure is the user's choice.** When a user needs to show something (that they own an address, where funds came from, what they owe in tax), the wallet lets them **prove** it. Nobody else gets standing access.
3. **The project never holds or coordinates anyone's money.** No project custody, no project-run escrow arbiter, no project-run mixer, no cut of fees.

Any proposed compliance feature can be checked against three questions:

| Question | Better answer |
| :--- | :--- |
| Does it live in the protocol or at the edge? | At the edge |
| Does it give someone else access, or let the user prove something? | Let the user prove something |
| Does it make the project hold or coordinate anyone's money? | No |

A feature that passes all three can be added without weakening Credits.

---

## 2. Hurdles and responses

Each item lists the rule, why it matters to Credits, and the response. Status is one of **Built**, **Planned** or **Policy** (a rule the project follows rather than code).

### 2.1 EU ban on "anonymity-enhancing" coins

- **The rule.** The EU Anti-Money Laundering Regulation (AMLR) applies from **10 July 2027**. It bars regulated exchanges and custodians (crypto-asset service providers, CASPs) from handling anonymity-enhancing coins. Exchanges began delisting Monero and Zcash in Europe well before that date.
- **Why it matters.** Mainnet launches on 1 January 2027 (`2027-01-01T00:00:00Z`), before this rule applies. If Credits is classed as an anonymity-enhancing coin, EU users lose regulated ways to buy and sell it.
- **Response.**
  - Credits has **public account addresses** (`address:…`) alongside private stealth addresses (`address/private:…`). Exchanges only ever need to deposit to, and withdraw from, public accounts. Other users can keep paying to stealth addresses or through the shielded pool. *(Built)*
  - Publish an **exchange integration guide** that sets out a public-accounts-only deposit and withdrawal flow, the ownership proof (2.2) and the travel-rule data (2.2). *(Planned)*
  - Whether "privacy by default, transparent at regulated exchanges" is enough under AMLR was not settled in mid-2026. It depends on how the EU's new AML authority (AMLA) and national regulators read the rule.

> [!WARNING]
> **Primary pre-mainnet legal question:** Whether "private by default, transparent public accounts at regulated exchanges" satisfies the EU AMLR ban on anonymity-enhancing coins (applying **10 July 2027**) is the first question for European counsel.

### 2.2 The travel rule and self-hosted wallets

- **The rule.** FATF Recommendation 16, and in the EU the Transfer of Funds Regulation (applied from 30 December 2024), require exchanges to send sender and recipient information with transfers. When an EU exchange sends more than €1,000 to or from a **self-hosted wallet**, it must check that its customer owns or controls that wallet.
- **Why it matters.** Every Credits wallet is self-hosted. If owning a wallet is hard to prove, exchanges either refuse withdrawals or ask for screenshots and other weak evidence.
- **Response.**
  - **Address ownership proof** *(Built: `xcr_sdk::ownership`, `xcr-cli prove-address` / `verify-address-proof`, Credits Desktop and Credits Mobile)*:
    - **Offline challenge-response:** The exchange shows a challenge; the wallet signs it with the account's hybrid Schnorr + ML-DSA-65 key and returns an `xcrown1_` proof embedding its key bundle. The exchange checks it offline with no node, learning only that this person controls the address—quantum-safe and verifiable from the address alone.
    - **Replay protection:** The signed message is domain-separated (`XCR.ADDRESS_OWNERSHIP.V2`) and names the network and its genesis, so a proof can never be replayed as a transaction, and a practice-network proof never checks as a mainnet one.
  - **Travel-rule data in receipts** *(Built: `xcr_sdk::payment_receipts`, `xcr-cli pay-with-receipt` / `receipt-accept`, `xcr-gateway` `/api/receipt`, Credits Desktop and Credits Mobile)*:
    - **IVMS101 fields &amp; verification:** End-to-end encrypted receipts carry standard IVMS101 originator and beneficiary fields (name, account, address, national id, date and place of birth, customer number, and both exchanges). The wallet checks the originator is identifiable as FATF Recommendation 16 requires before paying, and the exchange exports the fields as IVMS101 JSON.
    - **Off-chain sealed delivery:** The receipt is sealed to the exchange's private address with the same hybrid X25519 + ML-KEM exchange private payments use, and goes wallet to exchange (posted to the `receipt=` address in its deposit link, or copied by hand), never on-chain.
    - **Deposit matching &amp; enforcement:** Receipts carry payment evidence so an exchange can match them to the deposit. An exchange's deposit link asks for the fields with `tr=1`; the wallet refuses to pay that link without them.
  - **Proof of reserves without exposing customers** *(Built: `xcr_sdk::reserves`, `xcr-cli reserves-build` / `reserves-verify`, `xcr-gateway` `/api/reserves`, the reserves check in both apps)*:
    - **Curve-free solvency proof:** An exchange or shop holding customers' XCR publishes a curve-free post-quantum report proving its accounts hold at least what it owes (`PqCustomerTree` RPO-256 Merkle-sum tree + Goldilocks STARK `PqSolvencyProof`, with hybrid ownership proofs over the tree's root).
    - **Zero customer leakage:** Neither the total owed nor any balance or customer is revealed, and each customer checks their own entry. Credits itself holds nothing: this is a tool for the businesses that do.

### 2.3 Developer liability for non-custodial tools

- **The rule.**
  - **FinCEN guidance (2019):** US regulators have long said that software which never takes custody of funds is not money transmission.
  - **2025 convictions:** In 2025, however, the Tornado Cash developer was convicted of conspiring to operate an unlicensed money-transmitting business, and the Samourai Wallet founders pleaded guilty to the same charge.
  - **2025–2026 DOJ posture:** US prosecutors also said in 2025 that they would not pursue developers of truly decentralised, non-custodial software who lacked criminal intent, though the line still depends on the facts; in 2026 the Justice Department sought a retrial on the remaining Tornado Cash counts.
  - **Pending legislation:** The Blockchain Regulatory Certainty Act, which would confirm that non-custodial developers aren't money transmitters, was introduced in January 2026 and hasn't passed. The CLARITY Act, the wider market-structure bill, failed a Senate procedural vote on 15 September 2026 and lapses with this Congress.
- **Why it matters.** This is the most personal risk: it falls on the people who write and run the project, not on the network.
- **Response.**
  - **Never hold keys or money.** Fees split 70% to workers, 15% to the on-chain Security Endurance Pool and 15% burned. None goes to the project, and that stays true. *(Built, Policy)*
  - **Keep project infrastructure replaceable.** *(Policy)*
    - **Serverless peer discovery:** `xcr-p2p` uses LAN UDP broadcast, dual-stack sharded Mainline DHT with `dht_routers.bin`, Kademlia DHT, and optional operator-supplied `--seed` / `XCR_SEED_PEERS`—with zero hardcoded project seed IPs or DNS hostnames.
    - **Independent operators:** `xcr-gateway` and the explorer must be things anyone can run, and the apps must keep working when the project's own servers are gone. Before Mainnet, check how much of the first committee runs on the project's own machines, and encourage independent operators to join.
  - **Describe privacy as everyday privacy**, like cash or a closed bank statement. Never market it as a way around the law. *(Policy)*

### 2.4 Peer-to-peer fiat escrow

- **The rule.** Whoever holds a key that can move a user's funds in a dispute starts to look like a custodian or money transmitter.
- **Why it matters.** The `2-of-3` CredScript fiat escrow needs a third key-holder to settle disputes. If the project holds that key, or appoints who does, the project is in the middle of the payment. Centralised peer-to-peer platforms that did this were eventually regulated or shut down.
- **Response.** The two traders choose any arbiter they both accept. The project ships no default arbiter and runs none. *(Policy)*

### 2.5 Sanctions

- **The rule.** Sanctions law (for example OFAC in the US, and EU and UK lists) bars dealing with listed people and addresses. Exchanges and many merchants must screen.
- **Why it matters.** Credits has no freeze keys, so the protocol cannot block an address, and it should not try.
- **Response.**
  - **Optional screening at the edge.** Off-by-default screening in `xcr-gateway` against a list the merchant chooses. *(Planned)*
  - **Proofs of Innocence** *(Built; see [ZK_COMPLIANCE.md](ZK_COMPLIANCE.md), section 4)*:
    - **Clean-origin STARK proofs:** A payer proves their funds come from a published set of clean deposits without revealing their history (the Privacy Pools approach, which launched on Ethereum in 2025). For shielded-pool payments, wallets attach a zero-knowledge STARK proof bound to each note spent, and recipients verify it before accepting the payment.
    - **Carry-forward:** Clean sets can hold the outputs of payments whose inputs all proved clean, so received money and change can prove clean again.

### 2.6 Purchasing power

- **The rule.** Under the EU Markets in Crypto-Assets Regulation (MiCA), a token that keeps a stable value by referring to a basket of assets is an **asset-referenced token**, with heavy obligations on its issuer: authorisation, reserves and redemption rights. US stablecoin law (the GENIUS Act, 2025; the OCC's final rule followed in October 2026) covers tokens pegged to a single currency and expects issuers to freeze tokens on lawful order.
- **Why it matters.** A price basket, or a second coin steered toward one, is the part of a design most likely to be read as a regulated stable token.
- **Response.**
  - The nine-pillar basket and the reserve vault that tracked it are withdrawn (December 2026).
  - Purchasing power is the sealed work rate: verified compute per credit, from the seals. It does not refer to goods or to a national currency, and it does not create a loan or a second coin. *(Built in `xcr-consensus`, `work_credit.rs`.)*

### 2.7 Tax reporting

- **The rule.** The OECD Crypto-Asset Reporting Framework (CARF), the EU's DAC8 (from 1 January 2026) and US broker reporting on Form 1099-DA all require **exchanges and brokers** to report their customers' transactions. Wallets are not brokers. Users still owe tax: on mining rewards as income in most countries, and on gains when they sell or spend.
- **Why it matters.** Honest users need records. Without a wallet export, they rebuild them by hand, or give their history to a third-party tax service.
- **Response.** **Local tax export** *(Built: `xcr-cli tax-export`, Credits Desktop Advanced → Tax Records, Credits Mobile Settings → Records)*:
  - **Device-local CSV:** The wallet writes a CSV of its own activity (UTC date, type, signed XCR amount, reference, memo) from its encrypted history. Nothing is sent anywhere.
  - **Balance-reconciled history (`xcr_sdk::AccountBook`):** Every wallet keeps its history in step with its balance, recording what the app does (sends, private payments received) and logging any unexplained balance change as an incoming payment, reward, or fee—including funds that arrived while the app was closed.
  - **Scope:** Records start from when a wallet first runs this version, with one history per wallet and network.

### 2.8 Data protection and the right to erasure

- **The rule.** The EU and UK GDPR, and similar laws elsewhere, give people a right to have personal data erased. Public blockchains cannot erase anything.
- **Why it matters.** Credits is in good shape: stealth addresses break the link between payments and identity, and receipts stay off-chain and encrypted. The weak spot is **`@name.xcr` handles**, which can hold a real name permanently on-chain.
- **Response.** *(Built: active on Mainnet from genesis and on the practice network from epoch 1,000,000.)*
  - **Minimal on-chain record:** Store only the name-to-address link with nothing else about the person—just the name, its owner's address and key, a stealth address, and the epoch its current owner took it.
  - **Voluntary release &amp; dormancy expiry:** A handle stays with its wallet until the owner releases it (`ReleaseHandle`, `xcr-cli handle-release`), and the network frees it only when that wallet has a zero balance and no signed activity for five years plus a 30-day grace period ([LONG_TERM_SUSTAINABILITY.md](LONG_TERM_SUSTAINABILITY.md) item 9). A freed or released handle's record is removed from the ledger.

### 2.9 Pressure through software updates

- **The rule.** Few rules address this directly, but authorities anywhere can push a developer to ship a change.
- **Why it matters.** If one key signs desktop and mobile releases, that key is the obvious place to apply pressure for a backdoor.
- **Response.**
  - **k-of-n hybrid multisig signing:** Every desktop and node updater already refuses a release without a signature under one pinned quantum-safe key, which may be a `k`-of-`n` policy requiring up to six signatures (`xcr-protocol/crates/messages/xcr-wire-protocol/src/release_wire/authority.rs`, re-exported by `xcr-release/src/release_authority.rs`, `xcr-cli release-policy`).
    - The key is not yet pinned, and whether it will be a single signer or a policy is still to be decided. *(Built in code; pinning is an operator step, see [RELEASE_AND_OPERATIONS.md](RELEASE_AND_OPERATIONS.md))*
  - **Reproducible builds &amp; transparency log:** Reproducible builds were completed in December 2026 ([REPRODUCIBLE_BUILDS.md](REPRODUCIBLE_BUILDS.md)) so anyone can check that a binary matches the source; independent builders' signed hashes are kept on the `build-attestations` branch, and keyholders sign only reproduced releases. Publishing release hashes in a public, append-only transparency log is planned. *(Planned)*

> [!TIP]
> Together, `k`-of-`n` multisig signing and reproducible builds turn "trust the developer" into "check it yourself"—protecting both users and developers from coerced updates.

---

## 3. What already works in Credits' favour

- **24-hour Safety Vault with `emergency_cancel`:** genuine consumer protection against theft and scams.
- **Review screens before every money action:** the same "check before you pay" idea as UK confirmation-of-payee and authorised-push-payment fraud rules.
- **Viewing keys (`xcrivk1_`, `xcrfvk1_`):** users of the shielded pool can show their history to an auditor, accountant or court when they choose, with no backdoor for anyone else.
- **Fair launch:** no premine, no venture allocation and no token sale. Every Credit is earned. This keeps XCR as far as possible from being treated as a security. In 2025 US securities regulators said that protocol mining rewards are not securities transactions.
- **Post-quantum cryptography:** governments have set deadlines to retire RSA and elliptic-curve cryptography (NIST, roughly 2030–2035), so hybrid accounts and stealth addresses will read as foresight.

---

## 4. Questions for a lawyer before mainnet

1. Does AMLR's ban on anonymity-enhancing coins catch a coin that is private by default but has transparent public accounts for exchanges?
2. Does the project's operation of optional operator-run `--seed` nodes (the protocol itself ships zero hardcoded seed IPs or DNS hostnames and discovers peers serverlessly via Mainline DHT + LAN broadcast), `xcr-gateway`, or the explorer create any licensing obligation in the jurisdictions where its developers live?
3. Which entity, if any, should publish the apps, and in which jurisdiction?
4. Does the sealed work-per-credit rate, which refers to verified compute and not to goods or a national currency, keep XCR outside the asset-referenced token rules?
5. Does any default in the apps (a suggested arbiter, a default node, a featured exchange) put the project "in the middle" of users' payments?

Four more questions about cross-chain swaps with Bitcoin, Ethereum and XRP are in [BITCOIN_ETHEREUM_XRP.md](BITCOIN_ETHEREUM_XRP.md), section 5.5.

---

## 5. Key dates

| Date | Event |
| :--- | :--- |
| 30 Dec 2024 | MiCA and the EU Transfer of Funds Regulation (travel rule) fully apply |
| 1 Jan 2026 | EU DAC8 tax reporting begins |
| 16 Jul 2026 | FATF's targeted update brings DeFi into scope where a person has "control or sufficient influence" |
| 15 Sep 2026 | The US CLARITY Act fails a Senate procedural vote (49–50) |
| 30 Sep 2026 – 28 Feb 2027 | The UK FCA's authorisation window for crypto firms |
| 1 Jan 2027 | Official Credits Mainnet launch, 00:00 UTC (earlier if the network is ready) |
| 18 Jan 2027 | GENIUS Act standards apply to US payment stablecoin issuers |
| 2027 | First CARF exchanges of 2026 data between tax authorities |
| **10 Jul 2027** | **EU AMLR applies, including the ban on anonymity-enhancing coins** |
| 25 Oct 2027 | The UK's crypto-asset regime begins |
