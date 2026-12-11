# Armada Shielded Yield: End-to-End Demo and Verification

Armada lets users earn Aave v3 lending yield on USDC without revealing their wallet identity or linking deposits to withdrawals on Ethereum. This page explains how the shielded yield flow works, what our live Proof-of-Stake end-to-end tests and interactive browser demo verify today, how to run them locally, and how the single-machine demonstration setup maps onto a real production deployment.

## How the shielded yield flow works

Instead of building a custom in-channel lending protocol with on-chain liquidations and price oracles, Armada models USDC yield as a two-asset swap inside a standard Nitro state channel, as specified in [ADR-0017](engineering/09-architecture-decisions.html) and [Hub Yield and Swaps](engineering/15-hub-yield-and-swaps.html).

A user starts with regular USDC on Ethereum and shields it into Armada's privacy pool (`PoolSol`), creating a private note whose ownership is proven with a BN254 Groth16 zero-knowledge proof. From that shielded balance, the user opens a two-party channel with a Hub Custodian (`HubCustodianSol`), funding their side of the channel directly from their shielded note. An on-chain observer sees a channel deposit occur, but cannot link it back to the user's Ethereum address. On the counterparty side, the Hub Custodian—controlled on-chain by a 2-of-3 secp256k1 FROST threshold signing group rather than a single private key—manages Aave v3 liquidity outside any channel. It wraps USDC into Aave v3's non-rebasing ERC-4626 share token (`waUSDC`), shields those shares into `PoolSol`, and deposits them into its side of the channel.

Once both sides are funded, entering yield is a single off-chain channel update. The Hub quotes an exchange rate read live from Aave v3's `waUSDC` vault with a short expiration window. The user signs the swap state first, exchanging their in-channel USDC for the Hub's in-channel `waUSDC`, and the Hub countersigns with a 2-of-3 FROST signature. Because `waUSDC` is a non-rebasing vault share whose redemption value in USDC rises continuously as on-chain Aave v3 borrowers pay interest, the user accrues real lending yield simply by holding `waUSDC` inside the channel. Neither the channel adjudicator nor any settlement contract needs to track interest rates or consult an oracle.

Two on-chain safety properties protect the user throughout the lifecycle. First, whenever a channel turn is co-signed, the user's client arms an autonomous Rust watchtower with a signed `checkpoint` transaction for that turn. If an adversary tries to close the channel on an older state via `AdjudicatorSol.challenge`, the watchtower detects the event and submits the newer co-signed state; `AdjudicatorSol` verifies the Hub's 96-byte FROST signature against `HubCustodianSol` via EIP-1271 and clears the challenge. Second, exiting never depends on Hub cooperation or Aave redemption liquidity. The user can settle cooperatively by swapping `waUSDC` back to USDC inside the channel and settling to shielded USDC, or exit unconditionally by concluding the channel and running a per-asset `AdjudicatorSol.transfer` proof for `waUSDC` alone. When a channel holds a split balance between the user and the Hub—which happens whenever a swap occurs at a non-1:1 Aave exchange rate or for part of the channel's liquidity—`AdjudicatorSol.transfer` uses a two-output (`1x2_owned`) Groth16 circuit to pay the user's `waUSDC` into a fresh shielded note while simultaneously paying the Hub's remaining share into a `HubCustodianSol`-owned note. From there, the user unshields `waUSDC` and redeems it for USDC on Aave v3.

## Formal guarantees behind the Hub signing gate

Every security-critical decision on the Hub is enforced by a formally verified state machine rather than ad-hoc server logic. The swap and vault rules are written and proved in Lean 4 (`HubSwap.lean`), comprising nine machine-checked theorems with no unproven assumptions beyond Lean's standard axioms. A deterministic code generator compiles that Lean specification directly into a `#![no_std]` Rust module (`core_model::hub_swap_step`), and 48 differential test traces confirm that the Lean model and the compiled Rust code agree on every transition.

On the Hub daemon, all yield-swap channel signatures must pass through a single countersigning endpoint gated by `core_model::hub_swap_step`, while the generic turn-signing route refuses registered yield-swap channels with HTTP 400. By construction and proof, the Hub cannot sign before the user, cannot honor an expired quote, cannot violate conservation across USDC and `waUSDC`, cannot execute an Aave wrap or redemption outside its slippage bound, and can never block a user's direct `waUSDC` exit regardless of its own USDC inventory.

## What the live end-to-end tests verify

Everything is verified against a real local Ethereum Proof-of-Stake network—Geth and Lighthouse running in Docker, configured by `armada-nitro`'s reconciler—rather than an in-memory mock chain. There are no mocked JSON-RPC servers, no proof-verification bypasses, and no `evm_increaseTime` or `evm_mine` shortcuts to manufacture yield. All deployed contracts (`PoolSol`, `AdjudicatorSol`, `HubCustodianSol`, `ConsensusAppSol`, USDC, Aave v3, ERC-4626 `waUSDC`, and the `1x1_owned`, `1x2_owned`, and `2x1_owned` contract-owned Groth16 verifying keys) are the real compiled Solidity bytecode.

The full browser and two-daemon suite compiles the native Rust `armada-daemon` binary (which requires no Node.js runtime at execution time) and runs two local instances: one as Alice's client daemon with native Groth16 proving, watchtower, and static web server enabled, and one as the simulated 2-of-3 FROST Hub Custodian. A real headless Chrome instance opens the Armada-skinned web interface, shields 20 USDC, and opens a yield channel—autonomously driving the Hub Custodian's live FROST Aave wrap, `waUSDC` shield, and `depositFromNote` transactions alongside Alice's deposit. Chrome then executes the `USDC → waUSDC` swap through the Lean-proved signing gate while the test confirms that the generic turn-signing endpoint rejects the channel. Next, an independent account supplies collateral and borrows USDC on Aave v3 so live pool utilization pushes `waUSDC.convertToAssets(1e18)` strictly upward across real Proof-of-Stake slots. An adversary challenges with the stale Turn 0 state, and Alice's watchtower autonomously clears it on-chain at Turn 2 via EIP-1271 FROST verification. Chrome concludes the channel, settles `waUSDC` with a live two-output `1x2_owned` Groth16 split proof, unshields `waUSDC`, and triggers Aave v3 `waUSDC.redeem` through Alice's daemon. Finally, Alice's daemon restarts and confirms all seven on-chain transaction receipts survive in SQLite with zero browser console or network errors.

Two additional live Proof-of-Stake suites verify the surrounding boundaries. A 10-test headless Rust daemon suite verifies fail-closed startup when FROST shares do not match `HubCustodianSol`'s on-chain group key, two-daemon challenge recovery, direct FROST Aave wraps and redemptions, and user-first `hub_swap_step` enforcement. A zero-daemon standalone browser suite opens the web frontend from a plain static file server with no Rust daemon running, confirming that Chrome loads the WebAssembly state machine, connects directly to Geth RPC and an EIP-1193 wallet, shields USDC, verifies circuit digests with WebCrypto, generates a `1x1` Groth16 unshield proof in-browser using `snarkjs`, and confirms the unshielded balance on-chain with zero page errors.

Alongside the live-chain tests, an offline release gate verifies that the Lean proofs build cleanly, the Lean-to-Rust emitter and invariant bindings have zero drift, all Rust and TypeScript unit tests pass, the packaged Linux release tarball contains zero Node.js files and boots cleanly under Chrome, and the interactive launcher (`npm run demo`) starts cleanly, serves the Armada-skinned interface and WebAssembly core, and tears down cleanly on exit. All of these checks pass today on our linear feature branches (`armada-client`, `armada-nitro`, and `armada-circuits`); the only remaining release step is integrating those branches onto `main`.

## Running the demo and tests locally

The current shielded yield work lives on linear feature branches under `github.com/AFDudley`. Clone `armada-client` and `armada-nitro` as sibling directories so the demo launcher can locate `armada-nitro` automatically (or set `ARMADA_NITRO_DIR` to its path):

```bash
git clone -b feat/w3-client-full-nitro-abi-linear https://github.com/AFDudley/armada-client.git
git clone -b feat/w3-nitro-charter-cutover-linear https://github.com/AFDudley/armada-nitro.git
cd armada-client && npm ci
```

The companion circuit and SDK branches are `feat/w1-circuits-owned-shapes` on [AFDudley/armada-circuits](https://github.com/AFDudley/armada-circuits) and `feat/w3-sdk-32-shapes-and-shielded-fees` on [AFDudley/armada-sdk](https://github.com/AFDudley/armada-sdk).

If this is your first time booting the local Proof-of-Stake Ethereum network from `armada-nitro`, build its warm base snapshot once so subsequent boots take a few minutes instead of compiling everything from scratch:

```bash
(cd ../armada-nitro && stack/scripts/fixturenet-base-build demo-base && stack/scripts/fixturenet-teardown --reap demo-base)
```

To launch the interactive local demo and click through the full shielded yield lifecycle in Chrome, run `npm run demo` from `armada-client` and open the printed `http://127.0.0.1:8080/` address. The launcher boots a fresh local Proof-of-Stake network, extracts its deployment manifest and Groth16 circuits, builds `armada-daemon` and `apps/web`, starts both daemons, opens an active Aave v3 USDC borrow, and tears the network down cleanly when you press `Ctrl-C`. To attach to an already-running network instead, pass `--manifest <env-dir>/manifest.json --rpc http://127.0.0.1:<port> --circuits-dir <circuits-dir>` to `node scripts/run-demo.mjs`.

To run the offline formal, drift, unit, and Linux tarball checks from `armada-client`:

```bash
(cd lean && lake build && lake build hubSwapConformance)
python3 scripts/emit_core_model.py --check
exophial refine --ir-path .exophial/invariants.ir.json --emit-dir packages/invariants/src --targets typescript --check --json
npm run check
node scripts/e2e-linux-release.mjs
```

To run all three live Proof-of-Stake suites against a booted local Ethereum test network (using its extracted deployment directory `<env-dir>` and circuit artifacts directory `<circuits-dir>`):

```bash
node scripts/e2e-browser-chrome.mjs \
  --manifest <env-dir>/manifest.json \
  --rpc http://127.0.0.1:<port> \
  --circuits-dir <circuits-dir>

node scripts/e2e-browser-standalone-pos.mjs \
  --manifest <env-dir>/manifest.json \
  --rpc http://127.0.0.1:<port> \
  --circuits-dir <circuits-dir>

ARMADA_FIXTURENET_RPC=http://127.0.0.1:<port> \
ARMADA_FIXTURENET_MANIFEST=<env-dir>/manifest.json \
ARMADA_FIXTURENET_FROST_SHARES=<env-dir>/share-1,<env-dir>/share-2 \
ARMADA_PROVER_CIRCUITS_DIR=<circuits-dir> \
  cargo test -p armada-daemon --test fixturenet_e2e -- --ignored --test-threads=1 --nocapture
```

## Addendum: Why this demo is not the production deployment system

The local demo proves that the contracts, Groth16 circuits, FROST threshold signatures, Lean-verified Hub rules, watchtower defense, and browser UI all work together on real Proof-of-Stake Ethereum blocks. To make that verification runnable on a single machine, the demo deliberately collapses several distinct actors onto `127.0.0.1`: it spawns `armada-daemon` twice (once as the user's client and once as the Hub Custodian), loads two of the three FROST key shares into a single process, and allows the browser to invoke the Hub's Aave wrap and channel-deposit endpoints so one person can drive the entire loop without running a separate operator console. None of those shortcuts reflect how Armada is deployed for real users.

In particular, asking everyday retail users to install and manage a background Linux `systemd` daemon just to earn shielded yield is not realistic. In the demo, the user-side daemon covers three responsibilities—fast native Groth16 proving, encrypted local persistence, and an always-on watchtower that monitors Ethereum while the browser is closed. In production, those responsibilities split cleanly across four distinct deployment targets:

**Native mobile apps with delegated watchtowers (primary consumer surface).** Everyday users run a native iOS or Android application that compiles the same Rust core and native Groth16 prover directly into the app. That keeps proving fast and on-device with no background daemon, while private keys remain inside the iOS Secure Enclave or Android StrongBox Keystore rather than on a filesystem. Because a phone sleeps and cannot poll Ethereum continuously, offline dispute protection moves to delegated watchtowers. `AdjudicatorSol.checkpoint` is permissionless to broadcast and validates only the already co-signed state, so the mobile app uploads each turn's signed `checkpoint` payload to two or three independent watchtower operators. A watchtower holds zero custody—it can never move funds or forge a state, only publish a newer state the user already signed—and with a production challenge window measured in days, the phone itself serves as a fallback whenever it wakes up.

**Hosted static web app with delegated watchtowers (zero-install desktop surface).** Because the browser frontend is pure static HTML, CSS, JavaScript, and `armada_wasm.wasm` with no Node.js server requirement, the same interface can be hosted on a normal web server or IPFS for desktop users who do not install software. In that mode the browser pairs with an existing EIP-1193 or hardware wallet, keeps encrypted notes in IndexedDB, proves transactions in-browser via WebAssembly or WebGPU workers, and registers signed `checkpoint` payloads with the delegated watchtower network. The standalone browser suite already demonstrates this zero-daemon path live on Proof-of-Stake for shielding and in-browser Groth16 unshielding.

**Standalone Linux daemon (institutions, treasuries, and self-hosters).** The single-binary Linux `armada-daemon`—packaged as a signed tarball, `.deb`, or `.AppImage` and run under `systemd`—belongs where background Linux services are standard: institutional treasuries, DAO signers, automated CLI workflows, and self-hosters who want hardware-backed local signing, local native proving, and their own self-hosted watchtower.

**Multi-node Hub Custodian fleet (operator infrastructure).** Placing two of three FROST shares on one server defeats threshold custody. A production Hub Custodian separates into a public, rate-limited API gateway behind TLS (exposing only counterparty quotes, channel funding coordination, and turn countersigning), three independent FROST signer nodes on isolated hosts or enclaves connected over authenticated mTLS (each holding exactly one key share and independently verifying `core_model::hub_swap_step` before releasing a partial signature), and a strictly internal operator treasury service that manages Aave v3 wraps, redemptions, and channel deposits according to inventory policy rather than client requests.
