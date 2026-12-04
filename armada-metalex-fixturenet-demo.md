# armada-metalex: fixturenet E2E demo

## Goal

The immediate goal of `armada-metalex` is a **reproducible, live end-to-end demo of MetaLeX with
Armada privacy running on the `armada-nitro` fixturenet**: one local Ethereum L1 fixturenet
(`laconic-so` real `geth` + `lighthouse` brought to target state by `armada-nitro`'s reconciler)
deploying `PrivacyPool`, `GaslessShieldWrapper`, `ArmadaNitroAdjudicator`, `HubCustodian`, and
MetaLeX's Ethereum contracts together, driven by `armada-client`'s standalone zero-Node Rust
daemon (`crates/daemon`) and browser UI (`apps/web`).

In line with `armada-client`'s engineering rules (*"Everything is proven on the fixturenet before
Sepolia. Done = the e2e gate is green."*, `docs/SPEC.md` §4–5; *"Build the whole machine, shallow
and running, before any part of it is deep."*, `docs/process.md`), this document isolates the
minimum path to a live, clickable, gate-verified fixturenet demo — **41 points** (3 parallel
waves) for **Act 1** (relayed zero-gas `cyberSign`) and **59 points** cumulative (4 parallel
waves) for **Act 1 + Act 2** (full private-funding `cyberRAISE` deal + `gaslessShield` return to
`0zk`).

For the complete multi-product Ethereum L1 scope (MetaVesT, LeXscroW, RicardianTripler, BORG,
LeXcheX, company formation, and mobile/institutional apps, 110 points total), see
[`armada-metalex-plan.html`](armada-metalex-plan.html).

## 1. What the live demo proves (before vs. after)

Every action executes against real compiled Solidity contracts on real local Ethereum blocks
produced by the `armada-nitro` fixturenet — zero mocked EVM calls, zero synthetic receipts.

| What an observer inspects on fixturenet blocks | MetaLeX today (user's main EOA `0xMain`) | Act 1: relayed `cyberSign` (`0xClean_1`, 41 pts) | Act 2: funded `cyberRAISE` + return (`0xClean_3`, 59 pts) |
|---|---|---|---|
| On-chain party recorded by MetaLeX | `0xMain` (links wallet history, balances, ENS) | Fresh `0xClean_1` derived per engagement | Fresh `0xClean_3` derived per engagement |
| Gas source | `0xMain` pays gas from personal ETH | Relayer pays gas; `0xClean_1` holds **0 ETH** | Privately funded via `PrivacyPool` (or hub inventory) |
| Backward trace of inbound funds | Traces straight to user's personal wallet / CEX | **None** — zero inbound transfers to `0xClean_1` | Stops at `PrivacyPool` unshield (or `HubCustodian` / hub inventory) |
| Forward trace of refunds / proceeds | Returns to `0xMain` or known user wallet | N/A (signature-only agreement) | Terminates inside `PrivacyPool` (`gaslessShield` → `0zk` note) |
| Link across two MetaLeX engagements | Same `0xMain` appears on every agreement & deal | `0xClean_1` and `0xClean_2` share zero on-chain history | `0xClean_3` shares zero history with `0xClean_1`, `0xClean_2`, or `0xMain` |
| Automated gate verdict | — | `metalex-cybersign` green (0 ETH, valid registry state) | `metalex-cyberraise` green (provenance + `0zk` return verified) |

## 2. Fixturenet E2E topology

All components run inside one self-contained local environment. `armada-client` builds no chain of
its own: the `armada-nitro` fixturenet reconciler deploys both Armada and MetaLeX contracts and
publishes one deployment manifest consumed by `armada-client` (`scripts/config-from-manifest.mjs`).

```mermaid
swimlane-beta TB
  subgraph UI["Browser · armada-client apps/web"]
    u1["Act 1: New Engagement,<br/>Sign & Relay cyberSign"]
    u2["Act 2: Shielded 0zk → Fund,<br/>submitEOI / Pay → gaslessShield"]
  end
  subgraph DAE["Daemon · armada-client crates/daemon"]
    d1["crates/core-model (Lean 4.35)<br/>crates/armada-crypto (k256, HKDF)"]
    d2["SQLite WAL encrypted registry<br/>watcher.rs / rust-watcher"]
    d3["POST /relay & /relay/metalex<br/>(--enable-relayer)"]
  end
  subgraph FIX["armada-nitro fixturenet · geth + lighthouse"]
    f1["PrivacyPool &<br/>GaslessShieldWrapper"]
    f2["ArmadaNitroAdjudicator &<br/>HubCustodian (optional M7)"]
    f3["MetaLeX suite (M8):<br/>CyberAgreementRegistry,<br/>RoundManager, DealManager"]
  end
  subgraph EOA["Clean EVM addresses"]
    e1["0xClean_1 (0 ETH)<br/>0xClean_3 (pool-funded)"]
  end
  subgraph GATE["Fixturenet E2E gates"]
    g1["metalex-cybersign &<br/>metalex-cyberraise<br/>(provenance assertions)"]
  end
  u1 -->|HTTP JSON| d1
  u2 -->|HTTP JSON| d1
  d1 --> d2
  d1 -->|signatures / proofs| d3
  d3 -->|signContractFor| f3
  d3 -->|transact unshield| f1
  f1 -->|USDC + gas| e1
  f2 -.->|"hub inventory payout (M7)"| e1
  e1 -->|submitEOI / signDealAndPay| f3
  f3 -->|refund / proceeds| e1
  e1 -->|"permit + ShieldIntent via /relay"| f1
  f1 -->|receipts & logs| g1
  f3 -->|receipts & logs| g1
```

## 3. Live demo script (two acts on one fixturenet)

### Environment bringup

1. Start the `armada-nitro` fixturenet with the MetaLeX deploy module (`M8`): `geth` + `lighthouse`
   boot, the reconciler deploys Circle USDC, Aave/StataToken, `PrivacyPool`, `GaslessShieldWrapper`,
   `ArmadaNitroAdjudicator`, `HubCustodian`, and MetaLeX's `CyberAgreementRegistry`,
   `RoundManager`, and `DealManager`, and writes the fixturenet deployment manifest.
2. Generate `armada-client`'s runtime config directly from that manifest via
   `node scripts/config-from-manifest.mjs`.
3. Launch the standalone zero-Node daemon (`./target/debug/armada-daemon --enable-relayer
   --evm-rpc-url <fixturenet-rpc> --db ./data/armada.sqlite3`) and open `apps/web`.

### Act 1 — Zero-gas private `cyberSign` (41 points: `M1`–`M5`, `M8`)

1. In `apps/web`, click **New MetaLeX Engagement**. `crates/armada-crypto` derives `0xClean_1`
   via `HKDF-SHA256(ikm = rootSecret, salt = "armada-metalex", info = "engagement/0")` inside a
   `Zeroizing` buffer (zero raw keys on the JS heap, `AC-013`) and persists the encrypted index in
   SQLite WAL (`crates/daemon/src/store.rs`).
2. Select a standalone agreement deployed on fixturenet `CyberAgreementRegistry`; `crates/daemon`
   reads `agreements(contractId)` and confirms `finalizer == address(0)`.
3. Click **Sign & Relay**. `crates/armada-crypto` builds and signs EIP-712 `SignatureData`
   (verified against the deployed registry's `DOMAIN_SEPARATOR()` and `SIGNATUREDATA_TYPEHASH()`)
   and submits it to `POST /relay/metalex`.
4. The relayer broadcasts `signContractFor(0xClean_1, ...)` to the fixturenet.
5. **Audience verification on live fixturenet state:**
   - `CyberAgreementRegistry` records `0xClean_1` as a valid signatory on-chain.
   - `msg.sender` is the relayer; `eth_getBalance(0xClean_1) == 0` and inbound transfer count is `0`.
   - Click **New MetaLeX Engagement** a second time and sign another agreement → `0xClean_2` signs
     with `0 ETH` and zero on-chain relationship to `0xClean_1`.

### Act 2 — Funded `cyberRAISE` deal + private return (59 points cumulative: `+M6`, `+M9`)

1. Start in `apps/web` with shielded USDC in the user's `0zk` balance on the fixturenet
   `PrivacyPool` (using `armada-client`'s existing shield loop).
2. Click **New Deal Engagement** → derives fresh `0xClean_3` (structurally disjoint from
   `0xClean_1`, `0xClean_2`, and `0xMain` via closed Lean `EngagementKind` types).
3. Click **Fund Clean Address** → `M6` generates a live unshield proof and relays
   `PrivacyPool.transact` to deliver a rounded USDC + gas allocation to `0xClean_3`. (When
   optional `M7` is also landed, the user can toggle **Fund via Nitro Hub** to demonstrate a
   `HubCustodian` standing-inventory payout backed by an off-chain Nitro channel update settled
   later via `AllocationType.SHIELD = 3`.)
4. Click **Sign & Submit EOI / Pay Deal** → `0xClean_3` signs the deal's `CyberAgreementRegistry`
   payload (whose finalizer is `RoundManager` / `DealManager`) and submits `submitEOI` /
   `signDealAndPay` directly to the fixturenet MetaLeX contract.
5. Trigger an expired-EOI refund (`recallEOI`) or proceeds payout to `0xClean_3`, then click
   **Return to Shielded Pool** → `0xClean_3` signs an EIP-2612 permit + `ArmadaGaslessShield` v1
   `ShieldIntent`, and the relayer submits `gaslessShield` (`0x6e53fbcb`) back into the user's
   `0zk` note.
6. **Audience verification on live fixturenet state + gate:**
   - Backward trace from `0xClean_3` stops at `PrivacyPool` (or standing hub inventory) — never
     reaching `0xMain` or `0xClean_1`.
   - Forward trace from `0xClean_3` terminates inside `PrivacyPool` (`gaslessShield`) — never
     connecting to any other EOA.
   - Restart `armada-daemon` and confirm the encrypted engagement registry in SQLite WAL survives
     restart (`AC-007`) and exports/restores via AES-256-GCM `BackupBlob` (`AC-019`, `AC-020`).

## 4. Built baseline vs. exact demo slice

This fixturenet demo reuses `armada-client` (`integrated` @ `ee5cd57`, 29/29 closed pebbles,
`AC-000`–`AC-031`) and `armada-nitro` (`integrated` @ `4265b3c6`) directly:

- **Already built and verified:** Lean 4.35.0 spec + deterministic `Lean -> Rust` emitter
  (`scripts/emit_core_model.py --check`, `crates/core-model`, 100+ conformance traces);
  `crates/armada-crypto` (`#![forbid(unsafe_code)]`, `hkdf_extract_sha256`/`hkdf_expand_sha256`,
  `k256`, `alloy-primitives`, `BackupBlob` AES-256-GCM, live `anvil`-verified `HubCustodian`
  FROST/EIP-1271 per `AC-031`); `crates/daemon` (SQLite WAL + `ON DELETE CASCADE`, `watcher.rs`
  `block_progress`, 9-step `relay.rs` skeleton disabled by default per `AC-009`, live JSON-RPC
  transport in `hub_custodian_rpc.rs`, zero-Node Linux packager); `apps/web` zero-Node ESM shell;
  `armada-nitro` fixturenet reconciler (`PrivacyPool`, `ArmadaNitroAdjudicator`, `HubCustodian`).
- **Remaining slice specifically for the fixturenet E2E demo:** `M1`–`M6`, `M8`, `M9` (plus
  optional `M7` for the Nitro hub-inventory funding toggle).

### Correctness-by-construction design check

1. **Illegal states made impossible by construction:**
   - *Cross-engagement linkage, persona mixing, and key-space collisions* are ruled out by closed
     Lean ADTs (`EngagementKind.ephemeral` vs. `EngagementKind.durable PersonaKind`, monotonic
     index) emitted to `crates/core-model` (`--check`) and domain-separated HKDF-SHA-256 inside
     `crates/armada-crypto` (`Zeroizing`, zero JS-heap raw keys per `AC-013`).
   - *Unprovenanced funding or leaking returns* are ruled out by typed `crates/core-model`
     transitions, `SpendPolicy` checks (`AC-023`), and mandatory on-chain provenance assertions in
     both fixturenet E2E gates.
   - *Fixturenet-to-implementation drift* is ruled out by deriving all addresses from the
     `armada-nitro` fixturenet deployment manifest (`scripts/config-from-manifest.mjs`) and
     running every gate against real deployed bytecode on real local blocks.
2. **Eliminated duplication and synthetic shortcuts:**
   - Zero separate TypeScript repo, zero duplicate crypto/storage/relayer core, and zero mocked
     EVM/relayer stand-ins: `M4` replaces the local stand-ins in `crates/daemon/src/relay.rs`
     steps 7 & 9 with real JSON-RPC submission, and `M6` replaces the skeleton `DefaultPort` in
     `packages/wallet/src/wallet.ts` with live unshield + `gaslessShield` execution.

## 5. Execution waves & critical path

Chunk IDs and sizes match [`armada-metalex-plan.html`](armada-metalex-plan.html) §10 exactly
(`<= 12` points per `exophial` worker; **1 point = 10,000 tokens** of peak linear context).

| Wave | Chunk | Scope | Depends on | Points | Demo milestone unlocked |
|---|---|---|---|---:|---|
| 1 | **M1** | Invariants (`AC-036+`), Lean engagement/persona spec (`lean/ArmadaClient/Spec/MetaLeX.lean`), `crates/core-model` emission (`--check`), MetaLeX manifest/address config | — | 5 | Formal core & manifest schema ready |
| 2 *(parallel)* | **M2** | Engagement-key HKDF derivation & `k256` signer (`crates/armada-crypto`) + encrypted SQLite engagement table (`crates/daemon/src/store.rs`, `BackupBlob` parity) | M1 | 6 | Clean-address derivation & persistence |
| 2 *(parallel)* | **M3** | MetaLeX EIP-712 / raw-digest / `SafeTx` / permit / `ShieldIntent` builders (`crates/armada-crypto`) with `cast`-verified digest vectors | M1 | 6 | Ground-truth signing payloads |
| 2 *(parallel)* | **M4** | Live JSON-RPC gas estimation & submission in `crates/daemon/src/relay.rs`, `gaslessShield` (`0x6e53fbcb`), and `/relay/metalex` selector allow-list (`crates/daemon` + `armada-relayer`) | M1 | 7 | Live MetaLeX & gasless relay |
| 2 *(parallel)* | **M8** | MetaLeX deploy module in `armada-nitro` fixturenet stack (`stack/`, `env/reconciler`) writing deployed MetaLeX addresses into the fixturenet manifest | M1 | 9 | Live fixturenet with MetaLeX + Armada |
| 3 *(parallel)* | **M5** | **Act 1 end to end:** `cyberSign` daemon routes, Hermes-safe `packages/contracts` encoders, clickable `apps/web` Act 1 panel, and `metalex-cybersign` fixturenet gate | M2, M3, M4, M8 | 8 | **Act 1 fixturenet E2E demo live (41 pts)** |
| 3 *(parallel)* | **M6** | Live `PrivacyPool` unshield funding & `gaslessShield` return wired into `armada-client` wallet/daemon routes, with privacy provenance assertion | M2, M4 | 8 | Live private funding & return path |
| 4 | **M9** | **Act 2 end to end:** `cyberRAISE` client (`submitEOI`, `signDealAndPay`, `recallEOI`, officer actions), clickable `apps/web` Act 2 panel, and `metalex-cyberraise` fixturenet gate | M3, M6, M8 | 10 | **Act 1 + Act 2 fixturenet E2E demo live (59 pts)** |
| 4b *(optional, parallel)* | **M7** | `armada-nitro` hub-inventory funding via off-chain channel updates + `HubCustodian` payout & `SHIELD = 3` settlement toggle in `apps/web` | M6 | 6 | **Adds Nitro hub-inventory route (65 pts)** |

- **Act 1 fixturenet E2E demo (`M1`–`M5`, `M8`):** **41 points** across 3 sequential waves
  (critical path `M1` → `M8` → `M5` = 22 critical-path points).
- **Act 1 + Act 2 fixturenet E2E demo (`M1`–`M6`, `M8`, `M9`):** **59 points** across 4
  sequential waves (critical path `M1` → `M4` → `M6` → `M9` = 30 critical-path points).
- **With optional Nitro hub-inventory toggle (`+M7`):** **65 points** (runs in parallel with `M9`,
  adding zero wall-clock waves).

## 6. Automated acceptance criteria ("done")

The fixturenet E2E demo is done only when every gate below runs against the live `armada-nitro`
fixturenet and exits green with flat JSON verdicts (zero skips, zero mocks):

1. **Formal & emitter gate (`node scripts/test.mjs --verify-core-model`):** Lean 4.35.0 zero
   `sorry`, `scripts/emit_core_model.py --check` zero drift, 100+ Lean-vs-Rust differential traces.
2. **Crypto & vector suite (`cargo test`):** HKDF engagement derivation vectors (disjoint from
   `0zk` and `derive_wallet_id`), `cast`-verified `CyberAgreementRegistry` / `ShieldIntent` /
   EIP-2612 digest vectors, and fail-closed `SpendPolicy` negative tests.
3. **Act 1 gate (`metalex-cybersign` on fixturenet):** deploys and drives `armada-daemon` +
   `apps/web` against live fixturenet `CyberAgreementRegistry`, asserting valid on-chain signature
   for `0xClean_1`, relayer as `msg.sender`, `eth_getBalance(0xClean_1) == 0`, zero inbound
   transfers, and distinct unlinkable `0xClean_2` on a second agreement.
4. **Act 2 gate (`metalex-cyberraise` on fixturenet):** runs `shield → unshield fund 0xClean_3 →
   submitEOI / signDealAndPay → recallEOI / proceeds → gaslessShield return to 0zk`, asserting
   from fixturenet block logs that every inbound transfer to `0xClean_3` came strictly from
   `PrivacyPool`, the relayer, or hub inventory (`HubCustodian`), and every outbound return landed
   in the user's `0zk` commitment.
5. **Daemon & web invariants:** `AC-009` relayer disabled unless `--enable-relayer` is passed,
   zero `node:*` imports in `apps/web`, and SQLite WAL encrypted engagement persistence verified
   across a live `armada-daemon` restart and `BackupBlob` export/restore round-trip.

Once these fixturenet gates are green, moving the identical demo to **Ethereum Sepolia** is a
manifest swap (`scripts/config-from-manifest.mjs`), and the remaining MetaLeX product clients
(`M10`–`M16` in [`armada-metalex-plan.html`](armada-metalex-plan.html)) fan out independently.
