# Pantograph is the standard Lean worker interaction layer and part of the vintage (2026-11-26)

Operator decision, 2026-11-26.

## Ruling

1. **Worker and proof-search interaction layer:** Lean proof workers and step-search harnesses
   (replacing `leanprover-community/repl` / `repl-v4350` in `.scratch/repl-spike/{spike.py,scorer.py}`)
   standardize on **Pantograph** (`stanford-centaur/Pantograph`, `dev` branch, pinned at
   `6479c9bb8ce67e94b24ffba57f59633b3da9b344` for `leanprover/lean4:v4.35.0`).
2. **Vintage constraint:** Pantograph's supported Lean version is part of the pinned vintage tuple
   alongside the Lean toolchain, Mathlib, Batteries, and compiler profile. Lean toolchain bumps do not
   advance ahead of Pantograph's supported Lean version; no fallback `leanprover-community/repl` is
   maintained.
3. **Gate separation:** The commit-boundary gate and `exophial.lean_oracle` remain batch-only
   (`lake build` and `exophial.lean_check`). Pantograph never enters the gate or certification verdict
   path.

## Context

In the 2026-11-18/19 step-search spike (`labbook/2026-11-19-qwen-repl-step-search.md`), interactive
step search moved local Qwen 3.8 27B from 2/22 to 10/22 proved `armada-lean` theorems, but hit
structural limitations of `leanprover-community/repl`: single-tactic text framing, top-level error
reporting quirks, namespace self-citation via `exact?` against the sorried theorem in scope, and no
native goal-tree branching or per-goal targeting for case splits and long constructions. Pantograph
provides immutable goal-state branching, per-goal targeting, structured goal/hypothesis JSON, and
`have`/`calc` drafting directly on `leanprover/lean4:v4.35.0`.

## Affected repositories

- `armada-laconic-mono`: add Pantograph to the `## Vintage` tuple and ship the vintage-pinned
  Pantograph binary in the `v4.35.0` Lean worker environment.
- `armada-lean`: expose the vintage-pinned Pantograph binary in the Lean worker environment / Nix
  flake output (outside the gate verdict path).
- `armada-laconic`: port `.scratch/repl-spike/{spike.py,scorer.py}` from `repl-v4350` to Pantograph.
