# Evaluate causal-rebase usability before expanding ranges

Canonical work item: [#27](https://github.com/jwh3times/vcs-lab/issues/27).

When required: Before expanding linear rebase; work remains parked. The issue carries current status, decisions, and completion evidence.

Owner role: Maintainer and representative workflow users.

Prerequisites: This feature remains parked. Prepare examples of existing linear v1 behavior; do not implement range expansion merely to collect feedback.

1. Have the agent prepare concrete target-context examples covering a clean replay, a covered change, and an unexpected empty/conflict blocker, with the existing mapping and recovery behavior visible.
2. Ask participating users to explain the predicted changes, origin/result identities, and recovery action for each example. Record misunderstandings and whether the behavior is understandable.
3. Review the feedback and record whether the proposed range generalization is useful and explainable, needs a revised design, or should stay deferred.

Verification: Concrete user feedback and the resulting scope decision must be recorded before broadening linear v1.

Failure handling and cleanup: Keep work parked if clarity is unresolved. Use examples or disposable fixtures rather than experimenting in valuable history.

Completion: attach the evidence/decision to [issue #27](https://github.com/jwh3times/vcs-lab/issues/27), resolve its human-action label when satisfied, update the private board, and point the Human TODO entry to the completed outcome.

Publish only evidence suitable for the public issue/wiki. Redact private paths, repository content, and credentials from shared output. Sensitive vulnerability findings belong in a draft security advisory.

[Back to Human TODO](human-todo) · [Benchmark host baselines](Benchmark-host-baselines)
