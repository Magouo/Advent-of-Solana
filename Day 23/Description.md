# Day 23: Santa's Gift Vault (Mini-Hackathon Day 4/5) — Security Audit & On-Chain Events

Welcome back to the North Pole for Day 23 of **Advent of Solana**!

Now that our core escrow lifecycle (`create_gift`, `claim_gift`, `cancel_gift`) is designed, today we put on our auditor hat and **try to break our own hackathon program**. The test suite fires 4 real-world exploit attempts at Santa's Gift Vault, then verifies structured **Anchor events (`emit!`)** directly from Solana's on-chain `Program data:` logs.

- **Starter code & 12-tests:** [Open in Solana Playground](https://playground.solana.com/gist/f36ef49ed2f94619c7fe4d96548db821)


---

## What You'll Build Today (Day 4/5)
- **Red-team exploit suite (3 audit tests, 4 attacks):** Verify Anchor's account constraints block impostor claims (`ConstraintHasOne`), unauthorized cancellations (`ConstraintHasOne` / `ConstraintSeeds`), fake mint swaps (`ConstraintHasOne`), and double-claim replays on closed vaults (`AccountNotInitialized`).
- **On-chain events (`src/events.rs`):** Define `GiftCreated`, `GiftClaimed`, and `GiftCanceled` using Anchor's `#[event]` macro with the exact field order from the spec.
- **Event emission (`emit!`):** Wire `emit!(...)` into `create_gift.rs`, `claim_gift.rs`, and `cancel_gift.rs` so frontends and indexers can track every gift live.

---

## Your Task: Turn All 12 Tests Green (0/12 → 12/12 Passing)
1. Open the Day 23 Solana Playground link above (all milestone instructions start as `NotImplemented` stubs—zero spoilers from Days 20–22!).
2. Connect your Playground wallet and make sure you have Devnet SOL (`solana balance` / `solana airdrop 2`, or [faucet.solana.com](https://faucet.solana.com/)).
3. Click **Build** → **Deploy** → **Test** first—you'll see **12 failing tests** waiting for your implementation.
4. Paste in your working `create_gift.rs`, `claim_gift.rs`, and `cancel_gift.rs` from Days 20–22 (or build them fresh from the specs).
5. Implement `GiftCreated`, `GiftClaimed`, and `GiftCanceled` in `src/events.rs`, then emit each event at the end of its instruction.
6. Run **Build** → **Deploy** → **Test** again—all **12 tests should turn green**, ready for tomorrow's Day 24 Mini-Hackathon finale!