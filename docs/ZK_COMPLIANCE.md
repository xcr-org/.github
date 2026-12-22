<p align="center"><img src="../assets/brand/doc-banner.jpg" alt="Credits (XCR) — shield mark over vertical ∀ cryptographic and mathematical streams" width="100%" /></p>

# Credits (`XCR`) privacy and compliance specification

**Version:** 0.5.7 (December 2026) · **Crates:** `xcr-crypto`, `xcr-bulletproofs`, `xcr-stark`, `xcr-stark-circuits` (in `xcr-protocol`) and `xcr-sdk`, `xcr-wallet` (in `xcr-core`)

This specification describes how Credits keeps everyday payments private, and how users can still show a regulated merchant or institution what it needs to know without giving anyone standing access to their finances.

> [!IMPORTANT]
> **Executive Summary — Privacy and Compliance Without Backdoors**
> - **For bankers and regulators:** Credits provides selective, user-initiated transparency without base-layer `freeze()` or `blacklist()` keys. Users can prove funds originate from a published clean set via zero-knowledge **Proofs of Innocence** (`CleanOriginProof`), share read-only **viewing keys** (`xcrivk1_` / `xcrfvk1_`) for audits, attach encrypted **ISO 20022 / IVMS101** receipts (`xcrreceipt1_`), and custodians can publish constant-time, curve-free post-quantum **Proofs of Reserves** (`PqSolvencyProof`).
> - **For privacy engineers:** Everyday payments are **private by default from Mainnet genesis** (`2027-01-01T00:00:00Z`, `ProtocolRules::shielded_pool_deposits: true`), hiding sender, recipient, and amount with post-quantum Goldilocks STARKs (`xcr-stark`, Suite `0x01` SHA-256 and Suite `0x02` SHA3-384) and ML-KEM-768 note encryption, settling in ~150–250 ms via fast-path nullifier certification with strict on-chain turnstile conservation.

### At-a-Glance Guide

| Audience | What you need to know | Start here |
| :--- | :--- | :--- |
| **Financial executives & regulators** | How selective disclosure, clean-set Proofs of Innocence, and ISO 20022 / IVMS101 receipts work without standing surveillance | [§1 Principle](#1-the-principle-everyday-privacy-that-works-with-commerce) · [§4 Proofs of Innocence](#4-proofs-of-innocence-privacy-pools) · [§5 ISO 20022 receipts](#5-encrypted-iso-20022-receipts-optional) |
| **Merchants, exchanges & custodians** | Private refunds, verifiable payment receipts, viewing-key audits, and post-quantum Proof of Reserves | [§5.1 Wallet-to-shop receipts](#51-receipts-sent-wallet-to-shop-xcrreceipt1_) · [§6 Proof of reserves](#6-private-proof-of-reserves) |
| **Privacy & cryptography engineers** | Hybrid stealth addresses, compact plaintext mode (`IFR-11`), STARK shielded pool mechanics, turnstile invariants, and carry-forward proofs | [§2 Base-layer privacy](#2-base-layer-privacy) · [§3 Shielded pool](#3-the-shielded-pool-xcr-stark-and-xcr-stark-circuits) · [§4 Proofs of Innocence](#4-proofs-of-innocence-privacy-pools) |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/privacy-compliance-tiers-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/privacy-compliance-tiers-light.svg" />
    <img src="../assets/diagrams/privacy-compliance-tiers-dark.svg" alt="Credits (XCR) privacy and compliance tiers: private-by-default shielded pool payments, voluntary viewing keys and ISO 20022 receipts, edge-verified Proofs of Innocence, and curve-free post-quantum Proof of Reserves" width="100%" />
  </picture>
</p>

---

## 1. The principle: everyday privacy that works with commerce

Cash has two qualities people value:

1. **Direct ownership.** Money in your wallet is under your control.
2. **Everyday confidentiality.** Buying something doesn't publish your savings or your history.

Regulated merchants, employers and institutions, for their part, often need assurance that a payment isn't from stolen or sanctioned funds. Credits serves both:

- **The base layer offers private payments** (stealth addresses, section 2, and a shielded pool, section 3) and has no `freeze()` or `blacklist()` keys.
- **Users prove what's needed, when it's needed.** A Proof of Innocence (section 4) shows that funds come from a published set of clean deposits, without revealing balances, counterparties or identity. Viewing keys let a user show an auditor their history, by choice.

The regulatory side of this is covered in [FINANCIAL_REGULATION.md](FINANCIAL_REGULATION.md).

---

## 2. Base-layer privacy

**Private by default (active from Mainnet genesis).** Private-by-default payments are active from Mainnet genesis as well as on the practice network and development networks (`ProtocolRules::shielded_pool_deposits: true`, section 3).

Every ordinary payment hides its sender, recipient, and amount by default. Only the user can open their own payments to an auditor, tax agent, or authority—through viewing keys and per-payment receipts they choose to share.

On any custom schedule with deposits disabled, an ordinary payment (`FastTransfer`) shows its sender and amount, a stealth address hides only the recipient, and the wallet says so in one line before it pays (`xcr_wallet::private_default`).

How it works:

- **Genesis-enabled STARK privacy.** Shielded-pool deposits ship open from Mainnet Epoch 0 (`ProtocolRules::shielded_pool_deposits: true`), supporting:
  - Suite `0x01` (SHA-256, `MAX_POOL_TX_BYTES = 100 KiB`) and Suite `0x02` (SHA3-384, `MAX_POOL_TX_BYTES_PQ128 = 256 KiB`) STARKs;
  - 60-bit note range checks, native-only `asset_id == ZERO`, on-chain turnstile conservation checks, and `CleanSet` (`XCS3`).
  - On any custom schedule with `shielded_pool_deposits: false`, an ordinary payment falls back to a public Account payment and the wallet states so explicitly.
- **Every ordinary payment is a pool spend.** The wallet pays from its shielded notes (section 3). The spend is final in one round trip—about 150–250 ms after it is sent—when the committee certifies its nullifiers, and settles into the note tree when the epoch is sealed ([CONSENSUS_PONC.md](CONSENSUS_PONC.md) §4.3.1). Making the proof comes first, on the device (below).
- **Public Accounts remain explicit.** Public Accounts stay available for mining rewards, exchanges, and anyone who chooses public payments. A public send is an explicit choice in the wallet and the CLI (`--public`), never a silent fallback:
  - Paying a public address without `--public` is refused with a prompt asking for the payee's private address (`address/shielded:`, from `xcr-cli pool-keys`).
  - Passing `--public` to a private address is refused as well.
  - A wallet whose shielded notes cannot cover a payment says so and offers to shield first (`xcr-cli pool-shield`).
- **Auto-shielding from an Account.** Mining rewards arrive in the miner's Account. The wallet moves funds into the pool (a deposit: a contract operation charged to the Account's daily limit and confirmed at the next seal) up to a user-configured private balance target, which defaults to the Account's daily limit.
  - **Safety split:** Funds above the target stay in the Account under its daily limit and Safety Vault rescue, preserving theft protection over most of a large balance.
  - **Automatic top-up:** Because `shielded_pool_deposits` is `true` from Mainnet genesis (section 3), private-by-default routing and auto-shielding are active from Epoch 0.
    - Whenever the wallet contacts a node to check its balance or make a private payment (while deposits are open at that node's epoch), it makes one deposit for the gap up to the target—capped by what the Account holds and its daily limit allows, and skipped when that amount does not exceed the fee.
  - **Configuration:** A public payment does not shield first, since it pays from the Account. The target is stored beside the wallet (`xcr-cli pool-target --amount <XCR>`); setting it to `0` turns auto-shield off.
- **Fees.** A pool spend pays the network minimum fee from inside the pool. The three free transfers a day belong to an Account and do not apply to pool spends, which name no account to count them against.
- **Proving on phones.** A one- or two-note spend proof takes about 1.3 s on the reference desktop (`xcr-stark`, release build); on a phone it is expected to take a few seconds. It is made before sending and is not part of the confirmation time. A wallet keeps its notes consolidated so that a payment needs at most two of them.
- **How a recipient confirms receipt.** The recipient's wallet queries a node for the spend's status (`GetPoolSpendStatus`, using the transaction id from the sender's receipt, section 5.1).
  - Once final, the node returns the spend's certificate epoch and encrypted outputs; the wallet decrypts its output with its incoming viewing key and displays the payment as received (`xcr-cli pool-status --to <TX_ID>`). The note becomes spendable once the next seal places it in the tree.
- **User-controlled disclosure only.** No node, validator, or issuer holds a key that opens a payment:
  - **Viewing keys (`xcr-cli pool-keys`):** Export an incoming viewing key (`xcrivk1_`, every payment received) or full viewing key (`xcrfvk1_`, every payment received and sent, yielding full balance and history) so an auditor, tax agent, or authority can scan the pool (`xcr-cli pool-audit`).
  - **Single-payment receipts:** To prove one payment and nothing else, share that payment's receipt (section 5.1). Neither a viewing key nor a receipt can spend.

> [!TIP]
> **Practical takeaway for privacy users:** Everyday spends route through the shielded pool automatically, while funds above your private balance target stay protected in your Account under its daily limit and Safety Vault rescue. You never need to expose your full wallet history to prove a single payment.

### 2.1 Stealth addresses (`address/private:`)
A recipient publishes a reusable stealth address made of three parts: an X25519 scan key, an ML-KEM-768 scan key, and the commitment to a hybrid (Schnorr + ML-DSA-65) spend key. To pay it:

1. **Shared secret.** The sender makes an ephemeral X25519 key pair **and** an ML-KEM-768 encapsulation to the recipient. Both shared secrets go into one combined secret $s$, bound to the ephemeral key, the ciphertext and the spend commitment.
2. **What the exchange produces:**
   - **A one-byte view tag,** a quick first check on each payment. The wallet has to recover $s$ before it can check the tag, which costs one ML-KEM decapsulation (about 80 µs) per payment. A cheaper pre-filter from the X25519 half alone would leak a little to a quantum attacker, so it isn't used. Instead, wallets check payments on every core and skip the ones they've already ruled out.
   - **A one-time address,** which can't be linked to the recipient or to other payments to them, even by a quantum attacker who breaks X25519.
   - **An independent memo key** (`XCR.STEALTH.MEMO_KEY.V2` sealing ChaCha20-Poly1305), derived directly from the X25519 + ML-KEM shared secrets rather than from the claim witness published on spend, so claiming an output never reveals its encrypted memo.
3. **Claiming.** The recipient claims with a hybrid signature, so the sender, who knows $s$, still can't take the funds back.

A full private address is 1,248 bytes (`2,520` characters in `address/private:…`; shielded pool addresses use `address/shielded:…`). Wallets can instead share a **short code** (`xcrsid1_…`): the payer's wallet fetches the full address from the network and checks it against the code's hash, so a dishonest node can't redirect the payment.

### 2.2 Pedersen commitments, Bulletproofs and compact plaintext mode (`IFR-11`)

An ordinary fast-path payment (`FastTransfer`, `BatchFastTransfer`, or `DirectStealthTransfer`) shows its amount in clear; its stealth address hides the recipient. Hiding sender, recipient and amount together is what the shielded pool (§3) is for.

Under **`IFR-11`** (compact plaintext mode, active across `xcr-node` and `xcr-wallet`), plaintext-amount `FastTransfer`, `BatchFastTransfer`, and `DirectStealthTransfer` payments carry a **0-byte** `bulletproof_672` paired with a deterministic plaintext commitment (`plaintext_fast_transfer_commitment` / `plain_wire_value_commitment`).

Validators check `amount + fee` with checked 128-bit arithmetic (`Amount(u128)`) without running unnecessary 672-byte Bulletproof IPA verification (`crates/xcr-node/src/mesh_node/payment_verify.rs`).

Optional 672-byte `BulletproofRange64` payloads remain accepted on legacy `FastTransfer` envelopes (decoded strictly in the prime-order subgroup) and are used by `ConfidentialTransferProof`. Proof of reserves (§6) is 100% curve-free Goldilocks STARK.

<details>
<summary><strong>Technical Deep-Dive: Curve25519 Pedersen Commitments &amp; Bulletproofs Math</strong></summary>

For confidential-amount proofs and legacy proof-of-reserves, Credits commits to amounts on Curve25519 ($-x^2 + y^2 = 1 + d x^2 y^2 \bmod 2^{255}-19$, subgroup order $\ell$):

$$C(v, \gamma) = v \cdot B + \gamma \cdot H$$

Here $H = 8 \cdot \text{HashToCurve}(\text{"XCR.PEDERSEN.H.V1"})$, which has no known discrete logarithm relative to $B$.

1. **Range proofs** (`BulletproofRange64`). A logarithmic Bulletproof shows $v \in [0, 2^{64})$ in **672 bytes**, using six inner-product folding rounds $(L_j, R_j)_{j=1..6}$.
2. **Balance** (`ConfidentialTransferProof`). Validators check that value is conserved directly on the commitments, with a Schnorr proof on $H$:

$$\sum C_{\text{in}} - \sum C_{\text{out}} - \text{fee} \cdot B = r_{\text{excess}} \cdot H$$

</details>

---

## 3. The shielded pool (`xcr-stark` and `xcr-stark-circuits`)
For users who want sender, recipient and amount all hidden, with protection that survives quantum computers:

- **Notes.** Each note is a hash commitment to its owner, value and randomness, held in a depth-32 Merkle tree built with the RPO hash. Spending reveals only a **nullifier**, bound to the note and its position in the tree.
- **The spend proof.** One zero-knowledge STARK—supporting both Suite `0x01` (SHA-256, `MAX_POOL_TX_BYTES = 100 KiB`) and Suite `0x02` (SHA3-384, `MAX_POOL_TX_BYTES_PQ128 = 256 KiB`)—proves, for up to two inputs and two outputs:
  - that the spender owns each input;
  - that each input is in the tree;
  - that each nullifier is correct;
  - that each output's value is below $2^{60}$;
  - and that inputs minus outputs equals the public amount entering or leaving the pool.
  The proof is bound to the rest of the transaction, so it is also the spend authorisation, and no public key is revealed.
- **Encrypted notes.** Each output's contents are encrypted to its recipient with ML-KEM-768, and V3 notes support `out_ciphertext` up to `MAX_OUT_CIPHERTEXT_BYTES = 2,352` bytes for outgoing viewing key (OVK) recovery and Oblivious Message Retrieval (OMR).
  - Tagged addresses (`SpendingKey::tagged_address`) attach an ephemeral X25519 public key and a 1-byte view tag (`NOTE_FLAG_X25519_VIEW_TAG = 0x8000`) authenticated inside the note MAC and STARK proof binding, keeping payload confidentiality 100% ML-KEM-768 keyed.
- **Viewing keys.**
  - The **incoming viewing key** (`xcrivk1_`) finds and decrypts every note sent to a wallet.
  - The **full viewing key** (`xcrfvk1_`) also recognises the wallet's own spends, so an auditor can check its whole balance and history.
  - Neither key can spend.
- **Scanning.** A wallet scans notes locally with its incoming viewing key (`PreparedMlKemDecapsKey`), on every core, so no node learns which notes are the wallet's. For tagged notes, the 1-byte X25519 view tag skips ~255/256 unrelated notes before running ML-KEM-768 decapsulation, while untagged V1 notes remain backward-compatible. An encrypted local cache ensures later scans fetch only new notes.
- **Turnstile.** The pool's public balance limits every withdrawal, so even a forged proof cannot take out more than went in.
  - The balance is an exact count of bits in the ledger and in its state root, so every node holds the same figure and checks it when applying the seal.
  - A deposit adds its exact amount; a withdrawal, estate sweep, and fee each subtract theirs with checked, non-wrapping arithmetic.
  - The ledger re-verifies that no pool record creates money both on write and on start-up WAL replay, and a syncing node adopts the pool total only inside a committee-certified state root.
- **Fast confirmation (active).** On networks with `fast_pool_spends` enabled (development networks, Mainnet from genesis, and the practice network from epoch 1,000,000), a spend moving money within the pool or out to an Account is final once the committee certifies its nullifiers in one round trip.
  - It settles at the epoch's seal, which must list every spend the committee voted for ([CONSENSUS_PONC.md](CONSENSUS_PONC.md) §4.3.1). Deposits into the pool remain contract operations confirmed at the seal.

**Open on Mainnet from genesis.** Under the permanently frozen protocol rules (`crates/consensus/xcr-consensus/src/rules.rs`), `shielded_pool_deposits` is `true` from Mainnet genesis as well as on the practice network and local development networks, with no deposit cap beyond the Account daily limit. Stealth payments (section 2.1) also work from day one.

On any custom or test schedule where `shielded_pool_deposits` is `false`, nodes refuse deposits (`crates/contracts/xcr-state-transition/src/pq_pool.rs`) while spending and withdrawing existing notes are never gated, so nobody's notes can be shut in.

> [!NOTE]
> **Turnstile Supply Guarantee:** Even if an adversary somehow forged a zero-knowledge spend proof, the on-chain turnstile strictly caps cumulative withdrawals at cumulative deposits in checked integer bits—making hidden inflation mathematically impossible.

---

## 4. Proofs of Innocence (Privacy Pools)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/zk-proof-of-innocence-flow-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/zk-proof-of-innocence-flow-light.svg" />
    <img src="../assets/diagrams/zk-proof-of-innocence-flow-dark.svg" alt="Credits (XCR) Proof of Innocence (CleanOriginProof) and carry-forward flow between payer, clean-set publisher, regulated recipient, and neutral validators" width="100%" />
  </picture>
</p>

> [!TIP]
> **Practical takeaway for banks, exchanges &amp; regulated merchants:** You can require a `CleanOriginProof` against any compliance or regional clean-set root you trust (`xcr-cli pool-accept-clean`) before submitting a payment. You verify clean provenance cryptographically at the edge without learning the payer's balance, history, or identity—while base-layer validators stay completely neutral.

When paying a regulated merchant, payroll provider or institution:

1. **Clean sets, published at the edge.** Compliance groups, security researchers, or regional institutions publish Merkle roots $R_{\text{clean}}$ of pool notes they consider clean—checked deposits excluding known theft or ransomware proceeds, plus carried-forward outputs (item 6) whose inputs all proved clean against their set.
   - Each leaf binds a note to its exact pool position: $H(\mathit{cm}, \mathit{position})$, so another note sharing the commitment at a different position is not clean.
   - A publisher retains every root it has published, and a proof against any of them counts. Validators stay neutral: only the receiving party (and the publisher during carry-forward) checks a root.
2. **The proof.** **Zero-knowledge proof** (`xcr_stark_circuits::CleanOriginProof`), active for shielded-pool payments. For each spent note, the payer's wallet proves in a STARK that:
   - it holds the note, and the note at its pool position is a leaf of $R_{\text{clean}}$;
   - the same note at the same position opens the payment's public spend nullifier;
   - the proof is bound to the payment's transaction id.

   The wallet (`xcr-wallet`, `build_innocent_payment`) spends only notes from the clean set, never merges notes first, and hands the recipient the payment and its proofs (`xcr_stark_circuits::association_set_proof::PoolInnocence`, about 68 KB per spent note) without submitting it (`xcr-cli pool-pay-clean`).
3. **What the recipient checks.** The recipient's wallet (`accept_innocent_payment`; `xcr-cli pool-accept-clean`) verifies that there is one proof per spent note—each naming that note's nullifier and this transaction against an accepted clean set—and that the payment's spend proof and every clean-origin proof verify.

   Only then does it submit the payment, accepting the funds only if the network accepts that exact transaction (a node already holding it counts). This guarantees:
   - a proof about a clean note can't vouch for a payment that spends another note;
   - a proof can't be moved to another transaction;
   - a clean note vouches for one payment only, because its nullifier can be spent once;
   - a payer can't show the recipient one payment and settle another, because the shown payment is the one submitted.
4. **What the recipient learns.** The clean-set root, the spend nullifiers (already public in the transaction), one exclusion nullifier per note and the proofs. It learns no Merkle path, leaf, leaf position, note commitment, value or owner. Validators never see or check the proof.
5. **Public payments.** A payment from a public Account spends no note, and its source is public, so it carries no Proof of Innocence. The earlier membership proof that the SDK attached to fast-path payments was not bound to the funds being spent and revealed the leaf, so it has been removed.
6. **Carry-forward.** Active today: proofs carry forward to a payment's outputs, so received money and change can prove clean again without any consensus change. Either party sends the payment and its proofs to the set's publisher (`xcr-wallet`, `admit_innocent_payment`; `xcr-cli pool-carry-forward`).

<details>
<summary><strong>Technical Deep-Dive: Publisher Carry-Forward Admission Rules</strong></summary>

Because a payment's outputs (the recipient's note and the payer's change) are new notes not yet in any clean set, the publisher adds the outputs to its set only when:

- every note the payment spends carries a valid proof against a root this publisher has published (a proof against another set, or one that leaves a spent note uncovered, adds nothing);
- every proof is bound to this payment (a proof replayed from another payment adds nothing);
- the network has accepted this very payment;
- each output commitment appears exactly once in the pool, so its position is unambiguous.

The publisher then adds $H(\mathit{cm}, \mathit{position})$ for each output; re-submitting an already carried-forward payment adds nothing. The publisher learns only what is already public (the payment, its nullifiers, output commitments, and pool positions) plus the zero-knowledge proofs—never which leaf was spent, the amounts, or the owners. No consensus change is involved.

</details>

---

## 5. Encrypted ISO 20022 receipts (optional)

For receipts, invoices, payroll and accounting, a payment can carry an end-to-end encrypted `Iso20022Memo`:

| Field | Contents |
| :--- | :--- |
| `message_id` | A receipt or settlement reference (for example, a `pacs.008` or `remt.001` identifier) |
| `purpose_code` | A four-letter ISO 20022 purpose code (`GDDS` goods, `SALA` salary, `SUPP` supplier) |
| `jurisdiction` | An optional ISO 3166 region code for the merchant's accounts |
| `invoice_ref` | An order or invoice reference |
| `tax_amount` | The VAT or GST included, in XCR |

The receipt is encrypted with a key shared by the sender and recipient (`XCR.ISO20022.ENC.V1`), so only they can read it. A user can export a per-receipt view key to share one receipt with an accountant or auditor.

### 5.1 Receipts sent wallet to shop (`xcrreceipt1_`)

A wallet can also hand a shop or exchange a fuller receipt after paying (`xcr_sdk::payment_receipts`). It is sealed to the recipient's private address: a fresh hybrid X25519 + ML-KEM-768 encapsulation, exactly as for a private payment, keys ChaCha20-Poly1305 (`XCR.RECEIPT.KEY.V1`). Only the holder of that address's scanning key can open it, and it never touches a node. It carries:

| Part | Contents |
| :--- | :--- |
| Payment evidence | For a private payment, the transfer exactly as signed and the output it paid: the shop recomputes the transaction id, checks the output opens with its own scanning key, and asks a node that the transaction is final. For a transfer to a public account, its transaction id, sender and amount, which the exchange matches to the deposit. |
| Invoice and ISO 20022 fields | The invoice reference and, optionally, an `Iso20022Memo` |
| Travel rule | Optional IVMS101 originator and beneficiary details and both exchanges' names; exported as IVMS101 JSON |
| Return address | Optional: a one-time private output the customer's wallet made out to itself, with a sealed note |

**Private refunds.** The return address is a complete stealth output (one-time address, ephemeral keys, KEM ciphertext, view tag) that the customer's wallet derived to its own private address.

A shop refunds by paying that output and announcing it with the customer's pre-sealed note. The customer's ordinary scan finds it, and on chain it looks like any other private payment. The shop never learns an address the customer uses again. One refund per return address.

**Kept private:** the receipt's contents from everyone but the recipient; the customer's long-term addresses from the shop.

> [!TIP]
> **Practical takeaway for exchanges &amp; merchants:** `xcrreceipt1_` lets you collect Travel Rule (IVMS101) and ISO 20022 invoice metadata directly from the customer's wallet—sealed end-to-end with X25519 + ML-KEM-768 and never posted on-chain—while enabling seamless one-time private refunds.

---

## 6. Private proof of reserves

A business holding customers' XCR can prove it holds at least what it owes them without showing what it owes or to whom (`xcr_sdk::reserves`).

1. **Liabilities (curve-free post-quantum Merkle-sum tree).** Each customer balance `b_i <= 2^60 - 1` is mapped into a curve-free `RPO-256` Merkle-sum tree (`PqCustomerTree`) under a salted customer tag (`XCR.RESERVES.CUSTOMER.V1`) and salted Goldilocks field limbs (`XCR.RESERVES.PQ_SALT.V1`).
   - Leaves are shuffled and may be padded with zero balances to hide the customer count.
   - Every internal node binds its children's hashes and checked 60-bit subtree sums up to `customer_tree_root`.
2. **Assets.** Each public account counted signs an ownership proof (`xcrown1_`, hybrid Schnorr + ML-DSA-65) over a challenge naming the report, `as_of_unix`, `customer_tree_root`, `entry_count`, and the asset total `A`, so a proof can't be reused in another report. Account balances are public.
3. **Solvency proof (Goldilocks STARK).** A deterministic two-cycle Goldilocks STARK (`PqSolvencyProof`, `PqSolvencyAir`) proves algebraically—with zero elliptic-curve commitments—that `left_sum + right_sum + surplus == A` with 3×60-bit range proofs bound directly to `customer_tree_root` and `liability_commitment`.

**Verification.** A verifier checks the `PqSolvencyProof` in constant time (< 1 ms, independent of customer count), verifies each hybrid ownership proof against the challenge, and reads each account's live balance from a node (it must still hold at least what was counted). Legacy curve-based V1/V2 reports are refused.

**Customer inclusion check.** Each customer receives an entry (`xcrreserve1_`, V2) carrying their `PqCustomerSumSibling` Merkle-sum path and verifies it against their own customer id and minimum expected balance (`check_entry`):
- The leaf's tag is recomputed from the id the customer supplies (not one written in the entry), and the Merkle-sum branch must open to `customer_tree_root` at the declared index and depth with at least the expected balance.
- An entry made for another customer, with a tampered sibling sum, or counting less is refused, preventing one leaf from being handed to multiple customers. The verifier also refuses any report with a duplicate customer tag or duplicate account.

> [!NOTE]
> **Disclosure Scope &amp; Snapshot Limits**
> - **Kept private:** every customer's balance and identity, and the total owed (so also the surplus).
> - **Shown:** the accounts counted and their balances (public on chain anyway), and the number of leaves (padding can blur it).
> - **Limits:** a report is a snapshot. A verifier sees today's balances, so funds moved out afterwards are caught, but funds borrowed for the moment of the check are not. Customers who never check their entry give no assurance that their own balance was included. A business could omit liabilities it owes to people who don't check.
