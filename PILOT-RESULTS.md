# RDS Pilot Results — Author Experiments P0–P2

> Status: informative author evaluation, 2 December 2026. Not an independent review, formal pilot conformance determination, certification or ratification. The candidate specification is unchanged.

## 1. Basis and evidence

All three experiments used the complete applicable CORE and R0 or R1 candidate at [RDS revision 9292c56](https://github.com/Robin-Goerlach/SASD-Rapid-Development-Standard-RDS-/tree/9292c562c2e620fc902ccc5004cc310c65438ba1). The owner requested continuation after the proposed tasks; the author selected the precise revision, isolated workspace, effort estimates and observable implementation/verification boundary, without separate confirmation of each detail. The activation conditions in CONCEPT 13.2 therefore were not fully demonstrated. Technical completion below is not a claim of complete RDS conformance. Future formal pilots must resolve this authority gap before implementation.

The author of this evaluation also authored the standard and the software. All experiments used local synthetic data, Debian 13.3 and Python 3.13.5, without elevated privileges for the project executions, additional packages, live systems or public software release. P1/P2 used Git 2.47.3. Total development effort and process overhead were not measured. The reported durations are test-run durations only.

| Experiment | Preserved identity and evidence |
| --- | --- |
| P0, R0 exact-line counter | `count.py`, SHA-256 `87cf33e5d3608803d33743fb83aae284aa531931da12314beedc75f0933cd6e8`. Original result retained in conversation, not a separate raw log. During consolidation the same source hash was confirmed and twelve practical checks were independently rerun by the author in an unprivileged temporary workspace; all passed. This is a new execution, not reconstruction of a historical log. |
| P1, R1 CSV-to-JSON 0.1.0 | Commit `7c500b1a8b55b176482aaf58bfb7b7a2faabc31e`; source SHA-256 `bd9a2198e92b7211dead31adce9f033ad7ec0410b9508cb0d664a8df9779441e`. Original HANDOFF.md, verification.log, tracked project export and p1-baseline.bundle in RDS-P1-CSV-to-JSON.zip. |
| P2, R1 maintenance 0.2.0 | Commit `319aa44c8a5914e68e8c5376be130c30271fd682`; source SHA-256 `8f1c714833b8efc024258027b0566a27cbba962993554afd45f554e8a6048734`. HANDOFF-P2.md, baseline.log, verification.log, compatibility.log, tracked export and p2-history.bundle in RDS-P2-CSV-to-JSON.zip. |

P1/P2 source hashes and original test logs were inspected during consolidation, and the P2 Git parent relationship and clean tracked workspace were checked. The archive SHA-256 values are P1 `f03d50e5a1a81ffd425f7e7f860fb95a3343768587badbbf0ef1778e912be637` and P2 `15149e649a8a2dfbc8006c1c49a54f0046b0f872105a5ccb3c979f42a911fae7`. These archives were delivered to the owner in the conversation, not published in this repository. A reviewer without them can evaluate this summary but cannot independently reproduce every software result from this repository alone. Do not equate reported evidence with a fresh independent test run.

## 2. Observed outcomes

| Measure | P0 (R0) | P1 (R1) | P2 (R1 maintenance) |
| --- | --- | --- | --- |
| Objective | Count exact OK lines | Convert small UTF-8 CSV files to JSON stdout | Add only two-space pretty JSON output |
| Implementation lines, including blanks/comments | 39 | 57 | 58 |
| Tracked project files (P0: retained script only) | 1 | 4 | 4 |
| Original final checks | 12 practical cases reported passed | 18 automated methods passed | 22 automated methods passed |
| Baseline test run | Not applicable | New development | 18/18 before edits, 18.417 s |
| Final test duration | Not retained | 17.882 s | 23.804 s |
| Additional compatibility evidence | Not applicable | Not applicable | 8 direct old/new comparisons plus one option-order check passed |
| Technical result | DONE for tested behavior | DONE for tested behavior | DONE for tested behavior |
| Formal conformance | Not established | Not established | Not established |

P0 consolidation recheck: LF, empty file, CRLF without final newline, case/whitespace, Unicode, lone CR, invalid UTF-8, missing file, unreadable file, missing argument, extra argument and directory input all passed. Success output and error status/diagnostic/empty stdout were checked as applicable. Existing fixture bytes and the source hash were preserved. No source modification was made. This recheck is not another independent pilot.

P1 covered quoted fields, Unicode, header-only input, line endings, strings and header preservation, multiple records, escaped quotes/multiline fields, invalid header/row shapes, malformed CSV, invalid UTF-8/BOM, file access, invocation and help/version. The 18 methods include grouped cases; do not treat method count as a coverage measure. Input preservation and absence of partial JSON for rejected input were checked.

P2 preserved the P1 commit as its direct parent. The converter parsing function was unchanged. Three tracked files changed (implementation +3/-2 lines, tests +30/-4, README +6/-3). All 18 original methods were retained; help/version expectations changed only for the authorized capability/version. Four new methods cover exact default output, pretty output, empty array and rejection. Eight direct comparisons showed matching exit status, stdout and stderr bytes and unchanged input for selected success and failure cases. These observations do not prove equivalence for all inputs.

## 3. Findings and their significance

| Finding | Evidence and consequence | Disposition |
| --- | --- | --- |
| F1 — Compact contract is useful | Encoding, whitespace, input shape, failure behavior and permitted use were explicit before coding. This helped define observable checks. No comparison group establishes causal benefit. | Retain the contract concept; test independent interpretation. |
| F2 — R0 and R1 are operationally distinct | P0 retained a single script with conversation-based usage/results. P1/P2 retained Git, repeatable automation and a concise README. None needed a framework, CI or formal audit artifacts. | Retain separate profiles; evaluate actual reading and interpretation cost. |
| F3 — Verification can dominate implementation size | P1 had 123 test lines versus 57 implementation lines; P2 added four methods for a one-line net implementation increase. Tests address behavior rather than a numeric quota. | Preserve risk-based checks; no required test-count or coverage target. |
| F4 — Preservation has concrete value | P2 established the 18-method baseline, then verified the successor and direct compatibility. No parser rewrite was needed. | Keep CORE-007/015/016 and R1 regression obligations; test genuine concurrent changes later. |
| F5 — Delivery identity includes recoverability | P1 bundle exported main but no default HEAD; its documented plain clone could not select the branch. Explicit clone with -b main recovered the original commit. P2 exported main and HEAD and corrected its restore instructions. | Concrete handoff/documentation defect, corrected in P2; retain history. Do not mandate Git bundles for ordinary R1 projects. |
| F6 — Use-context risk matters | Shell redirection to the input path can truncate the file before the read-only converter starts. P1 README warns against it; P2 retains the warning. | Keep the restricted use and warning. Output-file management would be a separate feature, not a necessary expansion for this contract. |
| F7 — Activation gap in our own experiment | The owner requested continuation but exact adoption and boundary details were selected by the author. Full CORE-001 and CONCEPT 13.2 activation cannot be claimed. | Do not retroactively label the experiments formally conformant. Seek clear owner approval of concrete future contracts; investigate whether ordinary concise approval is sufficiently clear without ceremony. |
| F8 — Effort evidence absent | Test runtimes are known for P1/P2; end-to-end human/agent effort, RDS-specific overhead and comparative baseline are not. | No productivity, ROI or measured acceleration claim. Collect minimal prospective observations in a comparable task if authorized. |

The considered optional features (more input formats, GUI, type inference, output-file handling, extra platforms, infrastructure) were excluded, and P2 was a separate continuation. No genuinely competing request arrived mid-implementation. These choices illustrate the intended brake, but do not validate its response to a real urgent change or budget exhaustion.

## 4. Coverage and remaining uncertainty

The following summarizes exercised aspects, not a per-requirement compliance verdict.

| Area | Observation | Not established |
| --- | --- | --- |
| CORE-001–004: agreement and authority | Bounded tasks, environment, assumptions and exclusions retained; isolated read-only use. | Formal activation, disputed authority, real deployment decisions. |
| CORE-005–009: engineering and preservation | Simple functions, standard-library dependencies, fixture preservation, P2 baseline/history and regression evidence. | Concurrent user edits, risky recovery, external dependency/license conflicts, production data. |
| CORE-010–013: scope and progress | Limited features, explicit P2 increment, final scope review; no repeated repairs. | Actual urgent requirement, optional allowance exhaustion, credible risk escalation, hard budget stop. |
| CORE-014–018: verification and delivery | Actual practical and automated checks, identified sources/commits, preserved test intent, handoffs and stopping after task. | Required check unavailable, stale compiled binary, rejected exception, unresolved mandatory failure or aborted increment. |
| CORE-019/020: handoff and promotion | Local Git bundle restoration and continuation by author. | Independent agent handoff, profile promotion, SDS gap closure, attempted downgrade. |
| R0-001–005 | Narrow script, usage, practical checks and retained identity. | Suitability at higher risk; R0-006 changed-use trigger not exercised. |
| R1-001–009 | Bounded CLI, Git, diagnostics, help/version, repeatable tests, README and final change review. | Other environments, major safeguards, CI or other lifecycle needs; R1-010 material context change not exercised. |

Residual software limits: only Debian/Python versions stated above were tested; converter uses the Python CSV dialect and field-size limit, buffers small files in memory, and output stream failures were not separately qualified. No actual concurrent user edits were present during P2. No live or privileged operations were authorized or needed.

## 5. R2 implications — hypotheses only

R1 was sufficient for these bounded tasks, including a small maintenance increment. Larger projects may need stronger interface stability, dependency policy, integration/regression scope, release reproducibility, maintenance responsibility and multi-agent coordination. These experiments do not establish which of those should be mandatory R2 rules. Do not infer R2 eligibility from time or code size alone. Defer the specification until independent review and a materially different, authorized use case justify its additional commitments.

## 6. Next decision boundary

Perform the [independent review](REVIEW-PROMPT.md) first on the normative candidate without using these conclusions as a checklist of expected answers; consult this report only after recording initial findings. Ask the reviewer to challenge activation semantics, small-task reading cost, failure/approval boundaries, applicability and evidence adequacy. If original artifacts are unavailable, record that limitation. Assess SDS classification and migration only against an identifiable applicable revision.

Resolve concrete blockers and material ambiguities before authorizing formal pilots. A future validation task should explicitly agree revision, intended use, action authority and stop boundary before starting; use ordinary project artifacts and prospective effort observations where feasible. Select additional scenarios because they test unexercised mechanisms, not to accumulate successful counts.

The author experiments support the feasibility of a small R0/R1 workflow but do not justify ratification, general safety claims, a productivity guarantee or a complete SDS equivalence mapping. No normative change, new validator, mandatory evidence matrix or additional project was justified by this consolidation. Stop here pending independent review and the owner's next decision.
