## Summary

<!-- Describe what this PR changes, why it is needed, and link any related issue or proposal. -->

> **Security notice:** Never open a public pull request for an unpatched security vulnerability. Report security issues privately via [GitHub Security Advisories](https://github.com/xcr-org/xcr-core/security/advisories/new) or encrypted email per [`SECURITY.md`](https://github.com/xcr-org/.github/blob/main/SECURITY.md).

## Protocol Boundary & Freeze Checklist

- [ ] **Mainnet invariants preserved:** Launch date remains `2027-01-01T00:00:00Z` (`MAINNET_GENESIS_UNIX = 1_798_761_600`, `xcr-mainnet-2027`); no Genesis feature flag disabled, stubbed, or silently bypassed.
- [ ] **`xcr-protocol` boundary respected:** No consensus rule, fee formula, wire magic, `domain_hash` tag, KDF, or custody/storage codec duplicated outside `xcr-protocol`; no OS I/O, `HashMap`/`HashSet`, floats, global mutable state, or `[OPERATIONAL-MUTABLE]` config placed inside `xcr-protocol`.
- [ ] **`Post-Launch Change Impact` header verified:** Boundary-sensitive files carry accurate tags per [`POST_LAUNCH_CHANGE_BOUNDARIES.md`](https://github.com/xcr-org/.github/blob/main/docs/POST_LAUNCH_CHANGE_BOUNDARIES.md).
- [ ] **End-to-end wiring & §3.4 Sans-I/O drivers:** Every new rule/codec/tag has `>= 1` non-test production caller and zero unsealed bypass APIs alongside §3.4 drivers.

## Zero-Dependency & Supply-Chain Checklist

- [ ] **Zero third-party Rust dependencies** preserved in `Cargo.lock` for the 7 zero-dep shipping workspaces (`xcr-protocol`, `xcr-core`, `xcr-console`, `xcr-gateway`, `xcr-keys`, `xcr-web-wallet`, `xcr-explorer`), and `cargo deny check` passes.
- [ ] *(GUI/mobile repos `xcr-ui`, `xcr-desktop`, `xcr-mobile` only)* Single `rustls` crypto provider, full multi-target `deny.toml` (`[licenses]`, `unmaintained = "all"`), and `cargo-vet` / `cargo-auditable` / `cargo-geiger` gates updated.
- [ ] *(Solidity `xcr-evm-swaps` only)* Hardhat, Foundry (`forge test`), and Slither checks pass; Mainnet EVM swap gating untouched unless externally audited.

## Security & Defensive Rust Checklist

- [ ] **Zero panics on untrusted input:** No `.unwrap()`, `.expect()`, unchecked indexing, or panicking wire encoders on network/RPC/WAL/file/CLI data; `overflow-checks = true` respected.
- [ ] **Zero silent error drops:** No `let _ =` on WAL commits, compaction, burns, custody/preimage writes, or anti-equivocation journals.
- [ ] **Write-before-sign & secret hygiene:** Votes/proposals and WOTS+/FORS leaf counters `fsync` before signing; no `#[derive(Debug)]` on secret-bearing types; constant-time secret comparison (`ct_eq_slice`); volatile zeroization preserved.
- [ ] **`unsafe_code` allowlist & lint mirroring:** No new `unsafe` crate/module added; any crate overriding `unsafe_code` explicitly mirrors workspace `[lints.rust]` and `[lints.clippy]` rules in its `Cargo.toml`.
- [ ] **Cross-platform & terminal safety:** Canonical `unix_o_nofollow()` (`0x8000` on ARM/ARM64/PowerPC), Windows `SO_EXCLUSIVEADDRUSE`/reparse-point/DACL checks, graceful `SIGTERM`/`SIGINT`/`SetConsoleCtrlHandler` shutdown, and ANSI/OSC/BiDi sanitization on untrusted terminal output.
- [ ] **Headers & naming:** 33-line Credits Apache-2.0 banner preserved; no `mod.rs`, retired filenames, hardcoded public IPv4 literals, or unknown `CLAIM-*` IDs.

## Verification Run

- [ ] `cargo fmt --all -- --check`
- [ ] `cargo clippy --workspace --all-targets -- -D warnings` *(plus `--all-features` and `--no-default-features` in `xcr-protocol`)*
- [ ] Unit, integration, and adversarial regression tests pass *(proving both valid and invalid/attack paths)*
- [ ] Golden vectors (`rpc_wire.txt`, `p2p_wire.txt`, `wal_records.txt`, `wal_leaf_hashes.txt`), `layers`/`firewall`/`domain_inventory`, and `xcr-claims` checked *(as applicable)*
