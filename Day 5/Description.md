# Day 5: Deterministic Sleighs with PDAs

Welcome back to the North Pole for Day 5 of **Advent of Solana**!

Yesterday, we locked down Santa's **Sleigh Ledger** so the Grinch couldn't tamper with the presents. However, every time we opened a new ledger, we had to generate a random `Keypair` and save its address, because if Santa lost that random public key, his ledger would be lost in the snow forever!

Today, we upgrade the workshop to use **Program Derived Addresses (PDAs)**. Instead of managing random keypairs, your program will deterministically calculate a unique ledger address straight from Santa's wallet.

**Starter code & test:** [Open in Solana Playground](https://beta.solpg.io/6b142b6374a75cd49b987669)

---

## What You'll Learn Today
- **Program Derived Addresses (PDAs):** Deterministic on-chain addresses owned by your program, no private key or `.signers([keypair])` required.
- **`seeds`:** Combining a static label (`b"sleigh"`) with Santa's wallet (`santa.key().as_ref()`) so every user gets their own predictable storage box.
- **`bump`:** A single-byte tweak Anchor uses behind the scenes to push the derived address off the Ed25519 curve, guaranteeing no human holds a private key for it.
- **Re-verifying PDAs on updates:** Adding the same `seeds` and `bump` constraints to `UpdateLedger` so Anchor confirms the right PDA is passed every time.

---

## Your Task: Upgrade to a PDA Sleigh Ledger
Replace random keypair accounts with a deterministic PDA tied to Santa's wallet:

1. Open the Solana Playground link above.
2. Connect your Playground wallet (bottom-left corner) and grab free test SOL if your balance is `0`:
  - Run `solana airdrop 2` in the bottom terminal (check with `solana balance`).
  - *Fallback:* If the Devnet reindeer hit a rate limit, copy your wallet address (`solana address`) and request test SOL at [faucet.solana.com](https://faucet.solana.com/).
3. In `src/lib.rs`, complete the two `TODO`s:
  - **TODO 1:** In `OpenSleighLedger`, add `seeds = [b"sleigh", santa.key().as_ref()]` and `bump` inside the `#[account(...)]` attribute above `sleigh_ledger`.
  - **TODO 2:** In `UpdateLedger`, add the exact same `seeds = [b"sleigh", santa.key().as_ref()]` and `bump` constraints so Anchor verifies the PDA on every update.
4. Click **Build** → **Deploy** → **Test**.