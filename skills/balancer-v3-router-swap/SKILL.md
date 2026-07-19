---
name: balancer-v3-router-swap
description: >
  Execute or prepare Balancer V3 router single-token swaps with cast, including approve path and confirmation.
---


# Balancer V3 router swap (cast)

## Goal
Swap via the user-facing Balancer V3 Router (exact-in style).

## Prerequisites
Router + token addresses; approval-ops or permit2-ops; user confirmation.

## Safety
Set minAmountOut / limits; confirm chain id; prefer fork first.

## Inspect / dry-run
```bash
cast call $TOKEN_IN "balanceOf(address)(uint256)" $USER --rpc-url $ETH_RPC_URL
cast call $TOKEN_OUT "balanceOf(address)(uint256)" $USER --rpc-url $ETH_RPC_URL
```

## Execute sequence
1. Approve TOKEN_IN -> Router (or Permit2 path)
2. cast send Router swap with deployment ABI + deadline + minOut
3. Verify balances

```bash
cast send $TOKEN_IN "approve(address,uint256)" $ROUTER $AMOUNT \
  --rpc-url $ETH_RPC_URL --private-key $PRIVATE_KEY
```

For IndexedEx-managed pools, prefer `indexedex-ops` Balancer SE router skill with exact signatures.

## Common failures
- Missing approval
- Slippage / minAmountOut
- Wrong pool/token order
