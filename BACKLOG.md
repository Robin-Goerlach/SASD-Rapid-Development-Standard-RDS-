# RDS Backlog

This is a compact planning aid, not a schedule, normative specification or implementation authorization. Items are deliberately not assigned dates or estimates before a concrete increment is agreed.

## Initial candidate

| Item | Status | Completion condition |
| --- | --- | --- |
| Common baseline | Candidate consolidated; independent review and pilot validation pending | CORE contains clear shared safeguards and no unnecessary process obligations. |
| R0 and R1 | Candidate consolidated; independent review and pilot validation pending | Separate compact candidate profiles agree with CORE and can be used without reading the full concept. |
| Entry path | Aligned with clarified candidate; independent review pending | Quick Start explains selection, contract, brake, checks and completion without adding requirements. |
| Independent review | [Task prepared](REVIEW-PROMPT.md); execution pending | A reviewer who did not author the draft evaluates consistency, ambiguity and realistic failure cases. |
| Controlled pilots | P0/P1/P2 author experiments completed; [results](PILOT-RESULTS.md) consolidated; formal activation and independent validation outstanding | R0 and R1 tasks and a maintenance scenario produce actual evidence of usability and verification; effort evidence where feasible. |

## Candidate review — clarified, not ratified

The author review clarified stop/handoff/regression wording and the five open design questions in the candidate: complete revision-specific adoption, compact contract contents, source/artifact and baseline verification, risk-based eligibility and mandatory R1 automation, and the distinction between estimated effort and authorized limits/review boundaries. See CORE-001/002/007/013/016 and R0/R1 for the applicable candidate wording. No blanket exception mechanism was introduced.

Author consolidation mapped all 36 requirement IDs to illustrative evidence in CONCEPT, removed repetitive wording and clarified that all applicable mandatory obligations must be met for DONE. No new required project artifact or requirement ID was added. Eight bounded author walkthroughs are recorded in CONCEPT section 13.1. CORE-010/011/017 were clarified for final scope comparison, optional allowance and unresolved versus corrected failures. Independent review remains outstanding. The three author experiments provide actual technical evidence, but do not establish formal pilot conformance or measured effort savings. See [PILOT-RESULTS.md](PILOT-RESULTS.md) for the activation gap, untested mechanisms and next decision boundary. Confirm adequate evidence and proportionality before ratification.

## Provisional 1.0 scope freeze — 2 December 2026

The owner agreed to limit first-release preparation to CORE, R0 and R1. The existing Quick Start, migration bridge and other informative material support that scope; the governance proposal remains subject to approval. R2, generators, automated validators and qualification infrastructure are deferred beyond the initial release unless a separately authorized scope decision is justified by concrete evidence.

This is a planning boundary, not ratification, a release authorization, license confirmation or a commitment to publish on a particular date. Necessary review corrections and validation within the scope remain possible; changes to normative obligations require owner authorization. The final release decision still depends on adequate evidence and resolution of applicable blockers. No fixed requirement count is a substitute for correctness.

## Open decisions before stable release

- Review [GOVERNANCE.md](GOVERNANCE.md); decide the exact ratified release scope, normative revision, language and versioning policy. Confirm the existing MIT LICENSE, copyright wording and intended coverage; the observed file has not been changed.
- Refine candidate eligibility, evidence and exception rules from pilot findings.
- R2 is deferred from the provisional first-release scope. Later evaluate whether it adds demonstrable value beyond repeated R1 increments and the applicable SDS entry path; see CONCEPT 13.3. No R2 support before specification and validation.
- [Migration bridge](MIGRATION.md) drafted against an identified SDS reference revision. Resolve shared applicability governance, select the actual target revision per migration, and validate evidence reuse in an authorized migration. R3 is not a single SDS quality level; complete equivalence remains out of scope.
- Evaluate the optional change allowance and effort checkpoint; no mandatory percentages without justification.
- Decide whether release notes alone suffice or a separate changelog is needed as release work begins.

## Deferred

- Project initializer and generated project instructions.
- Automated profile selection, requirement tracking, validators and mandatory metrics.
- Comprehensive template or prompt libraries.
- RDS qualification infrastructure or formal audit system.
- Repository merger with the SASD Development Standard.
- Full R2 specification before useful R0/R1 experience.

Record pilot findings and necessary corrections here or in existing issues. Do not convert a deferred idea into work without owner authorization. Remove or close items when their outcomes are demonstrably achieved.
