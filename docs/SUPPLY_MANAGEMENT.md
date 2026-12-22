<p align="center"><img src="../assets/brand/doc-banner.jpg" alt="Credits (XCR) — shield mark over vertical ∀ cryptographic and mathematical streams" width="100%" /></p>

# Supply management: the network-set supply line

**Applies to:** `core-0.5.7` · **Last updated:** 6 December 2026

> [!IMPORTANT]
> **Executive Summary**
>
> Credits preserves its whitepaper issuance curve (`100 XCR`/epoch decaying to a `5 XCR` tail) and `70 / 15 / 15` fee split unchanged, adding one self-regulating boundary: the **supply line (`L = A`)**. Measured strictly from one year of settled fees (`Y = 525,600` epochs), the supply line smoothly tapers the 15% fee burn above issuance into the Security Endurance Pool whenever live supply approaches a year of fee demand—preventing excessive fee burn from starving liquidity without introducing any tunable parameter, oracle, or governance switch.

### Supply Line At-a-Glance

| Parameter / Property | Specification |
| :--- | :--- |
| **Underlying Monetary Rules** | `100 XCR`/epoch (bonus above `5 XCR` tail halves every `525,600` epochs) · `70%` workers / `15%` Endurance Pool / `15%` burn |
| **Supply Line Definition** | `L = A`, the 1-year exponential moving sum of settled epoch fees (`Y = 525,600` epochs) |
| **Activation & Tunability** | Active on Mainnet from Epoch 0 (`supply_line: bool`); Testnet from epoch `1,000,000` (`PRACTICE_RULES_V2_EPOCH`); zero tunable parameters |
| **Conservation & Safety** | Bit-exact `u128` conservation (`U_w + U_p + (B − burned) + burned = U`); monotonic approach with zero self-oscillation |
| **Reference & Claim** | Safeguard 16 in [LONG_TERM_SUSTAINABILITY.md](LONG_TERM_SUSTAINABILITY.md) · Claim `CLAIM-SAFE-16` in [CLAIMS.md](CLAIMS.md) |

Credits keeps the whitepaper's money rules unchanged: the issuance curve (`100 XCR` an epoch, with its bonus above a `5 XCR` tail halving every `525,600` epochs) and the `70 / 15 / 15` fee split ([WHITEPAPER.md](WHITEPAPER.md) §5.1, [CONSENSUS_PONC.md](CONSENSUS_PONC.md) §5).

This document specifies the **supply line**—the single rule added on top of them. It prevents the 15% fee burn from shrinking supply below one year of the fees the network actually pays, replacing the earlier fixed supply floor (a share of everything ever issued) with a quantity derived strictly from consensus state agreed at every seal. No person picks or tunes it.

## 1. The problem

Every fee burns 15%, while issuance settles at a tail of `5 XCR` an epoch. Once fees pass about `33.33 XCR` an epoch, the burn outruns issuance and supply shrinks. Without a guard, the long-horizon simulator shows supply falling to about `2.7 M XCR` within 30 years under `100 XCR` of fees an epoch, leaving only about `33,000 XCR` circulating outside the Security Endurance Pool.

The previous guard was a fixed floor: halt burning whenever supply fell below half of everything ever issued (`supply_floor_bps = 5,000`). Its level was an arbitrary chosen constant, disconnected from network usage, that switched the burn off abruptly.

## 2. The rule

A seal settles the fees `U` of its epoch. Every node that applies it agrees on three values:
- `S`, the live supply the seal finds before its own operations run: circulating supply (everything issued less everything burned, with the pool and unsettled fees included) minus unreplenished archived dormant balances (`SupplyBeforeSeal` in `xcr-epoch-kernel` and `unreplenished_archived_bits`, [SELF_REGULATION.md](SELF_REGULATION.md) §3.1 `SR-07`);
- `M`, the seal's own issuance;
- `A`, the fee year, maintained in the ledger.

The rule uses only these three values:

1. **The line is one year of fees.** The ledger maintains `A`, an exponential moving sum of settled epoch fees updated at every seal:

   $$A' = A - \lfloor A / Y \rfloor + U, \qquad Y = 525{,}600 \text{ epochs}.$$

   Under steady fees `f` an epoch, `A` settles at `f · Y` (the fees paid in a year). When `U = 0`, the `[M-02]` zero-fee dust-stall fix `next_trailing_fee_ems_bits_no_stall` uses $A' = A - \lceil A / Y \rceil$ so residual balances below `Y` decay cleanly to zero instead of stalling. The line is `L = A` as the seal finds it, before its own update; a new network starts with `A = 0`.

2. **The burn tapers as supply nears the line** (`FeeSplit::compute_with_supply_line`, `crates/primitives/xcr-primitives/src/fees.rs` in `xcr-protocol`). The seal splits `U` via `FeeSplit::compute` into workers `U_w` (70%), the pool `U_p` (15%), and the burn share `B = U − U_w − U_p`. Workers always keep `U_w` and the pool always keeps `U_p`. Of the burn share `B`:
   - the part offsetting this epoch's issuance, `O = min(B, M)`, **always burns** when `unreplenished_archived_bits == 0` (including every spam scenario), and is relieved up to `min(O, unreplenished_archived_bits, floor(O · (L − S) / L))` into the Security Endurance Pool when `S < L` and archived dormant coins await replenishment ([SELF_REGULATION.md](SELF_REGULATION.md) §3.1);
   - above the line (`S > L`), the part beyond `O` burns in proportion to how far live supply stands above the line:

     $$\text{burned} = O + \left\lfloor \frac{(B - O)\cdot \max(0,\ S - L)}{S} \right\rfloor \quad (\text{and } O \text{ when } S = 0);$$
   - whatever does not burn, `B − burned`, goes to the Security Endurance Pool.

   Far above the line (`S ≫ L`), the full 15% burns. At or below it, fees offset issuance and never shrink supply. In between, the burn changes continuously with no abrupt switch.

3. **Integer arithmetic.** `A` and the product `(B − O)·(S − L)` are `u128`. Because fees cannot exceed circulating supply, with 12-decimal `Amount(u128)` (`1 XCR = 10^{12}` bits) over a millennium $A < S \cdot Y < 2^{92} \ll 2^{128}$, fitting with wide margin. Money is conserved to the bit: `U_w + U_p + (B − burned) + burned = U`.

4. **Agreed at the seal.** The seal of epoch `E` commits to the post-seal fee year `A'`, appending `A'` as 16 little-endian bytes to its body digest (`XCR.MESH.SEAL_BODY.V2`).
   - Every validator re-derives `A'` from the prior seal's `A` and the epoch's settled fees, voting only for a seal naming the identical value.
   - Applying the seal records `A'` in the ledger (`SetTrailingFeeEms`, WAL tag 58); nodes syncing a snapshot receive `A` with contract state and verify it against the seal body.

5. **Where fees burn.** On a network with the supply line, fees burn at the seal rather than when charged. Every handler and sealed operation charges a fee whole (`charge_split`, `crates/contracts/xcr-state-transition/src/lib.rs`), and the seal splits the epoch's fees with the line—ensuring supply changes only at seals and every node compares the exact same `S` and `L`.

6. **Where it applies.** Mainnet from Epoch 0; the practice network from epoch `1,000,000` (`PRACTICE_RULES_V2_EPOCH`, rule version 2); local development networks burn the full 15% when fees are charged, as stated in the whitepaper. The rule table holds a single flag (`supply_line: bool`) with no value to tune.

## 3. Why one year of fees, and why `Y`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/fee-split-and-supply-line-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/fee-split-and-supply-line-light.svg" />
    <img src="../assets/diagrams/fee-split-and-supply-line-dark.svg" alt="70/15/15 fee split, Security Endurance Pool drip, and the network-set 1-year fee supply line" width="100%" />
  </picture>
</p>

- **A year of fees is what the network spends to use itself.** If supply fell below it, the whole money stock would turn over into fees within a year. A fee load of 1 a year is a dimensionless bound: it comes from the ratio of two agreed quantities, not from a chosen share.
- **`Y` is the protocol's own clock, not a new number.** The issuance bonus halves every `525,600` epochs, and the Security Endurance Pool releases `1/525,600` of its balance each epoch (`ENDURANCE_DECAY_TIME_CONSTANT_EPOCHS`). Measuring the line over the same year keeps all three on one time constant.
- **Settled fees are the agreed record of use.** Instant payments are final by committee certificate and are not ordered by seals, so nodes do not agree on a count of payments, accounts, or volume at a seal; a line built on those would split consensus. Every paid transaction pays a fee, and every node agrees on the fees a seal settles. Free transfers pay none and cannot move the line.
- **The pool is not an input.** It already receives everything the line keeps from burning. Making the line depend on the pool as well would add a second feedback loop without extra protection.

## 4. Proofs

**It never overshoots.** Above the line (`S > L`), the burn beyond issuance is at most `(B − O)(S − L)/S`. Supply after the seal is therefore at least

$$S + M - O - (B - O)\frac{S - L}{S} \;\ge\; S - (S - L) = L,$$

because `M ≥ O` and `B − O ≤ S` (fees never exceed what circulates). Supply approaches the line from above monotonically, like a first-order system, and never crosses it.

At or below the line, the burn is at most `M`, so supply never falls. Because the line is a one-year moving sum, it moves smoothly; supply and line can swap sides only when external demand shifts, never back and forth on their own.

**It never oscillates on its own.** Under constant demand, the yearly change in supply keeps one sign for the whole run. Every sign change in the simulations below comes from demand switching, and the same changes occur with no guard at all.

**Spam cannot stop the burn.** Raising fees raises the line, but a higher line can at most stop the *net* shrinking of supply—the issuance-offset burn `min(B, M)` still burns regardless of `L`.
- To lift the line by `X`, a spammer must pay about `X` more in fees over a year, and at least 30% of that leaves the spammer even if they are the sole worker (15% to the pool, dripping to all workers over years, and 15% burned or pooled).
- Workers keep exactly 70%, so self-spamming never pays. Lowering the line to force a bigger burn would require stopping other users from paying fees, which no participant can do.

The simulator verifies every epoch across `525.6 M` epochs per run that:
- the burn lies between `min(B, M)` and `B`;
- supply never falls below `min(S, L)`;
- money is conserved to the bit;
- nothing overflows.

None of these checks failed in any scenario.

## 5. Simulation: 1,000 years under the line

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/emission-and-supply-curve-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/emission-and-supply-curve-light.svg" />
    <img src="../assets/diagrams/emission-and-supply-curve-dark.svg" alt="Credits (XCR) emission schedule and long-horizon supply curve" width="100%" />
  </picture>
</p>

`crates/xcr-sim` steps every epoch with the node's own functions (the issuance curve, `FeeSplit::compute_with_supply_line`, the pool's drip) and checks conservation every epoch. Supply is everything issued less everything burned, the pool included. The fixed floor (`50%`) it replaces is shown for comparison. All supply and line figures are in **millions of XCR (`M XCR`)**.

| Scenario | Guard | Y30 | Y100 | Y300 | Y1000 | Min | Line (Y1000) | First taper | Min / line |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: | ---: |
| **Silent** | all *(identical)* | 178.7 | 362.7 | 888.3 | 2,727.9 | 52.6 | 0.0 | never | — |
| **Steady** | all *(identical)* | 176.3 | 354.8 | 864.6 | 2,649.0 | 52.5 | 0.5 | never | 158 |
| **Growth** | none | 178.2 | 282.0 | 2.7 | 2.7 | 2.7 | — | — | — |
| | floor (50%) | 178.2 | 282.0 | 444.1 | 1,363.9 | 52.6 | 1,363.9 | Yr 113 | 1.000 |
| | **line** | **178.2** | **283.3** | **169.3** | **169.3** | **52.6** | **525.6** | **Yr 91** | **0.322¹** |
| **Boom & bust** | none | 99.9 | 165.6 | 297.0 | 756.9 | 48.6 | — | — | — |
| | floor (50%) | 99.9 | 194.5 | 457.3 | 1,377.1 | 48.6 | 1,363.9 | Yr 50 | 1.000 |
| | **line** | **103.9** | **176.3** | **321.3** | **802.4** | **48.6** | **0.0²** | **Yr 7** | **2.93** |
| **Burn > issuance** | none | 2.7 | 2.7 | 2.7 | 2.7 | 2.7 | — | — | — |
| | floor (50%) | 89.4 | 181.3 | 444.1 | 1,363.9 | 44.7 | 1,363.9 | Yr 8 | 1.000 |
| | **line** | **54.9** | **52.6** | **52.6** | **52.6** | **44.7** | **52.6** | **Yr 5** | **1.000** |
| **Collapse & recovery** | none | 2.7 | 2.7 | 2.7 | 2.7 | 2.7 | — | — | — |
| | floor (50%) | 89.4 | 181.3 | 444.1 | 1,363.9 | 44.7 | 1,363.9 | Yr 8 | 1.000 |
| | **line** | **54.9** | **52.6** | **54.2** | **52.6** | **44.7** | **52.6** | **Yr 5** | **1.000** |
| **Spam vs. burn** | none | 2.7 | 2.7 | 2.7 | 2.7 | 2.7 | — | — | — |
| | floor (50%) | 89.4 | 181.3 | 444.1 | 1,363.9 | 44.7 | 1,363.9 | Yr 8 | 1.000 |
| | **line** | **58.5** | **53.1** | **52.6** | **52.6** | **44.7** | **182.9** | **Yr 5** | **0.288³** |

> **Scenarios:** **Steady** = 1 XCR/epoch · **Growth** = 0.1 XCR/epoch doubling every decade to 1,000 XCR · **Boom & bust** = alternating decades of 50 XCR/epoch and 0 · **Burn > issuance** = 100 XCR/epoch forever · **Collapse & recovery** = 100 XCR/epoch for a century, 0 for the next, then 100 XCR/epoch · **Spam vs. burn** = *Burn > issuance* plus 1,000 XCR/epoch one year in ten.
>
> **Notes:** ¹ Line sits above supply (`burn = issuance`, supply stays flat). · ² Year 1,000 falls in a quiet decade. · ³ Line lifted by spam (`burn = issuance`).

- **Ordinary demand is untouched.** Silent and steady are bit-identical with and without the line.
- **Collapse and recovery.** During the quiet century the line decays and supply grows by the tail. When demand returns, the line climbs back to a year of fees within a few years, and supply comes down to it smoothly over the following decades (54.2 M at year 300, 52.6 M by year 1,000), never below it.
- **Spam.** A spammer paying an extra 1,000 XCR an epoch for one year in ten (about 525 M XCR of fees each time) held supply only about 3.6 M XCR higher at year 30 than without the spam, and made no difference after that.
- **The trade-off accepted.** Under demand that never stops outrunning issuance, the line holds supply at one year of fees (52.6 M XCR at 100 XCR an epoch), with the burn exactly offsetting issuance. The fixed floor kept more supply in absolute terms, but at a level nobody could justify from how the network is used.

## 6. The designs compared

Five ways of managing supply were compared over 1,000 years before this rule was chosen:

| Design | What it does | Changes the whitepaper? |
| :--- | :--- | :--- |
| **A (chosen)** | The whitepaper's issuance and 70/15/15 split, plus the supply line above | No. It only sends part of the 15% burn to the pool while supply is at or below a year of fees |
| B | A congestion-tracking burn, like EIP-1559's base fee: the burn share is `15% × min(1, u / u*)`, with `u` the sealed load as a share of capacity and `u* = 1/2` | Yes: the burn share |
| C | Security-driven issuance: mint `max(0, N − 0.7U − drip)` with need `N = max(curve(E), 0.7 · A/Y)`, the worker pay recent fees have funded and never less than the whitepaper curve | Yes: the issuance schedule |
| D | B and C together, with A's line as a last-resort brake | Yes: issuance and the burn |
| E | A smooth controller on the ratio of fees to supply: the burn share is `15% / (1 + r)`, `r = A / S` | No (same kind of change as A) |

Results come from a separate model that steps an hour at a time. The same demand is used for every design. Load is `0.3 ×` fees in XCR, at most 100%. The security budget is worker pay per epoch: issuance plus the 70% fee share plus the pool's drip.

| Design | Supply y1000: steady / extreme / crash-recover (M XCR) | Security budget under extreme demand (XCR an epoch) | Largest yearly supply swing, crash-recover | Fee stuffing: worker pay back per XCR stuffed | Smallest miner share for which stuffing pays |
| :--- | ---: | ---: | ---: | ---: | :--- |
| A0, the whitepaper with no guard | 2,649 / 3 / 3 | 33 | 99% | 0.85 | none (would need 118%) |
| **A, with the line** | 2,649 / 53 / 53 | **100** | **5%** | 0.85 | none (117%) |
| B | 2,681 / 3 / 3 | 33 | 99% | 0.91 | none (110%) |
| C | 2,202 / 0 / 0 | 5 | 596% | 1.01 | 99% |
| D | 2,202 / 5 / 53 | 32 | 84% | 1.03 | 97% |
| E | 2,649 / 26 / 26 | 100 | 10% | 0.85 | none (117%) |

Full results, supply in M XCR. "Budget" is the lowest yearly average and the average over years 900–1,000. "Max yoy" is the largest yearly change in supply after year 10. "Flips" counts sign changes in the yearly supply change after year 10.

| Design | Scenario | y30 | y100 | y300 | y1000 | Budget min / tail | Max yoy % | Flips |
| :--- | :--- | ---: | ---: | ---: | ---: | :--- | ---: | ---: |
| A | steady | 176 | 355 | 865 | 2,649 | 5.85 / 5.85 | 2.1 | 0 |
| A | growth | 178 | 283 | 169 | 169 | 5.17 / 1,000 | 3.9 | 1 |
| A | extreme | 55 | 53 | 53 | 53 | 96.0 / 100 | 1.6 | 0 |
| A | crash and recovery | 55 | 53 | 54 | 53 | 5.00 / 100 | 5.0 | 2 |
| A | boom and bust | 104 | 176 | 321 | 802 | 5.00 / 26.3 | 3.1 | 98 |
| A | silent | 179 | 363 | 888 | 2,728 | 5.00 / 5.00 | 2.1 | 0 |
| B | steady | 177 | 358 | 874 | 2,681 | 5.91 / 5.91 | 2.1 | 0 |
| B | growth | 179 | 283 | 3 | 3 | 5.20 / 33.3 | 46.7 | 1 |
| B | extreme | 3 | 3 | 3 | 3 | 33.3 / 33.3 | 35.7 | 0 |
| B | crash and recovery | 3 | 3 | 3 | 3 | 5.00 / 33.3 | 98.8 | 2 |
| B | boom and bust | 100 | 166 | 297 | 757 | 5.00 / 26.3 | 3.1 | 98 |
| C | steady | 163 | 310 | 731 | 2,202 | 5.00 / 5.00 | 1.8 | 0 |
| C | growth | 175 | 149 | 0 | 0 | 5.00 / 5.00 | 44.9 | 1 |
| C | extreme | 0 | 0 | 0 | 0 | 5.00 / 5.00 | 8.2 | 0 |
| C | crash and recovery | 0 | 0 | 0 | 0 | 5.00 / 5.00 | 595.9 | 2 |
| C | boom and bust | 2 | 27 | 27 | 27 | 5.00 / 18.8 | 238.6 | 98 |
| D | steady | 163 | 310 | 731 | 2,202 | 5.00 / 5.00 | 1.8 | 0 |
| D | growth | 175 | 157 | 102 | 102 | 5.00 / 643 | 4.5 | 1 |
| D | extreme | 5 | 5 | 5 | 5 | 32.0 / 32.0 | 0.0 | 0 |
| D | crash and recovery | 5 | 5 | 53 | 53 | 5.00 / 100 | 83.8 | 1 |
| D | boom and bust | 38 | 89 | 119 | 142 | 5.00 / 25.0 | 24.5 | 98 |
| E | steady | 176 | 355 | 865 | 2,649 | 5.85 / 5.85 | 2.1 | 0 |
| E | growth | 178 | 286 | 22 | 22 | 5.17 / 157 | 9.6 | 1 |
| E | extreme | 47 | 27 | 26 | 26 | 96.1 / 100 | 2.6 | 0 |
| E | crash and recovery | 47 | 27 | 35 | 26 | 5.00 / 100 | 9.9 | 2 |
| E | boom and bust | 115 | 197 | 361 | 876 | 5.00 / 26.4 | 2.8 | 98 |

Silent is the same for every design (179 / 363 / 888 / 2,728 M, budget 5.00).

Manipulation, measured against the steady run:
- **Congestion spam** fills the network with minimum-fee payments one year in ten (0.42 XCR an epoch).
  - Under B and D each XCR the spammer pays burns 0.29 XCR. Under A, C and E it burns 0.15.
  - It never pays the spammer back.
- **Fee stuffing**: a miner pays 100 XCR an epoch of fees to itself one year in ten.
  - Under A, B and E, workers receive 0.85–0.91 XCR for each XCR stuffed, so no miner share profits.
  - Under C and D, workers receive 1.01 and 1.03 XCR, and all of the extra is new money. A miner with 99% (C) or 97% (D) of the work comes out ahead, and every holder pays through inflation: supply at year 1,000 is 2.6% and 8.3% higher.

## 7. Why B, C, D and E were rejected

- **B (congestion burn).**
  - It burns less only when the network is quiet, which is when fees are tiny anyway.
  - It needs a capacity to measure load against. The chain records demand but not capacity, so that would be a picked number.
  - It doesn't stop the collapse: under extreme demand supply still falls to 3 M XCR and worker pay is capped at 33 XCR an epoch.
  - It doubles what a spammer burns per XCR, and it changes the split the whitepaper states.
- **C (security-driven issuance).**
  - Once fees cover the need, issuance stops while the burn carries on. Supply reaches zero under extreme demand and in crash and recovery, and swings by up to 596% a year.
  - Fee stuffing returns more than it costs.
  - Nothing on chain measures a security need in a silent network, so it still needs the whitepaper curve as its minimum.
  - Alternatives fail too. A need based on supply needs a picked multiplier. A need based on work chases itself, because work follows pay. Value moved isn't agreed at a seal.
  - It rewrites the issuance schedule the whitepaper promises.
- **D (B + C + line).**
  - The line stops the collapse, but issuance has already stopped, so supply freezes at whatever the bootstrap left (5 M XCR under extreme demand), and the money piles up in the pool.
  - Fee stuffing pays from a 97% share.
  - It changes both issuance and the split.
- **E (smooth fee-to-supply burn).** E was the runner-up. It has no line to cross and resists manipulation as well as A. But it settles supply at half a year of fees instead of a full year (26 M XCR against 53 M under extreme demand), and it swings more during growth (up to 9.6% a year against 3.9%). Its equilibrium also depends on the ratio of the burn to the tail (`r = 2` where `15%/(1 + r)` meets 5 XCR), so it doesn't come from network state alone.

**Chosen design:** design A, the whitepaper's issuance and `70 / 15 / 15` split plus the network-set supply line.

## 8. What the line does not cover

- **Coins lost before dormant archival.** Once an account sits inactive for 25 years on Mainnet, periodic checkpoint archival moves it out of live supply and bounded archival replenishment (`SR-07` in [SELF_REGULATION.md](SELF_REGULATION.md) §3.1) lets tail issuance replace it; before that 25-year window, the ledger cannot distinguish a lost key from cold savings, so those coins still count inside `S`.
- **Demand that responds to price or to the fee level.** The simulations take demand from outside the model.
- **The five-way comparison** uses a model that steps an hour at a time in floating point. The bit-exact, per-epoch evidence for the chosen rule is §5, from `crates/xcr-sim`.
