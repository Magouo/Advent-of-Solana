# Day 18: The Grinch's 3 Heists — Mini Security Audit (3 Exploit Tests)

Welcome back to the North Pole for Day 18 of **Advent of Solana**!

Before we start our final **Santa's Gift Vault** mini-hackathon on Day 20, it's time to put on your auditor hat. Today's program ships with **3 real-world Anchor vulnerabilities** and **3 failing exploit tests**. Your job is to patch every bug until all 3 tests pass green!

**Starter code & exploit tests:** [Open in Solana Playground](https://playground.solana.com/gist/3b3dfa1e5293553832c48a48f54806d9)

---

## The 3 Vulnerabilities to Patch
1. **Fake Mint Substitution (`DepositReward`):** Accepting any SPL `Mint` lets an attacker deposit worthless tokens and inflate `total_deposited`.
2. **Integer Overflow (`add_bonus`):** Using `wrapping_add` lets `50 + u64::MAX` silently wrap around to `49` (this repo uses `wrapping_add` explicitly so the bug triggers regardless of compiler `overflow-checks`).
3. **Missing `Signer` Check (`UpdateAuthority`):** `has_one = authority` only verifies that two `Pubkey` values match—without `Signer<'info>`, anyone can pass Santa's address without a signature and hijack the vault.

---

## Your Task
1. Open the Solana Playground link above.
   - *(Playground Beta uses raw `pg.PROGRAM_ID` instructions in `tests/anchor.test.ts` so the tests run cleanly even without `pg.program`.)*
   - *(Local Anchor `0.32.1` note: inside `mint_tokens` and `deposit_reward`, pass `ctx.accounts.token_program.to_account_info()` instead of `.key()` into `CpiContext::new`.)*
2. Click **Build** → **Deploy** → **Test** first and watch all **3 exploit tests fail**!
3. Fix the 3 `TODO`s in `src/lib.rs`:
   - **TODO 1:** Add `#[account(constraint = mint.key() == vault.reward_mint @ VaultError::InvalidMint)]` above `pub mint` in `DepositReward`.
   - **TODO 2:** Replace `.wrapping_add(amount)` with `.checked_add(amount).ok_or(VaultError::MathOverflow)?;` in `add_bonus`.
   - **TODO 3:** Change `pub authority: SystemAccount<'info>` to `pub authority: Signer<'info>` in `UpdateAuthority`.
4. Run **Build** → **Deploy** → **Test** again—all 3 heists should now be blocked!