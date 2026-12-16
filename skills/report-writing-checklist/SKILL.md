---
name: report-writing-checklist
description: "Write a detailed, paste-ready vulnerability report."
---

# Report Writing Checklist

Write a detailed, paste-ready vulnerability report.


## Workflow

1. Specific title, summary, severity with justification, reproduction steps, proof of concept, impact, recommendation, environment.
2. Quote exact approval-screen or response text from the latest run.
3. State caveats in the body: synthetic funds, one click required, prior connection.
4. Re-run the proof fresh and diff the draft against new evidence before sending.

## Falsifiers

- If draft and latest evidence disagree, the draft is wrong.
- Mark every unconfirmed item as unconfirmed.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
