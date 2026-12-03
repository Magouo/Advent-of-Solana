# Day 3: Wrapping & Unwrapping Gifts

Welcome back to the North Pole for Day 3 of **Advent of Solana**!

Yesterday, Santa opened his on-chain **Sleigh Ledger** so the workshop could finally track presents without losing sticky notes in the snow. Today, the wrapping stations are running at full speed, elves are loading newly wrapped gifts onto the sleigh and occasionally unwrapping a few when a label gets mixed up.

There is just one catch: without guardrails, an overeager elf could try to unwrap 20 presents when only 7 are actually sitting on the sleigh, breaking the workshop's math. Today, you'll unlock the ledger for updates and use safe arithmetic so the gift count never goes out of bounds.

**Starter code & test:** [Open in Solana Playground](https://beta.solpg.io/6b11dab874a75cd49b987667)

---

## What You'll Learn Today
- **Modifying existing accounts (`#[account(mut)]`):** On Solana, accounts passed into an instruction are read-only by default. Adding `#[account(mut)]` unlocks Santa's storage box so changes actually save on-chain.
- **Instruction arguments (`gifts: u64`):** Passing dynamic numbers straight into your program's functions when calling them.
- **Safe math (`.checked_add()` & `.checked_sub()`):** Preventing integer overflow and underflow bugs so smart contract math can't wrap around or drop below zero.
- **Failing safely with `.unwrap()`:** Immediately halting execution and reverting the entire transaction if an elf tries to unwrap more gifts than exist on the sleigh.

---

## Your Task: Keep the Sleigh Count Honest
The conveyor belts are rolling and the first batch of presents is ready to load:

1. Open the Solana Playground link above.
2. Connect your Playground wallet (bottom-left corner) and grab free test SOL if your balance is `0`:
  - Run `solana airdrop 2` in the bottom terminal (check with `solana balance`).
  - *Fallback:* If the Devnet reindeer hit a rate limit, copy your wallet address (`solana address`) and request test SOL at [faucet.solana.com](https://faucet.solana.com/).
3. In `src/lib.rs`, complete the three `TODO`s:
  - **TODO 1:** In `UpdateLedger`, add the `#[account(mut)]` attribute above `sleigh_ledger` to unlock the account for editing.
  - **TODO 2:** Inside `wrap_gifts`, safely add `gifts` to `ledger.wrapped_gifts` using `.checked_add(gifts).unwrap()`.
  - **TODO 3:** Inside `unwrap_gifts`, safely subtract `gifts` from `ledger.wrapped_gifts` using `.checked_sub(gifts).unwrap()`.
4. Click **Build** → **Deploy** → **Test**.