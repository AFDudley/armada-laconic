# armada-laconic

Design and collaboration documents for delivering Armada's Ethereum-privacy services
on Laconic infrastructure. Laconic delivers two things for Armada's shielded pool: the
**mobile-first private support services** that surround it, and **more yield** on top.
Armada builds the crypto core; Laconic provides the substrate around it and the yield.

**▶ Live site — [afdudley.github.io/armada-laconic](https://afdudley.github.io/armada-laconic/)**

## What's on the site

- **[index.html](./index.html)** — *Overview.* What Laconic delivers, how it plugs into
  Armada's three-tier model, and the tier map.
- **[architecture.html](./architecture.html)** — *The tier stack.* Seven tiers
  (T0 Ethereum anchor → T6 client): watcher parties, Nitro, Schnorr DSS, ordering
  & fault model, ex_net execution platform, adapters, identity, and the privacy
  boundary — with line-anchored citations to existing implementations.
- **[build-plan.html](./build-plan.html)** — *Status & backlog.* What's built vs.
  partial vs. net-new per tier, with a per-component confidence mark and a
  sequenced net-new backlog.
- **[execution-platform.html](./execution-platform.html)** — *ex_net (v2).* The
  frequent-batch-auction, curve-order matcher — Armada's **v2** price-discovery upgrade,
  not v1: lineage, the 2019–2020 matcher PoC, CLOB+RFQ in one order type, capital
  efficiency vs. AMMs.
- **[yield-clearing.html](./yield-clearing.html)** — *Yield & clearing (v1).* The money side:
  posted-price venue, clearing over Nitro (vouchers → channel allocations → USDC), the
  RelayAdapt "recipe" adapter, boundary-only amount privacy, and yield (shielded wstETH note
  for ETH; LP-buffered Aave for USDC; taker/maker; saturation → dribble-or-become-LP).
- **[mobile-privacy.html](./mobile-privacy.html)** — *Mobile end-to-end privacy.* Traces a
  mobile private swap through every privacy layer (device → network → transport → read →
  order → submit → settle → identity) with source-verified code references, plus an
  integration-difficulty scoping of assembling it all on a phone.
- **[laconic_ethereum_privacy_via_armada.html](./laconic_ethereum_privacy_via_armada.html)** —
  *The thesis.* Laconic as the sync / metering / client substrate beneath Armada's
  Railgun-circuit shielded pool.
- **[ex_net_whitepaper.pdf](./ex_net_whitepaper.pdf)** — Vulcanize's 2017 design ancestor.
- **[glossary.html](./glossary.html)** — *Glossary.* Terms and word-collisions across the
  three worlds — Vulcanize/Laconic/cerc-io, Nitro state channels, and Railgun/Armada —
  disambiguating overloaded words (relay, watcher/watchtower, swap, adapter, layer/tier).
- **[governance-audit-comparison.html](./governance-audit-comparison.html)** — *Governance
  audits compared.* The threat model, the coverage, and the method of the Armada external
  audit and the Laconic audit. It gives no details of open findings.
- **[armada-metalex-plan.html](./armada-metalex-plan.html)** — *armada-metalex: plan.*
  Ethereum L1 MetaLeX integration built on `armada-client`'s Lean/Rust single core, clean
  per-engagement EVM addresses, and private funding/return via `PrivacyPool` and `armada-nitro`.
- **[armada-metalex-fixturenet-demo.html](./armada-metalex-fixturenet-demo.html)** —
  *armada-metalex: fixturenet E2E demo.* Focused specification for the live two-act `armada-nitro`
  fixturenet demo (zero-gas `cyberSign` + funded `cyberRAISE` with `gaslessShield` return) and
  its automated privacy provenance gates.
- **[armada-client-option2-e2e-demo.html](./armada-client-option2-e2e-demo.html)** —
  *Armada Shielded Yield: End-to-End Demo and Verification.* How the shielded USDC / Aave v3
  `waUSDC` yield flow works over a 2-of-3 FROST Hub Custodian channel, what the live
  Proof-of-Stake verification suites prove, how to run the local demo, and how the local
  harness differs from production deployment.

## Code

Gitea-only Laconic repos (`git.vdb.to`) are vendored under [`code/`](./code) as
shallow, history-free snapshots at the pinned commits, so citations stay reviewable
if Gitea is unavailable.
