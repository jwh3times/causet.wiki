# Run the OneDrive path probe

Canonical work item: [#14](https://github.com/jwh3times/vcs-lab/issues/14).

When required: Before claiming OneDrive qualification. The bounded native decision and #83 delivery are complete independently; this measurement opens no wider phase. The issue carries current status, decisions, and completion evidence.

Owner role: Windows host owner.

Status 2026-09-15: the client was running again (up since 2026-09-14 19:37
local, actively processing) and the probe below was run by the agent during a
quiet window; the result is on
[#14](https://github.com/jwh3times/vcs-lab/issues/14#issuecomment-5679705997).
What remains human is the one thing the agent cannot see: confirm from the
tray that the client was signed in and unpaused on the intended root during
07:49 to 07:51 local on 2026-09-15. If it was, attach that confirmation to #14
and resolve the label; if it was not, or if the startup error returns, record
the exact error/code on #14 without account secrets, resolve it, and re-run
the probe with the tray verified first. Do not infer sync health from a
running process alone.

Prerequisites: #22 is complete; use the identified `lab-windows-a` baseline. Use a quiet Windows machine with OneDrive signed in and actively syncing and a disposable location approved by its owner. Current task authorization covers the disposable probe. If `Get-Process OneDrive` returns nothing, start OneDrive from the Windows Start menu and sign in if prompted. Check its tray icon for an active, unpaused sync connection to the intended root before continuing. A directory named OneDrive without a running client is not sufficient.

Resolution retention has a separate Windows path limit, tracked in
[#67](https://github.com/jwh3times/vcs-lab/issues/67). A `path-length-exceeded`
failure names the absolute ref lock-path length and is not evidence of a sync
failure. With Git long paths disabled, the lock path must fit within 259
characters; an ordinary SHA-1 repository root can therefore use at most 113
characters for a blob-result resolution. Linked worktrees use the common Git
directory's path. See the [current path budgets and recovery instructions](https://github.com/jwh3times/vcs-lab/blob/main/docs/testing.md#windows-resolution-retention-paths).

If this diagnostic occurs, preserve the output, abort any pending vlab operation
with that operation's `--abort` command, and repeat in a shorter disposable
location. Alternatively, enable `git config core.longpaths true` locally in the
affected fixture and record that setting in the evidence. Do not treat a run
that stopped on this path limit as a completed OneDrive qualification.

1. Confirm the OneDrive client is running with `Get-Process OneDrive` in PowerShell. Stop if the client is absent or the machine is under substantial load.
2. Choose a new disposable folder inside the synced tree. Record the original shell TEMP/TMP values, then point both at that folder for this shell only. Expected result: benchmark fixtures are created inside the synced location.

   In the same PowerShell session, from the clean checkout, run:

   ```powershell
   if (-not $env:OneDrive) { throw "Choose the actual synced OneDrive root first." }
   $vlabSavedTemp = $env:TEMP
   $vlabSavedTmp = $env:TMP
   $vlabProbe = Join-Path $env:OneDrive ("vp-" + [guid]::NewGuid().ToString('N').Substring(0,8))
   New-Item -ItemType Directory -Path $vlabProbe | Out-Null
   $env:TEMP = $vlabProbe
   $env:TMP = $vlabProbe
   ```

3. Run `npm run test:benchmark -- --host <assigned-windows-label> --json` from the clean source checkout, using the identified unsynced baseline on that same machine. Preserve output even if the check reports a regression; record the synced/unsynced distinction explicitly.
4. Compare Git-best-mode phase measurements with the unsynced reference. Record sync state, fixture path length, load conditions, failures, raw samples, and the distinction between the historical 1,000 ms reopening condition and ADR-0027's already accepted bounded native decision. Attach the evidence to #14. A pass in a stopped or paused client is not OneDrive qualification.

Verification: Evidence must come from a running OneDrive client and an identified quiet host, not an ordinary Windows CI runner. A measured miss informs #18; it does not automatically authorize native implementation.

Failure handling and cleanup: Restore the shell TEMP/TMP values in the same PowerShell session, including after a failed run:

```powershell
$env:TEMP = $vlabSavedTemp
$env:TMP = $vlabSavedTmp
```

After retaining the evidence, verify `$vlabProbe` names only this disposable
probe. **List what the run left behind before removing it**: the 2026-09-15
run left 95 items in the probe folder where an unsynced run leaves none, and
they were removed unlisted, so the next run must record them:

```powershell
Get-ChildItem -LiteralPath $vlabProbe -Recurse -Force | Select-Object FullName, Length, Attributes | Format-Table -AutoSize
```

Attach that listing (private path prefix redacted) to #14, then remove the
folder with `Remove-Item -LiteralPath $vlabProbe -Recurse`. The folder syncs
while present. Preserve failure evidence before cleanup.

Completion: attach the evidence/decision to [issue #14](https://github.com/jwh3times/vcs-lab/issues/14), resolve its human-action label when satisfied, update the private board, and point the Human TODO entry to the completed outcome.

Publish only evidence suitable for the public issue/wiki. Redact private paths, repository content, and credentials from shared output. Sensitive vulnerability findings belong in a draft security advisory.

[Back to Human TODO](human-todo) · [Benchmark host baselines](Benchmark-host-baselines)
