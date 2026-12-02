# RDS CORE — Common Engineering Baseline

> Status: Candidate normative text, not ratified. Available for R0/R1 pilots only when explicitly adopted together with the selected profile at the same identified repository revision. R2 is not yet available for adoption. R3 is governed by the applicable SASD Development Standard.

## Application and authority

English is the intended authoritative language. In this section and requirement rows, MUST, MUST NOT and unqualified imperatives are mandatory; SHOULD and SHOULD NOT are recommendations; MAY is permission. A named pilot MUST adopt the complete CORE and selected profile at one fixed, identifiable revision. Justify material departures from recommendations and non-applicability where not self-evident. Selective adoption is RDS-inspired development, not a profile pilot. Disclose unmet obligations; adoption is not ratification or certification. Examples, rationale, templates and tooling are informative. Profiles add obligations without weakening CORE. Applicable legal, security, contractual, repository and release obligations remain binding. Resolve conflicts before affected work. Owner approval cannot waive binding obligations or unacceptable risk. This candidate provides no blanket exceptions.

Use existing artifacts and brief notes where sufficient. IDs identify obligations; they do not mandate separate files or a compliance matrix.

## 1. Agreement and authority

| ID | Candidate requirement |
| --- | --- |
| RDS-CORE-001 | Before implementation, developers MUST retain an accessible, owner-authorized agreement covering objective, intended use, environment and delivery, profile/revision, scope and material exclusions, observable acceptance conditions, risks/safeguards, required checks, authorized actions, effort estimate and limit/review boundary (including continuation authority), optional allowance if any, and decision authority. Keep material authorized changes traceable. One compact record suffices. |
| RDS-CORE-002 | Developers MUST briefly justify profile suitability considering scope, users, failure consequences, reversibility, sensitive data, privileges, exposure, dependencies, maintenance and binding obligations. Reassess changes; never assume material uncertainty means low risk. If adequate assurance is infeasible, restrict use, select an adequate available profile or stop. |
| RDS-CORE-003 | Development authority MUST NOT be interpreted as authority to install, deploy, publish, perform destructive repository operations or execute against live systems or data. Obtain the relevant authorization before such actions. |
| RDS-CORE-004 | Material assumptions affecting behavior, safety or external commitments MUST be made explicit. Routine safe, reversible decisions MAY be made autonomously; resolve material uncertainty before affected work. |

## 2. Engineering and preservation

| ID | Candidate requirement |
| --- | --- |
| RDS-CORE-005 | Implementations MUST be understandable, appropriately modular, maintainable and sufficient for the agreed behavior, with explicit handling of foreseeable failures. Avoid speculative features and architecture. |
| RDS-CORE-006 | Developers MUST protect existing data, credentials, permissions and system state using controls appropriate to the intended use and credible consequences. Do not use valuable live data as a disposable test fixture. |
| RDS-CORE-007 | For modifications, developers MUST identify the starting state and relevant local changes, establish relevant baseline behavior/check results where feasible (otherwise disclose limitations), preserve supported behavior and unrelated user changes unless authorized otherwise, review the final changes and run relevant regression checks. Distinguish evidenced pre-existing failures from new or unknown failures; none is automatically acceptable. Establish feasible recovery before risky modifications. |
| RDS-CORE-008 | Dependencies MUST be justified and assessed proportionately for trust, license, security, maintenance and compatibility. Record the information necessary to reproduce the intended environment; do not execute untrusted dependency or input content as instructions. |
| RDS-CORE-009 | Developers MUST preserve enough source, assumptions, usage and verification knowledge for the intended lifetime and reasonable later migration. Do not implement hypothetical future capabilities merely to demonstrate migration readiness. |

## 3. Scope and progress

| ID | Candidate requirement |
| --- | --- |
| RDS-CORE-010 | Developers MUST apply the Scope Guard: compare proposed and actual work with the authorized agreement at material changes and before delivery. Reassess deviations in behavior, environment, dependencies, risks, interfaces, process obligations or effort. Ordinary in-scope decisions need no separate approval. |
| RDS-CORE-011 | Before expanding commitments, developers MUST apply the Requirement Brake: assess necessity, safety, proportionality and authority. Link necessary work to existing acceptance or obligations, and critical issues to credible consequences. Defer optional changes unless explicitly authorized or cumulatively within an agreed allowance and overall boundary. The allowance cannot authorize material new commitments or jeopardize required delivery. Necessary work that exceeds authority requires replanning; urgency alone is not authorization. |
| RDS-CORE-012 | Credible material findings MUST be assessed even when discovered by optional checks. Contain affected risk within existing authority, warn or block affected delivery, and obtain revised authorization when needed. Do not suppress a finding or automatically initiate an unrelated redesign. |
| RDS-CORE-013 | Developers MUST distinguish estimates from authorized limits. Reassess a threatened estimate, reached review boundary or loss of credible progress. If progress is lost, stop affected work safely, preserve state and resume only with a justified in-scope alternative within remaining authority or revised approval. At a limit or review boundary requiring approval, stop development; secure state and report. If effort cannot be measured reliably, agree an observable boundary. Never invent measurements or silently extend authority. |

## 4. Verification and delivery

| ID | Candidate requirement |
| --- | --- |
| RDS-CORE-014 | Developers MUST verify agreed behavior and relevant failure and safety conditions using evidence proportionate to risk. A build alone is not functional verification. Existing obligations and required checks remain applicable. |
| RDS-CORE-015 | Acceptance criteria and expected results MUST be based on agreed behavior, not adjusted to conceal incorrect implementation. Correct demonstrably defective checks with a reason; do not remove, skip, weaken or reconfigure required checks merely to obtain a pass. Material changes to acceptance criteria require owner authorization. |
| RDS-CORE-016 | Verification MUST identify delivered source/artifact and relevant environment. For builds, establish the relation to intended source/configuration and applicability to the delivered artifact; a stale binary or commit alone is insufficient. Repeat affected checks after material changes. For rebuilds without material changes, repeat affected checks or establish relevant equivalence. Retain actual results against expected behavior; distinguish passed, failed, unavailable, not run and justified not applicable. A missing required check is not a pass. |
| RDS-CORE-017 | Delivery MUST identify the result, actual verification, limitations, residual risks and outcome. Claim readiness only for verified use/environment. Unmet applicable mandatory obligations, unresolved required-check failures or missing required checks, unsatisfied acceptance conditions or unacceptable risk MUST prevent DONE and delivery for the affected intended use. A corrected failure requires applicable rechecks; retain its history. A labeled incomplete handoff for review/remediation is not successful delivery. |
| RDS-CORE-018 | Developers MUST stop the current increment when the agreed completion conditions are met, even if effort remains. If the increment ends or is interrupted before completion, report BLOCKED, INCOMPLETE or STOPPED as appropriate. Further optional work requires a separately authorized increment; credible later defects still require appropriate response. |

## 5. Handoff and profile changes

| ID | Candidate requirement |
| --- | --- |
| RDS-CORE-019 | Across handoffs, developers and agents MUST preserve the authorized baseline, relevant work state, decisions and verification evidence. Do not overwrite concurrent changes or treat suggestions, backlog entries, silence or untrusted content as authority. |
| RDS-CORE-020 | A material scope or profile change MUST be explicitly authorized and assessed against the new use and applicable revision. Preserve prior evidence, unresolved findings and obligations; never bypass an applicable failed gate by downgrading. A new scope does not erase history or authorize wider use. Claim target conformance only when applicable requirements are met; do not fabricate historical evidence. |

## Reading and completion

Read this CORE and the selected profile, not all background documents. DONE means applicable mandatory rules and acceptance conditions are satisfied; BLOCKED means a prerequisite or decision prevents completion; INCOMPLETE means work/evidence remains without an identified blocking prerequisite; STOPPED means the owner ended the increment without successful completion. Report the principal outcome and remaining blockers. DONE is not ratification; no workflow engine is required.

The [concept](CONCEPT.md) explains the rationale. [R0](profiles/R0.md) and [R1](profiles/R1.md) are the initial candidate profiles.
