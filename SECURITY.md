# Security Policy

## Scope and status

LIMENIA Contracts documents the shared live mainnet rails and the policy
guard specification.

- Live rails on Robinhood Chain (chain 4663), label **LIVE MAINNET**:
  SliceClaim `0xbdfda35a9ad5d5187aa42ac162faa332f390fe39` and
  AnswerEscrow `0xca2402fc4c50b1617d8d70c2cc495945ea5e2723`.
  Verify both addresses character for character before trusting any claim
  about them; an address that differs in any character is not these rails.
- The policy guard itself is specification only: not deployed and not audited.
- No audit is claimed for anything in this repository.

## Reporting a vulnerability

Do not open a public issue. Use this repository's private vulnerability
reporting (Security, then Report a vulnerability). Include the affected
section, file or address, the scenario you have in mind, and the impact you
expect.

## What to expect

This is an owner-run project. Replies come on a best-effort basis. No bounty
or payment is promised for reports. Nothing in this repository is a warranty.

## Out of scope

- Any contract, address or deployment other than the two rails named above.
- Claims that a rule is broken without naming the rule and the input that breaks it.
- Reports that rely on funds being sent to an address mentioned anywhere outside this repository.

## Safe harbour

Good-faith review of this specification and of this repository's own code is
welcome. Do not test systems you do not own or have permission to test, and
do not send funds to probe the rails.
