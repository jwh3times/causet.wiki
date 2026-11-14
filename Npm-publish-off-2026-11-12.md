# Turn off npm publishing from CI while npm/cli#9969 is open

Procedure for [issue #442](https://github.com/jwh3times/causet/issues/442), a follow-up of
[#440](https://github.com/jwh3times/causet/issues/440) (ADR-0048, decision 8). Related:
[#139](https://github.com/jwh3times/causet/issues/139) and
[npm/cli#9969](https://github.com/npm/cli/issues/9969). The issue is the record; this page is the
execution instruction.

**Owner role:** the repository owner.

**Why:** with #440 every landing runs `release.yml`, which publishes to npm only when the
repository variable `NPM_PUBLISH` is `true`; `promote.yml` likewise moves npm's `latest` only
then. Trusted publishing from this repository has failed on every tag run since v0.23.0
(npm/cli#9969), so with the variable `true` each landing's release run would go red after its
GitHub prerelease is out, and every promotion would be refused for a version npm lacks. The owner
decided on 2026-11-12 that npm stays a hand publish until the bug is fixed.

**When:** before #440 lands.

## Prerequisites

- Admin access to `jwh3times/causet`, and `gh` authenticated as that admin.

## Steps

1. Read the current value:

   ```bash
   gh variable get NPM_PUBLISH --repo jwh3times/causet
   ```

   Expected: `true`.
2. Set it to `false`:

   ```bash
   gh variable set NPM_PUBLISH --repo jwh3times/causet --body false
   ```

   In the UI: **Settings → Secrets and variables → Actions → Variables**, edit `NPM_PUBLISH`, set
   it to `false`.

## Verify

```bash
gh variable get NPM_PUBLISH --repo jwh3times/causet
```

Expected: `false`. Comment it on #442. After #440 lands, its release run shows **Publish to npm
with provenance** skipped and finishes green.

## While it is off

- Each landing is a GitHub prerelease only; `promote.yml` makes a version stable on GitHub alone.
- A version meant for npm is published by hand from the tarballs attached to its GitHub
  release: since 2026-11-13 (#448) with `scripts/publish-npm.ps1`, by
  [Human-action-139](Human-action-139#until-step-6-publish-each-stable-version-by-hand),
  "Until step 6".

## Turning it back on

When npm/cli#9969 is fixed, [#139](https://github.com/jwh3times/causet/issues/139) holds the
steps: a granular npm token in the `npm-promote` environment, a check that the packages'
"disallow tokens" setting lets it move a dist-tag, then `NPM_PUBLISH` back to `true`.
