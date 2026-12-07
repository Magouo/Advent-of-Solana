# Day 7: Dear Santa — On-Chain Wishlists (`String`, `#[max_len]`, & Custom Errors)

Welcome back to the North Pole for Day 7 of **Advent of Solana**!

So far we've only stored numbers and wallet addresses on-chain. Today, kids are sending their Christmas wishlists directly to Santa's program! Because Solana accounts require a fixed byte size upfront, storing a `String` means telling Anchor its maximum length, and validating user input so nobody clogs the North Pole with blank or giant letters.

**Starter code & test:** [Open in Solana Playground](https://beta.solpg.io/6b172f4374a75cd49b98766b)

---

## What You'll Learn Today
- **Storing `String` on-chain (`#[max_len]`):** Why dynamic types need a bounded size when using `#[derive(InitSpace)]` (Anchor reserves `4 + max_len` bytes).
- **Custom Errors (`#[error_code]`):** Defining readable, domain-specific error variants like `EmptyWish` and `WishTooLong`.
- **Input Validation (`require!`):** Guarding instructions cleanly and aborting transactions when conditions fail.

---

## Your Task: Build & Guard the Wishlist PDA
Set up space allocation and input checks for incoming wishlists:

1. Open the Solana Playground link above.
2. Connect your Playground wallet (bottom-left corner) and grab free test SOL if your balance is `0`:
   - Run `solana airdrop 2` in the bottom terminal (check with `solana balance`).
   - *Fallback:* If Devnet hits a rate limit, copy your address (`solana address`) and use [faucet.solana.com](https://faucet.solana.com/).
3. In `src/lib.rs`, complete the two `TODO`s:
   - **TODO 1:** Add `#[max_len(100)]` above `pub wish: String,` inside the `Wishlist` struct.
   - **TODO 2:** Inside `send_wish`, add two `require!` checks to reject empty wishes (`WorkshopError::EmptyWish`) and wishes longer than 100 bytes (`WorkshopError::WishTooLong`).
4. Click **Build** → **Deploy** → **Test**.