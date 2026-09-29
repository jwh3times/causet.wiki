# Decide and pilot the real branch-and-land workflow

Canonical work item: [#19](https://github.com/jwh3times/vcs-lab/issues/19).

When required: Before claiming real branch-and-land adoption evidence. The issue carries current status, decisions, and completion evidence.

Owner role: Repository owner and participating workflow users.

Prerequisites: Select a suitable real repository, participants, and identified Windows/POSIX hosts. Review the accepted [causal object retention policy and backfill procedure](Causal-object-retention); #49 is fixed by PR #75. Existing historical notes require explicit backfill before relying on their object retention.

The owner has adopted a bounded pilot in this repository; #19 records the earlier
increments and subsequent evidence. Continue with actual reviewed work using
the procedure below. This adoption does not establish the outstanding POSIX or
sustained-workload evidence by itself.

1. Fetch `origin` and start from the delivered base. In a clean working checkout,
   use `cst branch <work-branch> origin/main`. For stacked increments, explicitly
   name the preceding source branch and record the PR dependency. Never assume
   a previously landed source branch has advanced to the new `main`.
2. Implement and review one coherent increment. Stage the intended files with
   `git add`, inspect `git diff --cached`, then run
   `cst commit -m "<conventional subject>" --generated-by <agent> --json`.
   Use the agent actually producing the work. Do not declare `--reviewed-by`
   before that review has happened. Save the Change-Id, commit, and declared
   provenance. Measure whole-process elapsed time separately from receipt fields.
3. Push the work branch, notes, and retention root together:
   `git push --atomic origin <work-branch> refs/notes/causet refs/causet/retention`.
   Since 2026-09-29 this repository uses the causet names (#159, ADR-0039 §6): its
   `refs/notes/vcs-lab` and `refs/vcs-lab/retention` on origin are frozen and must
   never be pushed again. Push `refs/causet/retention` only from a checkout whose
   retention ref is known to match origin's; the Windows checkout's diverged one is
   never pushed, so from there push the branch or `main` and `refs/notes/causet` only.
   Open a PR with its issue, compatibility impact, and validation. Follow the
   ordinary review and CI policy; high-risk changes need full platform
   qualification on the source candidate. Use `Serves #N` for partial work so
   a merge does not close a larger evidence item prematurely.
4. After review and checks pass, fetch again in the clean checkout holding
   `main`. Confirm it matches `origin/main`, the source SHA still matches the
   reviewed PR, and the expected merge tree matches the reviewed result. For a
   stack, land in dependency order and retarget the next PR to `main` before its
   landing. Stop on an unexpected source or target movement.
5. Run `cst merge <work-branch> --compact -m "<landing subject>" --json` in that
   clean `main` checkout. Keep the source parent; do not use `--hard-squash` in
   this pilot. Measure the whole invocation and retain the receipt. Compare the
   resulting tree with the reviewed candidate and confirm the two parents.
6. Run `cst provenance <landing-commit> --json` and `cst metadata validate --json`.
   Confirm carried provenance names the absorbed source commit, expected actor
   declarations are retained, and validation reports no errors or warnings.
   Publish `main`, notes, and retention atomically:
   `git push --atomic origin main refs/notes/causet refs/causet/retention`.
7. Verify remote refs and the PR's merged state. Retain public-safe source/landing
   IDs, Change-Ids, receipt IDs, carried-provenance evidence, tree equality,
   metadata validation counts, CI links, and whole-invocation measurements on
   #19. State host/load conditions and distinguish unexercised forecast,
   resolution-reuse, workspace, or recovery behavior from observed outcomes.
8. Before the next independent increment, start a fresh branch from updated
   `origin/main`, or fast-forward a clean retained working branch with
   `git merge --ff-only origin/main`. Compact landing does not advance the old
   source branch. Never reset or discard dirty work to catch up.

Ordinary branch fetches do not transfer complete causal metadata between clones.
Use the [retention and transfer procedure](Causal-object-retention) when bringing
another participating clone or host into the pilot.

## Workspace and forecast participation

The [workspace pilot observation](https://github.com/jwh3times/vcs-lab/issues/19#issuecomment-5659735263)
uses real #86 work and a separate review workspace. It supplies one clean
forecast/application pair, not a conflicted-history rate or concurrent-agent
benefit. Repeat on actual work, including the participating POSIX host:

1. From the current repository, run `cst workspace create <work-name> --from origin/main --path <new-worktree-path> --owner <actual-actor> --focus <work-purpose> --json`. Record whole-process time and materialized files/bytes outside the tracked tree. Expected result: a registered workspace and `vlab/ws/<work-name>` compatibility branch.
2. Work in that path. Before a handoff, record HEAD and `git diff --cached`, run `cst workspace checkpoint --label <handoff-label> --json`, and confirm HEAD/index stayed unchanged while the checkpoint captured the intended draft. Record whether the next actor actually used it; do not manufacture a recovery event.
3. Commit the reviewed work with the attributed commit procedure above. Create a second clean review workspace from the intended target with the same `workspace create` syntax and a different name/path.
4. In the review workspace, run `cst forecast vlab/ws/<work-name> --json`. Inspect classifications, blockers, and predicted tree. If it is complete and acceptable, run `cst reconcile vlab/ws/<work-name> --use-forecast <forecast-id> --json`. If blocked or stale, preserve the report and resolve/reforecast through the documented workflow; do not bypass the pin.
5. Compare the forecast's predicted tree, receipt result tree, and `git rev-parse 'HEAD^{tree}'`. Validate the actual change and run `cst metadata validate --strict --json`. Retain source/result IDs, preserved Change-Ids, receipt schema, whole-invocation time, process counters, and observed outcomes on #19. Treat receipt phase timings separately from complete invocation timings.
6. Land the original reviewed source through the compact workflow above. A review-workspace application is an integration check, not the main landing. Preserve its branch/receipt evidence. When finished and clean with no pending operation, `cst workspace archive <review-name> --json` releases its worktree while retaining workspace identity and branch/checkpoint refs. Preserve failures and use the operation's `--abort` before archiving a pending operation.

Owner decisions still needed: name the participating POSIX host/actor, report
whether the workflow improved actual work, and define a user-consequence-based
budget for the named agent-step sequence. Functional hosted CI is separate.

Verification: The adoption decision and observed real workflow outcomes must be recorded. Synthetic demonstrations and ordinary Git PR merges alone do not establish the requested evidence.

Failure handling and cleanup: Stop the pilot on unexpected mutation or unsafe
recovery. If Git reports a merge conflict, no landing receipt has been recorded;
inspect `git status` and preserve evidence before using ordinary `git merge
--abort` to return to the clean pre-merge state. If a commit exists but metadata
publication fails, retain that commit and use the documented provenance/retention
repair procedure instead of rerunning the commit as if it never happened. If an
atomic push is rejected, fetch and inspect the conflicting refs; do not force
push. Preserve diagnostic evidence and do not rewrite shared history to
manufacture evidence.

Completion: attach the evidence/decision to [issue #19](https://github.com/jwh3times/vcs-lab/issues/19), resolve its human-action label when satisfied, update the private board, and point the Human TODO entry to the completed outcome.

Publish only evidence suitable for the public issue/wiki. Redact private paths, repository content, and credentials from shared output. Sensitive vulnerability findings belong in a draft security advisory.

[Back to Human TODO](human-todo) · [Benchmark host baselines](Benchmark-host-baselines)
