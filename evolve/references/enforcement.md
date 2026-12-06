# Selecting safeguards

Choose the earliest reliable, least invasive enforcement point that detects the actual defect rather than a superficial symptom. Reuse installed tools/configuration first. Stronger enforcement is preferred only when it accurately represents intended behavior.

| Mechanism | Typical guard |
| --- | --- |
| Invalid states/inputs | Existing type constraints, schema validation, targeted runtime/property tests |
| Forbidden dependencies | Scoped existing lint/import rule, architecture test resolving actual dependency paths |
| Specific incorrect behavior | Regression test with explicit expected outcome |
| Authorization/data boundaries | Integration/behavior tests with allowed and denied cases; not just checking that an auth function is mentioned |
| State transition or invariant | Model/property tests; existing formal verifier if already available |
| Performance regression | Existing benchmark with fixed workload/environment and defined tolerance; report variability |
| Repeated existing CI violation | Earlier feedback using the existing check; not redundant rules |
| Subjective or context-dependent choice | Documented workflow/advice or no change; not a purported deterministic guard |

Evaluate scope and exceptions, alternative representations, bypasses (aliases, indirect dependencies, optional paths), failure message usefulness, cost, and reversibility. Prefer existing helper abstractions or public APIs where they can prevent invalid states without broad refactors. Any change to product behavior or public contracts needs a separately authorized implementation task; the learning patch should not silently alter requirements. Do not add broad bans from one example without evidence they are valid.

If a rule checks a single import spelling, say so; it is not a complete architecture boundary. If a test checks a single input, say so; it is not a proof over all inputs. Never use arbitrary mutation counts or fabricated scores as adoption criteria. Candidate selection is evidence-first: required checks, then coverage and false positives within measured cases, then simplicity and measured cost. If incomparable, present trade-offs rather than inventing a winning score.

Advisory fallback: if no reliable executable guard is possible, propose a short scoped project instruction with rationale; mark it advisory, not verified deterministic prevention. Do not add rules merely to increase metrics.
