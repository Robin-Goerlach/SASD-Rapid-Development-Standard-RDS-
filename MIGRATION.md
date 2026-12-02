# Migration from RDS to the SASD Development Standard

> Informative bridge, not a normative profile, waiver, migration approval or conformance statement. R0 and R1 remain unratified candidates; R2 is not available. R3 refers to the applicable SASD Development Standard (SDS).

## 1. Purpose and reference basis

Develop rapidly when possible. Preserve engineering value. Adopt additional obligations when justified.

This guide connects the RDS promotion mechanism (CORE-002/009/020 and [CONCEPT.md](CONCEPT.md)) to the existing SDS legacy migration process. It does not duplicate that process or establish an equivalence mapping.

Reference basis for this author assessment: RDS commit [9264ae2](https://github.com/Robin-Goerlach/SASD-Rapid-Development-Standard-RDS-/tree/9264ae2383a4766d61d2119521877f418d63d7f8) and SDS commit [f12e2c0](https://github.com/Robin-Goerlach/SASD-Development-Standard/tree/f12e2c038205892107440b4a58bfd41f21214036). Relevant SDS documents are linked below at that revision. The SDS status identifies an Approved normative baseline 0.9.0 within the Version 1.0 Specification Candidate, not a released stable 1.0. Select and verify the actual applicable target revision at migration time.

## 2. Authority and applicability

Where SDS obligations already bind a project, RDS methods may simplify work only within those obligations. Adopting RDS does not remove a release gate, security requirement, contractual commitment or existing SDS classification. A project governed by SDS cannot escape its requirements by naming an increment R0 or R1.

For projects without such obligations, assess RDS suitability and obtain the required owner authorization. The organization-wide boundary between SDS-governed and RDS-only projects still requires an explicit governance decision. Uncertainty about applicability is not permission to assume RDS-only status. Resolve the affected issue before proceeding; neither repository is amended by this guide.

SDS normative documents are authoritative in German; the RDS candidate uses English. Apply each standard's actual authority and language rules. SDS exceptions are governed by its [exception process](https://github.com/Robin-Goerlach/SASD-Development-Standard/blob/f12e2c038205892107440b4a58bfd41f21214036/docs/40-governance/EXCEPTIONS.md), not by an RDS scope decision.

## 3. When to reassess

Typical triggers are new users, public distribution, persistent data or interface commitments, privileged or production operation, increased risk, integration complexity, binding obligations and sustained maintenance. Reassess even if no code changes. A version increment, elapsed time or line count alone does not require promotion.

A completed R1 tool can remain R1 if its use remains suitable. A project may move directly to SDS without passing through R2. If the present use becomes unsafe, contain or restrict it rather than waiting for migration.

## 4. Target classification

Use SDS [Project Classification](https://github.com/Robin-Goerlach/SASD-Development-Standard/blob/f12e2c038205892107440b4a58bfd41f21214036/docs/30-processes/PROJECT-CLASSIFICATION.md) (PROC-REQ-100–141) and [Quality Levels](https://github.com/Robin-Goerlach/SASD-Development-Standard/blob/f12e2c038205892107440b4a58bfd41f21214036/docs/10-core-standard/QUALITY-LEVELS.md). Determine separately:

- Size (Small, Medium, Large) and intended lifetime.
- Quality level (Minimum, Recommended, Production), including necessary domain-specific elevation.
- Risks, data, exposure, privileges, recovery and external obligations.
- Applicable Core and technology/project profiles, artifact depth and review authority.

There is no automatic R0-to-Minimum, R1-to-Recommended or R2-to-Production mapping. Recommended is the SDS suggested default for public or long-maintained projects; Production needs consideration for external users or critical commitments. QL-006/007 specify stronger safety-related obligations for particular risks and productive systems/data. Obtain classification approval before migration; PROC-REQ-136 requires at least a temporally separate structured self-review for a solo developer.

## 5. Preserve the baseline and reuse evidence

Identify source and artifacts, actual environment, supported behavior, existing failures, local user changes and recovery route. Assess existing evidence for provenance, relevance, coverage and current validity against specific target requirements.

| Existing RDS information | Potential SDS use |
| --- | --- |
| Authorized contract, exclusions and assumptions | Project brief, scope and classification inputs |
| Source, interfaces and dependencies | Architecture and technical assessment inputs |
| Version history and identified test results | Behavior baseline, regression and traceability evidence |
| README and handoff | Usage, known limitations and maintenance inputs |
| Findings and material decisions | Risk assessment, gap backlog and decision history |

Reuse is conditional, not automatic compliance credit. A newly performed review may demonstrate present adequacy but cannot create historical approval or evidence. Missing required checks remain gaps. Recheck affected behavior when configuration, environment, code or intended use changes.

## 6. Assess gaps and execute through SDS

Follow the SDS [Legacy Migration Process](https://github.com/Robin-Goerlach/SASD-Development-Standard/blob/f12e2c038205892107440b4a58bfd41f21214036/docs/30-processes/LEGACY-MIGRATION.md), not a parallel RDS migration lifecycle.

The process covers inventory and baseline (PROC-REQ-400–405), classification and assessment (406–411), stabilization (412–417), reversible waves (418–424), implementation and regression (425–431), relevant data/operation controls (432–437), and review/closure (438–444). Prioritize gaps by actual risk and dependencies. Keep functional expansion distinct from standards alignment where practical. Respect SDS requirements for decisions, exceptions, reviews and evidence. Do not restructure working code just to resemble a template (427).

Additional obligations depend on the target: classification approval, assessed applicability, architecture and test strategy, release controls, maintenance and security evidence may need to be added. Consolidate artifacts where SDS permits; compact presentation does not waive required content.

## 7. Worked example: P2 converter (hypothetical)

The [P2 author experiment](PILOT-RESULTS.md) retained commit `319aa44c8a5914e68e8c5376be130c30271fd682`, 22 passing automated test methods, source history and a concise README for isolated Debian/Python use. Suppose the owner later proposes public distribution and long-term maintenance.

Small and Recommended are plausible preliminary classifications, Core an obvious starting profile; assess actual risks and verify the classification rather than assuming it. The existing code and tests could supply a behavior baseline. Review public input risks, licensing, supported environments, requirements/architecture, test adequacy, release and maintenance responsibility. Resolve applicable gaps before wider use. No new parser, GUI or platform support is implied by migration.

This is not an executed migration, release approval or formal RDS/SDS conformance assessment. P2's formal pilot activation limitations remain visible.

## 8. Completion and claims

RDS DONE describes an increment, not SDS alignment. SDS distinguishes Not Assessed, Assessment in Progress, Partially Aligned, Aligned with Exceptions and Aligned. Formal alignment depends on the applicable published standard version and its Approved documents, assessed requirements and valid evidence. For the referenced Specification Candidate, describe a preliminary assessment against the identified baseline, not stable SDS 1.0 conformity.

Complete migration through the applicable SDS process, including target reassessment, unresolved gaps/valid exceptions and release or operational authority where relevant. Keep historical RDS work intact. No automatic equivalence, retrospective qualification, mandatory new RDS artifact or additional development profile follows from this guide.

Independent review of the bridge and an actual authorized migration remain open.
