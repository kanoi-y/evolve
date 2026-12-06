# Registry and reporting

Create `.evolve/registry.json` in the repository on the first meaningful learning run, not during a read-only run. Copy the empty template in `../assets/registry.template.json`; do not overwrite an existing registry. Keep one entry per durable lesson or processed disposition, with stable IDs. Use sequential `EVO-0001` identifiers after inspecting current IDs; resolve concurrent edits without dropping entries. Reuse an entry for the same mechanism and scope, append new evidence and attempts. Validate JSON syntax and required fields with available native tooling before presenting the patch. If the project already has equivalent structured tracking, reuse it with a mapping instead of duplicating it.

## Entry format

Example (illustrative evidence only; never copy as real outcomes):

```json
{
  "id": "EVO-0001",
  "sources": [{"key": "github:owner/repo:pr:128:review-comment:987", "url": "https://github.com/owner/repo/pull/128", "badRevision": "<commit>", "goodRevision": "<commit>"}],
  "scope": "apps/web/src/components",
  "mechanism": "direct-database-client-import",
  "requirement": "UI components must not import the database client directly",
  "rationale": "Confirmed project layer policy and resolved fixing diff",
  "kind": "lint",
  "status": "verified",
  "paths": ["apps/web/eslint.config.mjs"],
  "attempts": [{
    "candidate": "scoped existing lint rule",
    "evaluationRevision": "<base commit>",
    "independentHoldout": false,
    "checks": [{"case": "bad-before", "revisionOrFixture": "<fixture path>", "command": "<actual command>", "expected": "target rule diagnostic", "observed": "<actual diagnostic and exit code>", "result": "pass"}],
    "limitations": ["Direct static imports only"],
    "outcome": "verified"
  }],
  "integration": {"localCheck": "<actual command>", "remoteCI": "not-run", "pr": null, "mergedRevision": null},
  "rollback": "Revert only the improvement patch and update registry state"
}
```

Required entry fields: id, sources (unique stable keys), scope, mechanism, requirement, rationale, kind, status, paths, attempts, integration, rollback. For non-candidates use null kind, empty paths/attempts and an explanation. Allowed kind values: `structural`, `type`, `lint`, `test`, `workflow`, `advisory`, null. Additional evidence fields may be added without changing meanings. Never include human/AI reviewer classifications or weights. Every check result is one of `pass`, `fail`, `blocked`, `not-applicable` (with justification); include actual command and observation or reason not run. Record each candidate attempt including failed attempts, not just the winner. Store durable sanitized references to logs rather than full sensitive transcripts. Record timestamps/revisions when known, never fabricate them.

## States

`proposed` -> `verified` -> `active` (merge + actual required CI and wiring confirmed). `blocked` means missing prerequisites, evidence or isolation; `rejected` means evidence gate failed or candidate not justified. Both may return to proposed with new evidence. `already-covered`, `one-off`, `invalid` are processed dispositions; `advisory` is a non-executable recommendation. `superseded` / `retired` identify replaced/removed guards, with replacement IDs or rationale and validation evidence. Never delete history to inflate metrics. A locally verified entry committed in an improvement PR can remain verified until a subsequent run observes adoption. Never mark active based only on planned merge. Preserve state changes with dated notes or Git history.

## Reporting

Report coverage with denominators and observation windows. Distinguish unique mechanisms, source observations, executable vs advisory guards, verified vs active, blocked items and historical cases covered. Recurrence rate requires a defined mechanism, comparable scope/time window and denominator (e.g., reviewed PRs); incomplete collection is explicitly incomplete. CI time and false-positive rates require actual measured data; zero observed is not zero risk. Check for drift (missing guard paths or CI wiring). Read-only report must not repair records automatically. Include concrete next actions and do not make rule count a success target.
