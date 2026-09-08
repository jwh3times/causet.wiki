# Record the identified Linux benchmark baseline, or decide latency qualification is Windows-only

Canonical work item: [#68](https://github.com/jwh3times/vcs-lab/issues/68).

When required: Before POSIX latency qualification, or before the next release that claims one. The issue carries current status, decisions, and completion evidence.

Owner role: Linux qualification-machine owner, or the repository maintainer for the Windows-only decision.

Prerequisites: A real, quiet Linux machine — not a hosted CI runner and not a container sharing the maintainer's Windows host, since both share resources and can confirm deterministic counts but cannot qualify latency. A clean checkout, Node 20+, Git 2.40+, a stable public-safe host label, and no competing suites. Use platform defaults without engine or session overrides so the deterministic comparison against the preserved historical entry stays meaningful.

This procedure has two mutually exclusive outcomes. Decide which one applies before starting: if no quiet Linux machine is available and none is planned, go straight to step 6.

1. Confirm the gap still exists: `hosts` in `benchmarks/baseline.json` is empty, so every latency comparison is skipped on every machine. If another identified Linux entry already exists, this issue is already satisfied.
2. On the quiet Linux machine, run `npm run test:benchmark -- --host <assigned-linux-label>` before recording. A latency skip is expected for an unknown identity; inspect the deterministic findings.
3. Confirm the deterministic counts match the preserved `legacyHosts.linux` entry, whose `publication` count is already 57. Unlike Windows, no count change is expected here. Investigate any difference before recording.
4. Run `npm run benchmark:record -- --host <assigned-linux-label>` deliberately, then `npm run test:benchmark -- --host <assigned-linux-label> --json`.
5. Confirm the selected reference is `hosts.<assigned-linux-label>`, `latencySkipped` is false, and comparisons pass. Review CPU/memory, architecture, OS/toolchain, overrides, and the baseline diff, then commit the reviewed entry with its explanation. Preserve every other entry and all historical measurements; do not relax tolerances.
6. **Windows-only alternative.** If no quiet Linux machine will be available, record that decision on the issue with its reason, and update `docs/testing.md` so release-gate item 10 states which platforms it can actually cover. This is a legitimate outcome and is better than leaving the gate silently unsatisfiable, but it must be a deliberate decision rather than the status quo.

Verification: Either an identified `hosts.<label>` Linux entry with a passing matching-host check, or a recorded Windows-only decision with `docs/testing.md` updated to match. A deterministic-only pass or a latency skip does not qualify host latency, and neither does a container or CI run.

Failure handling and cleanup: On unexpected count growth, preserve the output and investigate before re-recording — a changed count is a real signal, not noise. Benchmark fixtures normally clean themselves; remove only identified disposable leftovers after evidence is retained. If the machine turns out not to be quiet, discard the run rather than committing figures taken under load.

Completion: attach the evidence or the decision to [issue #68](https://github.com/jwh3times/vcs-lab/issues/68), resolve its human-action label when satisfied, update the private board, and point the Human TODO entry to the completed outcome.

Publish only evidence suitable for the public issue/wiki. Redact private paths, repository content, and credentials from shared output. Sensitive vulnerability findings belong in a draft security advisory.

[Back to Human TODO](human-todo) · [Benchmark host baselines](Benchmark-host-baselines) · [Windows counterpart](Human-action-22)
