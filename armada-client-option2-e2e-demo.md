# Armada Shielded Yield: Linux and Browser End-to-End Demo

This document explains what the current Linux and browser end-to-end test of Armada's shielded yield architecture exercises, how its components fit together, and what has been verified on a live Proof-of-Stake Ethereum network. It is written for a technical reader who understands Ethereum, state channels, and zero-knowledge proofs, without assuming familiarity with our internal repository jargon.

> **Important framing:** The local demo runs both the user's client daemon and a simulated Hub Custodian on one machine so that every smart contract, zero-knowledge proof, threshold signature, and watchtower defense can be exercised end-to-end on real blocks. That setup proves the code works; it is **not** the intended consumer deployment topology. See the [Addendum: Production Deployment Topology](#addendum-local-demo-vs-production-deployment) at the end of this page.

## What the demo does

Armada lets a user earn real Aave v3 lending yield on USDC without exposing their identity or linking their deposits to their withdrawals on Ethereum. Rather than building an in-channel lending protocol with custom liquidations and price oracles, the current design (recorded in [ADR-0017](engineering/09-architecture-decisions.html) and [Hub Yield and Swaps](engineering/15-hub-yield-and-swaps.html)) treats yield as an ordinary asset swap inside a two-party Nitro state channel.

A user starts with plain USDC on Ethereum and shields it into Armada's privacy pool (`PoolSol`), receiving a private note backed by a BN254 Groth16 zero-knowledge proof. From that shielded balance, the user opens a two-party channel with a Hub Custodian (`HubCustodianSol`), funding their side directly from their shielded note so an on-chain observer sees a channel deposit without learning which wallet funded it. On the other side of the channel, the Hub Custodian—controlled on-chain by a 2-of-3 secp256k1 FROST threshold signing group rather than a single hot key—manages Aave v3 liquidity outside any channel. It wraps USDC into Aave v3's non-rebasing ERC-4626 share token (`waUSDC`), shields those shares, and funds its side of the channel.

Once both sides are funded, entering yield is a single off-chain state update. The Hub quotes an exchange rate read live from Aave v3's `waUSDC` vault with a short expiration window. The user signs the swap state first, trading their in-channel USDC for the Hub's in-channel `waUSDC`, and the Hub countersigns with a 2-of-3 FROST threshold signature. Because `waUSDC` is a non-rebasing share token whose redemption value in USDC increases continuously as on-chain Aave v3 borrowers pay interest, the user earns real Aave yield simply by holding `waUSDC` inside the channel. No smart contract on the settlement path needs to track interest rates or read an oracle.

Safety relies on two mechanisms that the demo exercises live on-chain. First, whenever a new channel state is co-signed, the user's daemon arms an autonomous Rust watchtower with a signed `checkpoint` transaction for that latest turn. If an adversary submits an older channel state to `AdjudicatorSol.challenge`, the watchtower detects the on-chain event and broadcasts the newer co-signed state, which `AdjudicatorSol` verifies against `HubCustodianSol` via EIP-1271 threshold-signature verification to clear the challenge. Second, closing the channel never depends on Hub cooperation or Aave liquidity: the user can always settle `waUSDC` directly back into the privacy pool via `AdjudicatorSol.conclude` and a per-asset `transfer` proof—using either a single-output (`1x1_owned`) or two-output (`1x2_owned`) Groth16 circuit when splitting the channel's held note between Alice and a non-zero Hub share—then unshield `waUSDC` and redeem it for USDC on Aave v3. On the cooperative path, the user can also swap `waUSDC` back to USDC inside the channel and settle directly to shielded USDC.

## Architecture and formal guarantees

The client stack packages its Linux runtime as a self-contained native Rust binary (`armada-daemon`) with no Node.js runtime dependency at execution time. The daemon serves an Armada-skinned static web interface (supporting dark mode and light mode using Armada's official design tokens and brand mark) over local HTTP, auto-configures the page from its `/config` endpoint, and loads a WebAssembly build of the client state machine in the browser. A separate standalone browser mode runs with no daemon at all, connecting directly to an Ethereum JSON-RPC endpoint and an EIP-1193 wallet, verifying SHA-256 circuit artifact digests via WebCrypto, and generating Groth16 proofs inside the browser with `snarkjs`.

Every security-critical Hub decision is anchored in a formally verified specification rather than ad-hoc runtime checks. The channel swap state machine is written and proved in Lean 4 (`HubSwap.lean`, nine machine-checked theorems with zero `sorry` placeholders and only standard Lean axioms) and deterministically compiled into a `#![no_std]` Rust module (`core_model::hub_swap_step`), with 48 differential test traces confirming that the Lean specification and the generated Rust code agree on every state transition. The Hub daemon routes all Option 2 signing requests through a single countersigning endpoint guarded by `hub_swap_step`, while its generic turn-signing endpoint refuses Option 2 channels outright. By construction and proof, the Hub cannot sign before the user, cannot accept an expired quote, cannot violate per-asset conservation across USDC and `waUSDC`, cannot execute an Aave vault deposit or redemption outside its slippage bound, and can never block a user's direct `waUSDC` exit regardless of its own USDC inventory.

## What the live end-to-end test actually runs

Our acceptance bar is a real local Ethereum Proof-of-Stake network—Geth and Lighthouse running inside Docker containers, bootstrapped by `armada-nitro`'s reconciler—rather than a fast-forwarded mock chain. There are no mocked JSON-RPC endpoints, no synthetic receipts, no proof-verification bypasses, and no `evm_increaseTime` or `evm_mine` shortcuts to fake interest accrual. Every contract on the fixturenet (`PoolSol`, `AdjudicatorSol`, `HubCustodianSol`, `ConsensusAppSol`, USDC, Aave v3, and ERC-4626 `waUSDC`, plus the `1x1_owned`, `1x2_owned`, and `2x1_owned` contract-owned Groth16 verifying keys) is the real compiled Solidity bytecode.

Three automated suites and an interactive demo smoke test run against this live Proof-of-Stake network:

1. **Full Chrome browser and two-daemon suite (zero harness shortcuts).** Spawns the standalone Rust release binary twice—one instance as Alice's client daemon with native Groth16 proving and watchtower enabled, and one instance as the simulated 2-of-3 FROST Hub Custodian—and drives a real headless Chrome instance over the Chrome DevTools Protocol with zero DOM-injected secrets or hidden form fields. The page auto-configures from `/config`, shields a plain round 20 USDC, and clicking Open Yield Channel autonomously drives the Hub Custodian's FROST `wrap`, `shield-wausdc`, and `deposit-wausdc` transactions alongside Alice's `depositFromNote`. Clicking Swap executes the atomic `USDC → waUSDC` turn through the Lean-proved signing gate while an independent check confirms the generic turn-signing route refuses the channel with HTTP 400. A third account opens a real on-chain Aave v3 USDC borrow so live pool utilization drives `waUSDC.convertToAssets(1e18)` strictly upward across real Proof-of-Stake slots. An adversary submits a stale Turn 0 challenge and Alice's watchtower autonomously clears it on-chain at Turn 2 via FROST EIP-1271 verification. Settlement executes a real two-output `1x2_owned` `AdjudicatorSol.transfer(assetIndex=1)` split proof—paying Alice her shielded `waUSDC` and simultaneously paying the Hub's remaining `waUSDC` into a cryptographically derived `HubCustodianSol`-owned note—followed by unshielding `waUSDC` and clicking Redeem in Chrome to call Aave v3's `waUSDC.redeem` through Alice's daemon. Finally, Alice's daemon restarts and confirms all seven on-chain receipts survive in SQLite with zero browser console or network errors.
2. **Headless Rust daemon suite (10 live tests).** Exercises local Groth16 proving, SQLite durability across restarts, fail-closed startup when FROST shares do not match `HubCustodianSol`'s on-chain group key, two-daemon ECDSA + 2-of-3 FROST challenge recovery, live FROST-signed Aave v3 wraps and redemptions, refusal of blind signing on Option 2 channels, and user-first `hub_swap_step` countersigning.
3. **Zero-daemon standalone browser suite.** Runs with no Rust daemon running, loading the WebAssembly core on a static-only host (`/?mode=standalone`), connecting directly to Geth RPC and an EIP-1193 wallet, shielding USDC into `PoolSol`, verifying circuit artifacts in WebCrypto, proving a `1x1` unshield in-browser with `snarkjs`, confirming the unshielded USDC balance on-chain, and finishing with zero page or network errors.
4. **Interactive launcher smoke test (`npm run demo`) and offline release gate.** Verifies that `scripts/run-demo.mjs` starts both daemons cleanly, serves the Armada-skinned UI, `favicon.svg`, `armada_wasm.wasm`, and auto-configured `/config`, ensures an active Aave v3 borrow is running, and shuts down cleanly on `SIGTERM`. The offline release gate separately verifies Lean proof compilation, zero emitter and invariant-registry drift, all Rust and TypeScript unit tests, and a Node.js-free Linux release tarball.

## Current status

All five shortcuts that previously existed in the initial Option 2 test—harness-driven Hub deposits with hidden DOM fields, the missing `1x2_owned` on-chain verifying key and its magic-number deposit workaround, missing browser `waUSDC.redeem` and in-channel `waUSDC → USDC` exit paths, manual unshield balance overrides, and the unstyled developer HTML without a demo launcher—have been eliminated and verified live on Proof-of-Stake. The only remaining step before broader release is integrating the linear feature branches (`armada-client`, `armada-nitro`, and `armada-circuits`) onto `main`.

## Running the demo and verification suites

To launch the interactive local demo against a Proof-of-Stake fixturenet and click through it in Chrome, run `npm run demo` from `armada-client` (or pass `--manifest <path> --rpc <url> --circuits-dir <dir>` to attach to an already-running fixturenet) and open the printed `http://127.0.0.1:8080/` URL.

To run the full offline formal, drift, unit, and Linux tarball checks:

```bash
cd lean && lake build && lake build hubSwapConformance && cd ..
python3 scripts/emit_core_model.py --check
exophial refine --ir-path .exophial/invariants.ir.json --emit-dir packages/invariants/src --targets typescript --check --json
npm run check
node scripts/e2e-linux-release.mjs
```

To run the three automated live Proof-of-Stake suites against a booted `armada-nitro` fixturenet:

```bash
node scripts/e2e-browser-chrome.mjs \
  --manifest /tmp/opt2-v2-env/manifest.json \
  --rpc http://127.0.0.1:<port> \
  --circuits-dir /tmp/opt2-v2-circuits-norm

node scripts/e2e-browser-standalone-pos.mjs \
  --manifest /tmp/opt2-v2-env/manifest.json \
  --rpc http://127.0.0.1:<port> \
  --circuits-dir /tmp/opt2-v2-circuits-norm

ARMADA_FIXTURENET_RPC=http://127.0.0.1:<port> \
ARMADA_FIXTURENET_MANIFEST=/tmp/opt2-v2-env/manifest.json \
ARMADA_FIXTURENET_FROST_SHARES=/tmp/opt2-v2-env/share-1,/tmp/opt2-v2-env/share-2 \
ARMADA_PROVER_CIRCUITS_DIR=/tmp/opt2-v2-circuits-norm \
  cargo test -p armada-daemon --test fixturenet_e2e -- --ignored --test-threads=1 --nocapture
```

---

## Addendum: Local Demo vs. Production Deployment

The local demo deliberately collapses several independent machines onto one laptop: it runs `armada-daemon` twice on `127.0.0.1` (once as the user's client and once as the Hub Custodian), loads two of the three FROST shares into a single process, and allows the browser to trigger the Hub's Aave vault wrapping and channel-deposit steps so a single person can step through the entire lifecycle end-to-end. That topology is a **verification and demonstration harness** that proves the contracts, proofs, threshold signatures, watchtower, and client state machine all work together on real Ethereum blocks. It is **not** how the system is deployed in production.

Asking retail users to install and maintain a background Linux `systemd` daemon just to earn shielded yield is not realistic. The local Linux daemon only sits on the user's machine in the demo to provide three capabilities—fast native Groth16 proving, encrypted local persistence, and an always-on watchtower that monitors Ethereum while a browser tab is closed. In production, those capabilities separate cleanly by audience and trust boundary:

**Consumer primary surface: native mobile app plus delegated watchtowers.** For everyday users, the primary client is a native iOS and Android app (`crates/armada-mobile-core`, `packages/enclave-module`). Compiling the same Rust core and native Groth16 prover directly into the mobile app keeps proving fast and on-device with no daemon to install, while storing private keys in the iOS Secure Enclave or Android StrongBox Keystore rather than on a filesystem. Because a phone sleeps and cannot poll Ethereum continuously, offline challenge protection moves to **delegated watchtowers**. `AdjudicatorSol.checkpoint` is permissionless to broadcast and requires only the already co-signed channel state, so the mobile app uploads the signed `checkpoint` payload to two or three independent watchtower operators on every turn. A delegated watchtower holds zero custody—it can never move funds or forge a state, only publish a newer state the user already signed—and with a production challenge window measured in days rather than minutes, the phone itself remains a fallback whenever it wakes up.

**Zero-install desktop surface: hosted static web app plus delegated watchtowers.** Because the browser interface is plain static HTML, CSS, JavaScript, and `armada_wasm.wasm` with no server-side Node.js runtime, it can be served from a standard web host or IPFS for desktop users who will not install software. In that mode, the browser pairs with an existing EIP-1193 or hardware wallet, stores encrypted notes in IndexedDB, generates proofs in-browser via WebAssembly/WebGPU workers, and registers signed `checkpoint` payloads with the same delegated watchtower network. Our zero-daemon standalone browser test already proves this path live on Proof-of-Stake for shielding and in-browser Groth16 unshielding.

**Where the Linux `armada-daemon` belongs in production.** The standalone Linux daemon—shipped as a signed tarball, `.deb`, or `.AppImage` and managed by `systemd`—belongs where background Linux services are actually expected: institutional and treasury users, DAO signers, headless CLI automation, and self-hosters who want local hardware-backed signing and their own self-hosted watchtower.

**Operator Hub Custodian fleet (multi-node FROST).** In production, co-locating two of three FROST shares on a single host would defeat threshold custody. Instead, the Hub Custodian runs across separate operator servers: a public, rate-limited API gateway behind TLS exposes only counterparty endpoints (`/hub/inventory`, `/hub/swap/quote`, channel funding coordination, and `/hub/swap/countersign`), while three independent FROST signer nodes—each on its own host or enclave holding exactly one key share over authenticated mTLS—each independently verify `core_model::hub_swap_step` before emitting their Round-1 commitment and Round-2 partial signature. Aave v3 wrapping, redemption, and channel funding (`HubCustodianSol.execute`) are driven exclusively by an internal operator treasury service according to inventory policy, never exposed as public client endpoints.
