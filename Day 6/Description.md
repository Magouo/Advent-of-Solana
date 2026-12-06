# Day 6: Closing Accounts & Reclaiming Rent SOL

Welcome back to the North Pole for Day 6 of **Advent of Solana**!

Yesterday, we upgraded Santa's **Sleigh Ledger** to a deterministic PDA. Every time you create an account on Solana, it locks up a small deposit of SOL (called **rent exemption**) to pay for storing those bytes on-chain.

Once all gifts are delivered, leaving empty ledgers sitting around traps SOL forever. Today, you'll learn how to close the ledger account, wipe its data, and refund the rent SOL straight back into Santa's wallet!

**Starter code & test:** [Open in Solana Playground](https://beta.solpg.io/6b15c43974a75cd49b98766a)

---

## What You'll Learn Today
- **Closing on-chain accounts:** How Solana programs delete state and free up blockchain storage once an account is no longer needed.
- **`close = santa`:** Anchor's built-in constraint that automatically zeroes out the account discriminator, drains all lamports to `santa`, and reallocates the account to 0 bytes, with zero boilerplate inside the instruction body.
- **Mutable destination accounts (`#[account(mut)]`):** Why `santa` must be marked `mut` whenever his wallet receives refunded lamports.

---

## Your Task: Close the Sleigh Ledger & Reclaim Rent
Clean up the workshop after delivery and return the locked SOL deposit to Santa:

1. Open the Solana Playground link above.
2. Connect your Playground wallet (bottom-left corner) and grab free test SOL if your balance is `0`:
   - Run `solana airdrop 2` in the bottom terminal (check with `solana balance`).
   - *Fallback:* If the Devnet reindeer hit a rate limit, copy your wallet address (`solana address`) and request test SOL at [faucet.solana.com](https://faucet.solana.com/).
3. In `src/lib.rs`, complete the two `TODO`s inside `CloseSleighLedger`:
   - **TODO 1:** Add `close = santa` inside the `#[account(...)]` attribute above `sleigh_ledger`.
   - **TODO 2:** Add `#[account(mut)]` above `pub santa: Signer<'info>,` so Santa's wallet can receive the refunded rent lamports.
4. Click **Build** → **Deploy** → **Test**.