# Human TODO

Required human actions have public issues and step-by-step procedures here,
with planning on the [private project board](https://github.com/users/jwh3times/projects/7).
The issue is the record of ownership, status, decisions, and evidence. These
instructions do not activate parked work or close a follow-up when implementation
merges. Agent preparation can continue while the human action is pending.

| Issue | Procedure | When needed |
| --- | --- | --- |
| [#14](https://github.com/jwh3times/causet/issues/14) | [OneDrive path probe qualified](Human-action-14) | **Done**: owner confirmed active sync during the 2026-09-15 probe window (confirmed 2026-09-16); remaining #14 work needs no human |
| [#18](https://github.com/jwh3times/causet/issues/18) | [Bounded native read-engine decision accepted](Human-action-18) | **Done**: ADR-0027 accepted; the bounded optional read increment shipped through #83 |
| [#19](https://github.com/jwh3times/causet/issues/19) | [Continue the adopted branch-and-land pilot](Human-action-19) | Windows evidence recorded; POSIX participation recorded 2026-09-22 (three compact landings with carried provenance). Still required: the workspace dimension on POSIX, a real conflict, concurrency, and a recovery in anger |
| [#22](https://github.com/jwh3times/causet/issues/22) | [Record the identified Windows benchmark baseline](Human-action-22) | **Done 2026-09-09**: `lab-windows-a` recorded and qualified; the procedure stays for the next re-record |
| [#68](https://github.com/jwh3times/causet/issues/68) | [Windows-only release latency qualification](Human-action-68) | **Done**: Windows-only scope delivered in PR #82; current releases qualify the matching `lab-windows-a` machine only. Functional Windows/POSIX qualification remains required |
| [#27](https://github.com/jwh3times/causet/issues/27) | [Causal-rebase usability judged](Human-action-27) | **Done**: the owner's walkthrough matched every prediction (2026-09-17); ADR-0032 accepted |
| [#41](https://github.com/jwh3times/causet/issues/41) | [Supply and review Gate B user evidence](Human-action-41) | Done: maintainer accepted the standing evidence record; all nine Gate B conditions remain unproven |
| [#42](https://github.com/jwh3times/causet/issues/42) | [Establish representative host evidence and ratify budgets](Human-action-42) | Real-clone Windows reads recorded; identified POSIX read measurements recorded 2026-09-22. Still required: representative workload selection and the budget ratification decision |
| [#124](https://github.com/jwh3times/causet/issues/124) | [Complete the v0.17.0 release](Human-action-124) | **Done** 2026-09-23: released at `cf371ea` after #122 (gate 3 run 35775710024, 15/15; gate 10 passed on `lab-windows-a`); [release](https://github.com/jwh3times/causet/releases/tag/v0.17.0) |
| [#115](https://github.com/jwh3times/causet/issues/115) | [Scope the board's auto-add workflow to this repository](Human-action-115) | The board keeps acquiring another repository's issues; project workflows are UI-only, so no agent can fix the filter |
| [#139](https://github.com/jwh3times/causet/issues/139) | [Set up npm publishing for @holland-vip/causet](Human-action-139) | **Step 5 done 2026-10-13:** the owner configured a trusted publisher and disallowed tokens on all three packages, and `NPM_PUBLISH` is `true`. Still required: the v0.22.0 tag's run as proof that the publish works ([#240](https://github.com/jwh3times/causet/issues/240)) |
| [#217](https://github.com/jwh3times/causet/issues/217) | [Complete the v0.21.0 release](Human-action-217) | v0.21.0 is tagged, released on GitHub and published to npm (2026-10-09), and trusted publishing was configured on 2026-10-13. Still required: the install check on a Windows machine (step 6) |
| [#240](https://github.com/jwh3times/causet/issues/240) | [Complete the v0.22.1 release](Human-action-240) | v0.22.0's tag run failed at the npm publish step (npm 12); nothing was published. Candidate `7e5f899` for v0.22.1 landed 2026-10-14; the agent tags it once the gates are green. Required after the tag run: confirm the npm publish, publish the GitHub release, and check an install |
| [#168](https://github.com/jwh3times/causet/issues/168) | [Rename the repository and the project board to causet](Human-action-168) | **Done 2026-09-29**: repository is `jwh3times/causet`, project 7 is "causet"; links updated in PR #169 (`de6e11e`) and the wiki |
| [#49](https://github.com/jwh3times/causet/issues/49) | [Published-object retention decision completed](Human-action-49) | **Done**: ADR accepted 2026-09-09; implementation merged in PR #75. [Backfill guide](Causal-object-retention) |

Each procedure identifies the owner role, prerequisites, numbered execution
steps, verification, failure handling, and completion evidence. Replace example
host labels with the stable label assigned to the actual machine. A latency skip
or deterministic-only pass does not qualify host latency.

After the human action is performed, attach suitable evidence or the decision to
the issue, remove `human-action-required` when that dependency is satisfied,
and update the board. Retain the procedure and issue link for future reference.
The [live human-action issue filter](https://github.com/jwh3times/causet/issues?q=is%3Aopen%20label%3Ahuman-action-required)
is the current list; this page provides the execution instructions.

Sensitive vulnerability details and restricted procedures belong in a **draft
repository security advisory**, with access-appropriate private board tracking,
until public disclosure is authorized. Do not put credentials or private
repository contents in public issue comments or wiki pages.

See the [agent follow-up policy](https://github.com/jwh3times/causet/blob/main/docs/human-followups.md)
and [benchmark host guide](Benchmark-host-baselines).
