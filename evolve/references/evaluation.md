# Evaluation protocol

The agent generates candidates; existing tools return observable results. The skill itself is not a trusted policy engine. Keep the requirement, baseline expectations and existing protected tests fixed. When available, obtain holdout cases from a separate reviewer or existing approved fixtures without exposing them to the generator; otherwise explicitly record that evaluation is not independent. New cases derived by the same agent are useful but are not holdouts.

## Safety and reproducibility

- Check working-tree state, identify base commit, use a separate scratch checkout/worktree when necessary and authorized. Never destroy existing edits. Avoid production databases and real external services. A separate checkout does not sandbox processes.
- Before executing generated code or old revisions, use an available restricted environment with no secrets, remote-write credentials, production data, or unintended external network access; inspect the command, code, configuration and dependencies. If sufficient isolation cannot be established, do static inspection only and mark dynamic checks blocked. No new Docker installation required.
- Use the project's pinned versions, lockfile, environment, test commands and applicable scopes. Record versions, revision, commands, timeout/seed when relevant. Avoid downloads and dependency changes unless authorized. For randomized/property tests, record seeds and reproduce failures. Flaky results are inconclusive.
- Establish the pre-candidate baseline on current code with the existing relevant CI commands. If unrelated failures prevent a meaningful required check, record and block verification rather than suppressing tests. Compare equivalent environments across revisions.

## Evidence matrix

| Case | Required observation |
| --- | --- |
| Bad-before | Candidate check fails against known defective revision/fixture for the intended assertion or diagnostic, not import/setup failure. |
| Good-after | Identical candidate check passes against corrected/current code. |
| Equivalent bad cases | Relevant variations are rejected when the stated scope includes them. |
| Legitimate cases | Normal behavior and intended exceptions are accepted. |
| Regression | Existing required checks pass in candidate environment; no disabling, skipped required checks, relaxed expectations, or unrelated product changes. |
| Integration | Normal local/CI check path actually runs the new guard; prove discovery or invocation, not mere file presence. |
| Cost | Record measured time if meaningful, or not measured. No invented thresholds. |

For a lint rule, run the rule's fixture tests (valid/invalid), check expected rule ID and message/location, and run it over the real current scope. If fixture-level tests wrap the expected invalid result as a passing harness, record that distinction. For a regression test, use the same test and assertion on bad and good code. If transplanting the test requires adaptation, explain and prove the assertion/contract is unchanged; otherwise block. Use mutation tests or carefully scoped synthetic mutations only when actual bad revision is unavailable or additional coverage is useful; identify synthetic evidence and do not label it an original historical reproduction. If only static evidence is available, it can inform a proposal but cannot replace required execution.

For structural changes that make invalid usage unrepresentable, verify negative compilation/usage cases and positive compile/behavior checks. For CI early-feedback improvements, show the existing guard catches the issue and the new path invokes it sooner; do not claim additional defect coverage. Advisory proposals use review of rationale only, never deterministic verification status.

## Gates and records

All applicable evidence gates must pass. Document why any gate is truly not applicable; missing access is not N/A. Keep exact commands, revision/fixture identifiers, expected and observed exit codes, diagnostic/assertion summaries, and sanitized evidence references. Do not claim a CI run succeeded if only its configuration was inspected or local equivalents ran; record those separately. A locally verified patch can be proposed before remote CI runs, but adoption is subject to actual required CI/review and merge. Protect existing checks, fixtures, policies, permissions and expectations. If a gate fails, reject or regenerate within the same scope and preserve the failed outcome; after two failed candidate attempts per lesson by default, stop and report. Block when evidence or permissions are unavailable. Never edit a protected evaluator or remove a case to pass.
