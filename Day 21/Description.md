# Day 21: Santa's Gift Vault (Mini-Hackathon Day 2/5) — Time-Locked Claim & Close

Welcome back to the North Pole for Day 21 of **Advent of Solana**!

Yesterday we locked Gingerbread Coins inside a `GiftVault` PDA. Today we build right on top of Day 20 to add **`claim_gift`**: enforcing the on-chain time-lock, releasing tokens with a PDA signature, and closing both vault accounts so zero rent SOL is left behind.

**Starter code & tests:** [Open in Solana Playground](https://playground.solana.com/gist/59ec4b47bb156ec80691586f9bd446db)

---

## What You'll Build Today (Day 2/5)
- **On-chain time-lock:** Check `Clock::get()?.unix_timestamp` and reject early claims with `GiftError::GiftStillLocked`.
- **PDA-signed release:** Derive `signer_seeds` from `[b"gift", maker, gift_id, bump]` and call `transfer_checked` via `CpiContext::new_with_signer`.
- **Full rent cleanup:** Close `vault_ata` with `close_account` and close `gift_vault` with `close = maker`, refunding all rent lamports back to Santa.
- **Strict account checks:** Enforce `has_one = recipient`, `has_one = maker`, and `has_one = mint` directly in `ClaimGift<'info>`.

---

## Your Task: Turn Both Day 21 Tests Green (4/4 Passing)
Implement `ClaimGift` and `handle_claim_gift` in `src/instructions/claim_gift.rs`:

1. Open the Solana Playground link above (includes Day 20's working `create_gift` plus the Day 21 starter stub).
2. Connect your Playground wallet and make sure you have Devnet SOL (`solana balance` / `solana airdrop 2`, or [faucet.solana.com](https://faucet.solana.com/)).
3. Click **Build** → **Deploy** → **Test** first—you'll see **2 passing** (Day 20) and **2 failing** (Day 21 `NotImplemented`).
4. Open `src/instructions/claim_gift.rs` and build `ClaimGift<'info>` + `handle_claim_gift` from the spec at the top of the file.
5. Run **Build** → **Deploy** → **Test** again—all **4 tests should turn green**, ready for Day 22!