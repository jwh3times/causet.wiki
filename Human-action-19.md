# Decide and pilot the real branch-and-land workflow

Canonical work item: [#19](https://github.com/jwh3times/vcs-lab/issues/19).

When required: Before claiming real branch-and-land adoption evidence. The issue carries current status, decisions, and completion evidence.

Owner role: Repository owner and participating workflow users.

Prerequisites: Select a suitable real repository, participants, and identified Windows/POSIX hosts. Review the accepted [causal object retention policy and backfill procedure](Causal-object-retention); #49 is fixed by PR #75. Existing historical notes require explicit backfill before relying on their object retention.

1. Review the proposed use of `vlab branch`, attributed `vlab commit`, and compact landing in #19. Decide whether to adopt it, run a bounded pilot, or defer, and record the reason.
2. For an adopted pilot, have the agent prepare a concrete reviewed workflow against the current CLI help and repository policy, preserving ordinary Git recovery. Specify the actor declaration and landing policy before changing real work.
3. Use the reviewed workflow for actual increments and capture carried provenance, receipt usefulness, forecast/application agreement, explicit resolution reuse, and recovery outcomes. Record whole-invocation measurements separately from receipt metrics that omit publication.
4. Attach the real-session evidence to the issue and feed the resulting evidence into the Gate B review.

Verification: The adoption decision and observed real workflow outcomes must be recorded. Synthetic demonstrations and ordinary Git PR merges alone do not establish the requested evidence.

Failure handling and cleanup: Stop the pilot on unexpected mutation or unsafe recovery. Preserve diagnostic evidence and use the reviewed recovery procedure; do not rewrite shared history to manufacture evidence.

Completion: attach the evidence/decision to [issue #19](https://github.com/jwh3times/vcs-lab/issues/19), resolve its human-action label when satisfied, update the private board, and point the Human TODO entry to the completed outcome.

Publish only evidence suitable for the public issue/wiki. Redact private paths, repository content, and credentials from shared output. Sensitive vulnerability findings belong in a draft security advisory.

[Back to Human TODO](human-todo) · [Benchmark host baselines](Benchmark-host-baselines)
