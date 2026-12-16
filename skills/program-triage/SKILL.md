---
name: program-triage
description: "Triage a bug bounty program before auditing: scope, fees, payout quality, gates."
---

# Program Triage

Triage a bug bounty program before auditing: scope, fees, payout quality, gates.


## Workflow

1. Read the official program page verbatim: scope, exclusions, reward table, total paid, submission count.
2. Check hidden gates in the logged-in dashboard: submit fee, credits, deposit, KYC at submit, reputation points.
3. Verify live funds or reachable surface before deep audit; a dead protocol pays nothing.
4. Classify HUNT / RESERVE / SKIP with the exact blocker named.

## Falsifiers

- Aggregator scope is not proof; verify on the official page.
- A discretionary reward with no floor can be zero; price that in.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
