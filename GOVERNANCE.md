# RDS Release Governance — proposal

> Informative design proposal, not an adopted governance policy, normative profile, license change, release approval or implementation authorization. Existing AGENTS.md instructions and applicable obligations remain in force. Only the owner can approve material policy and release decisions.

## 1. Purpose and scope

Protect the identity, meaning and integrity of published RDS revisions while keeping maintenance proportionate. Governance of the standard is distinct from application of the standard: an R0 developer need not perform the standard maintainer's release process.

This proposal draws on the SDS [versioning](https://github.com/Robin-Goerlach/SASD-Development-Standard/blob/f12e2c038205892107440b4a58bfd41f21214036/docs/40-governance/VERSIONING.md) and [change process](https://github.com/Robin-Goerlach/SASD-Development-Standard/blob/f12e2c038205892107440b4a58bfd41f21214036/docs/40-governance/CHANGE-PROCESS.md), without importing their full machinery. It does not amend SDS.

## 2. Authority and status

Proposed distinction:

| State | Meaning |
| --- | --- |
| Working draft | Design under development; no ratified obligations |
| Review candidate | Identified snapshot submitted for review or explicitly authorized pilots; not a stable release |
| Release candidate | Owner-authorized pre-release snapshot, evaluated against the intended release scope |
| Stable release | Owner-ratified normative set published at an exact revision after applicable release conditions are satisfied |
| Superseded or withdrawn | Previously published snapshot remains identifiable; status, reason and successor or recommended action are visible |

These are proposed standard-level states, not a workflow engine or additional project completion states. The current RDS remains an unratified candidate. A commit, passing test, completed pilot, review recommendation or tag alone does not establish ratification.

The proposed authoritative set is CORE.md and the explicitly included profile documents at one release commit, with English as authoritative language. Identify the applicable governance rules separately for maintainers. Informative material, translations, prompts and tooling cannot create or waive project requirements. No R2 support is claimed until specified and validated. R3 remains the applicable SDS; the cross-standard applicability decision is still open.

## 3. Versioning and adoption

Propose a single standard-level MAJOR.MINOR.PATCH version; do not introduce independent document version counters unless needed. Before a stable release, use exact commit identities or explicitly labeled pre-1.0 snapshots; incompatible changes remain possible. A release candidate could use 1.0.0-rc.N if the owner chooses a 1.0.0 target. No version number is assigned here.

For stable versions, define compatibility by the obligations and outcomes of existing correctly conforming projects within their previously supported scope:

- PATCH: editorial corrections or clarifications that do not change normative obligations.
- MINOR: compatible additions, e.g. an optional profile that does not alter existing profiles or obligations.
- MAJOR: a change that invalidates a previously correct application in its previously supported scope, including a new mandatory obligation where it has that effect.

If compatibility is uncertain, do not classify a change as harmless merely because its textual diff is small. A security correction is urgent, not automatically compatible; classify its actual impact and publish appropriate advice. No blanket security exception to versioning is proposed.

A proposed release uses an annotated tag referring to the exact approved commit. Do not silently move a published tag, replace its meaning or mix profile files across revisions. Projects retain their adopted revision; adoption of a successor requires a deliberate decision and relevant gap assessment. Pinning a revision does not justify ignoring credible hazards or newly binding external obligations.

## 4. Change control

Use one compact change record in an existing issue, pull request or commit-linked note: problem and evidence, affected IDs, proposed correction, impact on existing users and profiles, proportionality, compatibility, verification, decision and intended release. Avoid parallel registers. Retain the identity of the decision maker.

Editorial changes do not alter normative meaning. A material change needs owner authorization and review; consider adverse cases and practical evidence, then check related documents and actual diff. Preserve stable IDs for the same obligation, identify meaningful revisions, and never recycle retired IDs for unrelated obligations. If a replacement changes the identity of an obligation, identify its predecessor and successor.

Keep the review basis fixed while a review is in progress. Corrections can be proposed separately; material changes require review of the affected new candidate and regression of relevant findings. Emergency advice may be issued with appropriate authority; urgency is not permission to silently amend a ratified revision.

## 5. Proposed release readiness

Before the first stable release, the owner would evaluate a compact release decision against:

- Defined scope, authoritative language, exact normative documents and revision; applicability boundary with SDS resolved for the intended use.
- Independent review of the applicable candidate; material findings resolved or demonstrated not to block the intended scope. No open safety or integrity blocker.
- Explicitly authorized practical pilots with retained actual evidence, including verification and appropriate maintenance/handoff coverage. Author experiments alone do not establish independent validation or formal adoption.
- Relevant post-correction rechecks, consistency, IDs, internal references, status and reproducible identification of release content.
- License and rights-holder policy confirmed; known limitations and deferred profiles disclosed.
- Explicit owner approval of the release scope, version and exact commit; publication authority separate from drafting.

These proposed conditions are for the standard maintainer, not a new R0/R1 compliance checklist. A measured productivity improvement is a research question, not an automatic gate; make no quantified speed claim without suitable evidence.

One concise release record in release notes or an existing versioned document could retain version/date, approved commit, normative file set, review and pilot references, actual checks, limitations, changes and migration advice, owner decision and status. An additional approval manifest, register, validator or document hierarchy is not proposed. A release candidate would use the same relevant checks as the intended stable release; approval must correspond to the final content, including material changes since review.

## 6. Licensing and publication

The repository already contains [LICENSE](LICENSE), an MIT license with its existing copyright notice. The referenced SDS repository also contains an MIT license. This is observed repository content, not a new licensing decision. Preserve the file and notice. Confirm the intended license, rights-holder wording and coverage for the eventual standard and any distributed supplementary artifacts before release. Pilot archives outside this repository are not automatically assigned a license by this proposal.

Permission to copy or modify material is distinct from authority to speak for SASD or claim conformity, certification or official release status. No license modification, new restriction, trademark policy or legal determination is made here.

## 7. Decisions still open

The provisional first-release planning scope is CORE/R0/R1, agreed by the owner and recorded in BACKLOG.md. The owner still decides whether to adopt this proposed governance model, approve the final release scope, versioning and language policy, license confirmation, cross-standard applicability and release readiness. See [PILOT-RESULTS.md](PILOT-RESULTS.md), [MIGRATION.md](MIGRATION.md) and [BACKLOG.md](BACKLOG.md).

Stop at a reviewable proposal. No release, tag, ratification, license change, R2 specification or change to CORE/R0/R1 is authorized by this document.
