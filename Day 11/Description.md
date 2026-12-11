# Day 11: The Growing Nice List — Resizing Accounts with `realloc`

Welcome back to the North Pole for Day 11 of **Advent of Solana**!

On Solana, account storage size is fixed when an account is initialized. What happens when more kids earn a spot on Santa's **Nice List**? Instead of pre-allocating a massive account up front, Anchor lets you grow an existing account dynamically using `realloc` and `realloc::payer`.

**Starter code & test:** [Open in Solana Playground](https://beta.solpg.io/6b1bec4e74a75cd49b98766f)

---

## What You'll Learn Today
- **Dynamic account resizing (`realloc`):** Expanding an existing account's byte length on the fly (`current_len + 4 + kid.len()` for each new Borsh `String` in a `Vec<String>`).
- **Funding extra rent (`realloc::payer` & `realloc::zero`):** Charging `santa` for the additional rent-exempt lamports needed by the larger account, with `realloc::zero = false` when growing existing data.

---

## Your Task: Expand the Nice List On-Chain
Wire up dynamic reallocation so Santa can keep adding names:

1. Open the Solana Playground link above.
2. Connect your Playground wallet (bottom-left corner) and grab free test SOL if your balance is `0`:
   - Run `solana airdrop 2` in the bottom terminal (check with `solana balance`).
   - *Fallback:* If Devnet hits a rate limit, copy your address (`solana address`) and use [faucet.solana.com](https://faucet.solana.com/).
3. In `src/lib.rs`, complete the two `TODO`s:
   - **TODO 1:** Inside `AddKid`, add `realloc = nice_list.to_account_info().data_len() + 4 + kid.len(),`, `realloc::payer = santa,`, and `realloc::zero = false,`.
   - **TODO 2:** Inside `add_kid`, push `kid` into `ctx.accounts.nice_list.kids`.
4. Click **Build** → **Deploy** → **Test**.