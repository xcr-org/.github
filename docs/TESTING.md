<p align="center"><img src="../assets/brand/doc-banner.jpg" alt="Credits (XCR) — shield mark over vertical ∀ cryptographic and mathematical streams" width="100%" /></p>

# Credits (`XCR`) testing specification

**Applies to:** `core-0.5.7` (December 2026) · **Status:** active across all five layers · **Mainnet launch:** 1 January 2027 (`2027-01-01T00:00:00Z`)

> [!IMPORTANT]
> **Executive Summary — Five-Layer Assurance & Claims Enforcement**
> - **Zero unproven documentation claims:** Layer 1 (`crates/xcr-claims` + [CLAIMS.md](CLAIMS.md)) binds every factual promise in the docs to passing automated tests and fails CI if prose, status, or proofs drift.
> - **End-to-end real-node proof:** Layers 2–4 verify every safeguard inside the live node (`xcr-node`), across 7–20 node `xcr-testnet` chaos/soak meshes, and against adversarial exploit regressions and fuzzers (`xcr-bench-fuzz`).
> - **Millennium economics & crypto assurance:** Layer 5 (`xcr-sim`) simulates 1,000+ years of monetary and governance rules, backed by NIST/RFC/Wycheproof vectors, RustCrypto differential tests, and dudect-style constant-time checks.

This specification sets out how Credits proves that its code does what its documents say. It exists because a review in December 2026 found documented protections that were written and unit-tested but never called by the running node. The aim is that no document can promise something that a test does not prove, and that every safeguard is tested in the running network, not only in isolation.

The framework has five layers. Each change to the code or the documents must keep all of them passing.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/verification-pyramid-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/verification-pyramid-light.svg" />
    <img src="../assets/diagrams/verification-pyramid-dark.svg" alt="Credits (XCR) Five-Layer Verification Pyramid from Layer 1 Claims Ledger through Wiring, Multi-Node Network, Adversarial Attack, and 1,000-Year Simulation tests" width="100%" />
  </picture>
</p>

---

## 1. The claims ledger: documents tied to tests

1. **Every factual promise has an ID.** Each statement in the documents about what Credits does (for example "an ordinary payment hides sender, recipient and amount") is recorded in a ledger with a stable ID, such as `CLAIM-PRIV-01`, the document and section that make it, and its status: `active`, `planned` or `reserved`.
2. **Every active claim names its proof.** An active claim lists the tests that prove it. A planned or reserved claim lists none, and the document that makes it must say "planned" or "reserved" in the same words.
3. **CI enforces the link.** The check fails when:
   - an active claim has no test, or its test fails;
   - a test names a claim that is not in the ledger;
   - a document's wording about a claim's status disagrees with the ledger;
   - a claim's status changes without the document changing with it.
4. **Promotion is explicit.** A planned claim becomes active only in the commit that adds its passing tests and updates the document.

## 2. Wiring tests: the running node uses each rule

1. A rule that exists only in a library proves nothing about the network. For every safeguard and consensus rule in the ledger, at least one test drives the real node (`xcr-node`, through its request handlers and epoch seals) and observes the rule taking effect.
2. Each wiring test checks both sides: the case the rule must allow, and the case it must refuse. Examples:
   - a guardian action the rule must refuse is refused by the node;
   - a handle on an empty wallet dormant for five years is freed, and a handle on a funded wallet is kept;
   - once supply nears the supply line (a year of fees), the burn beyond issuance goes to the Security Endurance Pool instead ([SUPPLY_MANAGEMENT.md](SUPPLY_MANAGEMENT.md)).
3. A safeguard is listed as active in [LONG_TERM_SUSTAINABILITY.md](LONG_TERM_SUSTAINABILITY.md) only when its wiring test passes.

## 3. Network tests: real nodes, end to end

1. A harness starts a small network of real node processes on one machine (7 to 20 nodes) on a private network, with controllable clocks, latency and packet loss.
2. Scripted scenarios run against it from start to finish, including:
   - payments, private payments and their disclosure through viewing keys;
   - epoch seals, committee rotation and the reward split, including forwarding pay;
   - contract operations confirming at the seal;
   - a node crashing and rejoining, catch-up sync, and a network split and heal;
   - a signed release spreading in waves, and a desktop update prompt;
   - the Mainnet genesis unlock from a Bitcoin header chain.
3. Every claim about how the network behaves as a whole is proven here, not only piece by piece.
4. **Harness implementation (`crates/xcr-testnet`):**
   - Starts 7 real node processes by default (up to 20) on loopback, each with its own data folder and port on the development network profile.
   - Routes all peer traffic through an in-harness relay that injects latency, jitter, packet loss, and network partitions/heals.
   - Scenarios live in `crates/xcr-testnet/tests/network.rs`, alongside multi-node chaos and launch-soak suites in `chaos_soak.rs`, `deep_chaos_soak.rs` (`deep_chaos_1..6`), and `adversarial_launch_soak.rs`, plus end-to-end launch rehearsal tests in `crates/xcr-cli/tests/diamond_launch_e2e.rs`.
   - Clocks cannot be controlled yet: a node reads the operating system's clock and has no setting to change it.

## 4. Attack tests: every known weakness

1. Each known weakness, and each weakness found later, becomes a test that attempts the attack against the real node and must fail. Examples:
   - farming free transfers by hopping one coin through new Accounts;
   - catch-up sync that adopts a ledger without a seal certificate;
   - spoofed handshakes that force expensive key exchanges;
   - forged or colluding forwarding receipts, and deliberately slowing the network to raise forwarding pay;
   - a release signed by too few keyholders, or a release that 85% of compute has not backed.
2. Randomised fuzzing covers every wire format, request handler and stored record, so that inputs nobody thought of are tried too.
3. A weakness that is known but not yet fixed is recorded in the ledger as an open claim with its attack test marked expected to fail, so it cannot be forgotten.
4. The attack tests run against a test network of real nodes in `crates/xcr-testnet/tests/attacks.rs`, supplemented by the adversarial partition/equivocation/flood/WAL-crash scenarios in `crates/xcr-testnet/tests/chaos_soak.rs`, `crates/xcr-testnet/tests/deep_chaos_soak.rs` (`deep_chaos_1..6`), `crates/xcr-testnet/tests/adversarial_launch_soak.rs`, and `crates/xcr-cli/tests/diamond_launch_e2e.rs`.

## 5. Long-horizon simulations: 1,000 years and more

1. A fast, deterministic simulator runs the economic and permanent rules over at least 1,000 years of epochs: issuance and the tail, the fee burn and the supply line, the Security Endurance Pool, the forwarding thermostat with its self-adjusting target, floor and ceiling, handle expiry, and the release rule that keeps the keys on the send decision and requires 85% of compute before a node installs.
2. Each rule is run under growth, collapse, sudden shocks, sustained attack and extreme latency, and checked for overflow, drift and stuck states.
3. Results, including charts, are kept with the release as evidence. A permanent rule is not activated until its simulations pass, because it cannot be corrected later.

---

## Cryptography: vectors, differential tests and constant-time tests

`xcr-crypto` implements its primitives from scratch, so besides the five layers it is checked three ways. None of them is a proof; the independent cryptography audit ([SECURITY.md](SECURITY.md) §4) is still needed.

1. **Official test vectors, inside `cargo test`:**
   - **NIST & RFC suites:** The full NIST CAVP SHA-3/SHAKE suite, every NIST ACVP ML-KEM (FIPS 203) and ML-DSA (FIPS 204) key-generation, signing, verification, encapsulation, and decapsulation vector (`crates/crypto/xcr-crypto/tests/fips20{2,3,4}_nist_vectors.rs` in `xcr-protocol`, files unmodified in `xcr-crypto/tests/vectors/` with provenance), plus RFC vectors for SHA-256, X25519, ChaCha20-Poly1305, BLAKE2b, and Argon2id.
   - **C2SP Wycheproof suite:** Covers ML-KEM-768, ML-DSA-65 verification, X25519, and ChaCha20-Poly1305 (`crates/crypto/xcr-crypto/tests/wycheproof_vectors.rs` in `xcr-protocol`; Apache-2.0, files unmodified in `xcr-crypto/tests/vectors/wycheproof/` with upstream licence and pre-use SHA-256 checks).
   - **Edge-case coverage:** Catches wrong-length, non-canonical, and unreduced keys, malleated ciphertexts, bit-flipped signatures, malformed hint encodings, norm-bound violations, over-long contexts, and low-order X25519 points.
   - **Enforcement & scope:** Every case must match its expected outcome, and stealth-address senders must refuse invalid ML-KEM and low-order X25519 keys. Wycheproof's Ed25519 set is excluded because `xcr-crypto` uses Credits' own Curve25519 Schnorr construction rather than RFC 8032 Ed25519.
2. **Differential tests against independent implementations** (`tools/differential`, CI job `differential`):
   - Random inputs run through both `xcr-crypto` and RustCrypto (`ml-kem`, `ml-dsa`, `sha2`, `sha3`, `shake`, `blake2`, `chacha20poly1305`, `argon2`) plus `curve25519-dalek` / `x25519-dalek`.
   - Every output byte and accept/reject decision must agree across all three ML-KEM and ML-DSA parameter sets (including implicit rejection and tampered signatures), scalar/point arithmetic, and point decoding (where `xcr-crypto` also refuses non-canonical encodings dalek accepts).
   - NIST ACVP key-generation vectors and Wycheproof ML-KEM-768 encapsulation, ML-DSA-65 verification, and X25519 vectors run through both implementations and must produce the expected result.
   - `tools/differential` is an isolated Cargo workspace with its own `Cargo.lock`, keeping `xcr-core` completely free of third-party crates.
3. **Statistical constant-time tests** (`crates/xcr-bench-fuzz/src/bin/ct_timing.rs`, CI job `constant-time`):
   - A dependency-free dudect-style harness that interleaves fixed-secret and fresh-random runs and compares them with Welch's t-test.
   - Covers tag comparison, ChaCha20-Poly1305 tag checks, X25519, Edwards fixed- and variable-base multiplication, Schnorr signing, ML-KEM-768 decapsulation (valid vs. rejected ciphertexts, fixed vs. random message, fixed vs. random secret key, prepared keys), and ML-DSA-65 signing. Key generation is excluded because FIPS 203 and FIPS 204 permit variable-time rejection sampling.
   - A target fails above `|t| = 10` in two consecutive runs (a conservative threshold for noisy shared CI machines). While this checks timing on that machine and compiler rather than proving universal constant-time execution, it caught a real leak (now fixed) where LLVM's x86 `cmov` converter turned ML-KEM's masked conditional subtraction into data-dependent branches inside the NTT.

**Frozen key derivation.** Golden vectors pin what one public test recovery phrase produces, so any derivation change fails CI ([UPGRADES.md](UPGRADES.md) §8, CLAIM-REL-07): `crates/xcr-wallet/tests/frozen_seed_derivation.rs` in `xcr-core` and `crates/xcr-multichain/tests/frozen_seed_derivation.rs` in `xcr-ui`.

Shipping apps offer Bitcoin and Litecoin, while the same vectors also pin Ethereum, Base, Arbitrum, Solana, and XRPL so a later review can enable them without changing any address.

A Valgrind-based check (ctgrind / TIMECOP, marking secrets as undefined memory) is not used: it needs Valgrind client requests, which `xcr-crypto` cannot make without `unsafe` code or a third-party crate.

---

## When each layer runs

| Layer / Workflow | Every push & PR | Every merge to `main` | Nightly (`03:00 UTC`) | Before a release |
| :--- | :---: | :---: | :---: | :---: |
| 1. Claims ledger (`xcr-claims`, `ci.yml`) | Yes | Yes | Yes | Yes (`--require-launch`) |
| 2. Wiring, unit, differential & constant-time tests (`ci.yml`) | Yes | Yes | Yes | Yes |
| 3. Network & chaos tests (`xcr-testnet`, `ci.yml` / `nightly.yml`) | | Yes (`network-tests`) | Yes (two 20-node soak tests in `xcr-testnet/tests/network.rs`) | Yes |
| 4. Attack tests & fuzzing (`xcr-testnet`, `xcr-bench-fuzz`) | Yes (`xcr-bench-fuzz`) | Yes (`xcr-testnet`) | Yes | Yes |
| 5. Long-horizon simulations (`xcr-sim`, `ci.yml`) | Yes | Yes | Yes | Yes |
| 6. Reproducible double-build (`reproducible.yml`) | Build-affecting PRs/pushes | Build-affecting pushes | Yes | Yes (`release.yml`) |
| 7. Credits Console (`xcr-console` `ci.yml` & `build.yml`) | Yes (`ubuntu-22.04`, `windows-latest`, `macos-15`) | Yes | | Yes (`build.yml` on `v*` tags) |

## Genesis behavior

These rules hold at genesis. Each one is by design.

- Relay rewards are active from Mainnet genesis: `edge_relay_rewards` is enabled and verified relay shares settle in the forwarding pool. This is by design.
- The live state commitment at genesis is 256 bits. This is by design.
- The genesis minimum base fee stays above the one-bit floor. This is by design.

## Launch readiness

A launch-readiness report lists every claim in the ledger with its status and test results:

- Run `cargo run -p xcr-claims -- check` to validate every anchor and test binding.
- Run `cargo run -p xcr-claims -- report --require-launch` (invoked as a hard gate by `release.yml` on non-testnet tags) to print the report and fail if any launch-required claim is not active.

Mainnet ships only when every launch-required claim is active and proven, and every launch-blocking attack test passes.

## Ongoing discipline

1. Keep the claims ledger (`crates/xcr-claims`, [CLAIMS.md](CLAIMS.md)) and its CI check in lockstep with every documentation and code change.
2. Exercise every active consensus and node safeguard through real-node wiring and `xcr-testnet` harnesses.
3. Make each code change test-first: write the failing claim test, then the code, then promote the claim.
4. Keep attack tests (`crates/xcr-testnet/tests/attacks.rs`) and 1,000-year simulations (`crates/xcr-sim`) passing alongside the changes they cover.
