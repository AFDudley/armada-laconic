# armada-metalex: plan

> **Immediate deliverable — [Fixturenet E2E demo (`armada-metalex-fixturenet-demo.html`)](armada-metalex-fixturenet-demo.html):**
> Live, clickable two-act MetaLeX privacy demo running on the `armada-nitro` fixturenet (`Act 1`
> zero-gas `cyberSign` in 41 points; `Act 1 + Act 2` funded `cyberRAISE` + `gaslessShield` return
> in 59 points cumulative).

## Executive summary

`armada-metalex` adds Ethereum L1 MetaLeX support directly to **`armada-client`** so an Armada
user can take part in MetaLeX's on-chain legal and capital products (agreements, fundraising
rounds, grants, escrows, BORG membership, company formation) without exposing their identity or
the rest of their on-chain activity. MetaLeX is a client of this work and will cooperate on
deployment and testing.

The user acts in MetaLeX through a **clean EVM address**: a fresh secp256k1 key derived inside
`armada-client`'s native `#![forbid(unsafe_code)]` Rust crypto core (`crates/armada-crypto`) from
the user's Armada root secret, one per engagement, recoverable from their mnemonic or encrypted
AES-256-GCM backup. That address — never an Armada hub — is the party MetaLeX records, so the
user holds their agreements, allocations, and grants directly. Value reaches the address only from
Armada's shielded pool (an unshield from the user's `0zk` address) or from an `armada-nitro` hub's
standing inventory (a `HubCustodian` payout settled off-chain against a Nitro channel), and value
leaving it is shielded back to the user's `0zk` address. The address therefore carries the
engagement and nothing else: no link to the user's wallet, their other engagements, or their
shielded balance.

Where MetaLeX verifies a signature instead of the transaction sender, the relayer submits the
user's signature and the clean address never needs gas. Where MetaLeX requires the sender to act,
the address is funded with gas and the needed asset through the same private routes.

This revision replaces the October 2026 greenfield TypeScript-repository plan with a single-core
architecture built on what is already shipped in `armada-client` (`integrated` @ `ee5cd57`, 29/29
closed pebbles, `AC-000`–`AC-031`): the Lean 4.35.0 formal core (`lean/` → `crates/core-model`),
the audited Rust cryptography workspace (`crates/armada-crypto` + `packages/rust-core`), the
standalone zero-Node Linux daemon (`crates/daemon` over SQLite WAL + `ON DELETE CASCADE`), the
zero-Node browser client (`apps/web`), and the Expo 54 / React Native 0.81 (Hermes) consumer and
institutional MPC mobile apps (`apps/consumer`, `apps/institutional`). Durable MetaLeX personas
(LeXcheX, BORG, founder identities) can additionally use `armada-client`'s hardware enclave
(`packages/enclave-module`) and institutional MPC / `SpendPolicy` / GrapheneOS Titan M2
attestation boundary.

Following `armada-client`'s founding rule (*shallow and running end to end first*,
`docs/process.md`), a thin clickable browser UI slice in `apps/web` is pulled directly into the
first two milestones so MetaLeX privacy gains are demonstrable live as early as possible:

- **Demo 1 — Zero-gas private `cyberSign` in `apps/web` (32 points, `M1`–`M5`):** derive a clean
  address `0xClean_1`, sign a real `CyberAgreementRegistry` agreement, relay `signContractFor`,
  and verify on a block explorer that `0xClean_1` holds **0 ETH, 0 inbound transfers, and zero
  on-chain link** to the user's wallet or any other agreement. Requires zero shielded-pool proving.
- **Demo 2 — Funded `cyberRAISE` deal + private return in `apps/web` (51 points, `M1`–`M4`, `M6`,
  `M8`, `M9`; 59 points cumulative with Demo 1):** start from a shielded `0zk` USDC balance,
  derive an unlinkable `0xClean_2`, fund it privately from `PrivacyPool`, execute `submitEOI` /
  `signDealAndPay`, and shield proceeds/refunds back to `0zk` via `gaslessShield` — stopping both
  backward and forward Etherscan traces at the shielded pool.

Scope is Ethereum L1. Total remaining work for the full product suite is **110 points** across 16
exophial chunks (down from 124 points in the October 2026 greenfield plan, while adding formal
Lean proofs, native Rust cryptography, and desktop/browser/mobile coverage). For the dedicated,
self-contained **fixturenet E2E demo** specification (41 points for Act 1 on the `armada-nitro`
fixturenet; 59 points cumulative for Act 1 + Act 2), see
[`armada-metalex-fixturenet-demo.html`](armada-metalex-fixturenet-demo.html).

## 1. Scope

**In scope**, all on Ethereum mainnet, tested on Ethereum Sepolia, `anvil`, and the `armada-nitro`
fixturenet:

- MetaLeX's shared suite at its Ethereum deployment (`docs/reference/deployments.md:17-30`):
  `CyberAgreementRegistry` (cyberSign), the cyberRAISE round and deal managers, secondary trading,
  the cap-table and issuance contracts, and LeXcheX credentials.
- The Ethereum-only `ParentCoFactory` (`deployments.md:40`) and company formation, which is paid
  in USDC on Ethereum mainnet (`docs/webapp/formation.md:35,240`).
- Products that users deploy themselves, deployed on Ethereum: MetaVesT, LeXscroW,
  RicardianTripler, and BORG.

**Out of scope:** every MetaLeX element that runs on another chain. That covers ACE and the
PumpCorp stack (Base only), Solana-bridged tokens, and the shared suite's Base, Arbitrum, and
zkSync Era deployments. Off-chain MetaLeX tools that involve no address or transaction (the GAIBE
assistant, cap-table planning tools) need no wrapper.

## 2. Live demo path & observable privacy gain

For the dedicated, self-contained fixturenet E2E demo specification — including full bringup
steps, topology diagram, wave schedule, and automated acceptance gates — see
**[armada-metalex: fixturenet E2E demo](armada-metalex-fixturenet-demo.html)**.

To make the privacy gain immediately visible to MetaLeX and stakeholders — not buried behind a
CLI-only milestone — thin clickable browser flows in `apps/web` ship inside `M5` (Demo 1) and
`M9` (Demo 2).

### Before vs. after on a block explorer

| What an observer checks on Etherscan | MetaLeX today (user's main EOA `0xMain`) | Demo 1: `cyberSign` (`0xClean_1`, 32 pts) | Demo 2: `cyberRAISE` (`0xClean_2`, 51 pts) |
|---|---|---|---|
| On-chain party recorded by MetaLeX | `0xMain` (ENS, DeFi history, treasury exposed) | Fresh `0xClean_1` derived per engagement | Fresh `0xClean_2` derived per engagement |
| Gas source | `0xMain` pays gas directly from personal ETH | Relayer pays gas; `0xClean_1` has **0 ETH** | Privately funded via `PrivacyPool` or hub inventory |
| Backward trace of funding | Links directly to CEX withdrawals, payroll, or treasury | **None** — zero inbound transfers to `0xClean_1` | Stops at `PrivacyPool` unshield or standing hub inventory |
| Forward trace of refunds / proceeds | Lands back in `0xMain` or user's known wallets | N/A (signature-only agreement) | Terminates inside `PrivacyPool` (`gaslessShield` → `0zk`) |
| Link across two engagements | Same `0xMain` appears on every agreement and deal | `0xClean_1` and `0xClean_2` share zero on-chain history | `0xClean_2` shares zero on-chain history with `0xClean_1` or `0xMain` |
| Live dependency boundary | Existing MetaLeX web app | Runs on Sepolia / `anvil` against real `CyberAgreementRegistry`; **no ZK proving required** | Requires `M6` (wiring live unshield + `gaslessShield` into `armada-client`) |

### Demo 1 — Zero-gas private `cyberSign` (32 points: `M1`–`M5`)

**Goal:** Deliver a clickable browser demo on Ethereum Sepolia (or `anvil` against compiled
MetaLeX bytecode) as early as possible, without waiting for shielded-pool proving (`M6`).

1. Open `apps/web` connected to `armada-daemon --enable-relayer`.
2. Click **New MetaLeX Engagement** → `crates/armada-crypto` derives `0xClean_1` at engagement
   index `0` (and records the encrypted index in SQLite WAL).
3. Load an agreement from `CyberAgreementRegistry` (`0xa9E808B8eCBB60Bb19abF026B5b863215BC4c134`);
   the daemon verifies via `agreements(contractId)` that it has no finalizer.
4. Click **Sign & Relay** → `crates/armada-crypto` signs EIP-712 `SignatureData` inside Rust
   (`Zeroizing` buffer, zero raw keys on JS heap) and submits it to `POST /relay/metalex`.
5. The relayer broadcasts `signContractFor(0xClean_1, ...)`.
6. **Verify privacy on explorer:** open the transaction receipt and `0xClean_1` — the agreement is
   validly signed on-chain, `msg.sender` is the relayer, `0xClean_1` has `0 ETH` and zero prior
   transactions. Repeat for a second agreement to show `0xClean_2` has zero on-chain link to
   `0xClean_1`.

### Demo 2 — Funded `cyberRAISE` deal + private return (51 points: `M1`–`M4`, `M6`, `M8`, `M9`)

**Goal:** Demonstrate a complete private capital lifecycle — private funding, on-chain investment,
and private return — on the `armada-nitro` fixturenet and Ethereum Sepolia.

1. Start in `apps/web` with shielded USDC in the user's `0zk` balance (already part of
   `armada-client`'s shield/yield loop).
2. Click **New Deal Engagement** → derives fresh `0xClean_2` (disjoint from `0xClean_1` and from
   any durable persona).
3. Click **Fund Clean Address** → `M6` unshields a rounded USDC + gas amount from `PrivacyPool`
   (or, once `M7` lands, triggers a hub standing-inventory payout backed by an off-chain Nitro
   channel) directly to `0xClean_2`.
4. Click **Sign & Submit EOI / Pay Deal** → `0xClean_2` submits `submitEOI` or `signDealAndPay`
   (carrying its `CyberAgreementRegistry` signature inside the call) to MetaLeX's deployed
   `RoundManager` / `DealManager`.
5. When a refund (`recallEOI`) or proceeds arrive at `0xClean_2`, click **Return to Shielded
   Pool** → `0xClean_2` signs an EIP-2612 permit and `ArmadaGaslessShield` `ShieldIntent`, and
   the relayer executes `gaslessShield` (`0x6e53fbcb`) straight back into the user's `0zk` note.
6. **Verify privacy on explorer + automated gate:** `metalex-cyberraise` asserts every inbound
   transfer to `0xClean_2` came solely from `PrivacyPool`, the relayer, or hub inventory, and
   every outbound return landed in a `0zk` commitment — zero link to `0xMain` or `0xClean_1`.

## 3. Current baseline in `armada-client`

Before sizing net-new MetaLeX work, this table records what is already built and verified in
`armada-client` (`integrated` @ `ee5cd57`) and sibling repositories versus what remains to wire.

| Layer / capability | Status today | Grounded location | What MetaLeX reuses vs. adds |
|---|---|---|---|
| Formal state-machine core (`Lean 4.35 -> Rust`) | **Built & verified** (`zero sorry`, 100+ differential traces) | `lean/ArmadaClient/Spec/`, `scripts/emit_core_model.py`, `crates/core-model` | Extend `lean/` with closed MetaLeX engagement & persona ADTs; emit deterministically into `crates/core-model` (`--check` enforced). |
| Audited Rust crypto (`#![forbid(unsafe_code)]`) | **Built & verified** (HKDF-SHA-256, `k256` ECDSA, `alloy-primitives`, AES-256-GCM `BackupBlob`, `frost-secp256k1-evm` 3.0.0) | `crates/armada-crypto/src/{kdf,primitives,backup,deposit_binding,hub_custodian}.rs` | Reuse `hkdf_extract_sha256` / `hkdf_expand_sha256`, `k256`, `alloy-primitives`, and `BackupBlob`; add engagement-key KDF and MetaLeX EIP-712 / raw-digest builders. |
| Standalone zero-Node daemon & SQLite WAL | **Built & verified** (`rusqlite` WAL + `PRAGMA foreign_keys = ON` + `ON DELETE CASCADE`, Linux packager + `Dockerfile.rust`) | `crates/daemon/src/{store,server,routes,watcher,transport,hub_custodian_rpc}.rs`, `stack/` | Add encrypted engagement-registry tables under the same SQLite WAL / backup / wipe boundary and MetaLeX HTTP routes. |
| Chain watcher & Nitro watchtower | **Built & verified** (`block_progress` reorg cascade, `/watcher/ingest-block`, `/v1/logs`, `/watchtower/responses`, aligned with `AFDudley/rust-watcher`, `AC-030`) | `crates/daemon/src/watcher.rs`, `AFDudley/rust-watcher` | Index MetaLeX contract events (agreements, allocations, escrow deposits, vested payouts) through the existing `block_progress` pipeline. |
| `HubCustodian` live EVM execution & EIP-1271 | **Built & verified on `anvil`** (`AC-031`, 21-path adjudicator matrix, Hermes-safe encoders) | `crates/armada-crypto/src/hub_custodian.rs`, `crates/daemon/src/hub_custodian_rpc.rs`, `packages/contracts/src/hub-custodian.ts` | Reuse `hub_custodian_rpc.rs` JSON-RPC transport and `HubCustodian` delegate/FROST flow for hub-inventory funding and institutional personas. |
| Hardware custody, mobile signer & institutional MPC | **Built & verified** (iOS Secure Enclave, Android StrongBox/Titan M2 `SELF_SIGNED`, `ConsumerSignerBoundary` atomic `sign_batch`, `SpendIntentContext`, `SpendPolicy`, `NonceWal`, dual-curve MPC, Noise/X25519) | `packages/rust-core/src/`, `packages/custody/`, `packages/enclave-module/` | Keep clean-address private keys off the JS heap (`AC-013`); back durable BORG/LeXcheX/founder personas with enclave or institutional MPC custody. |
| Web & mobile client shells | **Built & verified** (`apps/web` zero-Node ESM; `apps/consumer` & `apps/institutional` Expo 54 / RN 0.81 Hermes, zero `nodejs-mobile`, Maestro specs) | `packages/ui/`, `apps/web/`, `apps/consumer/`, `apps/institutional/`, `e2e/maestro/` | Ship thin clickable `apps/web` demo panels directly inside `M5` (Demo 1) and `M9` (Demo 2); expand to full mobile/institutional views in `M15` (adopting v2 `Lean -> TS` emission as `AC-032`–`AC-035` land). |
| Relayer pipeline | **Partial** (`crates/daemon/src/relay.rs` implements the 9-step `AC-012` pipeline disabled by default per `AC-009`, but steps 7 & 9 are local stand-ins; `armada-relayer` already runs production `transact` + `gaslessShield` `0x6e53fbcb`) | `crates/daemon/src/relay.rs`, `armada-relayer/relayer-v2/actor/src/relay/selectors.ts` | Wire real JSON-RPC gas estimation & submission into `crates/daemon/src/relay.rs`, add `gaslessShield` and MetaLeX selector allow-list, and expose `/relay/metalex` in both daemon and `armada-relayer` (`M4`). |
| Shielded-pool proving & sync | **Partial** (`packages/wallet/src/wallet.ts` `DefaultPort` is a skeleton over `vendor/armada-sdk`; `packages/rust-core/src/prover.rs` defines the `< 3 GB` RSS / SHA-256 manifest prover boundary) | `packages/wallet/`, `vendor/armada-sdk`, `packages/rust-core/src/prover.rs` | Wire live unshield proof generation and `gaslessShield` (`armada-sdk/src/tx/gasless-shield.ts`) against the `armada-nitro` fixturenet and Sepolia pool (`M6`; not required for Demo 1). |
| MetaLeX domain modules | **Not yet built** (zero MetaLeX code in `armada-client`) | — | Build `M1`–`M16` below. |

### Correctness-by-construction design check

1. **General classes of illegal state made impossible by construction (and structural mechanisms):**
   - **Cross-engagement linkage and persona conflation** (reusing a one-off engagement address
     across engagements, silently mixing an ephemeral engagement with a soulbound `LeXcheX` /
     `BORG` / founder persona, or colliding with the `0zk` keyset): eliminated by closed Lean
     algebraic data types (`EngagementKind.ephemeral` vs. `EngagementKind.durable PersonaKind`,
     monotonic engagement indices) in `lean/ArmadaClient/Spec/` deterministically emitted to
     `crates/core-model` (`scripts/emit_core_model.py --check`), paired with domain-separated
     HKDF-SHA-256 derivation inside `crates/armada-crypto` (`#![forbid(unsafe_code)]`,
     `Zeroizing` key buffers, zero raw keys on the JS heap per `AC-013`).
   - **Unprovenanced funding or leaking return paths** (funding a clean address from a user's
     personal EOA or returning proceeds to a non-`0zk` address): eliminated by typed
     funding/return transitions in `crates/core-model`, `SpendIntentContext` / `SpendPolicy`
     verification in `packages/rust-core` (`AC-022`, `AC-023`), and mandatory on-chain
     provenance assertions in every fixturenet gate.
   - **Spec-to-implementation drift**: eliminated by registering MetaLeX invariants in
     `.exophial/invariants.ir.json` (`AC-036+`), enforcing `Lean -> Rust` emitter `--check` and
     differential conformance in `npm run check`, and running contract checks against compiled
     Solidity bytecode on `anvil` / `armada-nitro` fixturenet.
2. **Superseded plan and duplicated implementations eliminated:**
   - Supersedes the October 2026 plan for a standalone TypeScript `armada-metalex` repository
     carrying a parallel `viem` key-derivation/signing stack, a second encrypted storage format
     around `@armada/sdk`, a second relayer client, and standalone `armada-interface` React/wagmi
     components. Zero second crypto core, zero duplicate backup/storage engine, and zero JS-heap
     secp256k1 signing fallback coexist with `armada-client`.

## 4. How it works

Every engagement uses the same four steps, executed through `armada-client`'s single Rust core.

1. **Derive the clean address.** Inside `crates/armada-crypto`, derive
   `engagementKey = HKDF-SHA256(ikm = rootSecret, salt = "armada-metalex", info = "engagement/" || uint32(index))`,
   reduced to a valid secp256k1 scalar (`k256::SecretKey`, wrapped in `Zeroizing`).
   `rootSecret` is already derived byte-for-byte across Rust and TypeScript by
   `derive_root_secret` (`crates/armada-crypto/src/kdf.rs`, salt `"armada-v1"`, info `"root"`).
   The `"armada-metalex"` domain tag keeps engagement keys disjoint from the `0zk` keyset
   (`armada-sdk/src/wallet/derive.ts`) and from `derive_wallet_id` (`"armada-wallet-id:v1"`).
   Each engagement receives a unique monotonic index; the daemon and mobile apps persist the
   encrypted engagement-to-index map in their existing SQLite WAL database (`crates/daemon/src/store.rs`,
   `AC-007`), sealed with the same AES-256-GCM `BackupBlob` envelope (`crates/armada-crypto/src/backup.rs`,
   `AC-019`/`AC-020`) and destroyed on wallet wipe (`AC-016`). For durable institutional personas
   (`BORG`, `LeXcheX`, founder identities), `apps/institutional` can alternatively bind the persona
   to `packages/rust-core`'s secp256k1 FROST / hardware-enclave custody (`AC-021`–`AC-027`).
2. **Fund it, if the action needs funds or gas.** Two private routes are supported:
   - **Shielded pool unshield (`PrivacyPool.transact`):** Unshield ERC-20 tokens (or WETH/ETH) from
     the user's `0zk` address directly to the clean EVM address via the relayer.
   - **Hub inventory payout backed by an `armada-nitro` channel:** Because post-N1b/N2b
     `ArmadaNitroAdjudicator` holds pool commitments and settles channel exits inside the pool via
     `pool.transactOwned` rather than raw `_transferAsset` (`ArmadaNitroAdjudicator.sol:135-175`,
     `PoolSpend.sol:121-195`), the hub delivers native ETH (gas) and/or ERC-20 directly from
     standing hub inventory (via `HubCustodian.execute`, `HubCustodian.sol:91-117`, or the hub's
     hot payout wallet) against off-chain Nitro channel balance updates co-signed by the user and
     the hub's EIP-1271 delegate. The hub settles its accumulated channel balance back into the
     pool via `AllocationType.SHIELD = 3` (`ArmadaNitroAdjudicator.sol:18,39`). Because payouts
     come from standing hub inventory against off-chain channel updates, they correspond to no
     per-user on-chain deposit or unshield.
3. **Act.** Sign the MetaLeX payload with the clean key inside `crates/armada-crypto` /
   `packages/rust-core` (never exposing raw secret bytes to JS/Hermes, `AC-013`). If the MetaLeX
   contract verifies the signature rather than `msg.sender`, the relayer submits it; otherwise the
   clean address sends the transaction itself.
4. **Return value.** Whatever the clean address receives (vested tokens, refunds, sale proceeds)
   is shielded back to the user's `0zk` address — through the gasless permit shield
   (`gaslessShield`, selector `0x6e53fbcb`, `armada-relayer/relayer-v2/actor/src/relay/selectors.ts:21-23,40`,
   signed with `ArmadaGaslessShield` v1 `ShieldIntent` from `armada-sdk/src/tx/gasless-shield.ts`)
   when the token supports EIP-2612, or via a funded standard shield otherwise.

The `armada-nitro` hub is never a MetaLeX party. Its sole role is private funding from standing
inventory against off-chain channel updates.

### System interactions

The diagrams show the interactions between system components in three stages. Each lane is one
component. A label on an arrow names what passes to the next lane. `/relay/metalex` and the
MetaLeX signer/client modules are planned (`M1`–`M16`); every underlying `armada-client`,
`armada-nitro`, and `armada-relayer` primitive already exists.

**Funding.** `armada-relayer` already relays `transact`
(`armada-relayer/relayer-v2/actor/src/relay/selectors.ts:33`); `crates/daemon` already implements
the 9-step relayer pipeline (`crates/daemon/src/relay.rs`) and live `HubCustodian` JSON-RPC
(`crates/daemon/src/hub_custodian_rpc.rs`). Channel settlement uses `ArmadaNitroAdjudicator`
`SHIELD = 3` commitments (`ArmadaNitroAdjudicator.sol:39,159-175`).

```mermaid
swimlane-beta TB
  subgraph DEV["Device · armada-client (core-model, armada-crypto, rust-core)"]
    d1["prove unshield<br/>to clean address"]
    d2["co-sign off-chain Nitro<br/>channel update with hub"]
  end
  subgraph REL["Relayer · crates/daemon or armada-relayer"]
    r1["POST /relay<br/>transact"]
  end
  subgraph HUB["armada-nitro hub · HubCustodian"]
    h1["verify channel update,<br/>pay from standing inventory"]
  end
  subgraph POOL["PrivacyPool"]
    p1["transact: unshield"]
  end
  subgraph ADJ["ArmadaNitroAdjudicator"]
    j1["later settle hub balance<br/>via SHIELD = 3 commitment"]
  end
  subgraph EOA["Clean address"]
    a1["receives ETH, tokens"]
  end
  d1 -->|proof, fee note| r1
  r1 -->|transact| p1
  p1 -->|unshield| a1
  d2 -->|off-chain state| h1
  h1 -->|"ETH / ERC-20 payout"| a1
  h1 -->|"finalized channel"| j1
```

**Action.** The MetaLeX contract decides the path. If it checks the signature, the relayer submits
it through `/relay/metalex`. If it checks `msg.sender`, the clean address sends the transaction.

```mermaid
swimlane-beta TB
  subgraph DEV["Device · armada-client (armada-crypto, enclave/MPC)"]
    d1["sign EIP-712, permit,<br/>raw digest or SafeTx<br/>with clean key"]
    d2["sign transaction<br/>with clean key"]
  end
  subgraph REL["Relayer · crates/daemon or armada-relayer"]
    r1["POST /relay/metalex<br/>selector allow-list (M4)"]
  end
  subgraph EOA["Clean address"]
    a1["sends transaction,<br/>pays gas"]
  end
  subgraph MLX["MetaLeX contracts"]
    m1["signContractFor, voidContractFor,<br/>LeXscroW execute, depositTokensWithPermit,<br/>adoptBORGParticipationAgreementWithSignature,<br/>Safe execTransaction"]
    m2["submitEOI, signDealAndPay,<br/>MetaVesT withdraw, exercise, ..."]
  end
  d1 -->|"relayed: signature"| r1
  r1 -->|"msg.sender = relayer"| m1
  d2 -->|"sender: signed tx"| a1
  a1 -->|"msg.sender = clean address"| m2
```

**Return.** The gasless shield wrapper pulls EIP-2612 tokens from the clean address with the
permit and shields them to the user's `0zk` note. The relayer pays the gas
(`selectors.ts:21-23,40`).

```mermaid
swimlane-beta TB
  subgraph MLX["MetaLeX contracts"]
    m1["pay vested tokens,<br/>refunds, proceeds"]
  end
  subgraph EOA["Clean address"]
    a1["holds tokens"]
  end
  subgraph DEV["Device · armada-client (armada-crypto)"]
    d1["sign EIP-2612 permit<br/>and ShieldIntent"]
  end
  subgraph REL["Relayer · crates/daemon or armada-relayer"]
    r1["POST /relay<br/>gaslessShield (0x6e53fbcb)"]
  end
  subgraph POOL["GaslessShieldWrapper, PrivacyPool"]
    p1["gaslessShield<br/>→ shield to 0zk note"]
  end
  m1 -->|transfer| a1
  d1 -->|signatures| r1
  r1 -->|gaslessShield| p1
  a1 -->|"permit: transferFrom"| p1
```

## 5. Products

"Relayed" means the relayer submits the clean address's signature and the address needs no gas.
"Sender" means the contract checks or charges `msg.sender`, so the address sends the transaction
and needs gas.

### 5.1 cyberSign: CyberAgreementRegistry

| Action | Signature | Submission |
|---|---|---|
| Sign or countersign an agreement | EIP-712 `SignatureData` (§6.1) | Relayed through `signContractFor(signer, …)` (`CyberAgreementRegistry.sol:470`) when the agreement has no finalizer |
| Void an agreement | EIP-712 `VoidSignatureData` | Relayed through `voidContractFor`, which accepts any sender and checks the party's signature unless the finalizer submits |
| Set or revoke a signing delegate | none | Sender |
| Sign in to MetaLeX's app | Off-chain sign-in message | No transaction |

`signContractFor` checks the signer's signature (`:1016-1039`) and requires the sender to be the
finalizer or the signer **only when the agreement names a finalizer** (`:533-538`). The client
reads the finalizer from the registry's public `agreements(contractId)` getter (`:116`, field
`:78`) before signing:

- Standalone cyberSign agreements, created through `createStandaloneContractAndSignFor`, always
  have no finalizer (`:346-387`) and are always relayed.
- Agreements created by MetaLeX's contracts name that contract as finalizer: LeXcheX
  (`creds/lexchexMinter.sol:182,257`), deals (`storage/DealManagerStorage.sol:154`), rounds
  (`storage/RoundManagerStorage.sol:249`), secondary trades (`storage/SecondaryTradeStorage.sol:398`),
  and the SegCo and board-consent agreements (`ParentCoFactory.sol:512,539`;
  `MetaDAOFactory.sol:447,474`). Those signatures travel inside the product's own transaction.

### 5.2 cyberRAISE: rounds and deals

| Action | Submission | Funding and return |
|---|---|---|
| Submit an expression of interest (`submitEOI`), with the registry signature and payment | Sender; payment is taken from the caller | Fund the ticket amount and gas; the allocated LET lands at the clean address |
| Sign and pay a deal (`signDealAndPay`) | Sender | Same |
| Recall an expired expression of interest (`recallEOI`) | Sender | Shield the refund back |
| Secondary trades | Sender | Same pattern as primary deals |

A round can credential a qualifying investor with LeXcheX at allocation, binding the credential
to the clean address (§5.4). The issuer-side officer actions (`createRound`, `allocate`, `reject`)
are sender transactions, with the officer's escrowed signature checked under each `RoundManager`'s
own EIP-712 domain, read from the instance at runtime.

### 5.3 Cap table and company operations

Founder and officer actions are all sender transactions: setting up or forming a company
(formation costs 1,000 USDC on Ethereum mainnet), publishing officers, seating a board, and the
`IssuanceManager`'s `onlyOwner` certificate and scrip functions. Holders transfer, scripify, and
de-scripify LETs as senders, and shield any proceeds back. Approving security-class terms is an
off-chain signature. Board consents produce a cyberSign agreement (§5.1).

### 5.4 LeXcheX credentials

The user verifies their wallets with off-chain signatures and signs the LeXcheX agreement, whose
finalizer is the LeXcheX minter, so that signature rides in the minter's transaction. The
credential is soulbound to the address that earns it and records investor type, jurisdiction, and
KYC facts. An address holding a credential is therefore a durable **investor persona** modeled
explicitly in `lean/ArmadaClient/Spec/` (`EngagementKind.durable PersonaKind.lexchex`), kept
structurally separate from one-off engagement addresses, and the client requires explicit user
confirmation before minting. Institutional investors can hold this persona behind
`apps/institutional`'s hardware enclave and `SpendPolicy` boundary.

### 5.5 MetaVesT grants

The grant's award agreement is signed through cyberSign. Every grantee action on the grant itself
is sender-gated (`onlyGrantee`, `BaseAllocation.sol:306`; `TokenOptionAllocation.sol:134`;
`RestrictedTokenAllocation.sol:152`): withdrawing vested tokens, exercising options (strike paid
in USDC from the clean address), claiming repurchase proceeds, confirming milestones, and
transferring rights. The address is funded with gas, and with the strike for an exercise, and
received tokens are shielded back.

### 5.6 LeXscroW

| Action | Submission |
|---|---|
| `depositTokensWithPermit` | Relayed: the clean address signs an EIP-2612 permit and the relayer submits the deposit |
| `depositTokens` | Sender |
| `execute()` | Relayed: unpermissioned, anyone can call it |
| `updateBuyer`, `updateSeller`, `electToTerminate` | Sender |

Escrow outputs land at the party addresses and are shielded back.

### 5.7 RicardianTripler

Proposing and confirming a DoubleToken LeXscroW agreement are sender transactions.
`adoptBORGParticipationAgreementWithSignature` accepts a signature from anyone and is relayed.
That signature is over the **raw digest** `keccak256(abi.encode(details))`, checked with
`ecrecover` or ERC-1271 (`RicardianTriplerBORGParticipation.sol:144-148`), not an EIP-712 or
personal-sign message, so `crates/armada-crypto`'s signer exposes explicit raw-digest signing.

### 5.8 BORG

A BORG member is an owner of a Gnosis Safe that runs MetaLeX's guard. The member co-signs Safe
transactions with EIP-712 `SafeTx` signatures; the relayer submits `execTransaction`, and the guard
enforces the BORG's whitelist. Self-removal through `ejectImplant` is a sender transaction. Joining
starts with the BORG Participation Agreement (§5.7). Membership is long-lived, so a BORG address is
a durable persona (`EngagementKind.durable PersonaKind.borg`), and institutional BORG signers can
route `SafeTx` approvals through `apps/institutional`'s Operator / Co-Signer MPC workflow with
independent `SpendIntentContext` verification (`AC-022`), local `SpendPolicy` (`AC-023`), and
GrapheneOS Pixel Titan M2 attestation (`AC-025`).

## 6. Signing

All MetaLeX digest construction and secp256k1 signing live in `crates/armada-crypto`
(`#![forbid(unsafe_code)]`, using `alloy-primitives` and `k256`, already vendored in the
`armada-client` workspace), with pure Hermes-safe ABI encoders in `packages/contracts` where
mobile UI previews need calldata inspection without `node:*` imports.

### 6.1 CyberAgreementRegistry

- Domain: `EIP712Domain(string name,string version,uint256 chainId,address verifyingContract)`
  with name `CyberAgreementRegistry`, version `1`, the chain ID fixed at initialization, and
  verifying contract `0xa9E808B8eCBB60Bb19abF026B5b863215BC4c134`.
- Type: `SignatureData(bytes32 contractId,address signer,string legalContractUri,string[]
  globalFields,string[] partyFields,string[] globalValues,string[] partyValues)`, with string
  arrays hashed element by element (`_hashStringArray`, `:1068-1076`).
- Confirmed against the live Ethereum deployment: `DOMAIN_SEPARATOR()` returns
  `0x2449d9cb31bee23a0bc07db884e744da4fdb3d6614e0811a30fb96d3b874a4f4` and
  `SIGNATUREDATA_TYPEHASH()` returns
  `0xe37d17c3ab7740aee31093101f9d27d139a5c3b35324b266efe5d085d6486f05`, both equal to the values
  computed from source.
- `VoidSignatureData(bytes32 contractId,address party)` uses the same domain.

### 6.2 Other signatures

| Signature | Format | Where implemented |
|---|---|---|
| RoundManager / DealManager officer signatures | EIP-712 under each instance's own domain, read at runtime | `crates/armada-crypto/src/metalex/eip712.rs` |
| RicardianTripler adoption | Raw `keccak256(abi.encode(details))` digest | `crates/armada-crypto/src/metalex/signer.rs` |
| BORG co-signing | Safe EIP-712 `SafeTx` under the Safe's domain | `crates/armada-crypto/src/metalex/eip712.rs` (+ optional `apps/institutional` MPC approval) |
| LeXscroW permit deposit | EIP-2612 permit for the token | `crates/armada-crypto/src/metalex/eip712.rs` |
| Return to the pool | `ArmadaGaslessShield` v1 `ShieldIntent` (`armada-sdk/src/tx/gasless-shield.ts`) + EIP-2612 permit | `crates/armada-crypto/src/metalex/eip712.rs` |

## 7. Privacy

The clean address and everything it does are public by design: it is the user's MetaLeX identity
for that engagement. The architecture prevents linkage to anything else.

| Possible link | How `armada-client` prevents it |
|---|---|
| Where the address's funds come from | Its only inbound transfers are unshields from `PrivacyPool` and standing-inventory payouts from the `armada-nitro` hub; enforced in `crates/core-model` transitions, `SpendPolicy` (`AC-023`), and every gate's on-chain provenance assertion |
| Gas | Relayed actions need none. Gas for sender actions arrives through the same two private routes |
| Amount and timing of an unshield | Fund with rounded, slightly larger amounts, shield the change back, and fund ahead of the action where the product allows |
| Where its value goes | Back to the user's `0zk` address through `gaslessShield` (or standard shield), never to another address of theirs |
| Reuse across engagements | One address per engagement enforced by closed Lean types (`EngagementKind.ephemeral`); durable personas (`LeXcheX`, `BORG`, founder) exist only when explicitly created |
| Secret leakage on device | Keys stay in `crates/armada-crypto` (`Zeroizing`) / hardware enclave (`packages/enclave-module`), never on the JS heap (`AC-013`), with fail-closed auth (`AC-014`), complete wipe (`AC-016`), and zero secret telemetry (`AC-018`) |
| Network metadata | Reads and writes route through the relayer and `rust-watcher` / daemon read APIs, never the user's own public RPC identity |

Some products carry identity by nature. A LeXcheX credential records KYC facts, a company founder
is a named party, and formation's fixed 1,000 USDC fee is a recognizable amount. For these, the
guarantee is that the address's funding came from the pool or hub inventory — not that the person
behind it is unknown — and the client tells the user so before acting.

## 8. Integration into `armada-client` (and sibling repos)

MetaLeX is built inside **`armada-client`** under its existing exophial workflow, Nix flake gate
(`flake.nix` pinning Rust 1.86, Lean 4.35.0, Aeneas, Node 22.20.0, SQLite, Foundry 1.1.0), and
`Lean -> Rust` single-core process (`docs/process.md`). No separate TypeScript repository is
created.

```
armada-client/
  .exophial/invariants.ir.json          extend with MetaLeX invariants AC-036+
  lean/ArmadaClient/Spec/
    MetaLeX.lean                        closed EngagementKind / PersonaKind / lifecycle ADTs & proofs
  crates/core-model/src/generated.rs    emitted deterministically from Lean (--check gate)
  crates/armada-crypto/src/metalex/
    kdf.rs                              HKDF-SHA-256 engagement key derivation (salt "armada-metalex")
    signer.rs                           k256 secp256k1 signer (EIP-712, personal-sign, raw digest)
    eip712.rs                           typed-data & digest builders for every signature in §6
  crates/daemon/src/
    store.rs                            encrypted engagement-index SQLite WAL table (ON DELETE CASCADE)
    relay.rs                            live JSON-RPC submission + gaslessShield + /relay/metalex allow-list
    metalex.rs                          HTTP routes & product orchestrators (cyberSign, cyberRAISE,
                                        issuance/company, LeXcheX, MetaVesT, LeXscroW, Ricardian, BORG)
  packages/contracts/src/metalex/       Hermes-safe ABI encoders & Ethereum mainnet/Sepolia address config
  packages/ui/src/metalex/              shared MetaLeX engagement/persona view-models & approval cards
  apps/web/                             browser MetaLeX demo panels (Demo 1 in M5, Demo 2 in M9) + full UI
  apps/consumer/                        Expo 54 / RN 0.81 consumer MetaLeX engagement flows
  apps/institutional/                   durable BORG / LeXcheX / founder persona MPC approval flows
```

Changes in sibling repositories:

- **`armada-nitro`**: add a MetaLeX deploy module to the fixturenet stack (`stack/`,
  `env/reconciler`) publishing deployed MetaLeX contract addresses into the network manifest
  consumed by `armada-client` (`scripts/config-from-manifest.mjs`), plus the per-product gates
  under `env/gates/`.
- **`armada-relayer`** (`relayer-v2/actor`): add a `/relay/metalex` endpoint with the same
  MetaLeX selector allow-list (`signContractFor`, `voidContractFor`, LeXscroW `execute` and
  `depositTokensWithPermit`, RicardianTripler adoption, Safe `execTransaction`), modeled on
  `src/relay/selectors.ts`, so production relayers and `crates/daemon --enable-relayer` expose
  identical wire contracts.
- **`AFDudley/rust-watcher`**: no structural change required; MetaLeX contract addresses are
  supplied as indexed targets over the existing `block_progress` parent-hash lineage.
- **`armada-sdk`**: no change (reused unmodified at its pinned submodule boundary per `AC-002`).

## 9. Testing and gates

Verification follows `armada-client`'s `docs/SPEC.md` §5 and `docs/process.md` policy (zero mocks
in acceptance paths, ground truth from `cast` / real EVM execution, flat `stdout_json` verdicts):

- **Formal & core-model gate (`--verify-core-model`):** Lean 4.35.0 build with zero `sorry` for
  MetaLeX engagement/persona conservation and non-reuse theorems, `scripts/emit_core_model.py --check`
  zero drift, Stratum 5 non-exhaustive-match mutation gate, and 100+ multi-step Lean-vs-Rust
  differential conformance traces.
- **Crypto & vector tests (`cargo test`):** deterministic HKDF derivation vectors (domain-separated,
  disjoint from `0zk` keyset and `derive_wallet_id`, recoverable from mnemonic and `BackupBlob`),
  digest vectors for every §6 signature verified against `cast` and live `CyberAgreementRegistry`
  `DOMAIN_SEPARATOR()` / `SIGNATUREDATA_TYPEHASH()`, and fail-closed `SpendPolicy` negative cases
  rejecting non-derived funding targets or non-`0zk` returns.
- **Live EVM & fixturenet integration (`anvil` + `armada-nitro` fixturenet):** MetaLeX contracts
  deployed by the fixturenet reconciler with addresses published in its manifest. Each client runs
  end to end against real deployed bytecode: derive → fund → act → return. The first integration
  run checks a relayed `signContractFor` signature live against `CyberAgreementRegistry`.
- **Per-product gates** (in `armada-nitro` `env/gates` and `scripts/test.mjs` flat-JSON style):
  `metalex-cybersign` (relayed, zero gas at the clean address), `metalex-cyberraise`,
  `metalex-metavest`, `metalex-lexscrow`, `metalex-ricardian`, `metalex-lexchex`, `metalex-borg`,
  and `metalex-company`.
- **Privacy provenance assertion, in every gate:** assert from chain logs and traces that every
  inbound transfer to the clean address originates strictly from `PrivacyPool`, the relayer, or the
  `armada-nitro` hub (`HubCustodian` / hub inventory), and every outbound return lands in the
  user's `0zk` shielded pool commitment.
- **Multi-surface parity (`verify-mobile`, `apps/web`, `--verify-production-pack`):** confirm zero
  `node:*` imports in `apps/web` and Hermes bundles, zero `nodejs-mobile`, encrypted backup
  round-trip of engagement indices across web/daemon/mobile, and clean zero-Node Linux release
  packaging.

## 10. Work breakdown

Chunks are sized for `exophial` workers (`<= 12` points each; **1 point = 10,000 tokens** of peak
linear worker context, matching `armada-client/docs/exophial-plan.md`). Thin clickable `apps/web`
demo slices are embedded in `M5` (Demo 1) and `M9` (Demo 2) so both demos are browser-runnable
immediately upon landing.

| # | Chunk | Depends on | Points |
|---|---|---|---:|
| M1 | Invariants (`AC-036+`), Lean engagement/persona spec (`lean/ArmadaClient/Spec/MetaLeX.lean`), deterministic emission into `crates/core-model`, and MetaLeX mainnet/Sepolia address config | — | 5 |
| M2 | Engagement-key HKDF derivation & `k256` signer in `crates/armada-crypto` + encrypted SQLite engagement registry in `crates/daemon/src/store.rs` (with `BackupBlob` parity & derivation vectors) | M1 | 6 |
| M3 | MetaLeX signature & digest builders in `crates/armada-crypto` (§6 EIP-712, dynamic-domain officer, raw-digest, `SafeTx`, EIP-2612 permit, `ShieldIntent`) with `cast`-verified digest vectors | M1 | 6 |
| M4 | Live JSON-RPC submission in `crates/daemon/src/relay.rs`, `gaslessShield` (`0x6e53fbcb`), and `/relay/metalex` selector allow-list in `crates/daemon` and `armada-relayer` | M1 | 7 |
| M5 | **Demo 1 end to end:** `cyberSign` client (`crates/daemon` + Hermes-safe `packages/contracts` encoders), thin clickable `apps/web` Demo 1 panel (create engagement → sign & relay → tx receipt), and `metalex-cybersign` gate (zero gas) | M2, M3, M4 | 8 |
| M6 | Live `PrivacyPool` unshield funding & `gaslessShield` return wired into `armada-client` wallet/daemon routes, with the privacy provenance assertion | M2, M4 | 8 |
| M7 | `armada-nitro` hub-inventory funding via off-chain channel updates + `HubCustodian` payout & `SHIELD = 3` settlement | M6 | 6 |
| M8 | MetaLeX deploy module for the `armada-nitro` fixturenet stack (`stack/`, `env/reconciler`) publishing manifest addresses for `armada-client` | M1 | 9 |
| M9 | **Demo 2 end to end:** `cyberRAISE` client (`submitEOI`, `signDealAndPay`, `recallEOI`, officer actions), thin clickable `apps/web` Demo 2 panel (shielded balance → derive clean address → fund → act → return), and `metalex-cyberraise` gate | M3, M6, M8 | 10 |
| M10 | `MetaVesT` client (grantee withdraw, option exercise, repurchase, milestones, transfer) and `metalex-metavest` gate | M6, M8 | 6 |
| M11 | `LeXscroW` (relayed permit deposit & `execute`, sender admin) and `RicardianTripler` (raw-digest relayed adoption, DoubleToken) clients and gates | M3, M4, M6, M8 | 8 |
| M12 | `LeXcheX` client and durable investor persona workflow (soulbound warning, enclave/MPC option) with `metalex-lexchex` gate | M3, M8 | 6 |
| M13 | `BORG` client (relayed Safe `SafeTx` co-signing, `ejectImplant`, durable persona, `apps/institutional` MPC + `SpendPolicy` option) and `metalex-borg` gate | M3, M4, M8 | 7 |
| M14 | Cap-table, `ParentCoFactory` formation (1,000 USDC), `IssuanceManager` officer actions, and secondary trades, with `metalex-company` gate | M6, M8 | 8 |
| M15 | Full multi-surface UI expansion across `packages/ui`, `apps/consumer`, `apps/institutional`, and remaining `apps/web` product views (BORG/LeXcheX approval cards, MetaVesT, LeXscroW, company ops) | M5, M9, M12, M13 | 6 |
| M16 | `docs/SPEC.md` update, invariant & release-packaging verification (`package-rust-linux.mjs`, `Dockerfile.rust`, mobile manifests), and cross-repository cleanup | all | 4 |

**Total: 110 points** (vs. 124 points in the October 2026 greenfield plan; the 14-point net
reduction reflects eliminating standalone repo bootstrap, duplicate crypto/backup/storage, and
standalone UI scaffolding while absorbing Lean formalization, live daemon RPC wiring, and
clickable early browser demos).

- **Demo 1 — clickable zero-gas `cyberSign` in `apps/web`:** `M1`, `M2`, `M3`, `M4`, `M5` —
  **32 points** (no shielded-pool proving dependency; runs immediately against Sepolia or `anvil`).
- **Demo 2 — clickable funded `cyberRAISE` + private return in `apps/web`:** `M1`, `M2`, `M3`,
  `M4`, `M6`, `M8`, `M9` — **51 points** (or **59 points** cumulative after Demo 1).
- **Parallelism:** After `M1`, chunks `M2`, `M3`, `M4`, and `M8` run in parallel — putting Demo 1
  on a 3-step critical path (`M1` → `M4` → `M5`). Once `M3`, `M6`, and `M8` land, all remaining
  product clients (`M9`–`M14`) fan out across parallel `exophial` workers, followed by `M15` and
  `M16`.
