# Day 4: Stopping the Grinch with `has_one`

Welcome back to the North Pole for Day 4 of **Advent of Solana**!

Yesterday, we taught the workshop how to wrap and unwrap gifts safely using checked arithmetic. Everything ran smoothly, until an elf noticed a serious security flaw: anyone who knows the address of Santa's **Sleigh Ledger** can call `unwrap_gifts` and empty the entire sleigh!

Today, the Grinch is lurking outside the workshop trying to unwrap every present before Christmas Eve. You'll lock down the ledger by storing Santa's wallet address inside the account and requiring his cryptographic signature before any gift count can change.

**Starter code & test:** [Open in Solana Playground](https://beta.solpg.io/6b131ee674a75cd49b987668)

---

## What You'll Learn Today
- **Storing an owner (`Pubkey`):** Saving Santa's wallet address right inside `SleighLedger` when the account is created.
- **`Signer<'info>`:** Requiring the caller to prove they actually own the wallet by signing the transaction.
- **`has_one = santa`:** Anchor's built-in security constraint that automatically checks `sleigh_ledger.santa == santa.key()` and rejects impostors like the Grinch.
- **Automatic space sizing:** Watching `#[derive(InitSpace)]` automatically add 32 bytes for `Pubkey` without changing our `8 + SleighLedger::INIT_SPACE` math.

---

## Your Task: Lock Down the Sleigh Ledger
The Grinch has his eye on the sleigh—add an authority check before he sneaks into the workshop:

1. Open the Solana Playground link above.
2. Connect your Playground wallet (bottom-left corner) and grab free test SOL if your balance is `0`:
  - Run `solana airdrop 2` in the bottom terminal (check with `solana balance`).
  - *Fallback:* If the Devnet reindeer hit a rate limit, copy your wallet address (`solana address`) and request test SOL at [faucet.solana.com](https://faucet.solana.com/).
3. In `src/lib.rs`, complete the three `TODO`s:
  - **TODO 1:** Inside `open_sleigh_ledger`, save `ctx.accounts.santa.key()` into `ledger.santa`.
  - **TODO 2:** In `UpdateLedger`, add `has_one = santa` inside the `#[account(...)]` attribute above `sleigh_ledger`.
  - **TODO 3:** In `UpdateLedger`, add `pub santa: Signer<'info>,` so only a signed transaction from Santa can modify the ledger.
4. Click **Build** → **Deploy** → **Test**.