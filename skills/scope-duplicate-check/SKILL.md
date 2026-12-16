---
name: scope-duplicate-check
description: "Check scope and duplicates before investing in an audit."
---

# Scope Duplicate Check

Check scope and duplicates before investing in an audit.


## Workflow

1. Record in-scope repos/assets and the exact scope sentence for the component.
2. Search public reports, issues, audits, and fix commits by root cause and synonyms.
3. Match the candidate against every exclusion clause.
4. One report per root cause; chained bugs cross-reference each other.

## Falsifiers

- A component not named in scope is a dispute risk, not a detail.
- Same root cause with a different symptom is still a duplicate.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
