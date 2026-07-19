---
name: balancer-v3-add-remove-liquidity
description: >
  High-level cast sequence for Balancer V3 proportional join/exit via Router with safety checks.
---


# Balancer V3 add/remove liquidity (cast)

## Goal
Join or exit a Balancer V3 pool proportionally via Router.

## Safety
Confirm pool tokens, amounts, and minBptOut / minAmountsOut. User OK required.

## Sequence
1. Inspect pool BPT + underlying balances
2. Approve each underlying token to Router (or Permit2)
3. Call Router join/exit with ABI from deployment docs
4. Verify BPT and token balances
