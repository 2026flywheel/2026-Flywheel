![2026 Flywheel](2026f.png)

# 2026 Flywheel

A fully functional fee routing and redistribution system designed to route protocol fees into a conversion pipeline and return tokens to holders via deterministic, auditable accounting.

The core flywheel property is mechanical:

- Fees flow in
- Fees are converted into the target token under bounded execution conditions
- Converted tokens are allocated to eligible holders using verifiable rules

This repository documents the specification, operational model, and implementation considerations.

## Design Goals

1. **Auditability**
   - Every step emits explicit events for independent reconciliation.
   - Distribution math is deterministic and replayable.

2. **Bounded Execution**
   - Conversions enforce configurable slippage bounds.
   - Routes are explicit and can be constrained to allowlisted venues.

3. **Composable Fee Sources**
   - Multiple contracts or services can forward fees into the same vault.
   - Fee sources can be permissioned or permissionless depending on threat tolerance.

4. **Holder Alignment**
   - Rewards are proportional to holdings under an eligibility policy.
   - Eligibility can exclude known non economic balances if required.

5. **Operational Simplicity**
   - Minimal moving parts.
   - Clear onchain and offchain responsibilities.

## High Level Architecture

The system is split into four planes.

1. **Ingress Plane**
   - Fee sources forward assets to a vault address.
   - Assets can be the chain native token, stablecoins, or other fee assets.

2. **Aggregation Plane**
   - The vault aggregates fees until a conversion threshold is met.
   - Thresholds reduce swap frequency and amortize gas.

3. **Conversion Plane**
   - The vault converts aggregated fee assets into the target token using defined routes.
   - Conversions are executed with strict parameters: max slippage, max price impact, and optional TWAP checks.

4. **Distribution Plane**
   - Converted tokens are deposited into a distributor.
   - Holders receive tokens via a pull based dividend index or a snapshot based Merkle claim model.

## Components

### 1) FeeSource

A fee source is any producer of value that forwards assets to the flywheel vault.

Examples:
- protocol fee collector
- revenue share contract
- app level fees from a service
- fixed schedule treasury drip

Recommended interface:

```solidity
interface IFeeSource {
    event FeesForwarded(address indexed asset, uint256 amount, address indexed to);

    function forwardFees(address asset, uint256 amount, address to) external;
}
```

### 2) Vault

The vault is the custody and execution layer for conversions.

Responsibilities:
- accept inbound fee assets
- maintain route configuration
- execute conversions
- deposit converted tokens into the distributor

Recommended vault invariants:
- conversions must be atomic
- conversions must be bounded by config
- conversions must be observable via events

Suggested events:

```solidity
event FeesReceived(address indexed asset, uint256 amount, address indexed source);
event Converted(
    address indexed assetIn,
    uint256 amountIn,
    address indexed tokenOut,
    uint256 amountOut,
    bytes32 routeId
);
event RewardsDeposited(uint256 amount);
```

### 3) Router

The router selects the conversion path.

Routing can be implemented as:
- static paths on a single DEX
- multi hop paths across venues
- aggregator call with allowlisted calldata patterns

Route identifier:
- `routeId = keccak256(abi.encode(assetIn, tokenOut, venue, pathHash, paramsHash))`

This allows independent verification that a conversion matched an approved route.

### 4) Distributor

The distributor allocates the converted tokens to holders.

Two reference models are supported:

#### Model A: Dividend Index (Pull)

The contract maintains a global index which increases when rewards are deposited. Each user accrues claimable rewards based on their balance and the index delta since their last interaction.

This model has strong properties:
- no per user loops
- no merkle pipeline required
- constant storage per user

Canonical accounting logic:

```solidity
uint256 public index; // fixed point, e.g. 1e18
mapping(address => uint256) public userIndex;
mapping(address => uint256) public claimable;

function _accrue(address account, uint256 balance) internal {
    uint256 delta = index - userIndex[account];
    if (delta > 0) {
        claimable[account] += (balance * delta) / 1e18;
        userIndex[account] = index;
    }
}

function depositRewards(uint256 amount, uint256 totalEligibleSupply) external {
    require(totalEligibleSupply > 0, "NO_SUPPLY");
    index += (amount * 1e18) / totalEligibleSupply;
    emit RewardsDeposited(amount);
}

function claim(uint256 balance) external {
    _accrue(msg.sender, balance);
    uint256 amt = claimable[msg.sender];
    claimable[msg.sender] = 0;
    // transfer out
    emit Claimed(msg.sender, amt);
}
```

Balance sourcing:
- The distributor can read balances from the token contract if token supports `balanceOf`.
- Eligibility may require a wrapper token or an eligibility module.

#### Model B: Snapshot Merkle (Claim)

An offchain snapshot at block `B` produces a Merkle tree of `(account, amount)` and posts `root` onchain. Users claim with proofs.

Advantages:
- supports complex policies, multiple reward epochs
- bounded onchain storage

Tradeoff:
- requires snapshot tooling and operational discipline

## Eligibility Policy

Eligibility is an explicit rule defining who earns rewards and on what balance.

Common policies:

1. **All holders**
   - eligible supply equals total token supply excluding burn address.

2. **EOA only**
   - contracts excluded to prevent pooling extraction.
   - requires allowlist exceptions for known contracts.

3. **Minimum balance**
   - reduces dust accounts.
   - requires balance gate at claim time.

4. **Exclude LP positions**
   - prevents double counting and reduces MEV extraction.
   - requires detection of LP tokens and known pool addresses.

The policy must be:
- deterministic
- transparently documented
- enforceable onchain, or provably reflected in snapshot generation

## Conversion Controls

Conversions are the highest risk step. The vault should enforce multiple layers of control.

### Slippage Bound

Define `minOut = quoteOut * (1 - maxSlippageBps / 10000)`.

If swap returns less than `minOut`, revert.

### Price Impact Bound

If DEX reports pre trade and post trade prices, compute impact and enforce a max.

### Time Weighted Price Check

If an oracle or TWAP is available:
- compute reference price
- reject trades outside deviation bound

### Route Allowlist

Only allow conversions using approved route ids.

This mitigates:
- malicious route injection
- vault admin compromise escalation scope

## Accounting and Reconciliation

A third party should be able to reconstruct the flywheel from logs.

Minimal reconciliation algorithm:

1. Sum `FeesReceived` by asset and time window.
2. Sum `Converted` by route and compute realized average execution rate.
3. Sum `RewardsDeposited` to the distributor.
4. For Model A, compute expected per holder entitlement using:
   - index deltas
   - balances at accrual points
5. For Model B, verify Merkle root against published snapshot inputs.

If any mismatch occurs:
- investigate missing events
- validate vault custody balances against event totals
- verify token transfers align with events

## Security Considerations

### Reentrancy

All external token transfers should follow checks effects interactions. Claims should be guarded.

### Precision

Use fixed point math with high precision for index accounting. Avoid integer division truncation errors by scaling before dividing.

### Access Control

Parameters that affect funds must be protected:
- route allowlist changes
- max slippage updates
- treasury recipient changes, if any

Recommended:
- multisig admin
- timelock for high impact changes
- emergency pause for conversions and claims

### MEV

Mitigations:
- use private transaction submission for swaps
- split conversions into smaller tranches when liquidity is thin
- use TWAP checks and tight bounds

## Operational Runbook

### Initialization

1. Deploy vault
2. Configure allowlisted routes
3. Deploy distributor
4. Set distributor as recipient of converted token
5. Connect fee sources to forward into vault

### Normal Operation

- Ingress: fee sources forward fees continuously
- Aggregation: vault monitors balances
- Conversion: vault converts on threshold crossing or on schedule
- Distribution: vault deposits into distributor

### Monitoring

Monitor:
- vault balances for each inbound asset
- conversion success rates
- realized execution price vs reference
- distributor reward deposits
- claim volumes and outflow rates

Alert on:
- repeated conversion reverts
- abnormal slippage
- reward deposits not occurring despite fee inflow
- claim failures

## Repository Layout

- `README.md` Main specification and operational overview
- `docs/MECHANICS.md` Protocol level mechanics and distribution models
- `docs/THREAT_MODEL.md` Risk analysis and mitigations
- `2026f.png` Banner image used at the top of the README

## Disclaimer

This repository is documentation and specification. Any onchain deployment must be independently audited and configured with appropriate risk controls.
