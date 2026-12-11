# Day 12: No Peeking Before Christmas — Time Locks (`Clock`) & Anchor Events (`emit!`)

Welcome back to the North Pole for Day 12 of **Advent of Solana**!

No peeking before Christmas! Today we build a time-locked note on-chain that checks Solana's cluster `Clock` before revealing its message, then broadcasts a structured on-chain event using Anchor's `#[event]` and `emit!` macros.

**Starter code & test:** [Open in Solana Playground](https://beta.solpg.io/6b1bf13774a75cd49b987670)

---

## What You'll Learn Today
- **On-chain time locks (`Clock::get()?.unix_timestamp`):** Reading the Solana `Clock` sysvar inside an instruction to enforce unlock timestamps with `require!`.
- **On-chain events (`#[event]` & `emit!`):** Emitting typed, Anchor-serialized events into transaction logs for frontends and indexers.

---

## Your Task: Enforce the Time Lock & Emit an Event
Complete `open_note` so the note stays sealed until its unlock date:

1. Open the Solana Playground link above.
2. Connect your Playground wallet (bottom-left corner) and grab free test SOL if your balance is `0`:
   - Run `solana airdrop 2` in the bottom terminal (check with `solana balance`).
   - *Fallback:* If Devnet hits a rate limit, copy your address (`solana address`) and use [faucet.solana.com](https://faucet.solana.com/).
3. In `src/lib.rs`, complete the two `TODO`s inside `open_note`:
   - **TODO 1:** Get `now = Clock::get()?.unix_timestamp` and use `require!(now >= note.unlock_timestamp, WorkshopError::TooEarly);`.
   - **TODO 2:** Call `emit!(NoteOpened { recipient: note.recipient, message: note.message.clone(), opened_at: now });`.
4. Click **Build** → **Deploy** → **Test**.