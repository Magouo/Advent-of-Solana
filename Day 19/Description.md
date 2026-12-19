# Day 19: Loading the Sleigh — Modular Architecture & `remaining_accounts`

Welcome back to the North Pole for Day 19 of **Advent of Solana**!

Until today, every lesson lived inside a single `src/lib.rs` file. Production Anchor programs separate **state**, **errors**, and **instructions** into dedicated modules, the exact layout we'll use tomorrow for **Santa's Gift Vault** mini-hackathon! Today you'll work inside a modular program and use `ctx.remaining_accounts` to send SOL bonuses to a dynamic list of elves in a single transaction.

**Starter code & tests:** [Open in Solana Playground](https://playground.solana.com/gist/b8acc6ead603bf6cab926b5722951d62)

---

## What You'll Learn Today
- **Modular Anchor structure:** Splitting your program into `src/state.rs`, `src/error.rs`, and `src/instructions/` (with `pub use instructions::*;` in `src/lib.rs` so Anchor's `#[program]` macro can resolve your account structs).
- **Dynamic accounts (`ctx.remaining_accounts`):** Using `Context<'info, DistributeBonus<'info>>` to loop over an arbitrary number of recipients, verify `is_writable` and `owner`, and invoke `system_program::transfer` inside a loop.

---

## Your Task: Load the Sleigh & Pay the Elves
Complete `handle_distribute_bonus` in `src/instructions/distribute_bonus.rs`:

1. Open the Solana Playground link above.
2. Connect your Playground wallet (bottom-left corner) and grab free test SOL if your balance is `0`:
   - Run `solana airdrop 2` in the bottom terminal (check with `solana balance`).
   - *Fallback:* If Devnet hits a rate limit, copy your address (`solana address`) and use [faucet.solana.com](https://faucet.solana.com/).
3. In `src/instructions/distribute_bonus.rs`, complete the two `TODO`s:
   - **TODO 1:** Require `!ctx.remaining_accounts.is_empty()` (`SleighError::NoRecipients`), loop through `ctx.remaining_accounts.iter()`, verify `elf_account.is_writable` (`SleighError::RecipientNotWritable`) and `*elf_account.owner == ctx.accounts.system_program.key()` (`SleighError::InvalidRecipientOwner`), and call `transfer(cpi_ctx, amount_each)?;` with `CpiContext::new(ctx.accounts.system_program.key(), Transfer { from, to })`.
   - **TODO 2:** Safely update `ctx.accounts.sleigh.total_elves_paid` and `total_lamports_sent` using `checked_mul` / `checked_add` and `SleighError::MathOverflow`.
4. Click **Build** → **Deploy** → **Test**.