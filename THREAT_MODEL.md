# Threat Model

## Goals
- Prevent theft of fee assets and converted tokens.
- Prevent reward accounting manipulation.
- Minimize MEV and swap manipulation.
- Ensure liveness: conversions and claims remain possible.

## Assumptions
- Chain finality and consensus properties hold.
- Token contracts behave according to their interfaces.
- Oracles, if used, can fail and must be treated as advisory.

## Primary Risks
1. Swap route manipulation and MEV
2. Malicious fee source spoofing
3. Reward index rounding and precision errors
4. Reentrancy on claim paths
5. Admin key compromise

## Mitigations
- Use TWAP or bounded price impact checks
- Route allowlists and deterministic route ids
- Fixed point math with high precision and safe casting
- Reentrancy guards and checks-effects-interactions
- Multisig admin, timelocks for parameter changes
