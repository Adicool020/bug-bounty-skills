---
name: live-proof-gates
description: "Seven falsification gates a finding must pass before it is scored or submitted."
---

# Live Proof Gates

Seven falsification gates a finding must pass before it is scored or submitted.


## Workflow

1. Reproduce deterministically with a passing control case.
2. Trace reachability from an unprivileged attacker.
3. Quantify impact in numbers and compute net gain in the real formulas.
4. Check documented intent, known issues, and duplicate history by root cause.
5. Trace scanner hits manually to the user-facing effect.
6. Verify chain-specific semantics against the live chain, never a mock alone.

## Falsifiers

- Fail any gate: reject or downgrade, whatever the headline severity.
- Uncheckable gate means unverified; cap severity and write the live recipe.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
