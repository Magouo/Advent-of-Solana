# Day 17: Baking & Eating Cookies — PDA `mint_authority` & Burning Tokens (`burn`)

Welcome back to the North Pole for Day 17 of **Advent of Solana**!

When a real wallet holds `mint_authority`, users have to trust that person not to print infinite tokens. Moving `mint_authority` to a **Program Derived Address (PDA)** puts supply rules strictly inside your smart contract. Today you'll bake fresh Gingerbread Coins through a PDA `mint_authority` and **burn** 10 of them on-chain to unlock a `GoldenHat` PDA, a pattern you can even reuse as a custom twist in next week's mini-hackathon!

**Starter code & test:** [Open in Solana Playground](https://playground.solana.com/gist/c8229865f087d2ab51c175165259bf88)

---

## What You'll Learn Today
- **PDA as `mint_authority`:** Setting `mint::authority = bakery_authority` and invoking `mint_to` with `CpiContext::new_with_signer` so only your program can mint supply.
- **Burning SPL tokens (`token_interface::burn`):** Permanently destroying tokens from an ATA—reducing both the user's balance and the mint's total supply—to gate an on-chain reward (`GoldenHat`).

---

## Your Task: Bake Coins & Unlock the Golden Hat
Complete `bake_cookies` and `claim_golden_hat` in `src/lib.rs`:

1. Open the Solana Playground link above.
2. Connect your Playground wallet (bottom-left corner) and grab free test SOL if your balance is `0`:
   - Run `solana airdrop 2` in the bottom terminal (check with `solana balance`).
   - *Fallback:* If Devnet hits a rate limit, copy your address (`solana address`) and use [faucet.solana.com](https://faucet.solana.com/).
3. In `src/lib.rs`, complete the two `TODO`s:
   - **TODO 1:** Inside `bake_cookies`, build `signer_seeds` (`&[&[b"bakery", &[bump]]]`), wrap `MintTo` (`mint`, `to: elf_pocket`, `authority: bakery_authority`) in `CpiContext::new_with_signer`, and call `mint_to(cpi_ctx, amount)?;`.
   - **TODO 2:** Inside `claim_golden_hat`, wrap `Burn` (`mint`, `from: elf_pocket`, `authority: elf`) in `CpiContext::new`, call `burn(cpi_ctx, HAT_COST)?;`, and store `elf` and `cookies_burned` in `ctx.accounts.golden_hat`.
4. Click **Build** → **Deploy** → **Test**.