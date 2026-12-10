# Day 10: Buying Hot Cocoa — Withdrawing SOL from a PDA

Welcome back to the North Pole for Day 10 of **Advent of Solana**!

Yesterday the elves chipped in native SOL to fill the workshop's **Hot Cocoa Jar** PDA. Today the head elf needs to withdraw SOL to buy the hot cocoa! Because our program owns the `CocoaJar` PDA, it can deduct lamports directly via `try_borrow_mut_lamports()` without a CPI, as long as the remaining balance stays above Solana's **rent-exempt** minimum.

**Starter code & test:** [Open in Solana Playground](https://beta.solpg.io/6b1af9fa74a75cd49b98766e)

---

## What You'll Learn Today
- **Checking rent exemption (`Rent::get()`):** Computing `Rent::get()?.minimum_balance(data_len)` so withdrawals never drop a program account below its required rent reserve.
- **Direct lamport manipulation (`try_borrow_mut_lamports()`):** Safely moving native SOL out of a program-owned PDA (`**from.try_borrow_mut_lamports()? -= amount` and `**to.try_borrow_mut_lamports()? += amount`).

---

## Your Task: Withdraw SOL Safely
Complete `buy_hot_cocoa` so the head elf can buy hot cocoa without breaking the jar:

1. Open the Solana Playground link above.
2. Connect your Playground wallet (bottom-left corner) and grab free test SOL if your balance is `0`:
   - Run `solana airdrop 2` in the bottom terminal (check with `solana balance`).
   - *Fallback:* If Devnet hits a rate limit, copy your address (`solana address`) and use [faucet.solana.com](https://faucet.solana.com/).
3. In `src/lib.rs`, complete the two `TODO`s inside `buy_hot_cocoa`:
   - **TODO 1:** Compute `min_rent = Rent::get()?.minimum_balance(jar_info.data_len())` and use `require!` to ensure `jar_info.lamports() - amount >= min_rent` (returning `WorkshopError::BelowRentExempt` otherwise).
   - **TODO 2:** Subtract `amount` from `jar_info.try_borrow_mut_lamports()?` and add `amount` to `ctx.accounts.head_elf.to_account_info().try_borrow_mut_lamports()?`.
4. Click **Build** → **Deploy** → **Test**.