# Complete the v0.22.1 release

Procedure for [issue #240](https://github.com/jwh3times/causet/issues/240). The issue is the
record of ownership, status and completion evidence; this page is the execution instruction.

**Owner role:** the repository owner (`jwh3times`), who can push a `v*` tag and publish a GitHub
release, and who owns the npm `holland-vip` organization.

**What this completes:** the 0.22 line, which ends the `vcs-lab` migration window (ADR-0039 §8), carries the
notice that v0.23.0 removes the `vlab` alias, and finishes the rename in what the product prints.
The release candidate is **`7e5f89961df44684173e1dfda4f260b426ba494e`** on `main`.

**Why v0.22.1 and not v0.22.0:** the v0.22.0 tag (on `b81cd0f`) ran, but its publish step failed
under npm 12 before anything reached npm ([#240](https://github.com/jwh3times/causet/issues/240)).
The owner chose on 2026-10-13 to fix the workflow and release v0.22.1. The v0.22.0 tag stays,
immutable; its draft release was deleted. 0.22.1 ships everything 0.22.0 lists.

**When:** as soon as the three gate runs are green. Until it is done, `package.json` and the
README describe a release that does not exist.

## Prerequisites

- `gh` signed in with push access to `jwh3times/causet`, in any clean checkout.
- For the last step, a machine with Git, and Node.js for the npm half. Linux or Windows; nothing
  is built on it.
- No npm login is needed if the publish succeeds. The tag publishes through trusted publishing
  ([#139](https://github.com/jwh3times/causet/issues/139) step 5, configured 2026-10-13).

## Step 1: confirm the three gate runs

All three were dispatched against `7e5f899` on 2026-10-14. Their results are recorded on
[#240](https://github.com/jwh3times/causet/issues/240). Confirm before tagging:

1. [Run 38509822626](https://github.com/jwh3times/causet/actions/runs/38509822626) (`ci`, manual
   dispatch). **Expected:** every job green: six modes on Ubuntu and on Windows, the Node 20
   jobs, and static checks. Release gates 1, 2, 3, 6, 7 and 8.
2. [Run 38509824626](https://github.com/jwh3times/causet/actions/runs/38509824626)
   (`release-gates`). **Expected:** both runners green. Gates 4, 5 and 10.
3. [Run 38509827028](https://github.com/jwh3times/causet/actions/runs/38509827028) (`release`,
   manual dispatch). **Expected:** both `build` jobs, `assemble the package set` and both
   `install and smoke-test` jobs green; the attest-and-publish job skipped. Gate 9.
4. If any failed, stop. Record the failing job on #240 and do not tag.

A routine PR or `main` run does not stand in for these. If `main` has moved since, tag the
candidate, not the tip.

## Step 2: tag the release

The owner directed on 2026-10-14 that the agent pushes this tag once all three gates are green;
its run is recorded on #240. The commands are kept here for a re-run by hand.


```bash
git fetch origin
git tag -a v0.22.1 7e5f89961df44684173e1dfda4f260b426ba494e -m "causet 0.22.1"
git push origin v0.22.1
```

The tag starts the `release` workflow. Watch it:

```bash
gh run list --repo jwh3times/causet --workflow release.yml --limit 1
gh run watch --repo jwh3times/causet <run id>
```

**Expected:** every job green, including `attest and draft the release, and publish to npm when
enabled`. Unlike v0.21.0, its `Publish to npm with provenance` step **runs**, because
`NPM_PUBLISH` is `true`. A draft release named `causet v0.22.1` exists with these assets:

- `holland-vip-causet-0.22.1.tgz`
- `holland-vip-causet-win32-x64-0.22.1.tgz`
- `holland-vip-causet-linux-x64-gnu-0.22.1.tgz`
- `cst-0.22.1-x86_64-pc-windows-msvc.zip`
- `cst-0.22.1-x86_64-unknown-linux-gnu.tar.gz`
- `install.sh` and `install.ps1`
- `SHA256SUMS`

**If the tag is on the wrong commit:** release tags are immutable under the repository's
rulesets. This is recoverable only before anything is published to npm, which now happens in the
same run, so check the commit before pushing. If it is wrong and the publish step has not run,
cancel the run, disable the ruleset "release tags are immutable", delete and re-create the tag,
delete the draft release, enable the ruleset again, and say so on #240. If a package was already
published, stop and record it: that version exists for good, and the fix is a new patch release.

## Step 3: confirm the npm publish

The registry can take several minutes to show a new version.

```bash
npm view @holland-vip/causet-win32-x64@0.22.1 dist.shasum
npm view @holland-vip/causet-linux-x64-gnu@0.22.1 dist.shasum
npm view @holland-vip/causet@0.22.1 dist.shasum optionalDependencies bin
```

**Expected:** each prints a shasum; the main package lists both platform packages at exactly
`0.22.1`, and `bin` names `cst` and `vlab`.

**If the publish step failed in the run:** this is the first run to use trusted publishing.

- An authentication or OIDC error means a package's trusted publisher does not match. On
  `https://www.npmjs.com/package/<name>` → **Settings** → **Trusted Publisher**, check user
  `jwh3times`, repository `causet`, workflow `release.yml`, and no environment, for each of the
  three packages.
- **If no package was published,** retry the job. It creates the draft release before it
  publishes and would stop on the one that exists, so delete the draft first (the tag stays):
  `gh release delete v0.22.1 --repo jwh3times/causet --yes`, then re-run the failed job from
  the run's page.
- **If some packages were published and others were not,** do not re-run: npm refuses a
  version that exists. Publish the missing tarballs by hand from the draft release, platform
  packages before the main one, as [the v0.21.0 procedure](Human-action-217) step 4 describes.
  Publishing access disallows tokens, so this needs an interactive `npm login` with two-factor
  authentication.
- Never add an npm token to the repository to get past a failure. Record the exact error on
  #240 and on #139.

## Step 4: publish the GitHub release

The install scripts download from a published release; a draft's assets are not served at
`releases/latest/download`.

```bash
gh release edit v0.22.1 --repo jwh3times/causet --draft=false --latest \
  --notes "Ends the vcs-lab migration window, and gives notice that v0.23.0 removes the vlab alias. v0.22.0 was tagged but never published; this release ships everything it lists. See CHANGELOG.md, sections 0.22.1 and 0.22.0."
```

**Expected:** `gh release view v0.22.1 --repo jwh3times/causet` shows it as the latest release.

## Step 5: verify an install each way

On one machine, in an empty scratch directory. Linux is shown; on Windows use `install.ps1
-Prefix` and `cst.exe`, as in [the v0.21.0 procedure](Human-action-217) step 6.

```bash
curl -fsSLO https://github.com/jwh3times/causet/releases/latest/download/install.sh
sh install.sh --prefix ./script-prefix
./script-prefix/cst --version

npm install -g --prefix ./npm-prefix --allow-scripts=@holland-vip/causet @holland-vip/causet@0.22.1
./npm-prefix/bin/cst --version
```

**Expected:** `causet 0.22.1` from both.

- A refusal that names a SHA-256 mismatch means the release's assets and `SHA256SUMS` disagree.
  Stop and record it.
- **This release refuses an unmigrated repository.** If you try the new `cst` in a repository
  that still has `refs/notes/vcs-lab` and no `refs/notes/causet`, the refusal
  `unmigrated-repository` is the release working. Run `cst migrate` there.

Remove the scratch directory afterwards.

## Completion evidence

Attach to [#240](https://github.com/jwh3times/causet/issues/240):

- the three run links from step 1 and the tag's run from step 2, with their conclusions;
- the three `dist.shasum` values from step 3;
- the release URL;
- the two `--version` outputs from step 5.

Then remove `human-action-required` from #240, set its board card to `Done`, and point the
[Human TODO](human-todo) entry at the completed outcome. Record the tag's run on
[#139](https://github.com/jwh3times/causet/issues/139) as the proof of trusted publishing; #139
can then be closed. #231 becomes eligible for v0.23.0.
