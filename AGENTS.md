# Goal

Preserve QCABC fund accounting, authorization, and the economic behavior of deposits, redemptions, share pricing, fees, and portfolio updates. Deliver the requested change within scope and follow existing contract conventions.

# Context

- Solidity contracts built with Foundry. The default branch is `master`.
- `src/FundManager.sol` manages fund operations. `src/ShareToken.sol` represents fund ownership.
- Existing tests live in `test/unit/` and `test/fuzz/`. See `README.md` for architecture and access controls.
- The UI lives in the separate `qcabc-fund-manager-ui` repository. Merging here does not deploy contracts.

# Success criteria and verification

- Requested behavior works, existing financial and authorization invariants hold, and the diff contains no unrelated changes.
- Review your own code and aim for efficient code that isn't needlessly large.
- Run `forge build`, `forge fmt --check`, `forge build --sizes`, and `forge test -vvv` in an environment isolated from real credentials.
- If a check fails or cannot run, investigate within scope and complete the remaining work. Ask Blake before substituting a different outcome.
- Report what changed, what passed, and what remains unverified.

# Hard constraints

- Never read real `.env` or credential files. Never print secrets, keys, or account names. Never commit secrets.
- Never access, copy, move, or modify signing keys.
- Do not merge, deploy, broadcast, sign transactions, verify contracts on a block explorer, or perform live financial actions without Blake's explicit approval.
- Do not change fee, whitelist, oracle, or access-control behavior unless explicitly requested.
- Handle token amounts using the correct decimals. USDC uses 6 decimals.
- No new tests, CI workflows, or dependencies unless asked.
- No restarts, edits, commits, or deploys on the Mac mini without Blake's explicit approval.

# Delivery

- `ship_mode: pr`. Open a PR targeting `master` and wait for Blake.
- If Blake explicitly says "commit to main" or "ship it direct", commit directly to `master` after verification passes. This does not authorize deployment.

# Repo-specific notes

- Prefer direct Foundry commands. `Makefile` automatically includes `.env` when present.
- Preserve matching deposit and share token decimals. `ShareToken` uses 6 decimals, and `FundManager` scales share prices by `10 ** i_shareDecimals` despite references to 18 decimals in the documentation.
- Preserve rounding behavior, fee deductions before share minting, redemption liquidity and valuation freshness checks, and authorization for portfolio updates.
