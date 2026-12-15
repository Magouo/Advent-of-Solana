# Day 15: Baking & Gifting Gingerbread Coins — Minting & Transferring SPL Tokens via CPI

Welcome back to the North Pole for Day 15 of **Advent of Solana**!

Yesterday we opened an empty Gingerbread Pocket ATA. Today Santa fires up the North Pole bakery to **mint** fresh Gingerbread Coins into his pocket and **transfer** a reward to an elf using Cross-Program Invocations (CPIs) through `anchor_spl::token_interface`.

**Starter code & test:** [Open in Solana Playground](https://beta.solpg.io/6b217c9a74a75cd49b987675)

---

## What You'll Learn Today
- **Minting tokens via CPI (`token_interface::mint_to`):** Building a `CpiContext::new` with `MintTo` accounts so the Token Program mints new supply signed by the mint authority.
- **Safe transfers (`token_interface::transfer_checked`):** Using `TransferChecked` with `ctx.accounts.mint.decimals`—the recommended, Token-2022-compatible way to transfer tokens with on-chain decimal validation.

---

## Your Task: Bake & Gift Gingerbread Coins
Complete `bake_coins` and `gift_coins` so Santa can mint and send tokens:

1. Open the Solana Playground link above.
2. Connect your Playground wallet (bottom-left corner) and grab free test SOL if your balance is `0`:
   - Run `solana airdrop 2` in the bottom terminal (check with `solana balance`).
   - *Fallback:* If Devnet hits a rate limit, copy your address (`solana address`) and use [faucet.solana.com](https://faucet.solana.com/).
3. In `src/lib.rs`, complete the two `TODO`s:
   - **TODO 1:** Inside `bake_coins`, create `CpiContext::new` with `MintTo` (`mint`, `to`, `authority`) and call `mint_to(cpi_ctx, amount)?;`.
   - **TODO 2:** Inside `gift_coins`, create `CpiContext::new` with `TransferChecked` (`from`, `mint`, `to`, `authority`) and call `transfer_checked(cpi_ctx, amount, ctx.accounts.mint.decimals)?;`.
4. Click **Build** → **Deploy** → **Test**.