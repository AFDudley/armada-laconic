# BLS12-381 Launch Alignment: Shielded Fee Notes (`transactOwned`) and Stack Convergence

**Status:** Launch alignment issue (`K-0` / `P-1` blocker)
**Date:** 2026-12-17
**Scope:** BLS12-381 single-chain pool launch (`K-0`, `K-4`, `K-5`, `K-7`, `K-8`, `K-9`, `P-1`, `C-2`, `C-4`, `L-4`, `N-1`)

---

## 1. Hard Blocker: Public ERC-20 Fee Collection (`K-4` / `P-1` #6) Is a Nonstarter

The current launch plan (`K-4`, `P-1` item 6) rejects contract-owned fee notes and pays protocol shield fees as **plain unshielded ERC-20 transfers** out of `shield()` directly into `armada-2`'s `ArmadaTreasuryGov` (`0x9D6aaD9E29A0b9C19D441ebFbfcA4DE15764d55F`).

**Why this is a nonstarter:**

1. **Direct public taint commingling:** Every shield (including from arbitrary or sanctioned addresses) pushes a raw public ERC-20 transfer directly into one public treasury. Anyone paid out of `0x9D6a…d55F` receives directly traceable, taint-commingled public ERC-20s with no note-level separation or selective-disclosure boundary — contributors cannot accept payment from that treasury.
2. **Violates the shielded-treasury invariant (Rulings 12–15):** Protocol fees must remain shielded inside the pool as contract-owned notes spent via `transactOwned` (with selective disclosure / note-level screening), and raw ERC-20 transfers sent to treasury or pool addresses must never mix with fee notes.
3. **`ArmadaTreasuryGov` cannot call `transactOwned`:** Inspecting `ArmadaTreasuryGov.sol` confirms it only exposes `distribute`, `distributeETH`, `stewardSpend`, and `transferTo` — it has **no arbitrary `execute()`**. Minting owned notes to `0x9D6a…d55F` would permanently strand them.

### Required Fix (Works with Live `armada-2` `RevenueCounter` and `RevenueLock`)

1. **Mint shield fees as shielded contract-owned notes (`PoolSol` Ruling 15):**
   Gross custody stays inside the pool; each shield with `fee > 0` mints a contract-owned fee note (`feeNpk = PoseidonT3(feeOwner, feesBefore)`) and atomically increments `treasuryFees[token]`. Zero unshielded ERC-20 fee transfers leave the pool.
2. **Set `feeOwner` to `armada-2` `Timelock` (`0x4a7313796Dc204281f31F31290E54cb6A46D0DeD`) — or a `Timelock`-owned shielded treasury contract — NOT `ArmadaTreasuryGov`:**
   - `Timelock` can execute arbitrary calls, including `pool.transactOwned(...)`.
   - Governance spends specific, screened fee notes via `transactOwned` (into recipient notes or with selective-disclosure packages), never out of a commingled public ERC-20 balance.
   - Raw ERC-20 dust sent to `Timelock` or the pool is quarantined by construction and never mixes with fee notes.
3. **Preserve `armada-2` `RevenueCounter` and `RevenueLock` compatibility with zero changes to live contracts:**
   - `RevenueCounter.syncStablecoinRevenue()` (`0xfa65…7A0`) only reads `IFeeCollector.cumulativeFeesCollected()` (a monotonic `uint256` view). Exposing `treasuryFees[usdc]` satisfies `IFeeCollector` without unshielding fees.
   - **Bug fix for `L-4`:** Use `RevenueCounter.addRevenue()`, **not** `attestRevenue()` — `RevenueCounter.sol` explicitly warns that `attestRevenue` uses SET semantics that race with and silently overwrite concurrent `syncStablecoinRevenue()` accruals during the 23-day proposal window.

---

## 2. Keep Governance Plumbing Out of the Immutable Pool Core

Wire only what is strictly required inside the pool; keep policy and periphery logic outside:

- **Drop `ShieldPauseController.withdrawOnlyMode()` (`K-5`):** `ArmadaWindDown` freezes `RevenueCounter`, unlocks ARM, and sweeps `Treasury` on its own without calling the pool. The proposed "soft withdraw-only" rule is explicitly bypassable with a 1-wei unshield — it adds an external governance `STATICCALL` to an immutable pool for zero enforcement.
- **Drop the shield-only token blocklist (`K-5`):** A 23-day governance vote that cannot block USDC and never blocks exits does not belong in the immutable pool core (filter tokens at the interface/relayer layer if desired).
- **Keep `integratorBps` and gasless intents in `GaslessShieldWrapper` / peripheral router (`K-4`):** Let the wrapper take the integrator fee before calling `pool.shield(...)`. This removes `integratorBps` and 3-way transfer callback/reentrancy surface from the pool core. *(Ensure the EIP-712 signed intent covers both `integrator` address and `integratorBps`, and rejects `integrator == address(0) && integratorBps > 0`.)*
- **Keep SSTORE2 EIP-2537 verifying keys inside the external BLS `Groth16Verifier` (`K-8`):** Behind `PoolSol`'s existing `immutable verifier` seam, with init validation of `code[0] == 0x00` and exact `ic.length` (`N+M+3` plain / `N+M+4` owned), and drop the dead dynamic `artifactsIPFSHash` string from `VerifyingKey`.

---

## 3. Curve Alignment and Consolidating Parallel Implementations

### Adopt BLS12-381 Launch Curve; Consolidate on One Authoritative Stack

- **Curve and PQ strategy (aligned with launch plan):** Ship Groth16 over **BLS12-381 + Jubjub** for mainnet launch; keep PQ STARK and `leanSPHINCS` on the post-launch research track. On our side, this triggers the D1 BLS12-381 seam swap.
- **Eliminate duplicate parallel stacks (align on one authoritative core per layer):**

| Surface | Authoritative Core | BLS12-381 Launch Delta | Superseded / Deleted |
|---|---|---|---|
| **Contracts** | Charter-emitted `PoolSol` + `AdjudicatorSol` (+ untouched `HubCustodianSol`, `ConsensusAppSol`) | Swap `PoolSol` `immutable verifier` to EIP-2537 BLS + SSTORE2 vkeys and BLS `PoseidonT3`/`T4`; expose `cumulativeFeesCollected() => treasuryFees[usdc]`; set `feeOwner` = `Timelock`; regenerate `AdjudicatorSol` for BLS (`N-1`) | Hand-written `armada-poc` pool copy; BN254 `Groth16Verifier.sol` |
| **Native Prover** | `armada-client/crates/armada-prover` (pure-Rust `ark-groth16` 0.4.x + `wasmi`, zero Node.js) | Swap `ark_bn254::Bn254` → `ark_bls12_381::Bls12_381` (~5 pts). Immediately supplies the fast native BLS prover for daemon, relayer, and `armada-mobile-core` | BN254 prover backend |
| **Watcher / Indexer** | `rust-watcher` (Charter ABI `topic0` generator, zero drift) | Regenerate `topic0` filters from BLS `K-0` Charter ABI (incl. `TransactOwned`, `PreimageRecorded`, `Unshield`) and serve quick-sync | `armada-relayer` TS watcher |
| **Client Core & Web UI** | Lean-proved `crates/core-model` → `armada-wasm` + `armada-daemon` behind `armada-interface` PR #156 UX | Promote `AFDudley/armada-interface` `feat/armada-client-integration` / `feat/w3-interface-clean-and-sync` from additive `Debug.tsx` to primary backend | Duplicate `armada-client/apps/web` frontend |

### Visibility Sync: Existing `armada-client` (`20261211-RC`) and Shielded Yield Demo

The launch docs do not reference `armada-client`, assume there is "no fast native BLS prover yet," and treat ADR-0017 Nitro yield as future design work. Before freezing `K-0`, walk through the live demo in [Armada Shielded Yield: End-to-End Demo and Verification](armada-client-option2-e2e-demo.html) (`20261211-RC`, `npm run demo`):

- Zero-Node Rust `armada-daemon`, `armada-wasm`, `rust-watcher`, `crates/armada-prover`, and `armada-mobile-core` already pass live PoS Geth+Lighthouse and headless Chrome CDP E2E.
- Full ADR-0017 Aave v3 shielded yield (`USDC` ↔ `waUSDC`, 2-of-3 FROST `HubCustodianSol`, Lean-proved `HubSwap.lean`, watchtower, `1x2_owned` split proof) already runs live on PoS and needs only the BLS seam swap (`AdjudicatorSol` + `crates/armada-prover` + `rust-watcher`) to plug straight onto the mainnet BLS pool.
- `armada-interface` already ran against `armada-daemon` on `feat/armada-client-integration` and `feat/w3-interface-clean-and-sync`.

---

## 4. P0 Correctness and `P-1` Interface Decisions Required Before `K-0` (`01-02`)

1. **P0 — Delete `duplicateCommitment()` revert (`P-1` N2(b)):**
   - `AdjudicatorSol.transfer()` creates deterministic payout notes `Poseidon(a.destination, asset, afford)` with zero caller randomness. Under `duplicateCommitment()`, any 1-wei channel payee can shield 1 wei to themselves at zero cost and **permanently freeze the channel forever**, and any second channel paying the same `(npk, token, amount)` permanently bricks.
   - **Fix by construction:** Track each channel holding's `(treeNumber, leafIndex)` directly inside `AdjudicatorSol` (derived from `pool.nextLeafIndex()` delta on `transact`/`transactOwned`, exact across tree rollovers since `unshield == none`), compute `ownedNullifier = PoseidonT3(address(this), leafIndex)` locally, and delete `leafPos`/`leafRecorded` storage from the pool (saving 22k–66k gas/output). *(If `ownedNullifierOf` is kept on the pool, it must overwrite with latest on disclosed outputs — never revert, never keep-first.)*

2. **P0 — Enforce `< SNARK_SCALAR_FIELD` before EIP-2537 `G1MSM` (`K-9`) and at all boundaries (`K-7`, `S-1`):**
   - EIP-2537 `G1MSM` (`0x0c`) silently reduces scalars mod `r`. Because BLS12-381 `r ≈ 2^254.85`, `n`, `n + r`, `n + 2r`, and `n + 3r` all pass verification for the same proof while using distinct `nullifiers[treeNumber][n]` keys (3×–4× double-spend). Every Groth16 public input and every `npk`/Poseidon boundary input must reject `>= SNARK_SCALAR_FIELD` at launch (do not defer strict field-range checks to post-launch).

3. **`P-1` and `K-0` confirmations:**
   - **N1 (`N+M+3`):** Confirm `[merkleRoot, boundParamsHash, nullifiers[N], commitments[M], ownerField]` with zero `signal output`s in `TransactOwned.circom`.
   - **N3 (Owned ciphertexts):** Reject dummy placeholder padding; require `commitmentCiphertext.length == 0` on `transactOwned` and delete the `c5a42e7` padding workaround.
   - **Owned shapes:** Cut **32 → 12** (`1×1..4`, `2×1..4`, `4×1..2`, `8×1..2`). `AdjudicatorSol` only calls 6 shapes (`1×1..4`, `2×1`, `2×2`); 12 gives full consolidation/fan-out headroom while cutting 20 circuits (~62% of owned ceremony load, ~10M mainnet deploy gas) and eliminating width-16 Poseidon.
   - **Width-16 Poseidon (`C-2`/`C-4`):** Replace `IsZero(Poseidon(all public inputs))` in `TransactOwned` with `bphSq <== boundParamsHash * boundParamsHash` (1 constraint instead of ~1,000).
   - **Distinct inputs:** Confirm adding to `TransactOwned`.
   - **`K-0` locks:** Pin exact BLS `PoseidonT3` function signature (`poseidon(bytes32[2])`), fix `K-9` struct typo (`G1Point{uint256[2] x; uint256[2] y}`, `G2Point{uint256[4] x; uint256[4] y}`), and include `Unshield` in `K-7`'s disclosure event pin.

4. **Schedule fixes (`roadmap.md`):**
   - Fix all 10 milestone weekdays (currently off by 1 day from using the 2025/2026 calendar for 2026/2027).
   - Move `C-2` (Poseidon MDS checks) ahead of `M2` (`01-06`) so parameter regeneration cannot invalidate circuits as `M4` audit begins (`01-12`).
   - Add buffer between `M9` audit end and `M10` go/no-go (currently 2 working days for re-review, `TN-3`, ceremony disclosure check, and `S-8`).

---

## 5. Design Check and Acceptance Criteria

- **Illegal states made impossible by construction:**
  1. *Taint-commingled public ERC-20 treasury payouts* — prevented structurally by keeping gross shield custody inside the pool, minting shielded contract-owned fee notes to `Timelock` (`transactOwned`-only spend), and quarantining raw ERC-20 transfers.
  2. *Zero-cost permanent channel freeze from commitment collisions* — prevented structurally by tracking `(treeNumber, leafIndex)` per channel holding in `AdjudicatorSol` instead of rejecting duplicate commitments in a global commitment-keyed map.
  3. *Nullifier-malleability double-spends on EIP-2537 `G1MSM`* — prevented by strict `< SNARK_SCALAR_FIELD` checks before `G1MSM` and at all pool/SDK input boundaries.
  4. *Cross-stack ABI/event/state-machine drift* — prevented by generating contracts, `rust-watcher` `topic0`s, and `core-model`/`armada-wasm` from single formal sources with CI `--check` gates.
- **Deleted in the same cutover:** Plain ERC-20 shield-fee transfers (`K-4`), `ShieldPauseController` and token-blocklist hooks in the pool core, `duplicateCommitment()` revert and pool `leafPos`/`leafRecorded` storage, `c5a42e7` dummy ciphertext padding, 20 unused owned circuit shapes, hand-written duplicate pool contracts, TS relayer watcher, duplicate `armada-client/apps/web`, and BN254 verifier/prover backends.

### Acceptance Criteria

- Team confirms shielded contract-owned fee notes (`feeOwner` = `Timelock` / `Timelock`-owned shielded treasury) and drops plain ERC-20 fee transfers from `K-4`.
- `K-0` locks BLS `G1Point`/`G2Point`, `PoseidonT3` signature, `N+M+3` owned layout, `commitmentCiphertext.length == 0` on `transactOwned`, `< SNARK_SCALAR_FIELD` boundary checks, 12 owned shapes, and `duplicateCommitment()` removal.
- Single-stack alignment is agreed across Charter contracts, `crates/armada-prover` (BLS12-381), `rust-watcher`, and `armada-interface` on `armada-wasm`/`armada-daemon`, following a live walkthrough of `armada-client` `20261211-RC`.
