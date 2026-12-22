# LIMENIA Contracts — live mainnet rails + guard spec

## Live mainnet rails (Robinhood Chain, chain 4663)

LIMENIA runs on shared studio rails that are already deployed and funded on
mainnet. No new deployment, no new funding: the same contracts serve every
project in the studio.

| Rail | Address | Role |
| --- | --- | --- |
| SliceClaim | `0xbdfda35a9ad5d5187aa42ac162faa332f390fe39` | Epoch slice claims for challengers and registry contributors. Pool funded with 0.0117 ETH, zero admin withdrawal. |
| AnswerEscrow | `0xca2402fc4c50b1617d8d70c2cc495945ea5e2723` | Escrow for break-the-gate bounties and sealed-answer receipts. |

Verify both yourself on the Robinhood Chain explorer by address. Live pool
balance and block are read from RPC by the site (`/api/mainnet/rails`) and
shown on the Contracts page; nothing here promises a payout beyond the live
pool balance. Label: **LIVE MAINNET** for these two rails only.

## On-chain guard — specification

The policy guard that sits next to the owner's wallet is specified, not yet
deployed. It contains no Solidity in this repository yet and claims no audit.

LIMENIA is an intent gate for Robinhood Chain. One gate asks two questions:
what can this contract do, and what may this agent do? The guard checks an
intent against the owner's policy and returns `Pass`, `Hold`, or `Stop` —
the worst result across checks. Deny by default, per-payment limit plus a
rolling daily cap, allowlisted recipients, no unlimited approve, new-address
delay, owner-only policy changes visible before they take effect.

## Labels, never blurred

| Label | Meaning |
| --- | --- |
| `LIVE MAINNET` | Deployed rail above, verifiable on-chain today. |
| `LIVE RPC` | Read-only check against live chain state (bytecode, selectors, supply). |
| `SIM-TESTED` | Rule held in simulated runs. Evidence, not proof. |
| `SOLVER-PROVEN` | Only when a solver output exists for that exact bytecode. None claimed. |

## What this repository will not do

- It will not hold funds beyond the escrow rail above; it is a checkpoint, not a vault.
- It will not claim an audit that did not happen.
- It will not promise a sale, a reward, or a payout beyond the live pool.

## Official token — anti-clone

The only official LIMENIA token is **$LIMENIA** on Robinhood Chain (chain 4663):

`0x0e827a780ccbd618e220b2b0b4471cbc99c93649`

- Website: https://limenia.xyz
- X: https://x.com/limeniahq
- GitHub: https://github.com/limenialabs

Any other contract address using the LIMENIA name or ticker is not the official token. Always verify the address above character by character before buying or signing. This address is also published on the official website config at https://limenia.xyz/api/config.
