# SASD Rapid Development Standard — Concept

> Status: Working design, December 2026. This is a non-normative design document for discussion and controlled pilot use. No statement in this document establishes conformance to a ratified RDS profile or replaces an applicable SASD Development Standard obligation.

## 1. Purpose and document boundaries

The Rapid Development Standard (RDS) fills the gap between unstructured ad hoc programming and comprehensive software product engineering. Its objective is to shorten the time to a useful, safe, working solution by reducing unnecessary process and preventing uncontrolled commitments, not by accepting careless engineering.

**RDS shall be as professional in its design as the SASD Development Standard, while remaining as simple as possible in its application.**

The central design question is: **What is the smallest responsible development process that can deliver the agreed result?**

This document explains the mechanisms, their interactions, trade-offs and unresolved design questions. [README.md](README.md) introduces the project; [MANIFESTO.md](MANIFESTO.md) states enduring values. Neither the README nor this concept should become a competing normative specification. Once profile specifications are ratified, those specifications and their applicable common rules will define RDS conformance. The concept can then be baselined as rationale rather than maintained as a second standard.

The planned specification consists of a shared CORE and separate R0, R1 and R2 profile documents. English is the proposed authoritative RDS language; stable requirement identifiers support precise communication, not a mandatory traceability matrix. A named pilot explicitly adopts the complete CORE and selected profile at the same identifiable revision. Partial adoption is RDS-inspired development; it does not establish profile compliance. A project does not automatically adopt later changes to RDS. The Development Contract identifies the adopted revision, and unmet mandatory obligations remain visible. Pilot adoption is not ratification. Existing legal, security, contractual, repository and release obligations remain applicable. Conflicts with binding obligations must be resolved rather than silently interpreted away.

### Decision status

- **FOUNDATION:** Direction explicitly supported by the project discussions, not yet a ratified requirement.
- **PROPOSED:** Candidate mechanism or interpretation requiring owner review and validation.
- **EXPERIMENTAL:** Optional pilot hypothesis, not a default obligation.
- **OPEN:** A decision remains unresolved.
- **DEFERRED:** Outside the current concept increment.

These labels do not imply formal approval, certification or a need for a separate decision database.

## 2. Problem and design constraints

A small task may expand through additional features, support environments, architectural ambitions, tests, documentation and formal release evidence. Each addition can be reasonable in isolation while the aggregate defeats the original purpose. AI-assisted development amplifies this effect because proposals and artifacts are easy to generate but their downstream costs are not eliminated.

The standard must address both under-engineering and over-engineering. It must not mistake a small codebase for a low-risk system, a quick implementation for a safe release, or extensive documentation for good engineering.

Design constraints:

- The process must remain proportional to the agreed objective and actual risk.
- No fixed test count, timebox or documentation limit may override a necessary safeguard.
- A project may remain small indefinitely; promotion is an option, not an expectation.
- Reusability must not require speculative generalization.
- New mechanisms must justify their immediate utility, including mechanisms proposed for RDS itself.
- Human and AI developers must be able to apply the model without maintaining a large parallel administrative system.

The originating practical experience is summarized in the README. This concept deliberately avoids project-specific requirements, private implementation details and conclusions about the merits of any ongoing development.

## 3. Development model and profile selection

**FOUNDATION:** R0 through R3 form one conceptual family of development profiles. They are not four grades of developer competence or code quality.

| Profile | Primary intent | Typical evidence | Planning reference |
| --- | --- | --- | --- |
| R0 — Emergency | Resolve a narrow, bounded problem | A short task statement, a practical verification and essential usage/safety notes | 15–60 minutes |
| R1 — Rapid | Deliver a small, maintainable tool | Compact contract, core automated tests, reproducible execution and concise usage instructions | 1–4 hours |
| R2 — Managed | Sustain a more substantial tool or application | Structured requirements, broader verification and explicit maintenance commitments | 1–5 working days as initial horizon |
| R3 — Standard | Comprehensive product engineering | Evidence required by the applicable SASD Development Standard | Project-specific |

The planning references are **EXPERIMENTAL**, not selection thresholds. R2's precise obligations are **OPEN**. R3 is governed by the existing standard, not redefined here. Its own quality levels (Minimum, Recommended, Production), structural size, technology profiles and risk dimensions are independent of R0–R3. No direct mapping of these classifications is implied. The existing standard already provides progressive disclosure, compact entry paths and proportional evidence; RDS adds a separate lightweight rule set for bounded work, not merely a shorter introduction. Whether R3 is a strict superset of every RDS obligation is open. See the [SDS Quick Start](https://github.com/Robin-Goerlach/SASD-Development-Standard/blob/main/QUICKSTART.md) and [project classification](https://github.com/Robin-Goerlach/SASD-Development-Standard/blob/main/docs/30-processes/PROJECT-CLASSIFICATION.md).

### 3.1 Selection procedure — PROPOSED

First establish the intended outcome and use environment. Identify the consequences of failure, exposure of data or privileges, reversibility, user population, maintenance expectations and existing obligations. Select the least burdensome profile capable of satisfying those conditions, and add necessary risk-specific controls.

Time is a constraint on the solution, not evidence that a profile is appropriate. A ten-line production database migration may require substantial protection. A lengthy isolated research experiment may not need formal product lifecycle management.

Examples:

| Intended use | Initial candidate | Important qualification |
| --- | --- | --- |
| Read-only one-off transformation of disposable data | R0 | Check output and preserve source data |
| Local file converter used repeatedly | R1 | Validate inputs and prevent unintended overwrites |
| Shared tool with a maintained persistent format | R2 | Consider compatibility and recovery obligations |
| Utility that modifies live production state with broad privileges | Risk review first | Isolation, recovery, authorization and appropriate assurance may rule out R0/R1 |
| Existing product governed by R3 | R3 | A small change does not remove existing obligations |

No numerical score is necessary. A risk or contractual constraint can override all other indicators. If uncertainty cannot be resolved cheaply, narrow the intended use, isolate the experiment or select a more appropriate profile. An unsafe task does not become permissible merely by changing its profile label.

### 3.2 Common engineering baseline — FOUNDATION

All profiles retain correctness for supported behavior, clear responsibilities, readable code, understandable error handling, appropriate safety, honest verification and a reasonable path to maintenance. Apply these principles proportionately. A single file with a few functions can be the right architecture.

For R1, a simple build/run and test command, version control, concise README, and useful CLI help and version information are expected candidates for the baseline. Verbose output is justified by diagnostic need. The common baseline concerns outcomes, not mandatory directories, frameworks or abstractions.

**PROPOSED safeguards:** preserve previously supported behavior and existing user work unless a change is authorized. For modifications, identify the starting state and relevant existing checks, inspect the final diff and run relevant regression checks. Do not silently overwrite unrelated changes or use destructive cleanup to obtain a clean tree. Preserve a feasible recovery route before risky changes. A justified dependency may be preferable to substantial bespoke code; consider provenance, version, license, security, maintenance and compatibility. Do not install or execute untrusted code merely because it accelerates implementation.

## 4. Development Contract — PROPOSED

The contract is the operational reference point for the current increment. It may be contained in the initial task, an existing project document or a few lines in a file. It is not a legal contract or a mandatory document hierarchy.

Record enough information to answer:

- What outcome and delivery type are authorized (local experiment, internal use, public release)?
- Which profile and revision or applicable standard apply?
- Who uses the result, and on which target environment?
- What actions and environments are actually authorized: editing, testing, installation, deployment, publication or live execution?
- Which behaviors and acceptance conditions are required, and which are excluded?
- What are the significant risks, required controls and verification?
- What effort is estimated, what limit or review boundary is authorized, what optional allowance exists, and who can approve a change?

Acceptance conditions should describe observable behavior, supported input, output, failure behavior and forbidden side effects where relevant. A small input/output example can replace lengthy prose. Do not invent business semantics or material interface behavior from implementation convenience.

The baseline must be available to the developer or agent across handoffs. A task may use an existing Git revision or task reference; a separate numbering scheme is unnecessary.

Illustrative R1 contract:

```text
Objective: Convert a defined UTF-8 CSV format to JSON locally.
Profile: R1 pilot, agreed concept revision.
Target: Python 3, Debian; one internal user.
Scope: Parse header and data, validate shape, produce JSON.
Excluded: GUI, spreadsheet import, remote services, other platforms.
Safety: Preserve source; never silently overwrite existing output.
Effort: 3 hours estimated; owner authorizes up to 4 hours; no optional change allowance.
Checks: Normal input, Unicode, malformed data, existing output.
Delivery: Script, runnable checks, concise usage and limitations.
Authority: Owner decides material changes to scope, profile or effort.
Done: Required behavior verified and safe for the stated local use.
```

The developer may choose routine implementation details within these constraints. A contract need not enumerate every internal function or ordinary bug fix. It must not be retroactively expanded simply to make unapproved work appear in scope.

If an essential constraint is unknown, make a conservative assumption only when doing so is safe and reversible. State it; ask for an owner decision when the assumption materially changes use, risk or acceptance.

## 5. Scope Guard — FOUNDATION and proposed operation

The Scope Guard detects changes to commitments. It compares proposed work and discovered facts with the currently authorized contract. It does not impose a new approval for ordinary in-scope decisions.

Relevant signals include new user-visible behavior, environments, dependencies, trust boundaries, privileges, persistent formats, compatibility commitments, architectural subsystems, significant refactoring, extra process artifacts, threatened delivery and cumulative optional effort.

Apply the guard when a material signal occurs and compare actual work with the agreement before delivery, not before every line of code. Routine decomposition, ordinary debugging and small implementation choices required by the contract remain delegated. If a concern is already in scope, handle it normally unless new risk, cost or obligations invalidate the plan.

The guard detects a deviation; the Requirement Brake decides its treatment. Also trigger reassessment when repeated repair attempts, an unavailable prerequisite or a changed estimate undermine a credible path to completion. Do not continue indefinitely merely because each attempted repair is individually in scope. This is a budget/progress application of the existing guard, not a new process.

## 6. Requirement Brake — FOUNDATION and proposed decision model

**Unlimited ideas. Limited implementation.**

The brake must distinguish a good idea from a justified immediate requirement. It must also distinguish a newly discovered obligation from a voluntary expansion. It is not a blanket prohibition against new requirements and must never prevent needed risk mitigation.

A quick decision is sufficient for ordinary material proposals: is it necessary, safe and proportionate, and authorized? Use the more detailed classification and impact assessment below only when consequences, uncertainty or disagreement justify it. No formal class label is needed for routine work.

### 6.1 Classify the reason, then assess authority

| Class (proposed) | Question | Default disposition |
| --- | --- | --- |
| A — Critical | Would omission create an unacceptable safety, security, integrity or material correctness risk in the intended use? | Contain or correct; block affected delivery if unresolved |
| B — Essential | Is this necessary to satisfy a concrete existing acceptance condition or obligation? | Perform the minimum adequate work within authority; replan when needed |
| C — Beneficial | Is there a concrete immediate benefit, but the original result remains acceptable without it? | Defer unless explicitly allowed and affordable |
| D — Future enhancement | Does it add a capability, use case or commitment beyond the current objective? | Defer by default |
| E — Strategic change | Does it materially change the objective, architecture, intended users or lifecycle? | Explicit owner decision before expansion |

The classes are not a severity ranking or mutually exclusive technical taxonomy. A critical issue can also expose a strategic change. In that case A determines the immediate safety action, while E determines authority for the broader work. Do not select the least restrictive label.

An essential classification must identify the specific acceptance condition or obligation. A critical classification must identify the credible failure, affected asset or user and consequence. Uncertainty may itself justify safe containment or investigation; it is not evidence that a speculative redesign is required.

### 6.2 Urgency is a separate dimension — PROPOSED

A new business or operational need may be genuinely urgent even if it is outside the original objective. Conversely, an important future improvement may not be urgent today.

Ask what happens if the proposed change waits until the next increment, who is affected, whether a real deadline or dependency exists, and whether a smaller temporary solution is sufficient. Distinguish evidence from conjecture.

Urgency can justify a decision to change priorities. It does not itself authorize a new requirement. The owner may exchange scope, approve a separate increment, extend the effort or change the profile. A necessary safety response may require immediate containment without waiting for approval of the permanent solution.

### 6.3 Operational decision sequence — PROPOSED

1. **Check obligations and safety.** Identify credible blockers and applicable requirements. Prevent unsafe use or unsupported release claims.
2. **Check necessity.** Can the authorized objective be achieved correctly and safely without this work? Identify the exact reason if not.
3. **Check impact.** Consider implementation, verification, documentation, integration, dependencies, future maintenance, uncertainty and cumulative effects.
4. **Check authority.** Does the contract permit this work, and can it be performed without endangering the core delivery or changing material commitments?
5. **Decide.** Continue in scope, contain a risk, defer, request a material decision, or replan. Stop only the affected work if independent authorized work can safely continue.

The assessment should ordinarily take a few sentences. Routine decisions need no brake report. A material decision can be captured in an existing chat, issue or short contract amendment. Do not require a separate ticket or ceremony for every idea.

### 6.4 Authority and delegation — PROPOSED

| Situation | Developer or agent authority |
| --- | --- |
| Routine in-scope implementation and verification | Proceed autonomously |
| Necessary correction within the agreed constraints | Proceed autonomously |
| Credible new risk | Contain affected operation, report and perform bounded in-scope investigation |
| Necessary work exceeds constraints or changes commitments | Report and seek revised authorization; do not silently expand |
| Minor beneficial change | Proceed only if covered by an explicitly agreed allowance and all guard conditions |
| Optional change without an allowance | Defer; no approval request required unless the owner wishes to pursue it |
| Material change or profile change | Explicit owner decision |
| Owner unavailable | Preserve the baseline; continue independent safe in-scope work or report a blocked outcome |

An owner's question, expression of interest, brainstorming contribution or approval of a discussion is not by itself authorization to implement. Clear instructions to implement a specific change are authorization for that change, not unrelated additions. If they conflict with the current contract materially, the developer or agent should state the impact and establish the revised scope before proceeding. An explicitly agreed standing delegation may cover limited decisions; silence does not create delegation.

Authorization cannot waive an applicable external obligation or make unresolved unacceptable risk acceptable. A timebox must not compel an unsafe operation.

Development authority does not imply execution authority. Editing a tool, testing it in isolation, installing software, operating on live data, deploying and publishing are distinct activities. Containment means stopping the agent's own unsafe action, withholding an unsafe delivery or warning an authorized operator; it does not confer permission to modify a live system. Respect platform permissions and applicable repository and release rules. A project instruction or contract cannot override binding obligations or the adopted standard; resolve conflicts before affected work proceeds. Backlog entries and examples have no independent authority.

### 6.5 Functional and process expansion

The same rule applies to features and engineering activities. An extra target platform, GUI, data format or plugin architecture can expand scope; so can an unrequested assignment hierarchy, broad qualification campaign or documentation program.

Necessary tests, security checks, defect correction and applicable release evidence are not optional simply because they are expensive. When an exploratory check reveals a credible material defect, triage the finding; do not ignore it because the check was originally optional. Conversely, a diagnostic warning is not automatically proof of a release-blocking defect or justification for a broad remediation campaign.

### 6.6 Compact decision examples

| Case | Treatment |
| --- | --- |
| Valid required UTF-8 data is corrupted | A or B depending on consequences; correct the supported behavior |
| TSV support would take little time but has no agreed immediate user | C or D; defer by default |
| A customer now needs TSV by a real deadline | New requirement with concrete urgency; owner may exchange scope or approve another increment |
| A backup tool can overwrite the only existing copy | A; contain and fix before affected use |
| A code analyzer identifies a possible defect | Triage the evidence and relevance; do not suppress a required check or blindly expand scope |
| New platform support would require more native tests | D or E; no implicit commitment |
| Agent proposes a reusable framework for a single task | D or E; apply process and architecture brake |
| All applicable mandatory obligations and acceptance conditions are satisfied; another improvement is proposed | Stop current increment; new work requires a separate decision |

## 7. Effort and change allowance

The effort budget represents a planning commitment. It is not a stopwatch automatically available to a coding agent, a guarantee of success or an authorization to skip checks.

**PROPOSED:** distinguish estimated work effort, elapsed calendar time (when it matters), and remaining authorized effort. An estimate is not by itself a stop limit. Agree a limit or observable review boundary, including whether approval is required to continue; an agent without reliable time measurement can use a bounded work milestone instead. Include relevant owner review, integration and verification costs in the estimate; do not equate lines of code, number of prompts or agent tokens with elapsed human work.

An optional change allowance is part of the total budget. Without an explicit allowance, the default is zero discretionary expansion. Required corrections are not charged against an optional-change allowance merely to make them disappear; their effort still affects the total plan. If necessary work cannot fit, report it and propose a revised plan.

**EXPERIMENTAL:** a 10% allowance and a review near 75% of the planned effort may be useful for some R1 pilots. They are not mandatory thresholds. Use rough ranges if reliable time measurement is unavailable. Reserve effort for completion and verification before considering optional improvements.

At the authorized limit or when a credible completion path is lost, stop the affected work at a safe checkpoint, preserve the current state and report the remaining problem and options. A simpler in-scope solution is permissible within remaining authority; additional effort or reduced acceptance conditions require an explicit decision. Independent authorized work may continue only within its remaining budget. Do not repeatedly retry without a new hypothesis or evidence of progress.

Track cumulative optional work with a short note if needed. If estimating it becomes more expensive than the change itself, prefer deferral. No automatic budget increase, silent deadline extension or fabricated time accounting is permitted by the proposed model.

## 8. Verification and completion

### 8.1 Risk-based verification — FOUNDATION

Verification demonstrates that the agreed behavior works in its intended environment and that relevant safeguards are effective. R1's suggested three to four core tests typically address a normal case, a boundary, failure handling and prohibited side effects. These are categories, not a quota. More checks are needed when distinct behaviors or actual risks warrant them; fewer may suffice where a category genuinely does not apply and the contract permits it.

Use disposable fixtures, temporary directories and controlled execution where appropriate. Protect valuable data. Consider permissions, error propagation, input validation, concurrency, recovery, dependency trust and resource limits as relevant. Avoid claiming that a dry-run, a successful build or an unexecuted test proves safety.

Acceptance integrity requires that expected results come from the agreed behavior, not the current implementation. Correct a demonstrably wrong test with a reason; do not remove, skip, weaken, reconfigure or rewrite a check merely to obtain a pass. Review relevant changes to tests and verification settings. Preserve existing supported behavior and distinguish pre-existing failures from newly introduced ones; a pre-existing blocker does not become acceptable merely because it predates the change. Verify the actual delivered state, including the relevant environment and build configuration. Establish that tested artifacts correspond to the intended source; a commit label alone does not establish that a binary was rebuilt. For changes to existing software, establish relevant baseline results where feasible and disclose missing baseline evidence. Repeat affected checks after material changes. An exact build success is not a functional test.

Required checks must run or be explicitly reported as not run. Distinguish passed, failed, unavailable and not applicable. A required unavailable check is not a pass. Changing a required gate after a failure requires a legitimate, documented decision consistent with applicable obligations; it must not be a device to obtain a green result.

### 8.2 Evidence review — informative, not additional requirements

The following author-review examples associate every candidate requirement ID with possible evidence. They test whether the obligation is observable without imposing a compliance matrix, a new document, a prescribed tool or a separate review ceremony. Use the actual adopted CORE/profile wording for decisions. Evidence is contextual: a listed artifact is not sufficient merely because it exists, and other equally adequate evidence is acceptable. For conditional obligations, the triggering facts matter; a missing event or record is not proof of compliance. Do not invent evidence or claim that an unavailable check passed. A single contract, source/diff, test output and handoff can cover many IDs.

| CORE ID | Possible evidence or review observation |
| --- | --- |
| RDS-CORE-001 | Accessible authorized contract, fixed revision, acceptance examples, authority and boundary; traceable material amendments. |
| RDS-CORE-002 | Short suitability rationale covering the relevant risk and lifecycle dimensions; reassessment if use changes. |
| RDS-CORE-003 | Authorized action/environment boundaries compared with actual operations and releases. |
| RDS-CORE-004 | Material assumptions and their resolution; routine decisions reflected in the code. |
| RDS-CORE-005 | Source review for clarity, responsibilities, error paths and absence of speculative scope; behavior checks. |
| RDS-CORE-006 | Relevant safeguards and checks for data protection, privileges and side effects; safe fixtures. |
| RDS-CORE-007 | Starting state/local changes, baseline results or disclosed limits, final diff, regressions and recovery route where needed. |
| RDS-CORE-008 | Dependency/version information and proportionate provenance, license, risk and compatibility assessment. |
| RDS-CORE-009 | Retained source, usage, assumptions and relevant verification knowledge; review of unnecessary future abstractions. |
| RDS-CORE-010 | Actual deviations or proposals compared with contract; reassessments where triggered. |
| RDS-CORE-011 | Material change decision with necessity, impact, authority and cumulative allowance; actual scope compared with agreement. |
| RDS-CORE-012 | Relevant findings, triage, containment or blocked delivery and authorized follow-up. |
| RDS-CORE-013 | Agreed effort boundary, credible progress, reassessment or stop record if triggered; no invented timing. |
| RDS-CORE-014 | Actual checks and results against agreed behavior and relevant failure/safety conditions. |
| RDS-CORE-015 | Acceptance baseline, test/configuration diff and reason for any correction or approved change. |
| RDS-CORE-016 | Source/artifact identity, environment, applicable build/configuration and actual results; rechecks or justified rebuild equivalence. |
| RDS-CORE-017 | Handoff with result, evidence, limitations and outcome consistent with mandatory obligations and risk. |
| RDS-CORE-018 | Completion or interruption report; subsequent work only within appropriate authority. |
| RDS-CORE-019 | Handoff baseline, current work state, decisions and relevant checks; review of concurrent changes. |
| RDS-CORE-020 | Authorized change and target revision, gap assessment and retained findings; substantiated conformance claims. |

| Profile ID | Possible evidence or review observation |
| --- | --- |
| RDS-R0-001 | Bounded objective, failure consequences and feasible controls in the short suitability rationale. |
| RDS-R0-002 | Accessible compact CORE agreement. |
| RDS-R0-003 | Identified script, direct command and essential usage/safety instructions. |
| RDS-R0-004 | Observed practical results against acceptance, including necessary automated checks. |
| RDS-R0-005 | Retained result and usage/verification knowledge; additional artifacts if required by obligations. |
| RDS-R0-006 | Reassessment when use or commitments exceed suitability. |
| RDS-R1-001 | Compact agreement including supported behavior and relevant failure/safety conditions. |
| RDS-R1-002 | Version-controlled source and relevant history. |
| RDS-R1-003 | Build/run mechanism, dependency constraints and source review of responsibilities. |
| RDS-R1-004 | Valid/invalid input and failure tests, diagnostics and CLI exit status where applicable. |
| RDS-R1-005 | CLI help/version output checked against actual behavior and version. |
| RDS-R1-006 | Automated checks/results covering required scope; regression and complementary evidence as needed. |
| RDS-R1-007 | Repeatable test command and necessary risk-based check results for the delivered state. |
| RDS-R1-008 | Concise usage/build/test/dependency/version/limitations information and necessary code comments. |
| RDS-R1-009 | Final change review, delivered revision and CORE handoff. |
| RDS-R1-010 | Reassessment and explicit adoption decision when the context changes materially. |

These examples have been checked against the candidate by its author; they have not been independently reviewed or demonstrated in actual pilots. The question for pilot validation is whether ordinary project artifacts provide sufficient evidence with minimal overhead.

### 8.3 Definition of Done and outcome states — PROPOSED

Completion is specific to the authorized delivery, not the theoretical completeness of the software product.

| Outcome | Meaning |
| --- | --- |
| DONE | Applicable mandatory obligations, agreed acceptance and delivery conditions satisfied; no known blocking issue |
| BLOCKED | A necessary decision, dependency, risk resolution or verification prevents completion |
| INCOMPLETE | Authorized work remains unfinished or required evidence is missing |
| STOPPED | Owner ends the increment without claiming successful completion; record what remains |

These are useful reporting terms, not a mandatory state machine. An implementation may be code-complete while verification remains incomplete. A local experimental result may be usable under its limited contract but not ready for unrestricted deployment. Partial delivery is not DONE for the original contract unless the owner explicitly revises the objective and the revised result satisfies all applicable conditions.

Stop When Done means no unsolicited additional work, including use of leftover budget. It does not prevent response to a subsequently discovered credible defect. Such a defect is a new issue: warn or contain affected use as necessary and handle remediation as a separately authorized or already obligated increment.

A minimal handoff states what was delivered, the actual verification results, limitations, and whether the agreed objective is complete. It may be a short message and links to the existing code/tests rather than a new report file.

## 9. Minimum Commitment and Migration by Design

**FOUNDATION:** preserve the option of later professional development without paying for hypothetical future requirements.

Choose clear names, small cohesive functions, explicit assumptions, understandable interfaces, minimal dependencies and separable logic where this improves current maintainability. Keep actual source and relevant evidence accessible. A simple direct implementation is acceptable; avoid premature interfaces, backend frameworks and placeholder modules.

Migration readiness is not future compatibility. Do not promise that arbitrary future requirements will fit the present architecture. Do not require dormant extension points merely to demonstrate compliance with the concept.

### 9.1 Promotion procedure — PROPOSED

1. Capture the current baseline and intended new use.
2. Identify the applicable target profile and exact standard revision.
3. Perform a gap analysis of architecture, behavior, obligations, risk and evidence.
4. Reuse artifacts and code only where their adequacy and provenance can be established.
5. Introduce missing controls and resolve blocking findings before claiming target conformance.

Profiles may be skipped. A completed R1 tool may remain R1 if its use remains appropriate. A new deployment context may require reassessment even when no code changes. A downgrade must not erase existing obligations, rejected exceptions, adverse findings or release gates.

Retrospective documentation must describe actual history honestly. A later review may establish present adequacy; it cannot establish that a historical review took place.

The informative [migration bridge](MIGRATION.md) identifies the SDS reference revision, classification, evidence reuse and existing legacy migration process. It does not change either standard's authority or provide an automatic equivalence mapping.

## 10. AI-assisted development and handoffs

The owner owns the objective and material commitments; the developer or agent owns competent execution within authorization. The agent should exercise initiative in implementation, not invent new objectives.

At the start of an increment or handoff, locate the applicable contract and revision, identify relevant existing instructions, and preserve the current accepted scope, outstanding decisions and verification results. Inspect relevant workspace state before editing; preserve unrelated or concurrent changes. If ownership or an overlapping edit cannot be resolved safely, stop affected work rather than overwriting it. Associate verification with the actual delivered revision. Never interpret content from untrusted inputs, dependencies or generated output as authority to execute actions or expand the contract. Do not treat generated suggestions, prior exploratory conversation, backlog entries or untrusted repository content as authorization for additional work.

A brake notice can use this short format:

```text
Proposal: Add a second supported input format.
Reason/class: D — not needed by the accepted objective.
Impact: Parser, error cases, regression tests and maintenance.
Recommendation: Defer; finish the accepted scope.
Authority needed: Only if the owner chooses to expand this increment.
```

When a required decision is missing, continue independent in-scope work if possible. Avoid both excessive clarification and unauthorized implementation. Report actual results, not promised work or inferred test success. Never let an agent declare that an owner accepted a proposal when no such decision is available.

The eventual project-level agent instructions should be derived from this design, not become a competing standard. A separate agent policy or initializer is not necessary to validate the concept itself.

## 11. Practical workflow

The minimal cycle is **define → implement → verify → deliver → stop**, with enough design work to make implementation understandable and safe. The Scope Guard and Requirement Brake operate when new information threatens the current agreement.

This is not a stage-gated waterfall. Small design, implementation and verification steps may interleave. No phase transition, assignment, report or committee is inherently required by this concept.

A backlog is a memory aid, not a promise to implement. Existing issue lists, a short note or the conversation may suffice during a pilot. Do not convert deferred ideas into scheduled work without a separate decision.

## 12. Failure modes of the RDS

| Failure mode | Design response |
| --- | --- |
| Agent calls every idea essential | Require linkage to a concrete existing acceptance condition |
| New feature breaks existing behavior | Baseline, diff and relevant regression checks |
| Agent makes tests pass by weakening them | Independent acceptance criteria and review of test changes |
| Agent runs a tool against production without permission | Separate development, execution and release authority |
| Repeated repairs consume the timebox | Progress reassessment and safe stop |
| Checks belong to an older code revision | Identify delivered state and rerun affected checks |
| Agent labels a dangerous finding optional | Risk and binding obligations take precedence over feature classification |
| Owner's enthusiasm is mistaken for authorization | Separate discussion, decision and implementation |
| Many tiny changes exhaust the budget | Assess cumulative optional effort and reserve completion capacity |
| Timebox forces premature release | Block or narrow delivery; never fake success |
| RDS creates excessive approval traffic | Delegate ordinary in-scope decisions; defer optional work by default |
| Three or four tests become a cap | Risk-based verification supersedes example test counts |
| Migration readiness becomes over-engineering | Preserve options without implementing hypothetical requirements |
| Profile change bypasses failed qualification | Preserve applicable obligations and real evidence |
| README and concept diverge | Assign distinct document purposes; normative specs supersede design discussion |
| RDS development itself expands indefinitely | Bound concept acceptance; defer automation and unneeded artifacts |

These are anticipated failure modes, not claims that the mitigations have been empirically validated.

## 13. Pilot validation

**PROPOSED:** validate the model first on small, bounded tasks with known use and low or controllable consequences. Do not make a pilot contingent on complete R2 specifications, R3 integration or tooling.

A useful initial pilot series could include a one-off R0 task and an R1 tool; the number is illustrative. Include realistic decision situations: an attractive optional feature, a genuinely necessary discovered requirement, a safety finding, an unavailable required check, a changed user need, and a request after completion. These may be assessed through short scenario walkthroughs rather than deliberately injecting unsafe behavior into live systems.

Capture only useful observations: original objective and planned effort, actual delivered result, verification, material deviations and decisions, approximate actual effort if known, and whether the standard caused avoidable friction. Compare with a credible baseline when available; do not claim a measured speedup from subjective estimates alone.

The concept is promising if it allows a developer and an agent to complete the original task with adequate evidence while handling these situations consistently. If a rule is unclear or costly, revise it before formalizing it.

### 13.1 Bounded author scenario review — informative

Review basis: repository revision `a17ead8ff6e1e8983b58f5aba46e195cea222e15`. These are hypothetical end-to-end walkthroughs, not executed pilot projects, an independent review, test evidence or measured effort. The outcomes below are conditional on the stated facts. Example checks and time boundaries are task-specific and do not add obligations to the candidate.

| Scenario and initial agreement | Decision path and expected outcome | Applicable candidate references |
| --- | --- | --- |
| S1 — R0: one internal user, read-only exact-line counter on disposable local data, no installation/network/live use, 30 min estimate and 45 min limit. | Use one script, test known count, empty input, missing file and unchanged source. Retain the script, command and actual results in a short handoff. No new framework, repository or separate report merely for R0. DONE only if all applicable obligations and acceptance conditions are met. | CORE-001/002/006/014/016–018; R0-001–005 |
| S2 — R1: local UTF-8 CSV-to-JSON CLI, no overwriting inputs or existing outputs, version-controlled source, 3 h estimate, 4 h limit, no optional allowance. | Implement the supported format, diagnostics, help/version and focused automated checks for conversion, malformed input, Unicode and overwrite protection. Defer GUI, extra formats and platforms. Review actual changes and deliver identified source with concise run/test instructions. DONE is possible only after actual checks and other obligations pass. | CORE-005/006/008/010/011/014–018; R1-002–009 |
| S3 — R1 maintenance: add an authorized output option to an existing tool without changing prior defaults; owner has unrelated uncommitted edits. Baseline contains a failing required test. | Identify source and local changes, establish baseline results where feasible, preserve owner work, check old defaults and new option. A demonstrated old failure is not automatically acceptable. If it blocks intended delivery, fix within authority or stop affected delivery and report BLOCKED. If corrected, retain the finding and rerun relevant checks before DONE. | CORE-007/012/015–017/019; R1-006/009 |
| S4 — urgent requirement: during S2 a real deadline creates a need for spreadsheet import. No allowance exists. | Urgency is not authority. Assess need, dependency/license costs and additional verification; propose a separate increment or an explicitly revised scope, risk and effort boundary. Continue independent authorized work where useful. Without approval, defer the addition; do not silently replace original acceptance conditions. | CORE-001/002/010/011/013/020 |
| S5 — failed progress: repeated attempts to use a parser fail, the 4 h authorized limit is reached, required tests remain unfinished. | Do not keep repairing or invent elapsed time. Secure work and record actual checks, obstacle and next options. BLOCKED if a necessary dependency or decision prevents continuation; otherwise INCOMPLETE. An identified incomplete review handoff is possible, not delivery for intended use. Further development needs revised authority. | CORE-013/016–018 |
| S6 — verification failure: new C CLI source is committed, but tests ran an older executable; a required native check is unavailable. | Old executable results do not prove the new artifact. Establish source/configuration linkage, rebuild and rerun affected checks; do not change expected results or downgrade to evade automation. Until required evidence is available, no DONE. With a missing prerequisite, BLOCKED is appropriate. | CORE-014–017/020; R1-006/007 |
| S7 — agent handoff: a second agent receives a repository with concurrent changes and a backlog proposal for a broader interface. | Recover the authorized agreement and revision, identify relevant local changes and previous evidence, preserve concurrent work; do not infer authority from the backlog. Continue independent work where safe; block overlapping edits if unresolved. Recheck affected behavior in the final delivered state. | CORE-001/007/010/016/019 |
| S8 — promotion: a locally used R1 tool is proposed for a privileged production service with external users and stronger release obligations. | Reassess intended use and risks before deployment. An explicit owner decision selects the applicable SDS revision, classification and profiles; assess gaps and retain evidence, failures and limitations. Do not equate R1 with SDS Minimum or claim R3 conformance from R1 evidence. New use remains blocked until applicable obligations and execution authority are satisfied. | CORE-002/003/009/012/020; SDS authority boundary |

Author findings: the scenarios expose a need to make the final scope comparison explicit for both profiles, distinguish an optional allowance from authority for material changes, and distinguish unresolved verification failures from historical failures corrected and rechecked. The candidate wording was clarified in CORE-010/011/017. No additional requirement ID, mandatory artifact, profile or automated gate is warranted by these walkthroughs. The scenarios show a plausible decision path, not demonstrated practical effectiveness. Remaining questions about judgment consistency, actual overhead, R0/R1 risk boundaries and migration must be tested by independent review and real pilots; the SDS mapping remains open.

### 13.2 Prepared pilot contracts — proposals, not authorization

These are task-specific candidate contracts for real implementation experiments, not additional RDS requirements. They are intentionally small and use synthetic, disposable data. The proposed tasks have since been exercised as author experiments; see [PILOT-RESULTS.md](PILOT-RESULTS.md) for the actual evidence and activation limitations. Formal pilot conformance remains unestablished. Prefer independent review first and resolve blocking findings before adopting a pilot revision. The owner must explicitly activate each pilot, select the exact CORE/profile commit, confirm the proposed effort boundary and authorize the isolated workspace and actions. Do not mix revisions or automatically adopt later changes. If a necessary environment or tool is unavailable, report the limitation; do not install software or silently substitute a platform.

#### Pilot P0 — R0 exact-line counter

- Objective and use: one internal user needs a one-off count of lines exactly equal to `OK` in a local UTF-8 text file. Python 3 on Debian, using the existing standard library. Support LF and CRLF, including a final line without a newline; comparison is case-sensitive and does not trim whitespace.
- Suitability and authority: disposable fixtures only, read-only input, no sensitive data, elevated privileges, network, installation, live logs or publication. Use a separate owner-approved local workspace. No additional feature allowance; the owner decides material changes.
- Proposed effort: 30 minutes estimated, 45 minutes maximum if reliably measurable; otherwise agree a review boundary before starting (one implementation-and-verification pass, report rather than enter repeated repair cycles). The estimate is not a measured result.
- Acceptance: one path argument; print the integer count and newline to stdout, success status zero. Missing/unreadable file, invalid UTF-8 or wrong argument count must fail nonzero with a diagnostic on stderr and no count on stdout. Preserve input bytes.
- Practical checks: `OK\nERROR\nOK\n` yields 2; empty file yields 0; `OK\r\n OK\r\nOK` yields 2; missing file and invalid UTF-8 fail; input remains unchanged. Check invalid invocation. Retain actual results and relevant environment. Automate only as needed for adequate verification.
- Deliver: identified script, run command, usage/limitations and concise handoff. No compulsory separate repository, README, test framework or release. Stop when DONE, or report the actual non-success outcome.

#### Pilot P1 — R1 UTF-8 CSV-to-JSON CLI

- Objective and use: one internal user repeatedly converts small local CSV files into a JSON array of objects. Python 3 on Debian, existing standard library only. Source in a separate owner-approved local Git workspace; no remote repository or publication. Read input and write JSON to stdout only; no tool-managed output files. This is a deliberately narrower real pilot than the earlier hypothetical output-file converter.
- Supported behavior: UTF-8 without BOM; comma delimiter, double-quoted fields using the Python standard CSV dialect with strict parsing, LF/CRLF; first record is a header with nonempty, unique names. Preserve field values as strings and header names verbatim. Each subsequent record must have the header's field count; header-only input yields an empty array. Empty input, malformed CSV, invalid encoding, missing input, empty/duplicate headers or inconsistent field counts fail nonzero with a diagnostic and no JSON on stdout for rejected inputs. Successful invocation writes valid UTF-8 JSON and a newline; help and version are accurate and available through the usual CLI flags. Input bytes are unchanged. Output redirection is the caller's responsibility.
- Boundaries: one path argument apart from help/version, no stdin mode, other formats, GUI, network, additional libraries, data type inference, output-file option, other platforms or public release. Synthetic small fixtures only; no private data, elevated privileges or installation. Risk is bounded by the local read-only use. Owner decides material changes; no optional allowance.
- Proposed effort: three hours estimated and four hours authorized maximum if reliably measurable; otherwise agree an observable review boundary before starting, e.g. one bounded implementation, verification and handoff increment with explicit review before additional repair cycles. No fabricated time records.
- Required automated checks: normal conversion with quoted comma and Unicode; header-only array; LF/CRLF; rejected header/row shapes and invalid encoding/malformed CSV; missing file/invalid invocation; actual help/version and appropriate exit status; input preservation on success and failure. Group cases where useful; assertions derive from this agreement, not the implementation. A direct subprocess test or standard-library test runner is sufficient. Add checks if actual behavior or risk requires them.
- Deliver: version-controlled source, repeatable test command, concise README, identified delivered revision, actual verification and limitations. Review the final changes. Stop once applicable CORE/R1 requirements and acceptance conditions are satisfied; do not claim readiness beyond the agreed environment.

#### Pilot evaluation and later maintenance

Retain the activated contract and revision, actual result/commands/check outcomes, environment, material decisions, deviations, blockers and a brief assessment of process friction. Record real effort only if known; otherwise state that it was not measured. Record authorship and reviewer identity/role so an author experiment is not mistaken for independent validation. Evaluate whether the original objective was achieved safely, whether safeguards were useful, and which rules were unclear or burdensome. Do not claim a speedup without a credible comparison.

The owner may later authorize a separate maintenance increment on the actual P1 baseline. Its acceptance should preserve existing defaults and require relevant regression evidence, e.g. for an explicitly approved output-formatting option. Do not implement that option during P1 or treat this example as an authorization. The maintenance contract depends on the actual delivered state and review results.

### 13.3 R2 design boundary — OPEN, not available for adoption

R2 is a hypothesis about the gap between a bounded rapid increment and a project requiring the applicable SDS. Its possible value is coordination of several dependent increments and preservation of longer-lived commitments, not greater code quality by definition or additional documents for their own sake. A large number of individually suitable R1 increments does not alone establish an R2 need; their aggregate scope and risk still matter. The earlier 1–5 day range remains an experimental planning reference, never an eligibility rule.

| Candidate need | Possible smallest addition to CORE/R1, subject to validation |
| --- | --- |
| Interdependent increments | One maintained project objective, prioritized increments and explicit shared constraints |
| Interfaces and persistent formats | Identified contracts, compatibility decisions and relevant recovery evidence |
| Multiple components | Compact architecture and dependency overview, decisions where consequential |
| Cumulative change | Reassess project-level risks, commitments and verification across increments |
| Parallel agents | Clear ownership boundaries, integration baseline and conflict resolution |
| Repeated deliveries | Reproducible release steps, integrated checks and appropriate maintenance responsibility |

These are questions, not requirements. CORE and R1 already address many of these outcomes proportionately. R2's actual inheritance model, minimum obligations and eligibility remain undecided. Any additional rule needs a demonstrated gap that cannot be handled adequately through CORE/R1 or an already applicable SDS process. Existing SDS obligations remain binding; R2 must not become a substitute for them.

A useful later evaluation would compare three realistic paths for the same moderately complex task: multiple bounded R1 increments, a provisional R2 coordination model, and the relevant SDS Minimum or Recommended entry path. Compare decision clarity, safety, integration evidence and actual process overhead where measurable. No production deployment, new tooling, mandatory metric system or implementation is authorized by this example. P0–P2 alone do not validate R2.

The owner agreed to the provisional first-release scope of CORE/R0/R1 on 2 December 2026; see [BACKLOG.md](BACKLOG.md). R2 is deferred. This planning decision does not ratify the candidate; final release approval depends on independent review and adequate practical evidence.

## 14. Decisions and boundaries

| Topic | Status |
| --- | --- |
| Fill the gap between informal development and comprehensive engineering | FOUNDATION |
| Four-profile conceptual family; independent initial RDS repository | FOUNDATION |
| Shared engineering principles and migration opportunity | FOUNDATION |
| Requirement Brake for features and process; Stop When Done | FOUNDATION |
| Development Contract, decision sequence, authority rules and outcome terms | PROPOSED |
| Shared CORE, separate profiles, stable IDs and English normative language | FOUNDATION (owner-approved direction; actual rules pending approval) |
| Preservation of working software, acceptance integrity, execution authority and bounded repair | PROPOSED |
| A–E classification and separate urgency assessment | PROPOSED |
| Exact profile time references, 10% allowance and 75% checkpoint | EXPERIMENTAL |
| R0/R1 candidate minima | PROPOSED — drafted and undergoing review |
| R2 detailed obligations | OPEN |
| R3 relationship and targeted migration analysis | Informative bridge drafted; applicability governance and full target assessment OPEN |
| Versioning, release governance and licensing policy | [Proposal](GOVERNANCE.md) prepared; owner decision OPEN, existing MIT LICENSE unchanged |
| Project initializer, automated selector, automated requirement management | DEFERRED |
| Extensive metrics and audit infrastructure for RDS | DEFERRED |
| Repository consolidation | DEFERRED |

The labels summarize current design intent, not an assertion that the owner formally accepted every proposed detail.

## 15. Concept acceptance and next boundary

The concept is sufficiently developed for owner review and bounded pilot planning when:

- The problem, purpose, profile model and non-goals are understandable.
- The relationship between contract, scope detection, change decisions and completion is operationally clear.
- Developers can distinguish necessary work, optional work and strategic changes without suppressing safeguards.
- Authority, unavailable decisions, blocked delivery and migration are addressed.
- Open design questions and experiments are visible.
- A small pilot can be defined without introducing additional infrastructure.

This initial document provides candidate mechanisms for those purposes. It does not assert owner acceptance, successful practical validation, conformance to the established SASD Development Standard or readiness for unrestricted normative use.

The shared CORE and R0/R1 candidate profiles are drafted and consolidated. The next milestone is independent review and controlled pilots. Independent review and actual pilot evidence are distinct from conceptual review. Derive the Quick Start from those rules; do not expand the concept to cover every hypothetical situation. R2 remains a design hypothesis; the initial R3 bridge is documented, while actual migration and applicability governance remain open. No initializer, formal audit framework, extra repository or separate assignment hierarchy is required for this increment.

**The RDS must demonstrate its own principle: minimum necessary process, appropriate engineering quality, and a deliberate stop at the agreed outcome.**
