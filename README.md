# SASD Rapid Development Standard (RDS)

**RDS shall be as professional in its design as the SASD Development Standard, while remaining as simple as possible in its application.**

Deliver the smallest useful solution with sound engineering, proportionate assurance, and a clear path to professional product development.

> Status: Initial concept / working draft, December 2026. This document introduces the proposed development model; it is not a ratified normative standard or a certification scheme.

**Start here:** [QUICKSTART.md](QUICKSTART.md) provides the short application path. For an explicitly adopted pilot, read [CORE.md](CORE.md) and either [R0 — Emergency](profiles/R0.md) or [R1 — Rapid](profiles/R1.md) at the same identified revision. These are candidate specifications, not ratified rules. A named RDS pilot adopts the complete applicable CORE/profile pair at that revision; selective adoption is RDS-inspired development. R2 is deferred.

**Document guide:** [MANIFESTO.md](MANIFESTO.md) defines our enduring values. [CONCEPT.md](CONCEPT.md) explains the mechanisms, rationale and open decisions. [AGENTS.md](AGENTS.md) governs maintenance of this repository; [BACKLOG.md](BACKLOG.md) records remaining work, not authorization. [PILOT-RESULTS.md](PILOT-RESULTS.md) summarizes the three author experiments and their limitations; [REVIEW-PROMPT.md](REVIEW-PROMPT.md) prepares the independent review; [MIGRATION.md](MIGRATION.md) connects RDS to the existing SDS migration process; [GOVERNANCE.md](GOVERNANCE.md) proposes future standard-maintenance and release policy. This README is informative. Future ratified specifications will define conformance; existing applicable obligations remain in force.

## 1. Motivation

Not every software problem requires a software product. Sometimes a developer needs a small command-line utility, an administrative script, a data converter, a diagnostic program, or a short-lived research tool within an hour or an afternoon. It may never be used again, or it may become valuable enough to maintain for years.

At SASD, two approaches have historically been available: informal ad hoc development and the comprehensive SASD Development Standard. Informal development can deliver quickly but may omit basic engineering safeguards. The comprehensive standard provides systematic engineering and qualification, including a [Quick Start](https://github.com/Robin-Goerlach/SASD-Development-Standard/blob/main/QUICKSTART.md), progressive disclosure and proportionate evidence. Even its applicable minimum requirements may exceed the needs of a bounded, low-risk task. RDS is a separate compact rule set, not just another introduction to the existing standard.

RDS fills the gap. It introduces lightweight development profiles that preserve essential engineering discipline without automatically imposing the lifecycle of a fully managed software product.

The primary measure of success is **time to a useful, safe, working solution**, not the number of documents, features, tests, assignments or process artifacts produced.

Speed is not permission to hide defects, compromise safety or make unsupported claims. Equally, a high standard of craftsmanship does not require the maximum possible process for every task.

## 2. Lessons from practical development

RDS originated in experience with a small internal command-line utility initially intended to take only a few hours. As its capabilities expanded, the work evolved into a substantially more ambitious product engineering effort.

That evolution was legitimate and produced valuable engineering and research results. It also exposed a missing mechanism: there was no sufficiently explicit boundary between delivering the original utility and beginning its longer-term product development.

The following lessons are generalized from that experience; they do not criticize or alter the originating project or its existing release obligations.

| Observation | Lesson for RDS |
| --- | --- |
| A small feature can require new platform APIs, dependencies and verification. | Estimate the complete cost of a change, not just the code-writing effort. |
| Several individually reasonable improvements can collectively transform a project. | Protect the original scope and consider cumulative change costs. |
| Additional platforms and persistent formats introduce compatibility and maintenance obligations. | Treat these as explicit commitments, not incidental enhancements. |
| Working functionality and qualified release readiness are different states. | Define what is required for the intended delivery before implementation. |
| Documentation, formal assignments and qualification can become major workstreams. | Apply a process brake as well as a functional requirements brake. |
| Implementation may reveal unexpected technical risks. | Reassess risk and preserve necessary checks rather than forcing delivery within an arbitrary budget. |
| A failing required analysis or safety check cannot be made irrelevant by a change of terminology. | Never downgrade a project or waive a check merely to obtain a passing release result. |
| Useful research and reusable infrastructure may emerge from a small project. | Capture them separately; do not make them prerequisites for the original delivery without an explicit decision. |
| AI-assisted implementation makes new requirements and extensive plans easy to generate. | Require AI agents to protect the agreed objective and stop when it is achieved. |
| A small tool may become a durable product. | Keep code maintainable and preserve a truthful migration path without speculative infrastructure. |

The lesson is not that ambitious engineering is undesirable. The transition from problem solving to product engineering should be deliberate.

## 3. Objectives and non-objectives

RDS aims to:

- Shorten the path from a concrete need to usable software.
- Provide the minimum appropriate process between unstructured coding and comprehensive product engineering.
- Preserve correctness, readability, maintainability, testability and appropriate safety.
- Match verification and documentation to actual scope and risk.
- Prevent uncontrolled expansion of features and process obligations.
- Enable subsequent migration to the full SASD Development Standard.
- Give human developers and AI coding agents a common, understandable working agreement.
- Make completion an explicit and observable event.

RDS does not aim to replace the full SASD Development Standard, establish a universal development deadline, guarantee zero defects, or eliminate necessary security, legal, contractual or operational requirements. It is not a methodology for bypassing existing release gates. It does not require all projects to become long-lived products.

## 4. One engineering model, four profiles

The proposed SASD development model comprises four profiles. They differ in process depth, scope of assurance, lifecycle commitment and expected evidence, rather than representing numerical grades of code quality.

| Profile | Purpose | Indicative planning budget | Typical output |
| --- | --- | --- | --- |
| R0 — Emergency | Immediate, narrowly bounded problem solving | 15–60 minutes | Small script or disposable utility |
| R1 — Rapid | Small, maintainable and tested tool | 1–4 hours | Usable, limited-scope tool |
| R2 — Managed | More substantial or regularly maintained software | 1–5 working days as an initial planning horizon | Structured tool or small application |
| R3 — Standard | Comprehensive product engineering | Project-specific | Software developed under the full SASD Development Standard |

These time ranges are provisional planning aids, not eligibility rules, guarantees or maximum safe effort. The appropriate profile also depends on risk, complexity, intended users, expected maintenance, dependencies and external obligations.

R0, R1 and R2 are the proposed lightweight profiles developed in this repository. R3 refers to the established [SASD Development Standard](https://github.com/Robin-Goerlach/SASD-Development-Standard), which remains authoritative for projects governed by it. R3 is not a single SDS quality level: Minimum, Recommended and Production, technology profiles, size and risk classification remain separate SDS dimensions. No direct mapping from R0–R2 is implied. Its [project status](https://github.com/Robin-Goerlach/SASD-Development-Standard/blob/main/PROJECT-STATUS.md) identifies a specification candidate, not an already released stable 1.0.

Conceptually, R3 may become the most comprehensive profile of one unified SASD development framework. Whether the existing standard is a strict superset of every RDS requirement remains to be established through an explicit comparison. This repository does not redefine or weaken it.

RDS is initially developed independently so its concepts can be tested without destabilizing the existing standard. Future repository consolidation is possible, but is not part of the initial scope.

### 4.1 R0 — Emergency development

R0 is intended for a narrow, immediate task with bounded consequences. Prefer a simple implementation, explicit inputs, understandable behavior and a short execution or verification procedure. A single file may suffice.

Record the objective and relevant limitations, even if only in a header comment or task description. Perform at least a practical check of intended behavior and relevant failure or safety conditions before use. Automated tests, a repository, CLI help and version information are appropriate when useful, but need not be mandatory for every one-off script.

R0 is not a justification for running unverified destructive operations against important data or systems.

### 4.2 R1 — Rapid tool development

R1 is the principal profile for small tools that may be reused. It combines a bounded objective with maintainable implementation and focused automated verification.

The proposed baseline includes a simple build or execution mechanism, meaningful error handling, appropriate modularity, version control, concise usage documentation and a small set of automated core tests. A command-line tool should ordinarily provide clear help and version information; verbose output is useful when diagnostics justify it.

Three to four well-chosen tests are a starting point, not a coverage target or upper limit. Add tests for material risks and important independent behaviors. Do not construct an elaborate test framework merely to satisfy a process convention.

### 4.3 R2 — Managed development

R2 addresses tools whose size, maintenance expectations, integration needs or operational significance exceed the comfortable limits of R1, without necessarily warranting the full R3 process.

Likely additions include structured requirements, broader regression tests, an explicit dependency and platform policy, more detailed documentation, reproducible builds and automated checks where useful. The precise mandatory requirements and evidence obligations remain to be refined after practical experience with R0 and R1.

### 4.4 R3 — Standard development

R3 is the comprehensive SASD Development Standard. Its requirements, qualification rules and release decisions are determined by the applicable version of that standard, not by summaries in this README.

RDS shall not be used to circumvent a previously applicable R3 obligation. An existing R3 project is not automatically reclassified because its remaining tasks are small.

### 4.5 Indicative process comparison

| Activity | R0 | R1 | R2 | R3 |
| --- | --- | --- | --- | --- |
| Objective and exclusions | Brief | Explicit | Structured | Applicable standard |
| Architecture | Minimal | Lean | Structured | Applicable standard |
| Verification | Practical, risk-based | Core automated tests plus necessary safeguards | Extended regression and risk-based checks | Applicable standard |
| Documentation | Essential usage notes | Concise README and CLI help where appropriate | User and maintenance documentation | Applicable standard |
| Version control | As useful | Expected | Expected | Applicable standard |
| CI, formal records, audits | Only if required by actual obligations | Not automatic | As justified | Applicable standard |

This matrix is illustrative; it does not waive external obligations or define the requirements of R3.

## 5. Selecting a profile

Choose the smallest profile that can responsibly deliver the agreed objective. Consider the following dimensions together:

| Dimension | Questions to ask |
| --- | --- |
| Objective | What concrete problem must be solved? |
| Risk | What could happen if the program behaves incorrectly? Can the effect be reversed? |
| Data and privileges | Does the tool access sensitive data, modify important files, or require elevated privileges? |
| Users | Is this a private experiment, an internal tool, or a distributed product? |
| Complexity | Are there substantial dependencies, interfaces, concurrency or persistent formats? |
| Lifetime | Is repeated use or ongoing maintenance reasonably expected? |
| Environment | Which platforms and configurations actually need support? |
| Obligations | Are there existing release, security, contractual or regulatory requirements? |
| Budget | How much effort is justified by the immediate benefit? |

A short task with high consequences can require substantial verification, while a longer low-risk experiment may remain suitable for a lightweight profile. Risk determines safeguards; the profile determines the process framework. A risk assessment may rule out a profile altogether.

No automatic scoring system is required for the first RDS implementation. When uncertainty is significant, narrow the scope, use an isolated environment, or select a more suitable profile.

## 6. Common engineering principles

All profiles share a commitment to responsible engineering, applied in proportion to the task.

1. Implement the agreed behavior correctly and handle foreseeable errors.
2. Prefer simple, readable code and meaningful names.
3. Separate concerns where doing so improves understanding or testability.
4. Use clear interfaces and explicit assumptions; avoid hidden global effects.
5. Explain non-obvious decisions and constraints in comments or concise documentation.
6. Avoid unnecessary abstraction and prefer justified, trustworthy dependencies to either indiscriminate dependency use or avoidable bespoke implementation.
7. Protect user data, credentials and existing system state.
8. Verify behavior using evidence appropriate to risk and intended use.
9. Make execution, build and test procedures understandable and repeatable to the extent required.
10. State known limitations honestly and distinguish verified behavior from assumptions.

When modifying software, preserve existing supported behavior and unrelated user changes. Identify the starting state, review the final diff and run relevant regression checks. Do not silently destroy work or weaken acceptance criteria to make an implementation appear correct.

SOLID, separation of concerns and other architectural principles are tools for achieving these outcomes, not reasons to create unnecessary layers. A short script can have sound architecture without adopting a multi-package framework. Conversely, a small codebase is not necessarily a simple or low-risk system.

**Build disposable products when appropriate, not deliberately disposable engineering.**

## 7. The Minimum Commitment Principle

Commit only to the functionality, interfaces, environments and lifecycle obligations needed for the current objective.

Do not add a plugin system for hypothetical plugins, multiple platforms without a concrete need, a stable public API without a consumer, or a complex configuration framework for a tool adequately served by arguments.

The same principle applies to process: do not introduce formal assignments, extensive architecture records, translation projects, CI matrices, audits or metric systems merely because they might be useful someday.

This is related to YAGNI (You Aren't Gonna Need It), applied to both software and the development process.

Minimum commitment is not a prohibition against simple design choices that keep future options open. It is a prohibition against paying for unnecessary future capabilities today.

## 8. The Development Contract

Before implementation, establish a small, explicit agreement. It may be part of the task prompt, a README section, or a dedicated short file. R0 may need only a few lines; R1 should remain compact.

The contract identifies:

- The problem and intended outcome.
- The selected profile, intended users and target environment.
- Required behavior and meaningful acceptance conditions.
- Explicit exclusions and essential safety constraints.
- The effort estimate, authorized limit or review boundary, and any agreed optional change allowance.
- Required verification, documentation and completion criteria.
- Who can approve changes to scope, budget or profile.
- Authorized actions and environments, where relevant: development is not permission to install, deploy, publish or execute against live systems.

Example (illustrative, not a mandatory template):

```text
Objective: Convert one defined CSV format into JSON.
Profile: R1 — Rapid
Environment: Python 3 on Debian Linux
Effort: 3 hours estimated; 4 hours authorized
In scope: UTF-8 input, header mapping, valid JSON output, useful errors
Out of scope: GUI, Excel, networking, other platforms
Safety: Do not silently overwrite an existing output file
Checks: Valid conversion, malformed input, Unicode, existing output
Delivery: Script, tests, --help, --version, concise README
Done: Agreed behavior works; checks pass; limitations are stated
Changes: Optional additions go to backlog unless explicitly approved
```

The contract is a decision aid, not a miniature requirements bureaucracy. Its purpose is to make the destination visible and prevent accidental changes to it.

## 9. Scope Guard

The Scope Guard detects divergence from the Development Contract. It applies throughout implementation, not just during initial planning.

Review the scope whenever a new feature, dependency, target platform, data format, external interface, substantial refactor, qualification activity or documentation obligation is proposed.

The Scope Guard also detects cumulative expansion. Ten small additions are not necessarily a small change when their costs are combined.

If the agreed objective is still achievable without the proposed work, that work should not silently become part of the current delivery. Record the idea and apply the Requirement Brake.

Reassess when repeated repairs or an unavailable prerequisite undermine a credible completion path. At the authorized limit or when meaningful progress stops, preserve the current state and report options instead of silently extending effort.

Discovery of a defect or hidden prerequisite is not automatically scope creep. The original objective may require work that was not foreseeable during planning.

## 10. Requirement Brake

The Requirement Brake is the central mechanism for deciding whether newly discovered or proposed work belongs in the current delivery.

It is a brake on implementation, not on creativity. Developers are encouraged to discover and record new ideas. They are not encouraged to implement every idea immediately.

### 10.1 Three practical questions

1. Can the originally agreed objective be achieved correctly and safely without this change?
2. Would deferring it create a material risk, violate an existing obligation, or cause a concrete and significant avoidable cost?
3. Is the immediate benefit sufficient to justify the full additional implementation, verification, documentation and maintenance cost?

A new requirement should not be judged solely by how attractive it sounds or how few lines of code it requires. A quick necessity, safety, proportionality and authorization check is usually enough; detailed classification is for material or uncertain decisions.

### 10.2 Proposed classification

| Class | Meaning | Default disposition |
| --- | --- | --- |
| A — Critical | Material safety, security, data integrity or correctness issue | Assess and resolve or contain before affected use or delivery |
| B — Essential | Necessary to satisfy a concrete existing acceptance condition or obligation | Include the smallest sufficient solution within authorization; replan when needed |
| C — Beneficial | Useful improvement without a necessary role in the current objective | Defer by default; include only within an explicitly allowed change budget and risk boundary |
| D — Future enhancement | Additional capability, platform or use case | Record in backlog |
| E — Strategic change | Alters objective, architecture commitments, audience or lifecycle substantially | Require an explicit owner decision and possibly a profile change |

Classification depends on context. Support for an additional input encoding is essential if the original input data uses that encoding, but optional if it serves only hypothetical future users.

An issue can have both critical and strategic implications. In that case, contain the immediate risk without automatically authorizing a broader redesign. Assess the longer-term change separately. Necessity, urgency and authorization are distinct: a genuinely urgent new need may justify a scope decision but does not automatically authorize expansion. Link claims of necessity to an existing acceptance condition or obligation, and claims of criticality to a credible consequence.

### 10.3 When the brake must engage

The proposed mandatory review triggers are:

- The agreed objective, target environment or user population changes.
- A new external dependency or persistent interface creates additional commitments.
- A change affects trust boundaries, privileges, important data or destructive operations.
- A change introduces substantial architectural work or qualification obligations.
- The current estimate threatens the agreed budget or completion conditions.
- Cumulative optional work exceeds its permitted allowance.
- An agent proposes a new process artifact or development phase not required by the selected profile.
- The project has met its Definition of Done and further work is proposed.

These triggers require a short decision, not a committee, formal change request or separate assignment. Routine in-scope implementation and verification remain delegated; defer optional work by default and continue independent safe in-scope work when a material decision is pending.

### 10.4 Decision procedure

```text
New requirement or proposed activity
  |
  +-- Material safety/correctness issue?
  |     -> Contain or correct; block affected delivery if unresolved.
  |
  +-- Necessary for the agreed objective?
  |     -> Include minimum sufficient work within authorization;
  |        replan if necessary.
  |
  +-- Within an explicitly permitted optional allowance,
  |   no new material commitments, and core delivery not at risk?
  |     -> May include before completion.
  |
  +-- Otherwise
        -> Defer to backlog, or request explicit owner approval.
           Reclassify only if the new objective warrants it.
```

The owner may approve additional work, exchange it for other scope, extend the budget, initiate a separate increment, or change the profile. Necessary safety measures cannot simply be voted away. If safe delivery is not achievable within the budget, the permitted outcomes include reducing scope, containing the risk, obtaining a revised budget or withholding delivery.

### 10.5 Functional and process brakes

The same decision procedure governs two forms of expansion.

| Functional expansion | Process expansion |
| --- | --- |
| New commands or output formats | New document hierarchies |
| Additional platforms | Additional build or qualification matrices |
| New interfaces or user groups | Formal assignments and approval stages |
| Speculative architecture | New audit and metric systems |

Required verification remains required. The process brake rejects unnecessary process artifacts, not valid technical evidence. Credible adverse findings from optional checks must also be assessed according to their relevance and risk; neither automatic suppression nor automatic project expansion is justified.

### 10.6 Change budget

An optional change budget may reserve a small portion of planned effort for minor improvements. For example, a four-hour R1 project could reserve roughly 10% for optional work. This percentage is an experiment, not a normative rule.

The allowance is part of the total budget, not extra time. Estimate implementation, testing, documentation and foreseeable maintenance costs; approximate ranges are adequate. Distinguish planned effort from elapsed calendar time, and reserve capacity for verification and completion. Track cumulative optional changes without introducing detailed timekeeping or claiming elapsed time that cannot be measured.

If no allowance has been agreed, optional additions go to the backlog unless explicitly approved. The allowance never authorizes a strategic change or an expansion of safety risk. Defect correction and necessary safeguards are not optional enhancements; they may still require an explicit budget or scope adjustment.

### 10.7 Example decisions

| Project | Newly proposed or discovered work | Decision |
| --- | --- | --- |
| CSV converter | Corrupted output for valid Unicode input | Essential correction |
| CSV converter | Support for spreadsheet formats | Defer unless required by the original objective |
| Backup utility | Silent overwriting of existing backups | Critical safety issue |
| Backup utility | Graphical interface | Future enhancement |
| Calculator | Incorrect result in a supported operation | Required correction |
| Log analyzer | A malformed record crashes the scan | Correct according to agreed input/error policy |
| Log analyzer | Web dashboard and user management | Strategic change |
| Small CLI tool | Additional operating systems | Defer unless explicitly in scope |
| Small CLI tool | Extensive multilingual documentation | Apply process brake |

A concrete urgent new need can justify changing the current contract; urgency is established by actual consequences and use, not by enthusiasm or the mere fact that an idea is new.

## 11. Verification and documentation

RDS favors useful evidence over ceremonial evidence. The informative evidence examples in [CONCEPT.md](CONCEPT.md#82-evidence-review--informative-not-additional-requirements) illustrate how ordinary project artifacts can demonstrate candidate requirements; they are not a mandatory compliance matrix.

For a typical R1 utility, a compact test set might cover:

| Test | Purpose |
| --- | --- |
| Happy path | Demonstrate the main intended behavior |
| Boundary case | Verify an important limit or edge condition |
| Error path | Verify invalid inputs or predictable failure handling |
| Safety case | Verify that forbidden side effects do not occur |

Verify the delivered source or artifact and relevant environment, not an earlier revision or stale build. Derive expected results from the agreed behavior, not the current implementation; correct demonstrably wrong tests with a reason, never weaken them merely to get a pass. Review relevant test and configuration changes and preserve existing behavior. Required checks that are unavailable, skipped or unexecuted are not passes.

Choose tests based on actual behavior and risk. Three or four tests cannot establish the correctness of an arbitrarily complex program. Additional independent checks, integration tests, static analysis, sanitizers or recovery exercises may be necessary.

For tools that modify data, prefer bounded operations, explicit overwrite policies, isolated fixtures, dry-run modes where meaningful, and a recovery strategy appropriate to the consequences. A dry run is not proof of atomicity or absence of all side effects.

A concise README should tell users what the tool does, how to build or run it, how to test it, and which constraints matter. CLI help should match actual behavior. A central version identifier is preferable to conflicting hard-coded versions. Do not advertise unsupported platforms as tested.

Formal evidence, extensive manuals, translations, CI and release audits are introduced when required by the applicable profile, actual risks or external obligations. They are not automatically prerequisites for every R1 tool.

## 12. Stop When Done

Completion is determined by the agreed objective, not by the absence of possible improvements.

A typical R1 Definition of Done is satisfied when:

- The agreed core functionality is implemented.
- The tool builds or runs in the agreed environment.
- Required tests and safety checks pass.
- Relevant limitations and residual risks are disclosed.
- Essential user instructions and version information are available.
- No unresolved issue prevents the intended safe use.

DONE requires all applicable mandatory obligations as well as agreed acceptance and delivery conditions. Once these are met, stop the current increment and report the result, even if budget remains. Optional ideas remain in the backlog. Distinguish DONE, BLOCKED, INCOMPLETE and STOPPED outcomes as appropriate; missing required verification is not a pass. A known blocking failure must not be reported as successful completion. Distinguish implementation completion, verification completion and readiness for intended use. A subsequently discovered credible defect warrants risk assessment and, where necessary, containment or a new remediation increment.

Delivery may mean a locally usable tool rather than a public release. The contract determines which evidence is required for each. Never imply comprehensive product qualification merely because a rapid increment was completed.

**A completed small tool is more useful than an indefinitely unfinished larger tool.**

## 13. Migration by Design

RDS must keep the path to the full SASD Development Standard open. A rapid implementation should not require wholesale replacement merely because it was created under a lightweight process. This is a design intention, not a guarantee that every implementation will be suitable for reuse.

Keep future options open through comprehensible code, limited dependencies, separable logic, testable behavior, clear interfaces, version history where appropriate, and truthful documentation of assumptions. Do not implement hypothetical future functionality or build unused framework layers to demonstrate migration readiness.

A project may move directly from R0 or R1 to R3; intermediate profiles are not mandatory. A useful R1 tool may also remain R1 throughout its lifetime if its actual use and risk continue to justify that choice.

Migration is a conscious owner decision, commonly prompted by expanded distribution, substantial complexity, operational importance, maintenance commitments or a need for more systematic assurance.

A lightweight migration procedure is:

1. Record the current baseline, intended new use and applicable target standard version.
2. Assess gaps against the target profile, including risks, architecture, requirements, tests, documentation and release evidence.
3. Retain compliant code and evidence; refactor or replace only where justified.
4. Add missing requirements and qualification activities using the actual target standard.
5. Resolve blocking findings and obtain the required approvals before making claims of compliance.

Previously completed work does not automatically satisfy a new qualification requirement. Existing evidence may be reused if its provenance, applicability and adequacy can be established. Retrospective documentation must be identified as retrospective; do not fabricate historical reviews, test results or decisions.

Migration must not interrupt delivery of a completed lower-profile increment unless a genuine risk or obligation makes that necessary. A failed gate must not be bypassed by lowering the profile.

## 14. Human and AI-assisted development

RDS is intended for both conventional and agent-assisted development. It is particularly important when a coding agent can generate large amounts of code, plans and documentation faster than the owner can evaluate the consequences.

An agent working under RDS should:

- Read and follow the agreed profile, objective, exclusions and acceptance conditions.
- Choose the simplest sufficient implementation and perform required verification.
- Distinguish discovered defects, essential requirements and optional ideas.
- Apply the Requirement Brake before expanding functionality or process.
- Report material blockers, uncertainty and estimated consequences honestly.
- Continue independent in-scope work when possible instead of repeatedly requesting approval for routine details.
- Request an explicit decision for scope, budget or profile changes.
- Avoid unsolicited additional assignments, documentation programs and infrastructure.
- Stop once the agreed Definition of Done is met.

A concise brake notification may suffice:

```text
Requirement Brake
Proposal: Add a second input format.
Classification: D — Future enhancement.
Reason: Not required by the current objective.
Impact: New parser, error cases and compatibility tests.
Recommendation: Defer; finish the agreed format first.
Decision needed only if the owner wishes to expand this increment.
```

An explicit change decision authorizes the agreed change, not unlimited follow-on expansion. Discussion, expressions of interest, backlog entries and silence are not implementation authorization. Where a new instruction materially changes the contract, state the impact and establish the revised scope before proceeding. Preserve the authorized baseline across agent handoffs. Agents must not suppress diagnostics, invent successful verification results, or relax existing acceptance criteria to claim completion.

## 15. Example delivery workflow

| Step | Action |
| --- | --- |
| 1. Define | State the problem, profile, exclusions, budget and acceptance criteria. |
| 2. Design | Select the smallest adequate architecture and safety measures. |
| 3. Implement | Build only the agreed core functionality. |
| 4. Verify | Run targeted tests and required risk-based checks. |
| 5. Deliver | Provide usable software, essential instructions and known limitations. |
| 6. Stop | Record completion; defer additional ideas or initiate a separately approved increment. |

The Scope Guard and Requirement Brake operate throughout. If new information invalidates the plan, revise it explicitly rather than silently extending it.

A checkpoint around three quarters of planned effort may help identify threatened delivery early; it is a suggested practice, not a mandatory time-tracking mechanism.

## 16. Repository strategy and current scope

This repository is the initial home of the SASD Rapid Development Standard. It is deliberately separate from the existing SASD Development Standard during conceptual development and practical validation.

The initial work is to establish a shared CORE with stable requirement IDs and separate R0 and R1 profile specifications, outline R2, describe the R3 relationship, and validate the Scope Guard, Requirement Brake, completion criteria and migration approach. English is the intended normative language of RDS; adoption and ratification are separate from draft publication. A project adopts an identifiable revision, not an automatically changing branch. The concise Quick Start guides application without requiring developers to read the full design rationale. R2 is deferred until the initial profiles provide useful practical evidence.

The following remain outside the initial implementation scope: a project initializer, automated profile selector, requirements management software, extensive audit infrastructure, mandatory metric collection, a full template library and repository consolidation.

These are possible future ideas, not commitments. Even RDS must satisfy its own Requirement Brake. No additional repository, automation or documentation hierarchy is required merely to establish this concept.

The next useful milestone is a compact, applicable draft that can be tried on real small projects. Practical experience should determine which rules need refinement, rather than attempting to specify every conceivable situation before the first use.

## 17. How success will be evaluated

RDS is successful if developers reach their intended solution faster while preserving appropriate engineering quality and safety. Useful observations include planned versus actual effort, whether the original objective was reached, avoidable scope changes, process overhead, meaningful test results, and difficulties encountered during maintenance or migration.

No empirical improvement is claimed at this stage. Compare real pilot experiences before establishing mandatory metrics or numerical targets. If the standard itself becomes an obstacle to rapid development, simplify it while retaining its essential safeguards.

## 18. RDS manifesto

The enduring values and ten principles of the RDS are maintained in [MANIFESTO.md](MANIFESTO.md). The design rationale and working decisions are maintained in [CONCEPT.md](CONCEPT.md).

**Unlimited ideas. Limited implementation.**

**Minimum necessary process. Appropriate engineering quality.**

---

SASD Rapid Development Standard (RDS) — initial concept, December 2026.

This document is the initial project foundation. Detailed profile obligations, classification thresholds, change-budget defaults and compatibility with the established SASD Development Standard remain subject to review and practical validation. The repository contains an existing MIT LICENSE; release licensing policy confirmation remains open. This README establishes no external certification or normative release.
