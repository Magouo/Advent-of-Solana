# Day 16: The North Pole Cookie Jar — PDA-Signed Payouts & Closing Token Accounts

Welcome back to the North Pole for Day 16 of **Advent of Solana**!

Every SPL token escrow on Solana follows a three-step lifecycle: **lock** tokens inside a PDA-owned token account, **release** them using PDA `signer_seeds`, and **close** the empty token account so rent doesn't stay trapped on-chain. Today you'll build the release-and-close step using `CpiContext::new_with_signer` and `token_interface::close_account`.

**Starter code & test:** [Open in Solana Playground](https://beta.solpg.io/6b227e8a74a75cd49b987678)

---

## What You'll Learn Today
- **PDA-signed token transfers (`CpiContext::new_with_signer`):** Signing `transfer_checked` out of a PDA-owned vault (`cookie_jar`) using `&[&[b"jar", donor_key.as_ref(), &[bump]]]`.
- **Closing SPL Token Accounts (`token_interface::close_account`):** Draining the vault to `0` first, then invoking `close_account` via CPI to delete the empty ATA and refund its rent SOL back to `donor`.

---

## Your Task: Release the Jar & Reclaim Rent
Complete `claim_and_close_jar` so the recipient gets the tokens and the donor gets the ATA rent back:

1. Open the Solana Playground link above.
2. Connect your Playground wallet (bottom-left corner) and grab free test SOL if your balance is `0`:
   - Run `solana airdrop 2` in the bottom terminal (check with `solana balance`).
   - *Fallback:* If Devnet hits a rate limit, copy your address (`solana address`) and use [faucet.solana.com](https://faucet.solana.com/).
3. In `src/lib.rs`, complete the two `TODO`s inside `claim_and_close_jar`:
   - **TODO 1:** Build `TransferChecked` (`from: cookie_jar`, `mint`, `to: recipient_pocket`, `authority: jar_authority`) wrapped in `CpiContext::new_with_signer` with `signer_seeds`, and call `transfer_checked(..., amount, ctx.accounts.mint.decimals)?;`.
   - **TODO 2:** Build `CloseAccount` (`account: cookie_jar`, `destination: donor`, `authority: jar_authority`) wrapped in `CpiContext::new_with_signer` with `signer_seeds`, and call `close_account(...)?;`.
4. Click **Build** → **Deploy** → **Test**.