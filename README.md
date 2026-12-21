# LIMENIA Contracts — on-chain guard spec

**Status: PLANNED. Specification only.**

This repository describes the on-chain guard that LIMENIA intends to build once its specification has been reviewed. It contains no Solidity, no bytecode, no deployment scripts, and no addresses.

- No contract is written yet.
- No contract is deployed on any network, mainnet or testnet.
- No contract is audited.
- There are no deployed addresses to share, and none should be expected from this repository.

## What the guard is meant to be

LIMENIA is an intent gate for Robinhood Chain. One gate asks two questions: what can this contract do, and what may this agent do? The on-chain guard is the planned part that lives next to the owner's wallet and holds the owner's policy.

The intended shape is a policy contract, owned by the owner, that an agent can ask to execute an intent. The agent never holds the owner's key. The guard checks the intent against the owner's policy and lets it pass, holds it for the owner, or stops it. Nothing crosses unless the verdict allows it.

## Intended behaviour

| Area | Intent |
| --- | --- |
| Ownership | The policy belongs to an owner. The agent holds a limited key, never the wallet key. |
| Verdicts | `Pass`, `Hold`, `Stop`. The verdict is the worst result across checks: Stop over Hold over Pass. |
| One rule, one verdict | Each rule returns its own result and names itself. The decisive rule is emitted with every verdict. |
| Deny by default | A payment that matches no allow rule does not pass. |
| Limits | Per-payment limit and a rolling daily cap. |
| Allowlist | Recipients and contracts the owner has already accepted. |
| No unlimited approve | The policy refuses unlimited approval unless the owner explicitly allows it. |
| New-address delay | An address new to the agent waits for a delay or for the owner. |
| Hold | The intent waits until the owner approves or declines. Nothing moves in the meantime. |
| Policy changes | Owner only. Changes are visible before they take effect. |

## Labels

A verdict is never separated from what was actually checked.

| Label | Meaning | Today |
| --- | --- | --- |
| `PLANNED` | The rule is specified but not running against a deployment. | Every rule. |
| `SIM-TESTED` | The rule held in simulated runs. Evidence, not proof. | None on-chain. |
| `SOLVER-PROVEN` | A solver proved the property for this specific bytecode. | None. No solver has run. |

`SIM-TESTED` will not be shown as proof, and `SOLVER-PROVEN` will not be used until a solver output exists for the deployed bytecode it describes.

## What will exist here later

When the guard leaves PLANNED, this repository is intended to hold the specification revisions, the source code, the test suite and the label evidence for each deployment. Until then, this README is the specification draft.

## What this repository will not do

- It will not hold funds. It is a checkpoint next to the owner's wallet, not a vault.
- It will not claim an audit that did not happen.
- It will not describe a rule as proven when it was only simulated or only planned.
- It will not promise a token, a sale, a reward, or a payout.
- It will not depend on a token balance. A token never changes a verdict.

## Honest status

| Surface | Status | What is real today |
| --- | --- | --- |
| Specification | Draft, in review | This document. |
| Source code | Planned | None. |
| Testnet deployment | Planned | None. |
| Mainnet deployment | Planned | None. |
| Audit | Planned | None. No audit has started. |
| Token | None | No token exists. |

## Security

See [SECURITY.md](SECURITY.md). Do not send funds or approvals based on this repository.

## License

MIT — see [LICENSE](LICENSE).
