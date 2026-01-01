# Mechanics Specification

This document describes the flywheel at a protocol level. It is intended to be implementation-agnostic.

## Summary

The system collects protocol fees from defined sources, aggregates them into a routing vault, converts them into the target token using deterministic swap routes, and distributes the acquired tokens to holders according to a verifiable accounting rule.

## Terms

- **Fee Source**: Any contract or service that forwards fees to the system.
- **Router Vault**: Custody address that receives fees and triggers conversion and distribution.
- **Conversion**: Swap from fee asset(s) to the target token.
- **Distribution**: Allocation of converted tokens to eligible holders.

## Invariants

- Fees must be routed to the vault before conversion.
- Conversion must not reduce total value by more than configured slippage bounds.
- Distribution must be auditable using onchain events and deterministic snapshots.

## Distribution Models

### Model A: Dividend Index (Pull)

Holders claim rewards. The contract keeps a global index that increases whenever new rewards are deposited.

State:
- `index` (uint256)
- `userIndex[address]` (uint256)
- `claimable[address]` (uint256)

Update:
- When rewards `R` are deposited, `index += R / totalEligibleSupply`.

Claim:
- `claimable += balance * (index - userIndex)`
- set `userIndex = index`
- transfer `claimable`, set to 0

### Model B: Snapshot Merkle (Push via Claim)

A snapshot of balances at block `B` is taken, then a Merkle root is posted. Users claim with proofs.

Pros:
- Cheap distribution storage
- Supports complex eligibility filters

Cons:
- Requires offchain snapshot pipeline

## Events

- `FeesReceived(asset, amount, source)`
- `Converted(assetIn, amountIn, tokenOut, amountOut, routeId)`
- `RewardsDeposited(amount)`
- `Claimed(account, amount)`
