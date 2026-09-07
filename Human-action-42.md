# Establish representative host evidence and ratify budgets

Canonical work item: [#42](https://github.com/jwh3times/vcs-lab/issues/42).

When required: Before ratifying representative performance budgets. The issue carries current status, decisions, and completion evidence.

Owner role: Qualification-machine owners and repository maintainer.

Prerequisites: Select actual qualification machines, stable labels, representative real repositories/workloads, and quiet measurement windows. Coordinate Windows recording with #22.

1. Choose the representative workloads and document why they represent the intended use. Record host identity and environment without exposing credentials or private repository content.
2. On each qualification machine, run `npm run test:benchmark -- --host <assigned-label>` first. Investigate deterministic regressions. For an initial identified baseline, deliberately run `npm run benchmark:record -- --host <assigned-label>`, then recheck with `--json`.
3. Confirm each check selects the intended identified reference and does not skip latency. Review and commit the intended baseline changes with their provenance and reason.
4. Have the agent prepare the real-repository measurement plan and raw-Git comparison for the same operations. Run it on the identified hosts and retain semantic, process-count, and latency evidence, including Windows spawn overhead.
5. Review the evidence and explicitly ratify representative budgets or record why none can yet be ratified. Retain the decision and its consequences for the existing investment gates.

Verification: Identified synthetic baselines qualify those host checks only. Budget ratification additionally requires reviewed representative real-workload/raw-Git evidence; a deterministic-only pass does not qualify latency.

Failure handling and cleanup: On a mismatch or noisy run, stop and preserve evidence; arrange a quiet rerun rather than relaxing limits. Keep private workload details and run artifacts in the designated private destinations.

Completion: attach the evidence/decision to [issue #42](https://github.com/jwh3times/vcs-lab/issues/42), resolve its human-action label when satisfied, update the private board, and point the Human TODO entry to the completed outcome.

Publish only evidence suitable for the public issue/wiki. Redact private paths, repository content, and credentials from shared output. Sensitive vulnerability findings belong in a draft security advisory.

[Back to Human TODO](human-todo) · [Benchmark host baselines](Benchmark-host-baselines)
