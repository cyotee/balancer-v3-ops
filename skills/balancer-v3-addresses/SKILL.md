---
name: balancer-v3-addresses
description: >
  Resolve Balancer V3 Vault and Router addresses for a chain. Fail closed if unknown.
---


# Balancer V3 addresses

## Goal
Load Vault/Router addresses for the active chain.

## Tables

| Network | Chain ID | Component | Address | Notes |
|---------|----------|-----------|---------|-------|
| Base Sepolia (IndexedEx public) | 84532 | Balancer V3 Router (deployment) | `0xbd4855c98fb0B2BBcE2D5421fefbDD18C37A1cf2` | From IndexedEx public_sepolia/base; re-verify codesize |
| Base Sepolia (IndexedEx) | 84532 | Balancer V3 Standard Exchange Router | `0x0FEF2ebbD2Dd7B677F750740BA12623D4cC77344` | IndexedEx SE router |
| Ethereum / Base mainnet | 1 / 8453 | Vault / Router | *official Balancer deployments only* | Do not invent; look up official docs |

## Fail closed
If not listed and not in project deployment JSON, refuse.

## Verify
```bash
cast codesize $ROUTER --rpc-url $ETH_RPC_URL
```
