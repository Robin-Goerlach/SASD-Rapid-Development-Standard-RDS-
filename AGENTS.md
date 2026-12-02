# AGENTS.md — Maintaining RDS

These instructions govern work on this repository, not software projects that adopt RDS. They are repository-local maintenance instructions, not a normative RDS profile.

**RDS shall be as professional in its design as the SASD Development Standard, while remaining as simple as possible in its application.**

## Work within the authorized increment

- Identify the owner-authorized objective, boundaries, expected outcome and current revision. Do not infer implementation authority from brainstorming, a backlog item, a draft requirement or approval of an unrelated task.
- Proceed independently with routine in-scope work. Before a material change to scope, obligations, architecture, effort or publication, explain the impact and obtain authorization. Defer optional ideas by default. Continue safe independent work where possible.
- Protect existing files, user edits, approved decisions and history. Inspect the relevant starting state; do not overwrite concurrent work or perform destructive cleanup. Use only authorized repositories and actions.
- Do not silently relax acceptance criteria, invent evidence or report a proposal as approved. Stop affected work when a required decision is missing, a material risk remains unresolved or progress is no longer credible within authorized effort.

## Document responsibilities

| File | Role |
| --- | --- |
| README.md | Overview, motivation and navigation; informative |
| MANIFESTO.md | Enduring values; informative |
| CONCEPT.md | Design rationale, proposed mechanisms and open decisions; informative |
| CORE.md | Candidate shared normative rules |
| profiles/R0.md, profiles/R1.md, later profiles/R2.md | Candidate profile-specific normative rules |
| QUICKSTART.md | Practical entry path; informative, no additional requirements |
| BACKLOG.md | Open or deferred work, not authorization |
| REVIEW-PROMPT.md | Prepared read-only independent review task; execute only upon owner request |
| PILOT-RESULTS.md | Informative author-experiment evidence and limitations; no new obligations or conformance claim |
| MIGRATION.md | Informative bridge to the applicable SDS migration process; no waiver or equivalence claim |
| GOVERNANCE.md | Proposed standard-maintenance and release policy; not adopted, no release authorization |

Candidate specifications are not ratified merely because they are committed to main. A named RDS pilot explicitly adopts the complete CORE and selected profile at the same identifiable revision; selective adoption is RDS-inspired development. Only the owner may approve ratification, material policy decisions and release. R3 remains governed by the applicable SASD Development Standard; do not modify that repository under an RDS task.

## Editing and verification

- Use English for RDS documents. Keep normative candidate requirements in CORE and profiles, with stable IDs; never reuse an identifier for a different obligation. Prefer one clearly testable obligation per ID where practical.
- Keep shared requirements in CORE. Profiles add detail without silently waiving CORE. Examples and prompts must not create obligations.
- Apply the Requirement Brake to documentation, tools and process as well as features. Add no new file, automation or hierarchy unless needed for the authorized increment.
- Check changed text against related documents, local links, requirement identifiers, status labels and actual repository state. Review the diff, preserve relevant previous behavior, and report actual checks and limitations. Do not claim independent review or pilot validation unless performed.
- On completion, summarize changed files, revisions, checks and open decisions. Stop. Further work needs a new authorized increment.

The intended initial scope is CORE, R0, R1, a concise entry path and bounded practical validation. R2, automation and repository consolidation remain deferred until justified.
