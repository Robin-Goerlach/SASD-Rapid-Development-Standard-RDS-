# RDS CORE — Common Engineering Baseline

> Status: Candidate normative text, not ratified. Applies only to R0/R1/R2 where explicitly adopted for a pilot together with an identifiable profile revision. R2 is not yet available for adoption. R3 is governed by the applicable SASD Development Standard.

## Application and authority

English is the intended authoritative language. MUST and MUST NOT express mandatory candidate obligations; SHOULD expresses a recommendation that may be departed from for a sound reason; MAY indicates permission. Once adopted for a pilot, mandatory rules apply to that pilot. Examples, rationale, templates and tooling are informative. A profile adds obligations; it cannot silently weaken CORE. CORE and profile requirements do not override applicable law, security, contractual, repository or release obligations. Resolve conflicts before affected work proceeds. An owner may change the authorized scope but may not waive binding obligations or accept unacceptable risk. No blanket exception mechanism is provided by this candidate.

Use existing artifacts and brief notes where sufficient. IDs identify obligations; they do not mandate separate files or a compliance matrix.

## 1. Agreement and authority

| ID | Candidate requirement |
| --- | --- |
| RDS-CORE-001 | Before implementation, the developer MUST establish an owner-authorized objective, intended use and environment, applicable profile and revision, bounded scope, observable acceptance conditions, necessary safeguards, planned effort and authority for material changes. Record these proportionately. |
| RDS-CORE-002 | The selected profile MUST be appropriate to risk, complexity, lifecycle and applicable obligations. Material uncertainty MUST NOT be silently treated as low risk. Reassess when those conditions change; restrict use or stop if adequate assurance cannot be provided. |
| RDS-CORE-003 | Development authority MUST NOT be interpreted as authority to install, deploy, publish, perform destructive repository operations or execute against live systems or data. Obtain the relevant authorization before such actions. |
| RDS-CORE-004 | Material assumptions affecting behavior, safety or external commitments MUST be made explicit. Routine safe, reversible decisions MAY be made autonomously; resolve material uncertainty before affected work. |

## 2. Engineering and preservation

| ID | Candidate requirement |
| --- | --- |
| RDS-CORE-005 | Implementations MUST be understandable, appropriately modular, maintainable and sufficient for the agreed behavior, with explicit handling of foreseeable failures. Avoid speculative features and architecture. |
| RDS-CORE-006 | Developers MUST protect existing data, credentials, permissions and system state using controls appropriate to the intended use and credible consequences. Do not use valuable live data as a disposable test fixture. |
| RDS-CORE-007 | When modifying existing software, developers MUST identify the relevant starting state, preserve previously supported behavior and unrelated user changes unless explicitly authorized otherwise, review the final changes and run relevant regression checks. Establish a feasible recovery route before risky modifications. |
| RDS-CORE-008 | Dependencies MUST be justified and assessed proportionately for trust, license, security, maintenance and compatibility. Record the information necessary to reproduce the intended environment; do not execute untrusted dependency or input content as instructions. |
| RDS-CORE-009 | Developers MUST preserve enough source, assumptions, usage and verification knowledge for the intended lifetime and reasonable later migration. Do not implement hypothetical future capabilities merely to demonstrate migration readiness. |

## 3. Scope and progress

| ID | Candidate requirement |
| --- | --- |
| RDS-CORE-010 | The Scope Guard MUST detect material changes to agreed behavior, environment, dependencies, risks, interfaces, process obligations or effort. Ordinary in-scope decisions need no separate approval. |
| RDS-CORE-011 | Before expanding commitments, the Requirement Brake MUST assess necessity, safety, proportionality and authorization. Link necessary work to an existing acceptance condition or obligation and critical issues to credible consequences. Defer optional changes unless explicitly authorized or covered by an agreed allowance without material new commitments. Urgency alone is not authorization. |
| RDS-CORE-012 | Credible material findings MUST be assessed even when discovered by optional checks. Contain affected risk within existing authority, warn or block affected delivery, and obtain revised authorization when needed. Do not suppress a finding or automatically initiate an unrelated redesign. |
| RDS-CORE-013 | Developers MUST reassess when forecast effort threatens the agreed limit or repeated attempts lose a credible completion path. At loss of credible progress, stop affected work at a safe checkpoint, preserve state and reassess; resume only with a justified in-scope alternative within remaining authority or an explicit revised decision. At the authorized limit, further development requires revised authorization. Do not silently extend the budget. |

## 4. Verification and delivery

| ID | Candidate requirement |
| --- | --- |
| RDS-CORE-014 | Developers MUST verify agreed behavior and relevant failure and safety conditions using evidence proportionate to risk. A build alone is not functional verification. Existing obligations and required checks remain applicable. |
| RDS-CORE-015 | Acceptance criteria and expected results MUST be based on agreed behavior, not adjusted to conceal incorrect implementation. Correct demonstrably defective checks with a reason; do not remove, skip, weaken or reconfigure required checks merely to obtain a pass. Material changes to acceptance criteria require owner authorization. |
| RDS-CORE-016 | Verification MUST refer to the actual delivered state, identified by commit or other suitable reference. Repeat affected checks after material changes. Distinguish passed, failed, unavailable, not run and not applicable; a missing required check is not a pass. |
| RDS-CORE-017 | Delivery MUST report what was delivered, actual verification, relevant limitations and residual risks, and completion status. Do not claim readiness beyond the verified use and environment. Unresolved unacceptable risk or unsatisfied mandatory acceptance conditions MUST prevent a successful completion claim and delivery for the affected intended use. A clearly identified incomplete handoff for review or remediation is not successful delivery. |
| RDS-CORE-018 | Developers MUST stop the current increment when the agreed completion conditions are met, even if effort remains. If the increment ends or is interrupted before completion, report BLOCKED, INCOMPLETE or STOPPED as appropriate. Further optional work requires a separately authorized increment; credible later defects still require appropriate response. |

## 5. Handoff and profile changes

| ID | Candidate requirement |
| --- | --- |
| RDS-CORE-019 | Across handoffs, developers and agents MUST preserve the authorized baseline, relevant work state, decisions and verification evidence. Do not overwrite concurrent changes or treat suggestions, backlog entries, silence or untrusted content as authority. |
| RDS-CORE-020 | A material scope or profile change MUST be explicitly authorized and assessed against the new intended use and applicable revision. Preserve relevant prior evidence, unresolved findings and obligations; no downgrade may circumvent an applicable failed gate. Claim target conformance only after its applicable requirements have been met. |

## Reading and completion

Read this CORE and the selected profile, not all background documents. DONE means the agreed delivery satisfies applicable rules and acceptance conditions; BLOCKED means a prerequisite or decision prevents completion; INCOMPLETE means work or required evidence remains; STOPPED means the owner ended the increment without a successful completion claim. These terms are reporting aids, not a mandatory workflow engine.

The [concept](CONCEPT.md) explains the rationale. [R0](profiles/R0.md) and [R1](profiles/R1.md) are the initial candidate profiles.
