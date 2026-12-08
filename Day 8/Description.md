# Day 8: Faster Check-In — Caching PDA Bumps (`ctx.bumps`)

Welcome back to the North Pole for Day 8 of **Advent of Solana**!

Every morning at the workshop, hundreds of elves check in using their PDA ID badges. When you write `seeds = [...]` and `bump` on an instruction, Solana searches downwards from `255` until it finds a valid off-curve PDA—burning extra **Compute Units** every single time.

Since Anchor already finds that canonical bump during `init`, you can store it in your account state once and reuse it forever!

**Starter code & test:** [Open in Solana Playground](https://beta.solpg.io/6b17a47c74a75cd49b98766c)

---

## What You'll Learn Today
- **Accessing `ctx.bumps`:** How Anchor exposes every initialized PDA's canonical bump automatically inside `ctx.bumps.<account_name>`.
- **Saving Compute Units (`bump = badge.bump`):** Why passing a stored `u8` bump skips the iterative search loop and verifies the PDA in a single cheap check.

---

## Your Task: Cache & Reuse the Canonical Bump
Speed up the workshop check-in line in two steps:

1. Open the Solana Playground link above.
2. Connect your Playground wallet (bottom-left corner) and grab free test SOL if your balance is `0`:
   - Run `solana airdrop 2` in the bottom terminal (check with `solana balance`).
   - *Fallback:* If Devnet hits a rate limit, copy your address (`solana address`) and use [faucet.solana.com](https://faucet.solana.com/).
3. In `src/lib.rs`, complete the two `TODO`s:
   - **TODO 1:** Inside `register_elf`, save `ctx.bumps.badge` into `badge.bump`.
   - **TODO 2:** Inside `CheckIn`, replace the bare `bump` constraint with `bump = badge.bump`.
4. Click **Build** → **Deploy** → **Test**.