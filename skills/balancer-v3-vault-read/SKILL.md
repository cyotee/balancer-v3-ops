---
name: balancer-v3-vault-read
description: >
  Read Balancer V3 pool/vault state with cast for agent inspection before swaps or joins.
---


# Balancer V3 vault read (cast)

## Goal
Inspect pool-related state needed before a swap/liquidity action.

## Inspect
```bash
cast call $POOL "totalSupply()(uint256)" --rpc-url $ETH_RPC_URL
cast call $POOL "balanceOf(address)(uint256)" $USER --rpc-url $ETH_RPC_URL
cast call $POOL "symbol()(string)" --rpc-url $ETH_RPC_URL
```

Use official Vault query ABIs when available; do not invent function names.

## Verify
Re-read after any write; compare BPT and underlying balances.
