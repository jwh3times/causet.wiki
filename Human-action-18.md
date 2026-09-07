# Resolve the native-program decision

Canonical work item: [#18](https://github.com/jwh3times/vcs-lab/issues/18).

When required: Before changing the native-program decision or gates. The issue carries current status, decisions, and completion evidence.

Owner role: Repository maintainer.

Prerequisites: Read ADR-0024, the product native gates, and #14 evidence. Record missing evidence explicitly.

1. Review whether the OneDrive result establishes a Git-best-mode budget miss. Identify the measured host, phase, configuration, and evidence source.
2. Choose and record one outcome: accept closure at phase 0b when supported; revise/supersede the decision with a named qualifying miss; or explicitly defer while evidence remains unavailable. Explain the consequence and any retained reopening condition.
3. Have the agent align ADR-0024, the product phase table, and the issue/board to the recorded decision. Review the diff before it is treated as authoritative.

Verification: The records must express one consistent decision. Native-mode suite success must remain described as seam/fallback qualification until a backend exists.

Failure handling and cleanup: If evidence is insufficient, retain the existing implementation gate and record deferral. Do not open native implementation solely because a benchmark or suite passed.

Completion: attach the evidence/decision to [issue #18](https://github.com/jwh3times/vcs-lab/issues/18), resolve its human-action label when satisfied, update the private board, and point the Human TODO entry to the completed outcome.

Publish only evidence suitable for the public issue/wiki. Redact private paths, repository content, and credentials from shared output. Sensitive vulnerability findings belong in a draft security advisory.

[Back to Human TODO](human-todo) · [Benchmark host baselines](Benchmark-host-baselines)
