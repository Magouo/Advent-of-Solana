# Day 24: Santa's Gift Vault (Mini-Hackathon Day 5/5 — Finale) — Burn-to-Unlock

Welcome to the **Day 24 Finale** of **Advent of Solana**!

Over the last 5 days, we built a modular Anchor escrow from scratch in Solana Playground, purely from specs and failing TDD tests. Today we wrap up our hackathon with one last twist: **`peek_early` (Burn-to-Unlock)**.

Can't wait until `unlock_timestamp`? Open your locked gift early by paying a **20% Elf Tax** burned permanently from the SPL token supply via PDA-signed `burn` CPI, claim the remaining **80%**, close both vault accounts, and emit `GiftPeekedEarly`.

- **Starter code & full 15-test suite (zero spoilers):** [Open in Solana Playground](https://playground.solana.com/gist/c83579f0ee6ceba54af9b8b5e5e4b16b)

---

## What You'll Build Today (Day 5/5)
- **PDA-signed SPL `burn` CPI:** Mark `mint` as `#[account(mut)]` and invoke `anchor_spl::token_interface::burn` signed by the `GiftVault` PDA to permanently destroy 20% of the locked tokens.
- **Safe split math:** Compute `burned_amount = vault_ata.amount / 5` and `payout_amount = vault_ata.amount.checked_sub(burned_amount)` (`GiftError::MathOverflow`).
- **Anti-accidental-burn guard:** Require `Clock::get()?.unix_timestamp < gift_vault.unlock_timestamp` (`GiftError::GiftAlreadyUnlocked`) so nobody can accidentally burn 20% on an already-unlocked gift.
- **Full cleanup & event emission:** Transfer the remaining 80% via `transfer_checked`, close `vault_ata` + `gift_vault` (refunding rent to `maker`), and emit `GiftPeekedEarly`.

---

## Your Final Task: Turn All 15 Tests Green (0/15 → 15/15 Passing)
1. Open the Day 24 Solana Playground link above (all milestone instructions start as `NotImplemented` stubs—zero spoilers from Days 20–23!).
2. Connect your Playground wallet and make sure you have Devnet SOL (`solana balance` / `solana airdrop 2`, or [faucet.solana.com](https://faucet.solana.com/)).
3. Click **Build** → **Deploy** → **Test** first—you'll see **15 failing tests** waiting for your implementation.
4. Paste in your working Days 20–23 instructions and events (or build everything fresh from the specs), then implement `PeekEarly<'info>`, `handle_peek_early`, and `GiftPeekedEarly`.
5. Run **Build** → **Deploy** → **Test** again—all **15 tests should turn green**!

Thanks for coding through all 24 days of **Advent of Solana**, Merry Christmas & happy shipping!