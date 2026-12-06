# Optimize existing safeguards

Start with the registry and actual active checks. Scope optimization to selected mechanisms and guard files, not arbitrary cleanup. Inspect current requirements, history, overlapping detection, exceptions, stale paths, runtime overhead and failure messages. Prefer no change if evidence is insufficient.

For each proposed consolidation/generalization/removal:

1. Identify old guards and their historical bad/good fixtures, protected evaluation cases and scope. Establish measured baseline results and normal CI integration.
2. Define which behavior must be preserved, which obsolete requirement changed (with evidence), and what independent cases must continue passing/failing.
3. Produce a minimal candidate patch. Do not weaken or edit protected checks/evaluation cases; preserve the old evidence. Deletions of existing guards/tests or changes to required CI need separate explicit authorization before implementation. Otherwise present a proposal only.
4. Re-run the evaluation protocol against historical failure mechanisms and legitimate cases. If historical data is missing, label inability to establish equivalence; don't treat a clean current tree as proof of redundancy. Compare actual time/cost if measured.
5. Record retained coverage, measured improvement, trade-offs, replacement links and rollback. Keep retired/superseded entries rather than deleting them. No automatic merge.

Do not optimize for rule count, fewer review comments or pass rate alone. Optimize for relevant detection and prevention with less unnecessary burden. For meta-improvement, record repeated skill failures (missed checks, duplicated records, inconsistent execution). Propose a separate versioned Skill change or helper script with acceptance scenarios. Never self-edit this installed skill, evaluation policy or protected dataset as a shortcut. Dedicated automation is a later decision based on observed need.
