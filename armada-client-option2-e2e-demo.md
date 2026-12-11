# Armada Shielded Yield: Linux and Browser End-to-End Demo

This document explains what the current Linux and browser end-to-end test of Armada's shielded yield architecture actually exercises, how the pieces fit together, and what still separates the automated test suite from a clean, self-contained interactive demo. It is written for a technical reader who understands Ethereum, state channels, and zero-knowledge proofs, without assuming familiarity with our internal repository jargon.

## What the demo does

Armada lets a user earn real Aave v3 lending yield on USDC without exposing their identity or linking their deposits to their withdrawals on Ethereum. Rather than building an in-channel lending protocol with custom liquidations and price oracles, the current design (recorded in [ADR-0017](engineering/09-architecture-decisions.html) and [Hub Yield and Swaps](engineering/15-hub-yield-and-swaps.html)) treats yield as an ordinary asset swap inside a two-party Nitro state channel.

A user starts with plain USDC on Ethereum and shields it into Armada's privacy pool (`PoolSol`), receiving a private note backed by a BN254 Groth16 zero-knowledge proof. From that shielded balance, the user opens a two-party payment and swap channel with a Hub Custodian (`HubCustodianSol`), funding the channel directly from their shielded note so an on-chain observer sees a channel deposit without learning which wallet funded it. On the other side of the channel, the Hub Custodian—controlled on-chain by a 2-of-3 secp256k1 FROST threshold signing group rather than a single hot key—manages Aave v3 liquidity outside any channel. It wraps USDC into Aave v3's non-rebasing ERC-4626 share token (`waUSDC`), shields those shares, and funds its side of the channel.

Once both sides are funded, entering yield is a single off-chain state update. The Hub quotes an exchange rate read live from Aave v3's `waUSDC` vault with a short expiration window. The user signs the swap state first, trading their in-channel USDC for the Hub's in-channel `waUSDC`, and the Hub countersigns with a 2-of-3 FROST threshold signature. Because `waUSDC` is a non-rebasing share token whose redemption value in USDC increases continuously as on-chain Aave v3 borrowers pay interest, the user earns real Aave yield simply by holding `waUSDC` inside the channel. No smart contract on the settlement path needs to track interest rates or read an oracle.

Safety relies on two mechanisms that the test exercises live on-chain. First, whenever a new channel state is co-signed, the user's daemon arms an autonomous Rust watchtower with a signed `checkpoint` transaction for that latest turn. If an adversary submits an older channel state to `AdjudicatorSol.challenge`, the watchtower detects the on-chain event and broadcasts the newer co-signed state, which `AdjudicatorSol` verifies against `HubCustodianSol` via EIP-1271 threshold-signature verification to clear the challenge. Second, closing the channel never depends on Hub cooperation or Aave liquidity: the user can always settle `waUSDC` directly back into the privacy pool via `AdjudicatorSol.conclude` and a per-asset `transfer` proof, unshield the `waUSDC` to an Ethereum address, and redeem it for USDC on Aave v3—or, on the cooperative path, swap `waUSDC` back to USDC inside the channel and settle directly to shielded USDC.

## Architecture and formal guarantees

The client stack is designed so the Linux distribution ships as a self-contained native Rust binary with no Node.js runtime required to run the daemon, watchtower, or prover. The browser interface is served as static files directly by that daemon and communicates with it over local HTTP, while also loading a WebAssembly build of the client state machine for local state transitions. A separate standalone browser mode removes the daemon altogether, connecting directly to an Ethereum JSON-RPC endpoint and an EIP-1193 wallet, verifying SHA-256 circuit artifact digests via WebCrypto, and generating Groth16 proofs inside the browser with `snarkjs`.

Every security-critical Hub decision is anchored in a formally verified specification rather than ad-hoc runtime checks. The channel swap state machine is written and proved in Lean 4 (`HubSwap.lean`, nine machine-checked theorems with zero `sorry` placeholders and only standard Lean axioms) and deterministically compiled into a `#![no_std]` Rust module (`core_model::hub_swap_step`), with 48 differential test traces confirming that the Lean specification and the generated Rust code agree on every state transition. The Hub daemon routes all Option 2 signing requests through a single countersigning endpoint guarded by `hub_swap_step`, while its generic turn-signing endpoint refuses Option 2 channels outright. By construction and proof, the Hub cannot sign before the user, cannot accept an expired quote, cannot violate per-asset conservation across USDC and `waUSDC`, cannot execute an Aave vault deposit or redemption outside its slippage bound, and can never block a user's direct `waUSDC` exit regardless of its own USDC inventory.

## What the live end-to-end test actually runs

Our acceptance bar is a real local Ethereum Proof-of-Stake network—Geth and Lighthouse running inside Docker containers, bootstrapped by `armada-nitro`'s reconciler—rather than a fast-forwarded mock chain. There are no mocked JSON-RPC endpoints, no synthetic receipts, no proof-verification bypasses, and no `evm_increaseTime` or `evm_mine` shortcuts to fake interest accrual. Every contract on the fixturenet (`PoolSol`, `AdjudicatorSol`, `HubCustodianSol`, `ConsensusAppSol`, USDC, Aave v3, and ERC-4626 `waUSDC`) is the real compiled Solidity bytecode.

Three automated suites run against this live Proof-of-Stake network:

1. **Headless Rust daemon suite (10 live tests).** Exercises local Groth16 proving, SQLite persistence across restarts, fail-closed startup when FROST key shares do not match the on-chain `HubCustodianSol` group key, two-daemon ECDSA + 2-of-3 FROST channel co-signing and challenge recovery, live FROST-signed Aave v3 `USDC → waUSDC` wraps and redemptions through `HubCustodianSol.execute`, refusal of blind signing on Option 2 channels, and user-first `hub_swap_step` countersigning.
2. **Full Chrome browser and two-daemon suite.** Spawns the standalone Rust release binary twice (one instance as Alice's EOA daemon with native Groth16 proving and watchtower enabled; one instance as the 2-of-3 FROST Hub Custodian), drives a real headless Chrome instance over the Chrome DevTools Protocol, and executes the entire lifecycle on-chain: wrapping 50 USDC into `waUSDC` via FROST, shielding and depositing into the `[USDC, waUSDC]` channel, shielding 20 USDC for Alice and opening the channel, executing the atomic `USDC → waUSDC` swap through the Lean-proved signing gate, confirming that the generic signing endpoint rejects the channel with HTTP 400, opening a real on-chain Aave v3 USDC borrow from a third account so live pool utilization accrues real interest, submitting a stale Turn 0 challenge and confirming that Alice's watchtower autonomously clears it on-chain at Turn 2, waiting for `waUSDC.convertToAssets(1e18)` to strictly increase across real Proof-of-Stake slots (in our verified run, growing from `1,000,000,074,475,641,482` to `1,000,000,096,137,217,366`), concluding the channel and settling `waUSDC` independently back into `PoolSol`, unshielding `waUSDC` and redeeming it on Aave v3 for USDC, redeeming the Hub's remaining `waUSDC` shares via FROST, and restarting Alice's daemon to confirm every receipt survives in SQLite with zero browser console or page errors.
3. **Zero-daemon standalone browser suite.** Runs with no Rust daemon at all, verifying that Chrome loads the WebAssembly core, connects directly to Geth RPC and an EIP-1193 provider, shields USDC into `PoolSol`, verifies circuit artifacts in WebCrypto, proves a `1x1` unshield in-browser with `snarkjs`, and confirms the unshielded USDC balance on-chain.

An additional offline release check verifies that the Lean proofs compile cleanly, the Lean-to-Rust emitter and invariant bindings have zero drift, all Rust and TypeScript unit tests pass, and the packaged Linux release tarball contains zero Node.js files and boots cleanly under Chrome.

## Current state and remaining gaps

All three automated live Proof-of-Stake suites and the offline release gate pass on our feature branch (`armada-client` `feat/w3-client-full-nitro-abi-linear`). However, passing an automated test script is not the same thing as having a clean demo that a person can launch and click through in their own browser. Five concrete shortcuts remained in the initial Option 2 implementation, and we are removing them right now so the browser experience is genuinely self-contained.

First, the initial Chrome test script handled the Hub Custodian's side of channel funding from Node.js and injected the resulting note randomness into hidden browser form fields, meaning a human opening the page could not open a yield channel on their own. We have now added dedicated daemon endpoints so the Hub broadcasts and persists its own `depositFromNote` transaction (`POST /hub/vault/deposit-wausdc` and `GET /hub/swap/channel/:id`), removed the hidden form fields completely, and moved channel-open orchestration into the browser application itself.

Second, the fixturenet's on-chain Groth16 verifier originally registered only single-output (`1x1_owned`) and merge (`2x1_owned`) contract-owned circuit keys, omitting the two-output (`1x2_owned`) key needed whenever `AdjudicatorSol.transfer` splits a channel-held note between Alice and a non-zero Hub share or remainder. Because of that omission, the initial test script had to search for a carefully chosen deposit size that forced the Hub's post-swap `waUSDC` balance to zero. We have registered the `1x2_owned` verifying key in `armada-nitro`'s reconciler, rebuilt the fixturenet environment image, generalized the browser's settlement builder to emit `1x1_owned` or `1x2_owned` proofs automatically for any swap amount and any live Aave exchange rate, and added cryptographic derivation of the Hub's contract-owned settlement note inside the Hub's countersigning gate.

Third, the browser UI initially only exposed direct `waUSDC` exit and left the final Aave `waUSDC.redeem` call to the Node.js test harness. We have added a native daemon endpoint (`POST /wallet/redeem-wausdc`) so the browser can trigger real on-chain Aave redemptions directly, wired the cooperative in-channel `waUSDC → USDC` exit swap into the UI alongside direct `waUSDC` exit, and fixed unshielding so the browser spends the exact tracked shielded note without relying on manual balance overrides.

Fourth, the original web page was an unstyled developer form filled with raw hexadecimal inputs, unformatted six-decimal integers, and unrelated debug panels, with no single command to start the stack. We have skinned the interface with Armada's design tokens (dark mode and light mode gem-wash theme, typography, and brand mark from `armada-interface`), auto-configured connection details from the daemon's `/config` endpoint, moved legacy debug panels into a collapsible developer drawer, and added a one-command launcher (`npm run demo`) that boots the Proof-of-Stake fixturenet, both daemons, and an active Aave v3 borrower, then prints a localhost URL ready to open in a browser.

What remains right now is the final live Proof-of-Stake verification pass against the newly rebuilt `1x2_owned` fixturenet snapshot—exercising the updated zero-shortcut browser flow, the `npm run demo` launcher, and all three automated suites end-to-end—followed by integrating the linear feature branches onto `main`.

## Running the verification suites

From the `armada-client` repository, the offline formal verification, drift checks, full unit test suites, and Linux release packaging gate run with:

```bash
cd lean && lake build && lake build hubSwapConformance && cd ..
python3 scripts/emit_core_model.py --check
exophial refine --ir-path .exophial/invariants.ir.json --emit-dir packages/invariants/src --targets typescript --check --json
npm run check
node scripts/e2e-linux-release.mjs
```

Against a running `armada-nitro` Proof-of-Stake fixturenet (with its extracted deployment manifest, FROST share files, and circuit directory), the three live suites run with:

```bash
ARMADA_FIXTURENET_RPC=http://127.0.0.1:<port> \
ARMADA_FIXTURENET_MANIFEST=/tmp/opt2-env/manifest.json \
ARMADA_FIXTURENET_FROST_SHARES=/tmp/opt2-env/share-1,/tmp/opt2-env/share-2 \
ARMADA_PROVER_CIRCUITS_DIR=/tmp/opt2-circuits \
  cargo test -p armada-daemon --test fixturenet_e2e -- --ignored --test-threads=1 --nocapture

node scripts/e2e-browser-chrome.mjs \
  --manifest /tmp/opt2-env/manifest.json \
  --rpc http://127.0.0.1:<port> \
  --circuits-dir /tmp/opt2-circuits

node scripts/e2e-browser-standalone-pos.mjs \
  --manifest /tmp/opt2-env/manifest.json \
  --rpc http://127.0.0.1:<port> \
  --circuits-dir /tmp/opt2-circuits
```

To launch the interactive local demo once the `1x2_owned` fixturenet snapshot is built, run `npm run demo` from `armada-client` and open the printed `http://127.0.0.1:8080` URL in Chrome.
