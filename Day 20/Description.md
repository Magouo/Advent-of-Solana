# Day 20: Santa's Gift Vault (Mini-Hackathon Day 1/5) — Spec & Locking Gifts

Welcome back to the North Pole for Day 20 of **Advent of Solana**!

Our 5-day **Santa's Gift Vault** mini-hackathon starts today, and the training wheels are officially off. Instead of tiny `TODO`s, we're building **one continuous time-locked SPL token escrow program** day by day, starting from a spec and red tests. Each day we add the next feature on top of yesterday's code until we ship our finished vault on Day 24!

**Starter code & tests:** [Open in Solana Playground](https://playground.solana.com/gist/28997af8f9406a324d54459b86e3692e)

---

## What You'll Build Today (Day 1/5)
- **Modular escrow foundation:** `GiftVault` state PDA (`seeds = [b"gift", maker, gift_id]`) plus a PDA-owned `vault_ata` so only your program can release locked tokens.
- **`create_gift` from spec:** Write the full `CreateGift<'info>` accounts struct and `handle_create_gift` handler—validating inputs, locking SPL tokens with `transfer_checked`, and saving metadata and `bump` on-chain.

---

## Your Task: Lock Tokens in Santa's Gift Vault
Implement `CreateGift` and `handle_create_gift` in `src/instructions/create_gift.rs`:

1. Open the Solana Playground link above.
2. Connect your Playground wallet (bottom-left corner) and grab free test SOL if your balance is `0`:
   - Run `solana airdrop 2` in the bottom terminal (check with `solana balance`).
   - *Fallback:* If Devnet hits a rate limit, copy your address (`solana address`) and use [faucet.solana.com](https://faucet.solana.com/).
3. Click **Build** → **Deploy** → **Test** first and watch both Day 20 tests start red (`NotImplemented`).
4. Open `src/instructions/create_gift.rs` and build `CreateGift<'info>` + `handle_create_gift` from the account-order and logic spec at the top of the file.
5. Run **Build** → **Deploy** → **Test** again—both tests should pass green, ready for Day 21!