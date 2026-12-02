# RDS Backlog

This is a compact planning aid, not a schedule, normative specification or implementation authorization. Items are deliberately not assigned dates or estimates before a concrete increment is agreed.

## Initial candidate

| Item | Status | Completion condition |
| --- | --- | --- |
| Common baseline | Initial author review; policy decisions and independent review pending | CORE contains clear shared safeguards and no unnecessary process obligations. |
| R0 and R1 | Initial author review; policy decisions and independent review pending | Separate compact candidate profiles agree with CORE and can be used without reading the full concept. |
| Entry path | Draft checked against candidate rules; further review pending | Quick Start explains selection, contract, brake, checks and completion without adding requirements. |
| Independent review | Open | A reviewer who did not author the draft evaluates consistency, ambiguity and realistic failure cases. |
| Controlled pilots | Open | R0 and R1 tasks and a maintenance scenario produce actual evidence of usability, verification and effort. |

## Candidate review — decisions to resolve before pilot adoption

The initial author review clarified existing stop, handoff and regression wording and removed an R0 ambiguity. The following are design questions, not approved requirements:

- Adoption integrity: distinguish adoption of the complete applicable CORE/profile pair at one revision from a custom experiment using selected rules; decide the terminology for conformance and exceptions.
- Contract completeness: decide how explicitly CORE must retain exclusions, required checks and authorized action boundaries, including for R0. Keep one compact record, not another template hierarchy.
- Verification evidence: clarify sufficient starting-state evidence for modifications, treatment of pre-existing failures, and how to identify the tested executable or source and its relevant environment.
- Eligibility: determine whether a short risk screen and a clear response when essential automation is infeasible are sufficient for R0/R1. Do not invent a numeric risk score or silently waive R1 automated checks.
- Effort: distinguish a planning estimate from an authorized limit in the contract and pilot handoff; avoid requiring unavailable time measurements.

Independent review and actual pilot evidence are still outstanding.

## Open decisions before stable release

- Decide the exact ratified release scope, normative revision, language policy and license. No license is assumed merely because this repository is public.
- Refine candidate eligibility, evidence and exception rules from pilot findings.
- Decide whether R2 is needed in the first stable release; do not claim R2 support before specification and validation.
- Establish the applicable SDS revision and targeted migration mapping. R3 is not a single SDS quality level; a complete equivalence claim is out of scope.
- Evaluate the optional change allowance and effort checkpoint; no mandatory percentages without justification.
- Decide whether a separate migration guide or changelog is needed as release work begins.

## Deferred

- Project initializer and generated project instructions.
- Automated profile selection, requirement tracking, validators and mandatory metrics.
- Comprehensive template or prompt libraries.
- RDS qualification infrastructure or formal audit system.
- Repository merger with the SASD Development Standard.
- Full R2 specification before useful R0/R1 experience.

Record pilot findings and necessary corrections here or in existing issues. Do not convert a deferred idea into work without owner authorization. Remove or close items when their outcomes are demonstrably achieved.
