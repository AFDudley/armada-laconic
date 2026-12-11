# armada-client: Option 2 Linux & Browser E2E Demo

> **Status (2026-12-11):** Core live-PoS E2E verified across all 3 automated suites on `armada-client` (`feat/w3-client-full-nitro-abi-linear` @ `ebe4a47`, 0 merge commits). **Wave 10** is actively removing the remaining test-harness shortcuts ("cheese") — `1x2_owned` settlement, Hub self-deposited `waUSDC` without DOM-injected fields, in-channel `waUSDC → USDC` exit + browser `waUSDC.redeem()`, Armada UI skinning, and a one-command interactive launcher (`npm run demo`).

## 1. What this E2E test is (and what it is not)

This is the live end-to-end verification and interactive demo for **ADR-0017 Option 2** ([`engineering/15-hub-yield-and-swaps.html`](engineering/15-hub-yield-and-swaps.html)): shielded **USDC ↔ Aave v3 `waUSDC`** yield inside a two-party Nitro state channel (`[Alice EOA, HubCustodianSol]`) running on a real local Proof-of-Stake Ethereum L1 fixturenet (`geth` + `lighthouse`), driven by two zero-Node Rust daemons and a real Chrome browser.

**Scope boundary (fixed by ADR-0017 and the 2026-10-18 labbook ruling):**

- **In scope (v1.5 Option 2):** The Hub Custodian (`HubCustodianSol`, controlled by a 2-of-3 secp256k1 FROST threshold group) wraps USDC into Aave v3's ERC-4626 `waUSDC` outside any channel, funds a dual-asset `[USDC, waUSDC]` Nitro channel alongside Alice's shielded USDC, and executes atomic `USDC ↔ waUSDC` channel swaps under `ConsensusApp` gated by a Lean-proved pure Rust core (`core_model::hub_swap_step`). Real on-chain Aave v3 borrowing drives real `waUSDC.convertToAssets()` appreciation across live PoS slots; Alice's Rust watchtower defends against stale-turn attacks; Alice settles via `AdjudicatorSol.conclude()` + independent per-asset `AdjudicatorSol.transfer(assetIndex)` back into `PoolSol`.
- **Out of scope for this demo (v2 / rejected in 2026-10-18 labbook item 20 & §5):** An in-channel collateralized borrow/liquidation app with LTV and price oracles. Yield in this demo comes from real on-chain Aave v3 borrowers paying interest into the USDC reserve backing `waUSDC`.

## 2. Live PoS E2E topology

Every transaction executes against real Charter-compiled Solidity contracts (`PoolSol`, `AdjudicatorSol`, `HubCustodianSol`, `ConsensusAppSol`) and real Aave v3 contracts on real local PoS blocks — zero mocked RPCs, zero `evm_increaseTime`/`evm_mine` time-warps, zero synthetic receipts, zero proof bypasses.

```
┌─────────────────────────────────────────────────────────────────────────┐
│ Real Chrome Browser (apps/web + armada_wasm.wasm + @armada/sdk)         │
│  • Daemon Mode: talks to Alice's Rust daemon + Hub FROST daemon         │
│  • Standalone Mode: zero daemon; EIP-1193 + WebCrypto SHA-256 circuits  │
│    + in-browser snarkjs Groth16 proving directly against Geth RPC       │
└───────────────────────────────┬───────────────────────┬─────────────────┘
                                │ HTTP                  │ HTTP
              ┌─────────────────▼────────────┐  ┌───────▼─────────────────────────┐
              │ Alice Daemon (Rust, 0-Node)  │  │ Hub Custodian Daemon (Rust)     │
              │ • EOA Nitro peer + Watchtower│  │ • 2-of-3 FROST (--frost-shares) │
              │ • Native Rust Groth16 prover │  │ • Sole signing gate:            │
              │ • PoolScanner (SQLite WAL)   │  │   core_model::hub_swap_step     │
              │ • LiveExecutor (preflight +  │  │ • HubVaultClient (FROST         │
              │   broadcast + receipt ledger)│  │   HubCustodianSol.execute()     │
              └─────────────────┬────────────┘  │   for Aave wrap/redeem/shield)  │
                                │               └───────┬─────────────────────────┘
                                └───────────┬───────────┘
                                            ▼ JSON-RPC
              ┌───────────────────────────────────────────────────────────┐
              │ armada-nitro Live PoS Fixturenet (Geth + Lighthouse)      │
              │ • PoolSol + Groth16Verifier (plain + TransactOwned VKs)   │
              │ • AdjudicatorSol (allow-list: USDC, WETH, wstETH, waUSDC) │
              │ • HubCustodianSol (on-chain FROST EIP-1271 + execute())   │
              │ • Real USDC + Aave v3 Pool + ERC-4626 waUSDC (StataToken) │
              │ • Live Aave v3 Borrower (supplies & borrows USDC on-chain)│
              └───────────────────────────────────────────────────────────┘
```

## 3. Invariants and formal verification (`AC-040..AC-043`, ADR-0017 I1–I7)

The Option 2 implementation follows a strict **Construction → Proof → Check** hierarchy with a single authoritative pure core:

| Invariant | ADR-0017 | Enforcement rung | Source / Artifact |
|---|---|---|---|
| `AC-040` | I1, I2, I4 | **Proof + Construction** | [HubSwap.lean](https://github.com/AFDudley/armada-client) (9 zero-`sorry` theorems, standard Lean axioms only) → deterministically emitted via `emit_core_model.py --check` (`zero drift`) into `#![no_std]` `core_model::hub_swap_step` + 48 differential Lean-vs-Rust conformance traces. |
| `AC-041` | I3 | **Construction + Proof** | `POST /hub/swap/countersign` is the **sole signing gate** for Option 2 channels; verifies user signed first (`verify_user_signed_first`), quote active (`hubSwap_rejects_hub_first_*`, `hubSwap_rejects_expired_*`), and exact dual-asset conservation (`hubSwap_*_conserves_both_assets`). `POST /channels/propose-turn` rejects Option 2 channels fail-closed (`400`). |
| `AC-042` | I7 | **Construction + Proof** | `HubCustodianSol.execute()` Aave v3 wrap/redeem enforces exact `approve(0)`/`approve(amt)` and slippage bounds (`hubSwap_vault_rejects_slippage`) outside any channel. |
| `AC-043` | I5, I6 | **Proof + Construction** | Direct `waUSDC` exit (`SettleDirectWaUsdc`) is unconditional regardless of Hub USDC inventory (`hubSwap_direct_wausdc_exit_unconditional`), settled via independent `AdjudicatorSol.transfer(assetIndex=1)` under on-chain `holdingsLock[channelId]`. |

Canonical registry bindings are anchored in `.exophial/invariants.ir.json` and emitted to `packages/invariants/src/invariants_gen.ts` by `exophial refine` (`ok: true, count: 40, drift: []`).

## 4. What is currently verified on live PoS (at `ebe4a47`)

All three automated live-PoS suites and the offline release gate pass on `feat/w3-client-full-nitro-abi-linear` @ `ebe4a47` (verified on live PoS fixturenet `opt2-aave-e2e`, followed by clean teardown with `docker ps -a` empty and `NO_TMPFS_MOUNTS`):

| Suite | Command | Verdict | Verified On-Chain Evidence |
|---|---|---|---|
| **1. Headless Rust Daemon (10 live PoS tests)** | `cargo test -p armada-daemon --test fixturenet_e2e -- --ignored --test-threads=1` | **10/10 PASS** (`143s`) | Mismatched `--frost-shares` rejected fail-closed; 2-daemon `[Alice EOA, HubCustodianSol]` FROST `challenge → checkpoint`; live FROST `HubCustodianSol.execute()` Aave v3 `USDC → waUSDC` wrap & redeem; AC-041 `400` on `/channels/propose-turn`; user-first `core_model::hub_swap_step` swap & close. |
| **2. Zero-Node Linux Release + Real Chrome (Option 2)** | `node scripts/e2e-browser-chrome.mjs --manifest ... --rpc ... --circuits-dir ...` | **PASS** (`1m30s`, `ok: true`, `zeroPageErrorsOk: true`, `restartPersistenceOk: true`) | Hub FROST wrap `50,000,000 USDC → 49,999,996 waUSDC` (`0xd018…9c00`..`0x239e…41df`) + `waUSDC` shield & `depositFromNote` (`0xa85f…b696`) → Alice `PoolSol.shield(20 USDC)` (`0x891b…a8fe`) & `depositFromNote(USDC)` (`0x766c…13c7`) → Turn 0 `[USDC, waUSDC]` co-sign → Turn 2 atomic `USDC → waUSDC` swap via `/hub/swap/countersign` + AC-041 `400` check → live Aave v3 borrower driving `waUSDC.convertToAssets(1e18)` **`1000000074475641482 → 1000000096137217366`** → stale Turn 0 `challenge()` (`0x3c17…373b`) + autonomous `rust-watcher` Turn 2 FROST `checkpoint()` (`0x99b3…8db2`, `ChallengeCleared` turn 2) → `conclude()` (`0xee7b…2fa9`) + independent `transfer(assetIndex=1)` (`0x0072…ec61`, direct `waUSDC` SHIELD exit) → `waUSDC` unshield (`0xfcf5…0e21`, `19,899,998 waUSDC`) → Alice Aave `waUSDC.redeem()` (`0x5121…b451`, recovering `19,900,000 USDC`) → Hub FROST redeem (`89,999,999 waUSDC → 90,000,008 USDC`, `0xe01d…ff68`); all 6 receipts durable across SQLite restart. |
| **3. Zero-Daemon Real Chrome (Standalone Browser Mode)** | `node scripts/e2e-browser-standalone-pos.mjs --manifest ... --rpc ... --circuits-dir ...` | **PASS** (`10s`, `ok: true`, `zeroDaemonVerified: true`, `inBrowserSnarkjsUnshieldOk: true`) | Zero `armada-daemon` running; `armada_wasm.wasm` + EIP-1193 `approve` (`0x7c1b…9d61`) + `PoolSol.shield` (`0x3be4…c9212`) + WebCrypto-SHA-256-verified in-browser `snarkjs` `1x1` unshield (`0xf8b7…bcc4`). |
| **4. Offline Formal, Drift & Zero-Node Tarball Gate** | `lake build && emit_core_model.py --check && exophial refine --check && npm run check && node scripts/e2e-linux-release.mjs` | **PASS** | 0 `sorry`; `emit_core_model: zero drift`; `exophial refine: ok=true, count=40, drift=[]`; 247/247 TS tests + full Rust workspace tests green; `zero_node_in_release: true`, `browser_chrome_ok: true`. |

## 5. Honest status: what is still "cheese" and actively being fixed (Wave 10)

The automated suites above prove the real on-chain cryptography, FROST signing, Aave v3 yield accrual, watchtower rescue, and per-asset settlement — **but the current `ebe4a47` snapshot is not yet a clean, human-clickable browser demo.** Five concrete shortcuts ("cheese") still exist at `ebe4a47` and are being eliminated in **Wave 10**:

| # | Shortcut / Gap at `ebe4a47` | Why it blocks a real human user | Wave 10 Fix & Live Status |
|---|---|---|---|
| **1** | **Test harness runs the Hub's `waUSDC` funding leg & injects hidden DOM fields** (`#hub-wausdc-held-note-random`, `#hub-wausdc-held-note-value`, `#hub-wausdc-amount`) | A human clicking **Open Yield Channel** in Chrome cannot fund the Hub side without `e2e-browser-chrome.mjs` doing it from Node and pasting randoms into the DOM. | **In progress (W10-2 + W10B):** Lock-free `POST /hub/vault/deposit-wausdc` + `GET /hub/swap/channel/:id` on the Hub daemon; browser orchestrates the real Hub leg directly; delete all 3 hidden DOM inputs. |
| **2** | **`1x2_owned` VK missing from fixturenet `Groth16Verifier`** (forcing a magic-number `shieldGross` search in `e2e-browser-chrome.mjs` so `hubWaUsdc_after == 0`) | Any human typing an arbitrary USDC amount (e.g. `10` or `25` USDC) when `waUSDC` rate > `1.0` leaves a non-zero Hub remainder and reverts `AdjudicatorSol.transfer` with `payoutCountMismatch()`. | **Code committed (W10-1 `a01ce515` in `armada-nitro`, rebuilding env image; W10-3 `8fa2cb6`, 33/33 tests pass):** Registered `(1, 2)` (`1x2_owned`, already built in `armada-circuits`) on `Groth16Verifier` and generalized `buildPerAssetShieldTransferTx` to emit `1x1_owned` or `1x2_owned` automatically. |
| **3** | **No browser UI path for in-channel `waUSDC → USDC` exit (`SettleUsdc`) or Alice `waUSDC.redeem()`** | Chrome can only do direct `waUSDC` exit today, and Node calls `aliceWaUsdc.redeem()` after unshield. | **In progress (W10-2 + W10-3 + W10B):** Add lock-free `POST /wallet/redeem-wausdc` on Alice's daemon and wire both **Exit Swap (`waUSDC → USDC`)** and **Direct `waUSDC` Exit + Redeem** buttons into Chrome. |
| **4** | **`core_model` `delta: 0` / mismatched `#unshield-amount` workaround** | `liveOption2Swap` leaves `core_model`'s scalar balance at `19,900,000` (USDC principal) after swapping to `19,899,998` `waUSDC`, forcing the test script to pass the principal into `#unshield-amount`. | **Queued (W10B):** Display real multi-asset balances (`USDC`, `waUSDC`, live `convertToAssets` USDC value) directly in the UI and spend the tracked shielded note cleanly without faking `#unshield-amount`. |
| **5** | **Raw Stage-0 developer HTML + no one-command launcher** | `apps/web/index.html` is a 799-line raw debug form (manual hex secrets, URLs, raw integers) with no way to launch and click through the demo in one command. | **Skin committed (W10-4 `b7259e3`):** Ported official Armada dark + light gem-wash CSS tokens and chevron SVG mark from `armada-interface`. **W10B** wires the clean demo layout, collapsible dev drawer, auto-config from `GET /config`, and one-command `scripts/run-demo.mjs` (`npm run demo`). |
| **6** | **Branches not yet integrated onto `main`** | All Wave 9–10 work lives on linear feature worktrees (`armada-client`, `armada-nitro`, `armada-circuits`). | Integrate linearly onto `main` after Wave 10 passes full live-PoS verification. |

## 6. How to run the current live-PoS verification

From `armada-client` (`feat/w3-client-full-nitro-abi-linear`):

```bash
# 1. Offline formal proofs + emitter drift + invariant bindings + full Rust/TS + zero-Node tarball
cd lean && lake build && lake build hubSwapConformance && cd ..
python3 scripts/emit_core_model.py --check
exophial refine --ir-path .exophial/invariants.ir.json --emit-dir packages/invariants/src --targets typescript --check --json
npm run check
node scripts/e2e-linux-release.mjs

# 2. Against a booted armada-nitro live PoS fixturenet (with extracted /env + /circuits):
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

Once **Wave 10B** lands and passes live PoS, this page will be updated with the `npm run demo` one-command launcher instructions and final zero-cheese verification results.
