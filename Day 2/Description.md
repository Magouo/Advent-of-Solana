# Day 2: Opening Santa's Sleigh Ledger

Welcome back to the North Pole for Day 2 of **Advent of Solana**!

Yesterday, Santa tested the network by sending a quick greeting to Mrs. Claus, and the program forgot everything right after. This morning the workshop bells rang, the cocoa machines fired up, and the elves ran into a classic problem: paper sticky notes keep getting lost in the snow, so nobody knows how many presents are actually wrapped.

Before the toy lines start rolling, Santa is replacing paper notes with a permanent **Sleigh Ledger** on Solana Devnet, and covering the tiny setup fee straight from his own wallet.

**Starter code & test:** [Open in Solana Playground](https://beta.solpg.io/6b1056ae74a75cd49b987666)

---

## What You'll Learn Today
- **Saving data on Solana:** Your code and your saved data live in separate "boxes" (accounts). Today we create our first storage box to remember how many gifts are wrapped.
- `#[account]` & `#[derive(InitSpace)]` — defining what goes inside Santa's ledger (`wrapped_gifts`) and automatically measuring how big the box needs to be.
- `init` & `payer` — telling Anchor to create a brand-new storage box and specifying who pays the small setup fee.
- `space` — reserving enough room on the sleigh: 8 bytes for Anchor's built-in label plus the size of our struct (`SleighLedger::INIT_SPACE`).
- `Program<'info, System>` — including Solana's built-in helper that creates new storage boxes behind the scenes.

---

## Your Task: Boot Up the Workshop Ledger
The elves are standing by with rolls of wrapping paper, waiting for the official counter to go live:

1. Open the Solana Playground link above.
2. Connect your Playground wallet (bottom-left corner) and grab free test SOL if your balance is `0`:
   - Run `solana airdrop 2` in the bottom terminal (check with `solana balance`).
   - *Fallback:* If the Devnet reindeer hit a rate limit, copy your wallet address (`solana address`) and request test SOL at [faucet.solana.com](https://faucet.solana.com/).
3. In `src/lib.rs`, complete the two `TODO`s:
   - **TODO 1:** Add an `#[account(...)]` attribute above `sleigh_ledger` to initialize the new account, set `santa` as the payer, and reserve the right amount of `space` (Anchor's 8-byte label + `SleighLedger::INIT_SPACE`).
   - **TODO 2:** Inside `open_sleigh_ledger`, set `wrapped_gifts` on `sleigh_ledger` to `0` and use `msg!` to log: `Ho ho ho! Sleigh ledger opened. Wrapped gifts: 0`
4. Click **Build** → **Deploy** → **Test**.
