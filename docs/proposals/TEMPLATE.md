# XIP-NNNN: Title in a few words

| Field | Value |
| :--- | :--- |
| **Number** | NNNN (given by a maintainer) |
| **Author(s)** | Name, GitHub login |
| **Type** | Interop / Format (RPC, wallet, or client standard) · Process / Governance · Non-Mainnet Consensus / Parameter *(Mainnet consensus rules and `xcr-protocol` freeze permanently at Epoch 0)* |
| **Tier** | 1, 2, Process, or 3 *(non-Mainnet / pre-launch schedules only; see [UPGRADES.md](../UPGRADES.md) §10)* |
| **Status** | Draft · Review · Accepted · Rejected · Implemented · Active · Failed · Withdrawn |
| **Created** | YYYY-MM-DD |
| **Discussion** | Link to the pull request |
| **Release and deployment** | Filled in when implemented: release tag (and, for non-Mainnet rule schedules only, deployment name, signal bit, start epoch) |

## Summary

Two or three sentences a node operator can read without the rest of the document.

## Motivation

What problem this solves, for whom, and why it requires a coordinated XIP (confirming it
respects the Frozen Mainnet Protocol Invariant: `xcr-protocol` is permanently read-only after
Mainnet Epoch 0, and `Activation::Fixed` / Mainnet `RuleSchedule` mutations are forbidden on
Mainnet).

## Specification

The exact change, precise enough for a second, independent implementation to agree with this one
byte for byte. Name every message, record, field and constant it adds. Post-launch Mainnet XIPs
must not modify `xcr-protocol` or Mainnet's `RuleSchedule`; for non-Mainnet experimental
schedules, a rule change is a new entry in `RuleSchedule`, never an edit to an existing one
([UPGRADES.md](../UPGRADES.md) §8).

## Activation

For Tier 1 / Tier 2 / Process XIPs: release rollout and compatibility timeline (no Mainnet
consensus-rule change). For non-Mainnet experimental schedules only: signalled (85% compute over
30 days, then 30 days of grace, [UPGRADES.md](../UPGRADES.md) §3) or fixed epoch (non-Mainnet
consensus-bug fixes only, §4 there — **forbidden on Mainnet**). Say which, and why.

## Compatibility

What nodes, wallets, the gateway and other implementations that have not upgraded will see, and
what each of them must do. Old data must still check against the rules of its own epoch.

## Security

New attacks this makes possible or prevents, and how they were tested. Confirm that it does not
touch what [UPGRADES.md](../UPGRADES.md) §5 says can never change.

## Test vectors

Inputs and expected outputs, added to the relevant `crates/*/tests/vectors/` file in the
implementing pull request.

## Documents and claims

Which documents change, and which entries in [CLAIMS.md](../CLAIMS.md) are added or change
status.

## Alternatives

Other designs considered, and why this one was chosen.

## Reference implementation

Link to the pull request, once there is one.
