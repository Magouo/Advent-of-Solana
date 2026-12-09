# Day 9: The Hot Cocoa Jar — Native SOL Transfers via CPI

Welcome back to the North Pole for Day 9 of **Advent of Solana**!

The workshop elves are chipping in lamports to fund a shared **Hot Cocoa Jar** PDA. On Solana, programs don't pull native SOL out of user wallets directly, instead, your program makes a **Cross-Program Invocation (CPI)** to Solana's built-in **System Program**, forwarding the elf's signature so it can transfer lamports on their behalf.

**Starter code & test:** [Open in Solana Playground](https://beta.solpg.io/6b199f7374a75cd49b98766d)

---

## What You'll Learn Today
- **Cross-Program Invocations (`CpiContext::new`):** How one Solana program calls another program (`system_program`) inside an instruction.
- **Native SOL transfers (`system_program::transfer`):** Moving lamports from a `Signer` wallet directly into a `SystemAccount` PDA without needing custom account data.

---

## Your Task: Fill the Hot Cocoa Jar
Wire up the System Program CPI inside `chip_in`:

1. Open the Solana Playground link above.
2. Connect your Playground wallet (bottom-left corner) and grab free test SOL if your balance is `0`:
   - Run `solana airdrop 2` in the bottom terminal (check with `solana balance`).
   - *Fallback:* If Devnet hits a rate limit, copy your address (`solana address`) and use [faucet.solana.com](https://faucet.solana.com/).
3. In `src/lib.rs`, complete the two `TODO`s inside `chip_in`:
   - **TODO 1:** Construct `Transfer { from: ctx.accounts.elf.to_account_info(), to: ctx.accounts.cocoa_jar.to_account_info() }` and pass it into `CpiContext::new(ctx.accounts.system_program.to_account_info(), cpi_accounts)` *(note: on Anchor `0.31+` locally, pass `ctx.accounts.system_program.key()`)*.
   - **TODO 2:** Call `system_program::transfer(cpi_ctx, amount)?;`.
4. Click **Build** → **Deploy** → **Test**.