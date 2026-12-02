# RDS Quick Start

> Informative guide to the candidate standard. Not a ratified standard, an adoption decision or a new source of requirements. For a named RDS pilot, agree the complete CORE and selected profile at the same identified revision before implementation. Selected rules alone are RDS-inspired development.

**Professional in design. As simple as possible in application.**

## 1. Choose the smallest responsible profile

- [R0 — Emergency](profiles/R0.md): one narrow, immediate, bounded task.
- [R1 — Rapid](profiles/R1.md): a small, maintainable, tested tool.
- R2 — Managed: not yet specified; do not claim R2 conformance.
- R3: use the applicable [SASD Development Standard](https://github.com/Robin-Goerlach/SASD-Development-Standard).

Read [CORE.md](CORE.md) and the selected profile. You do not need the full README, manifesto or concept to apply the adopted candidate rules. Briefly assess failure consequences, reversibility, data, privileges, exposure, dependencies and maintenance. Risk and applicable obligations may rule out a lightweight profile regardless of time budget; R1 requires automated checks.

## 2. Agree the increment

Use a short prompt or existing project record:

```text
Objective and observable acceptance:
Profile and adopted revision:
Intended users, environment and delivery:
In scope / excluded:
Risks, safeguards and authorized actions:
Effort estimate / limit or review boundary (who may continue) / optional allowance:
Required checks and completion:
Owner / decision authority:
```

For R0, combine these details into a few lines. For existing software, identify the starting state and preserve working behavior and user changes.

## 3. Implement and protect the scope

Work autonomously within the agreement. For a material new proposal, ask whether it is necessary, safe and proportionate, and authorized. Optional work is deferred by default. Contain credible risks within existing authority. If effort or progress no longer supports completion, preserve state and reassess rather than repeatedly retrying.

Development permission is not installation, production execution or publication permission.

## 4. Verify and stop

Check the actual delivered source or built artifact in its relevant environment against acceptance conditions, relevant regression, failure and safety behavior. A stale build is not evidence. Never adjust tests just to conceal incorrect results. Report actual results, missing checks, limitations and the delivered state. Failed or missing required checks and other unmet mandatory obligations block DONE. A short existing test record or handoff may suffice; no separate compliance matrix is required.

When done, stop even if effort remains. Otherwise report BLOCKED, INCOMPLETE or STOPPED as appropriate. Further optional ideas belong in a separate authorized increment.

**Minimum necessary process. Appropriate engineering quality.**

For rationale and open decisions, see [CONCEPT.md](CONCEPT.md) and [BACKLOG.md](BACKLOG.md).
