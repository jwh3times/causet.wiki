# Complete the v0.21.0 release

Procedure for [issue #217](https://github.com/jwh3times/causet/issues/217). The issue is the
record of ownership, status and completion evidence; this page is the execution instruction.

**Owner role:** the repository owner (`jwh3times`), who holds the `lab-windows-a` qualification
machine, push access for tags, and the npm `holland-vip` organization.

**What this completes:** v0.21.0 is the cutover of
[ADR-0037](https://github.com/jwh3times/causet/blob/main/docs/adr/0037-reimplement-the-cli-in-rust-as-a-semantics-preserving-port.md):
the first release whose installed `cst` is the Rust executable. The release candidate is
**`2510b81426cac3b34965fa8b534ad451b6582c0a`** on `main`.

**When:** as soon as practical. Until it is done, `package.json` and the README describe a release
that does not exist.

## Prerequisites

- The quiet Windows host identified as `lab-windows-a`, with a clean checkout, no competing
  suites, and no engine or session overrides in the environment.
- Rust 1.98.1 and the MSVC build tools on that host, to build the executable the benchmark
  compares.
- `gh` signed in with push access to `jwh3times/causet`.
- An npm session for an owner of the `holland-vip` organization, with two-factor authentication.
  Node.js 22.14 or later and npm 11.5.1 or later. Check with `npm whoami`.
- A Linux machine or container with Node.js and Git, for the last verification step. The Fedora
  checkout serves.

## Step 0: nothing left to decide

**Decided 2026-10-08.** The install command ships as the README has it:
`npm install -g --allow-scripts=@holland-vip/causet @holland-vip/causet`. npm 12 runs no install
script unless told to ([#150](https://github.com/jwh3times/causet/issues/150)), and the owner
accepted ADR-0038's third amendment rather than hold this release: install scripts over the GitHub
release assets become the primary channel in a later release
([#218](https://github.com/jwh3times/causet/issues/218)), and npm stays as the second.

The release candidate is still `2510b81`. `main` has moved past it with that amendment, which is
documentation only; tag the candidate, not the tip.

## Step 1: confirm the two dispatched runs

Both were dispatched against `2510b81` on 2026-10-08, and **both are green**
([recorded on #217](https://github.com/jwh3times/causet/issues/217#issuecomment-6071063227)).
Confirm before tagging:

1. Open [run 37855733995](https://github.com/jwh3times/causet/actions/runs/37855733995)
   (`ci`, manual dispatch). **Expected:** every job green, 15 of 15: six modes on Ubuntu and on
   Windows, plus two Node 20 jobs, plus static checks. This is release gate 3. A routine PR or
   `main` run does not satisfy it.
2. Open [run 37855736559](https://github.com/jwh3times/causet/actions/runs/37855736559)
   (`release`, manual dispatch). **Expected:** both `build` jobs, `assemble the package set`, and
   both `install and smoke-test` jobs green; the `draft the release` job skipped. This is the
   package half of release gate 9.
3. If either failed, stop. Record the failing job on #217 and do not tag.

## Step 2: release gate 10 on `lab-windows-a`

On the Windows host, in the checkout:

```powershell
git fetch origin
git switch --detach 2510b81426cac3b34965fa8b534ad451b6582c0a
git status --porcelain            # expected: no output
node bin/vlab.js --version        # expected: causet 0.21.0
npm run build:native              # builds native\target\release\cst.exe
native\target\release\cst.exe --version   # expected: causet 0.21.0
npm run test:benchmark -- --host lab-windows-a
```

**Expected:** `0 regressions`, the reference named as `hosts.lab-windows-a`, and no line saying
the latency comparison was skipped. A latency skip, a deterministic-only pass, or a historical OS
entry does **not** satisfy this gate.

Then run it once more against the executable being released, for the record:

```powershell
$env:CAUSET_CLI = (Resolve-Path native\target\release\cst.exe).Path
npm run test:benchmark -- --host lab-windows-a
Remove-Item Env:CAUSET_CLI
```

**Expected:** the same deterministic counts as the first run. Latencies should be lower; a higher
one is worth a line on #217 but does not gate (ADR-0037, decision 7).

**If it reports regressions:**

- `scale:metadataStatus medianProcesses 12 -> 14` and `publication processes 57 -> 183` were
  seen on the Fedora host with **both** CLIs
  ([#212](https://github.com/jwh3times/causet/issues/212)). If these are the ones, they predate
  this release. Find what changed the counts before deciding whether to re-record; do not relax
  a tolerance to pass.
- Anything else: stop, keep the full output, and record it on #217.

## Step 3: tag the release

In any clean checkout with push access:

```bash
git fetch origin
git tag -a v0.21.0 2510b81426cac3b34965fa8b534ad451b6582c0a -m "causet 0.21.0"
git push origin v0.21.0
```

The tag starts the `release` workflow. Watch it:

```bash
gh run list --repo jwh3times/causet --workflow release.yml --limit 1
gh run watch --repo jwh3times/causet <run id>
```

**Expected:** every job green, including `draft the release, and publish to npm when enabled`.
Its `Publish to npm with provenance` step is **skipped**, because the repository variable
`NPM_PUBLISH` is not set. A draft release named `causet v0.21.0` now exists with these assets:

- `holland-vip-causet-0.21.0.tgz`
- `holland-vip-causet-win32-x64-0.21.0.tgz`
- `holland-vip-causet-linux-x64-gnu-0.21.0.tgz`
- `cst-0.21.0-x86_64-pc-windows-msvc.zip`
- `cst-0.21.0-x86_64-unknown-linux-gnu.tar.gz`
- `SHA256SUMS`

**If the tag is on the wrong commit:** delete it locally and on origin
(`git tag -d v0.21.0`, `git push origin :refs/tags/v0.21.0`), delete the draft release, say so on
#217, and tag again.

## Step 4: publish the three packages

This first publish of the platform packages is manual: npm configures a trusted publisher only on
a package that exists ([#139](https://github.com/jwh3times/causet/issues/139), step 4).

1. Download the assets into an empty directory and check them:

   ```bash
   mkdir release-0.21.0 && cd release-0.21.0
   gh release download v0.21.0 --repo jwh3times/causet
   sha256sum --check --ignore-missing SHA256SUMS
   ```

   **Expected:** `OK` for all three `.tgz` files and both archives. On Windows without
   `sha256sum`, compare `Get-FileHash -Algorithm SHA256 <file>` with the line in `SHA256SUMS`.

2. Publish the platform packages **first**, so the main package never names one that is absent:

   ```bash
   npm whoami
   npm publish holland-vip-causet-win32-x64-0.21.0.tgz --access public
   npm publish holland-vip-causet-linux-x64-gnu-0.21.0.tgz --access public
   ```

3. Publish the main package:

   ```bash
   npm publish holland-vip-causet-0.21.0.tgz --access public
   ```

4. Check all three. The registry can take several minutes to show a new version:

   ```bash
   npm view @holland-vip/causet-win32-x64@0.21.0 dist.shasum
   npm view @holland-vip/causet-linux-x64-gnu@0.21.0 dist.shasum
   npm view @holland-vip/causet@0.21.0 dist.shasum optionalDependencies bin
   ```

   **Expected:** each prints a shasum; the main package lists both platform packages at exactly
   `0.21.0` and `bin` of `{ cst: 'bin/native/cst.exe', vlab: 'bin/native/cst.exe' }`.

**If a publish fails:** stop and record the exact npm error on #217. A version, once published,
cannot be published again; do not retry with a changed tarball. If only the main package failed,
the platform packages are harmless by themselves.

## Step 5: verify the installed command on both platforms

On the Windows host and on a Linux host, each in a scratch directory:

```bash
npm install -g --prefix ./prefix --allow-scripts=@holland-vip/causet @holland-vip/causet@0.21.0
```

Then run the installed command (`./prefix/bin/cst` on Linux, `.\prefix\cst.cmd` on Windows):

```bash
./prefix/bin/cst --version
mkdir repo && cd repo && git init -q -b main && ../prefix/bin/cst doctor
```

**Expected:** `causet 0.21.0`, and a `doctor` report with `"implementation": "rust"`,
`"node": null` and `"launcher": null`.

- `"launcher": "node"` means the install script did not run. On npm 11 and earlier the flag is
  unknown and harmless; on npm 12 it is required. Reinstall with it.
- A line on stderr saying the JavaScript CLI is running means the platform package was not
  installed. Check `npm view` from step 4 and the host's platform.

Remove the scratch directories afterwards.

## Step 6: publish the GitHub release

```bash
gh release edit v0.21.0 --repo jwh3times/causet --draft=false --latest \
  --notes "The cutover of ADR-0037: cst is now a native executable. See CHANGELOG.md, section 0.21.0."
```

**Expected:** `gh release view v0.21.0 --repo jwh3times/causet` shows it as the latest release.

## Step 7 (after this release): trusted publishing

With all three packages on npm, finish [#139](https://github.com/jwh3times/causet/issues/139)
step 5: configure a trusted publisher for each (repository `jwh3times/causet`, workflow
`release.yml`), disallow tokens, and set the repository variable `NPM_PUBLISH` to `true`. From the
next release the tag publishes with provenance, and step 4 here is not needed.

## Completion evidence

Attach to [#217](https://github.com/jwh3times/causet/issues/217):

- the two run links from step 1 and the tag's run from step 3, with their conclusions;
- the output of both benchmark runs from step 2;
- the three package URLs and their `dist.shasum` values, beside the matching `SHA256SUMS` lines;
- the two `doctor` reports from step 5, with the npm version used;
- the release URL.

Then remove `human-action-required` from #217, set its board card to `Done`, and point the
[Human TODO](human-todo) entry at the completed outcome. #152 and #150 can then be closed, and
#139 once step 7 is done.
