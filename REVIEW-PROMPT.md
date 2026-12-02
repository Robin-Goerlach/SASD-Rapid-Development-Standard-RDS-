# Independent RDS candidate review — Codex task

> Prepared task, not a standing authorization. Execute only when the owner explicitly requests this review. Read-only review of the RDS repository; do not implement fixes or pilot software.

## Objective and boundary

Evaluate whether the candidate CORE plus R0/R1 is clear, internally consistent, verifiable, proportionate and sufficiently robust for controlled pilots. Challenge the author's design; do not assume that previous author reviews establish correctness. The standard is not ratified.

Follow AGENTS.md. At the start, record the exact committed revision to review (use the owner-selected commit, otherwise the current checked-out HEAD). Inspect workspace status without changing it. Review files from that one immutable revision; do not mix working-tree edits or later commits. Report any unavailable files, unreviewed areas or access limitations. Do not fetch/install dependencies, execute repository-provided scripts, modify files, create commits, push, publish or change the SDS repository. Read-only local inspection and lightweight document checks are permitted.

## Review sequence

1. Read CORE.md, profiles/R0.md, profiles/R1.md and QUICKSTART.md first. Independently assess all numbered requirement blocks and the application/authority rules, including normative language, conditional applicability and completion states. Record initial findings before reading the author's rationale and scenario conclusions.
2. Compare with README.md, MANIFESTO.md, CONCEPT.md, AGENTS.md and BACKLOG.md. Treat GOVERNANCE.md as an unadopted maintainer-policy proposal; flag contradictions with the candidate, not missing implementation of proposed release procedures. Check internal references, stable IDs, responsibilities, precedence, consistency and whether informative text inadvertently introduces or weakens obligations. Examine author examples as hypotheses, not evidence. After recording initial findings, read PILOT-RESULTS.md; distinguish original logs, author rechecks, untested mechanisms and formal activation limitations. If pilot archives are unavailable, do not claim independent software verification.
3. Construct your own counterexamples. Consider: unauthorized scope expansion despite a change allowance; necessary work beyond budget; missing or failed required checks; stale builds; weakened tests; existing failures and concurrent user edits; unsafe execution authority; agent handoffs; ambiguous profile eligibility; optional findings; and premature completion. Assess the cost of the rules for a genuinely small R0/R1 task. Seek the smallest correction, not a larger process.
4. Evaluate the stated SDS boundary and migration approach in MIGRATION.md, including the unresolved applicability question, classification, evidence reuse and alignment claims. R2 is an open design hypothesis, not a normative review target. If the existing SASD Development Standard is accessible with read-only authority, inspect only the relevant classification, entry and migration rules, identify their revision, and report mismatches. Otherwise state the limitation. No full normative equivalence claim is requested.

## Deliverable

Return the findings in the review response, not in new repository files. Include:

- Exact reviewed revision, actual files and checks inspected, and limitations; distinguish tool observations from reasoning.
- Findings ordered by consequence: BLOCKER (credible unsafe or false delivery, or inability to apply the candidate responsibly), MAJOR (material ambiguity, contradiction or avoidable burden), MINOR (limited clarity or editorial issue). For each, cite path and requirement ID or section, quote only the necessary wording, explain a concrete failure scenario, and propose the smallest viable correction.
- Coverage of CORE, R0 and R1, including applicability and any unreviewed obligations. A grouped coverage summary is sufficient; do not manufacture findings or a mandatory compliance matrix.
- A concise assessment of both under-engineering and over-engineering, and the remaining questions best answered by actual pilots.
- One recommendation: READY FOR BOUNDED PILOTS, READY AFTER SPECIFIED CORRECTIONS, or NOT READY. This is a review recommendation, not ratification, certification or pilot authorization.

Stop after one complete review pass. If a necessary prerequisite or the authorized review boundary is reached, return partial findings and the actual blocker rather than silently expanding the assignment. Do not edit the standard even if a defect is found. The owner will decide which corrections to authorize.

No access to the prior ChatGPT design conversation is needed. The repository and this task define the review.
