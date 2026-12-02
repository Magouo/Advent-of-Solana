# Day 1: The North Pole Runs on Solana

Welcome to Day 1 of **Advent of Solana**. Today runs completely in your browser—no local installation required.

**Starter code & test:** [Open in Solana Playground]([]https://t.co/DhmL57WTw9)

---

## What You'll Learn
- `declare_id!` — the on-chain address of your deployed program.
- `#[program]` — the module containing callable instructions.
- `#[derive(Accounts)]` & `Context` — how Anchor declares which accounts an instruction uses (empty today since we aren't storing state yet).
- `msg!` — printing logs directly into Solana transaction logs.

---

## Your Task
Help Santa send his first on-chain greeting to Mrs. Claus:

1. Open the Solana Playground link above.
2. In `src/lib.rs`, complete the two `TODO`s inside `greet`:
   - Add `name: String` as the second parameter.
   - Use `msg!` to log: `Hello <name>! The North Pole is on-chain.`
3. Connect the Playground wallet (bottom-left corner) and fund it with Devnet SOL if your balance is `0`:
   - Run `solana airdrop 2` in the bottom terminal (check with `solana balance`).
   - *Fallback:* If the terminal hits a Devnet rate limit, copy your wallet address (`solana address`) and request Devnet SOL at [faucet.solana.com]([]https://faucet.solana.com/) if your balance is `0`.
4. Click **Build** → **Deploy** → **Test**.
