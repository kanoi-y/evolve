# Feedback collection and validation

## PR feedback

Resolve the repo and PR explicitly before fetching. Use an available authorized GitHub integration or existing `gh` authentication; do not install or authenticate silently. Examples from the correct repository:

```sh
gh pr view 128 --json number,url,state,baseRefOid,headRefOid,mergeCommit,commits,reviews,comments,files
gh api --paginate 'repos/{owner}/{repo}/pulls/128/comments'
gh pr diff 128
```

Quote endpoints and substitute the correct number/repo. `gh pr view` general comments/reviews do not replace inline comments. If needed, fetch review threads via GraphQL with pagination to inspect resolution/outdated status; those are signals only. Do not assume every comment was accepted. Identify review IDs/comment IDs, path/line, commit IDs, relevant discussion, and actual fixing diff. Inspect exact revisions with read-only Git commands (`git show`, `git diff`); fetch missing refs only when allowed. The defective revision may be an intermediate PR commit, not its base. If it cannot be recovered (squashed/rebased history), use a justified minimal fixture and label it reconstructed. If reconstruction is not faithful, block verification.

## CI and conversational input

Collect run/check/job ID, commit, relevant error signature, original command, fix and rerun outcome. Redact secrets. Flaky failures, network outages, missing dependencies and infrastructure errors are not evidence of a code defect. Already caught failures are candidates for earlier feedback or workflow improvement, not duplicate detection.

For direct feedback use the user's stated durable requirement, observed wrong behavior and correction. Record a stable local reference or explicit issue identifier; do not persist raw chat by default. Separate one-off requests, changed specifications and durable invariants.

## Normalization and deduplication

Use source keys such as `github:owner/repo:pr:128:review-comment:987`, `github:owner/repo:run:123:job:456:failure:<signature>`, or a local unique key. Capture additional evidence links when merging records; dedupe by source key, then compare normalized mechanism + scope + intended invariant. Never merge different requirements solely because their wording matches. Search existing tests, rules and the registry before proposing a candidate. Re-evaluate earlier blocked/rejected cases only when evidence or requirements change; preserve previous history.

For bootstrap inspect the bounded merged PR list, e.g. `gh pr list --state merged --search 'merged:>=YYYY-MM-DD' --limit 20 --json number,url,mergedAt`. Use actual date cutoffs and label incomplete access/pagination. Review high-value recurring patterns; no candidate is required for every PR. Treat no recent failures as insufficient evidence of absence.

## Triage output

Capture: source keys, exact bad/good revision or fixture, relevant current requirement and evidence, mechanism, scope, observed or plausible recurrence (distinguish them), existing safeguards, and disposition. Dispositions: learn, already-covered, one-off, invalid/superseded, insufficient-evidence. Do not classify the person or agent who supplied feedback. Use the same criteria for all sources. If evidence conflicts, report the conflict; do not enshrine an uncertain requirement as a rule.
