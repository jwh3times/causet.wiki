# Performance testing

This is the running performance report for the [standalone Rust CLI program](https://github.com/jwh3times/vcs-lab/issues/136).
Measurements are taken at fixed checkpoints and recorded here, newest first. Raw samples are kept on
[#151](https://github.com/jwh3times/vcs-lab/issues/151).

**Policy ([ADR-0037](https://github.com/jwh3times/vcs-lab/blob/main/docs/adr/0037-reimplement-the-cli-in-rust-as-a-semantics-preserving-port.md), decision 7).**
No benchmark result stops the program, blocks a command from going native, or holds the cutover.
The owner set this on 2026-09-27: Rust is the right implementation, and interim numbers are
information, not a verdict. A result that is slower than the JavaScript CLI becomes an
**optimization issue**, linked from the checkpoint that found it.

## Checkpoints

| # | When | What it shows | Status |
| --- | --- | --- | --- |
| 0 | Before any Rust CLI code | The JavaScript CLI baseline: startup, whole commands on a real clone, and benchmark phases against the raw-Git floor | **Recorded 2026-09-27** |
| 1 | After [#141](https://github.com/jwh3times/vcs-lab/issues/141), with every command delegated | The cost of the delegating shell on top of the JavaScript CLI | Pending |
| 2 | After [#144](https://github.com/jwh3times/vcs-lab/issues/144), read-only commands native | The first native whole-command numbers | Pending |
| 3 | After [#145](https://github.com/jwh3times/vcs-lab/issues/145), metadata writes | Note writes, envelopes, init and commit | Pending |
| 4 | After [#146](https://github.com/jwh3times/vcs-lab/issues/146), landing | Compact landing and cherry-pick | Pending |
| 5 | After [#147](https://github.com/jwh3times/vcs-lab/issues/147), forecast and reconcile | Forecasts on both engines, and reconciliation | Pending |
| 6 | After [#148](https://github.com/jwh3times/vcs-lab/issues/148), causal rebase | Rebase planning, forecast and execution | Pending |
| 7 | After [#149](https://github.com/jwh3times/vcs-lab/issues/149), workspaces and specs | Workspace lifecycle and spec merge | Pending |
| 8 | After [#150](https://github.com/jwh3times/vcs-lab/issues/150), the packaged install | Startup through the npm-installed command, including any launcher | Pending |
| 9 | At [#152](https://github.com/jwh3times/vcs-lab/issues/152), the cutover | The full picture with no Node on the path | Pending |

Each checkpoint measures the Rust CLI, the JavaScript CLI, and the raw-Git floor side by side, on
the same repository and in alternating order.

## Method

**Host.** `lab-windows-a` ([benchmark host baselines](Benchmark-host-baselines)) is the reference.
It is an AMD Ryzen 7 5800X3D (16 logical CPUs) with 32 GiB of memory, Windows 11, and Git
2.55.0.windows.3. POSIX figures are added when a host is available and are labeled as such. Record
the load conditions with every run (CPU and free memory, and anything heavy that was running). No
checkpoint claims a quiet host unless it was one.

**Measurements**, on the same commit, in this order:

1. **Startup.** `vlab --version` for each implementation, against `git --version` and a bare
   runtime launch. Take 31 samples each after 3 warm-up runs, and report the median and p95.
2. **Whole commands on a real clone.**
   - Use `scripts/measure-real-repository.mjs` on a `--no-local` clone of this repository with
     notes and `refs/vcs-lab/*` fetched. See `docs/testing.md`, "Measuring a real repository".
   - Clone to a short path under `%TEMP%`, because resolution refs need path headroom on Windows.
   - Use the controlled environment: unset `GIT_CONFIG_COUNT`, `GIT_CONFIG_KEY_*` and
     `GIT_CONFIG_VALUE_*` if a launcher injects them.
   - From checkpoint 1 on, run once per implementation with `VLAB_CLI` selecting it
     ([#140](https://github.com/jwh3times/vcs-lab/issues/140)).
3. **Benchmark phases.** `npm run test:benchmark` with `VLAB_BENCHMARK_HOST=lab-windows-a`. It
   reports each phase against the plain-Git equivalent, with process counts.

**Recording.**
- Add a section below for the checkpoint, headed with its number, the date, and the exact commits.
- Include the tables, the load conditions, and the findings.
- Post the raw JSON on #151.
- For every regression, file an optimization issue that carries the measurement and a suspected
  cause, and link it in the checkpoint's findings.

---

## Checkpoint 0: the JavaScript CLI baseline (2026-09-27)

Measured on `lab-windows-a` with Node v26.4.0 and Git 2.55.0.windows.3, while no game or test suite
was running.

### Startup

This was measured at `f3ff1b4`, with no source changes since v0.18.0 (`5e4523b`). CPU was at
14–18% and 11.6 GiB of memory was free.

| Command | Median | p95 |
| --- | ---: | ---: |
| `vlab --version` (`node bin/vlab.js`) | **99.2 ms** | 107.7 ms |
| `node -e 0`, a bare Node launch | 35.6 ms | 41.8 ms |
| `git --version` | 16.4 ms | 19.7 ms |

About **64 ms** of every command is the JavaScript CLI loading its modules before it does any work,
on top of 36 ms of Node itself. This is the fixed cost a native binary is expected to remove. For
scale, the whole of `git --version` is 16 ms.

### Whole commands on a real clone

The clone was of this repository at `ccd9b9b`, carrying #134's change (the source matches
`0fe6421`). It has 233 commits, 388 files, 144 accepted records, and **no resolutions**, so the
resolution catalog measures only its empty path. The environment was controlled. CPU was at about
26% and 2.3 GiB of memory was free, so treat these as indicative. Raw samples are on
[#42](https://github.com/jwh3times/vcs-lab/issues/42).

| Phase | Git engine, phase median | Native reads, phase median | Whole CLI, Git engine | Whole CLI, native reads | Git processes, Git / native |
| --- | ---: | ---: | ---: | ---: | --- |
| `noteCatalog` (`receipts`) | 96.1 ms | 61.2 ms | 238.6 ms | 196.4 ms | 2 / 0 |
| `resolutionCatalog` (`resolve list`) | 35.5 ms | 36.9 ms | 150.0 ms | 148.7 ms | 1 / 0 |
| `metadataStatus` (`metadata status`) | 426.1 ms | 214.3 ms | 536.8 ms | 325.7 ms | 10 / 3 |

The raw-Git floor for the resolution catalog was 36.2 ms. The whole-command column is what the Rust
CLI changes most. Whole-command time minus phase time is roughly 110–140 ms per command here, most
of it startup and module loading.

### Benchmark phases against the raw-Git floor

This is the v0.18.0 release-gate run on the candidate `745b74c`, compared against the
`hosts.lab-windows-a` baseline of 2026-09-19. There was no regression, and every process count was
unchanged. CPU was at 7–28% and 12 GiB of memory was free. Node startup is excluded from both
sides.

| Phase | vlab | Plain Git | Ratio | Processes, vlab / Git |
| --- | ---: | ---: | ---: | --- |
| `history` | 36.86 ms | 38.23 ms | 96% | 1 / 1 |
| `gitWorktrees` | 33.42 ms | 38.04 ms | 88% | 1 / 1 |
| `workspaceStatus` | 156.86 ms | 136.63 ms | 115% | 4 / 4 |
| `noteCatalog` | 85.76 ms | 75.24 ms | 114% | 2 / 2 |
| `resolutionCatalog` | 104.06 ms | 61.61 ms | 169% | 2 / 2 |
| `metadataStatus` | 391.76 ms | 206.82 ms | 189% | 9 / 6 |
| `workspaceCreate` | 448.01 ms | 414.05 ms | 108% | 2 / 1 |
| `workspaceCreateCone` | 231.41 ms | 177.65 ms | 130% | 4 / 3 |

`workspaceRegistry` (0.36 ms) has no plain-Git equivalent. Forecast totals were: worktree
(ordinary) 2,248 ms and 63 processes; worktree with the session 1,101 ms and 23 processes;
merge-tree with the session 429 ms and 9 processes.

### Findings

- **Startup dominates short commands.** 99 ms of `vlab --version` compares with 16 ms of
  `git --version`. A command whose domain work takes 37 ms runs for 149 ms end to end.
- **The ratios above exclude startup.** At checkpoint 2 and later, the report shows them both with
  and without startup, because a native CLI makes the whole command the honest comparison.
- **Optimization issues:** none yet. Checkpoint 0 is the reference, not a result to act on.
