# Day 22: Santa's Gift Vault (Mini-Hackathon Day 3/5) — Cancel Locked Gifts & Refund

Welcome back to the North Pole for Day 22 of **Advent of Solana**!

Our vault can now lock SPL tokens (`create_gift`) and release them after the unlock time (`claim_gift`). Today we finish the core escrow lifecycle by adding **`cancel_gift`**: letting Santa reclaim tokens *only while the gift is still locked*, closing both vault accounts, and returning every lamport of rent.

**Starter code & tests (zero spoilers):** [Open in Solana Playground](https://playground.solana.com/gist/051bb79323e2161c9cfa27442951455c)

---

## What You'll Build Today (Day 3/5)
- **Inverse time-lock (anti-rug rule):** Check `Clock::get()?.unix_timestamp < gift_vault.unlock_timestamp` so already-unlocked gifts cannot be canceled (`GiftError::GiftAlreadyUnlocked`).
- **Maker-only authorization:** Enforce `maker: Signer<'info>` plus `has_one = maker` and `has_one = mint` inside `CancelGift<'info>`.
- **PDA-signed refund & cleanup:** Sign `transfer_checked` and `close_account` with the `GiftVault` PDA seeds to refund all tokens back to `maker_ata` and return rent from both accounts (`vault_ata` + `gift_vault`) to `maker`.

---

## Your Task: Turn All 6 Tests Green (0/6 → 6/6 Passing)
1. Open the Solana Playground link above (all milestone instructions start as `NotImplemented` stubs—zero spoilers from Days 20–21!).
2. Connect your Playground wallet and make sure you have Devnet SOL (`solana balance` / `solana airdrop 2`, or [faucet.solana.com](https://faucet.solana.com/)).
3. Click **Build** → **Deploy** → **Test** first—you'll see **6 failing tests** waiting for your implementation.
4. Paste in your working `create_gift.rs` & `claim_gift.rs` from Days 20–21 (or implement all three from the specs), then build `CancelGift<'info>` and `handle_cancel_gift` in `src/instructions/cancel_gift.rs`.
5. Run **Build** → **Deploy** → **Test** again—all **6 tests should turn green**, ready for Day 23's security audit & on-chain events!