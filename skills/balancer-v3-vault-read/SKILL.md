---
name: balancer-v3-vault-read
description: >
  Read Balancer V3 pool/token state with cast before swaps or joins. Address
  tables from balancer-v3-addresses or IndexedEx deployment artifacts.
---

# Balancer V3 vault / pool read (cast)

## Goal

Inspect pool-related state needed before a swap or liquidity action.

## Address sources

- Pool / BPT token: from pool list or IndexedEx vault config
- Base Sepolia sample router (not vault): see `indexedex-networks-addresses`

```bash
export POOL=0x...   # BPT / pool contract — from registry, never invent
export USER=0x...
```

## Inspect

```bash
cast call $POOL "totalSupply()(uint256)" --rpc-url $ETH_RPC_URL
cast call $POOL "balanceOf(address)(uint256)" $USER --rpc-url $ETH_RPC_URL
cast call $POOL "symbol()(string)" --rpc-url $ETH_RPC_URL
cast call $POOL "decimals()(uint8)" --rpc-url $ETH_RPC_URL
cast call $POOL "name()(string)" --rpc-url $ETH_RPC_URL
```

For Vault-centric queries, use the official Vault ABI from Balancer deployments (function names differ by V3 release). Example pattern:

```bash
# Only if VAULT address is from a trusted address table
cast call $VAULT "getPoolTokenInfo(address)(...)" $POOL --rpc-url $ETH_RPC_URL
```

If the selector is unknown, fetch ABI from the block explorer for that deployment — do not invent.

## Dry-run

Reads only; no state change.

## Verify

After any write (swap/join/exit), re-run inspect calls and compare BPT + underlying balances.

## Related

- `balancer-v3-router-swap`, `balancer-v3-add-remove-liquidity`, `balancer-v3-addresses`
