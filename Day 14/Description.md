# Day 14: Gingerbread Pockets — Creating Associated Token Accounts (ATAs)

Welcome back to the North Pole for Day 14 of **Advent of Solana**!

The North Pole is launching **Gingerbread Coins**! On Solana, a wallet address doesn't store SPL tokens directly, instead, each `(wallet, mint)` pair gets its own deterministic **Associated Token Account (ATA)**. Today you'll use `anchor_spl::token_interface` and `associated_token` constraints to open a Gingerbread Pocket ATA for an elf.

**Starter code & test:** [Open in Solana Playground](https://beta.solpg.io/6b205f4274a75cd49b987674)

---

## What You'll Learn Today
- **Token Interface (`anchor_spl::token_interface`):** Using `InterfaceAccount<'info, Mint>`, `InterfaceAccount<'info, TokenAccount>`, and `Interface<'info, TokenInterface>` so your program works seamlessly with both SPL Token and Token-2022.
- **Initializing an ATA (`associated_token::*`):** Deriving and creating a deterministic token account via `associated_token::mint`, `associated_token::authority`, and `associated_token::token_program`.

---

## Your Task: Open an Elf's Gingerbread Pocket
Complete `OpenPocket` and `open_pocket` so any elf can receive a Gingerbread Pocket ATA:

1. Open the Solana Playground link above.
2. Connect your Playground wallet (bottom-left corner) and grab free test SOL if your balance is `0`:
   - Run `solana airdrop 2` in the bottom terminal (check with `solana balance`).
   - *Fallback:* If Devnet hits a rate limit, copy your address (`solana address`) and use [faucet.solana.com](https://faucet.solana.com/).
3. In `src/lib.rs`, complete the two `TODO`s:
   - **TODO 1:** Inside `OpenPocket`, add `associated_token::mint = mint,`, `associated_token::authority = elf,`, and `associated_token::token_program = token_program,` to `pocket`.
   - **TODO 2:** Inside `open_pocket`, log `ctx.accounts.pocket.owner` and `ctx.accounts.pocket.mint` with `msg!`.
4. Click **Build** → **Deploy** → **Test**.