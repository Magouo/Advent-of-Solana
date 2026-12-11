# Day 13: Unwrapping Gifts & Reclaiming Rent — Closing Accounts (`close`)

Welcome back to the North Pole for Day 13 of **Advent of Solana**!

Every account on Solana holds rent-exempt SOL while it exists. Once a gift has been unwrapped, keeping an empty `GiftBox` PDA around locks up SOL unnecessarily. Today you'll use Anchor's `close` constraint to delete the account safely, zero its data, and refund the rent lamports back to the elf who paid for it.

**Starter code & test:** [Open in Solana Playground](https://beta.solpg.io/6b1bf69774a75cd49b987671)

---

## What You'll Learn Today
- **Closing accounts (`close = <target>`):** Letting Anchor automatically drain all lamports from a PDA to a target account, zero out its bytes, and hand ownership back to the System Program.
- **Preserving history with events (`emit!`):** Logging a `GiftUnwrapped` event before the account is wiped from on-chain state.

---

## Your Task: Close the Gift Box & Refund Rent
Complete `UnwrapGift` and `unwrap_gift` so unwrapping reclaims the PDA's rent:

1. Open the Solana Playground link above.
2. Connect your Playground wallet (bottom-left corner) and grab free test SOL if your balance is `0`:
   - Run `solana airdrop 2` in the bottom terminal (check with `solana balance`).
   - *Fallback:* If Devnet hits a rate limit, copy your address (`solana address`) and use [faucet.solana.com](https://faucet.solana.com/).
3. In `src/lib.rs`, complete the two `TODO`s:
   - **TODO 1:** Inside `UnwrapGift`, add `close = elf` to the `#[account(...)]` attribute on `gift_box`.
   - **TODO 2:** Inside `unwrap_gift`, call `emit!(GiftUnwrapped { recipient: gift.recipient, toy: gift.toy.clone() });`.
4. Click **Build** → **Deploy** → **Test**.