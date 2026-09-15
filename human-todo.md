# Human TODO

Required human actions have public issues and step-by-step procedures here,
with planning on the [private project board](https://github.com/users/jwh3times/projects/7).
The issue is the record of ownership, status, decisions, and evidence. These
instructions do not activate parked work or close a follow-up when implementation
merges. Agent preparation can continue while the human action is pending.

| Issue | Procedure | When needed |
| --- | --- | --- |
| [#14](https://github.com/jwh3times/vcs-lab/issues/14) | [Run the OneDrive path probe](Human-action-14) | Probe run 2026-09-15 with the client up (result on the issue); confirm the tray showed signed-in, unpaused sync during the window, or re-run with the tray verified and list leftovers before cleanup |
| [#18](https://github.com/jwh3times/vcs-lab/issues/18) | [Bounded native read-engine decision accepted](Human-action-18) | **Done**: ADR-0027 accepted; the bounded optional read increment shipped through #83 |
| [#19](https://github.com/jwh3times/vcs-lab/issues/19) | [Continue the adopted branch-and-land pilot](Human-action-19) | Windows compact/workspace/checkpoint/forecast evidence recorded; POSIX participation and sustained outcomes remain required |
| [#22](https://github.com/jwh3times/vcs-lab/issues/22) | [Record the identified Windows benchmark baseline](Human-action-22) | **Done 2026-09-09**: `lab-windows-a` recorded and qualified; the procedure stays for the next re-record |
| [#68](https://github.com/jwh3times/vcs-lab/issues/68) | [Windows-only release latency qualification](Human-action-68) | **Done**: Windows-only scope delivered in PR #82; current releases qualify the matching `lab-windows-a` machine only. Functional Windows/POSIX qualification remains required |
| [#27](https://github.com/jwh3times/vcs-lab/issues/27) | [Evaluate causal-rebase usability before expanding ranges](Human-action-27) | Kit and transcript on the issue since 2026-09-15; run it with the intended users, record predictions, then decide on ADR-0032 (Proposed) |
| [#41](https://github.com/jwh3times/vcs-lab/issues/41) | [Supply and review Gate B user evidence](Human-action-41) | Done: maintainer accepted the standing evidence record; all nine Gate B conditions remain unproven |
| [#42](https://github.com/jwh3times/vcs-lab/issues/42) | [Establish representative host evidence and ratify budgets](Human-action-42) | Real-clone Windows reads recorded; broader workloads, POSIX measurements, and budget decision remain |
| [#49](https://github.com/jwh3times/vcs-lab/issues/49) | [Published-object retention decision completed](Human-action-49) | **Done**: ADR accepted 2026-09-09; implementation merged in PR #75. [Backfill guide](Causal-object-retention) |

Each procedure identifies the owner role, prerequisites, numbered execution
steps, verification, failure handling, and completion evidence. Replace example
host labels with the stable label assigned to the actual machine. A latency skip
or deterministic-only pass does not qualify host latency.

After the human action is performed, attach suitable evidence or the decision to
the issue, remove `human-action-required` when that dependency is satisfied,
and update the board. Retain the procedure and issue link for future reference.
The [live human-action issue filter](https://github.com/jwh3times/vcs-lab/issues?q=is%3Aopen%20label%3Ahuman-action-required)
is the current list; this page provides the execution instructions.

Sensitive vulnerability details and restricted procedures belong in a **draft
repository security advisory**, with access-appropriate private board tracking,
until public disclosure is authorized. Do not put credentials or private
repository contents in public issue comments or wiki pages.

See the [agent follow-up policy](https://github.com/jwh3times/vcs-lab/blob/main/docs/human-followups.md)
and [benchmark host guide](Benchmark-host-baselines).
