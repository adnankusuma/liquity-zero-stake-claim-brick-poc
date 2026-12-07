# Liquity V2-gov: claimFromStakingV1 reverts at zero stake

`Governance.claimFromStakingV1` sweeps a user's UserProxy rewards by
calling `unstake(0)`, which calls V1 `LQTYStaking.unstake(0)`. V1
requires a non-zero stake, so once a user's proxy stake reaches zero,
any ETH/LUSD sitting in the proxy is unclaimable through the only claim
path until the user re-stakes. Reachable by a full exit through
`withdrawLQTY(amount, false, recipient)` (rewards left in the proxy) or
by stray ETH/LUSD arriving at the proxy after exit.

## Cell (mainnet fork, deployment B 0x807DEf5E...d6EeE1)

`test_X8_proxyExecution`:
- full exit with `doSendRewards=false` succeeds, 1 ETH reward stays in
  the proxy;
- `claimFromStakingV1` reverts "LQTYStaking: User must have a non-zero
  stake", ETH stranded;
- recovery: re-stake 1 LQTY, claim succeeds, proxy drained.

Run: `forge test --fork-url https://ethereum-rpc.publicnode.com -vv`

Fix direction: when the proxy stake is zero, sweep proxy balances
directly instead of routing through V1 unstake (e.g. a dedicated
zero-stake sweep in UserProxy/Governance).
