# Protocol Shield Fees Should Stay Shielded

## The issue

The current launch plan sends protocol shield fees as plain ERC-20 transfers out of the pool directly into the armada-2 treasury contract (0x9D6aaD9E29A0b9C19D441ebFbfcA4DE15764d55F). That design does not work.

When the pool pushes a raw ERC-20 fee transfer on every shield, fees from every depositor, including arbitrary or sanctioned addresses, are commingled in a single public balance. Anyone paid out of that treasury receives directly traceable, taint-commingled tokens with no note-level separation and no selective-disclosure boundary. Contributors cannot accept payment from a tainted public fee pool, which defeats the purpose of collecting fees to fund ongoing work.

## The solution

Keep gross custody inside the pool and mint each protocol shield fee as a shielded contract-owned note instead of transferring ERC-20 tokens out in the clear. That keeps the pool's custody boundary intact, quarantines raw ERC-20 transfers sent to governance addresses, and lets the treasury spend specific, screened fee notes through transactOwned with selective-disclosure proofs.

The armada-2 treasury contract cannot own these notes directly because it only exposes token distribution and transfer methods. It has no arbitrary call function and cannot invoke transactOwned, so notes minted to it would be stranded. Instead, mint the fee notes to the armada-2 timelock (0x4a7313796Dc204281f31F31290E54cb6A46D0DeD), or to a minimal timelock-owned shielded treasury contract. The timelock can execute arbitrary governance calls, so it can spend clean fee notes directly via transactOwned into shielded recipient notes rather than paying out of a commingled public ERC-20 balance.

This requires no changes to the deployed armada-2 revenue contracts. The live RevenueCounter (0xfa65D8b3d239878aaD722F3081bE0B1931Ffd7A0) and RevenueLock (0xd042d43A9e8486E005e86B4DaCdF8c879D0EFF32) do not inspect ERC-20 transfers or treasury balances; they only read a monotonic counter through cumulativeFeesCollected. The pool already increments its cumulative USDC fee total when minting a shielded USDC fee note, so exposing that counter wires straight into RevenueCounter with no unshielded transfers. If governance needs to credit fees collected between pool deployment and wiring the fee collector, it should call addRevenue rather than attestRevenue, since attestRevenue overwrites concurrent permissionless syncs during the proposal window.

The only reason to prefer plain ERC-20 transfers to the treasury contract is that ArmadaWindDown sweeps plain ERC-20 balances during a wind-down. That sweep convenience is not worth tainting every fee at collection time. With shielded fee notes, governance controls fees through the timelock and transactOwned for the life of the pool, and any wind-down settlement moves notes explicitly through transactOwned.
