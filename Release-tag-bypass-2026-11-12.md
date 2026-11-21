# Let the release workflow create release tags

Procedure for [issue #441](https://github.com/jwh3times/causet/issues/441), a follow-up of
[#440](https://github.com/jwh3times/causet/issues/440) (PR #443, ADR-0048 item 7). The issue is the
record of ownership, status and completion evidence; this page is the execution instruction.

**Superseded 2026-11-20 by
[ADR-0049](https://github.com/jwh3times/causet/blob/main/docs/adr/0049-stamp-each-landings-changelog-section-and-tag-after-it-lands.md)
(PR #470):** `release.yml` no longer pushes a tag and has no **Tag the landing** step.
`version.yml` tags each landing as it lands, with the release GitHub App's token, and
`release.yml` reads the version from that tag ("Releases" and "Repository rules" in
[`docs/testing.md`](https://github.com/jwh3times/causet/blob/main/docs/testing.md#releases)). The
page below is kept as the record of #441; its steps are done and need no repeat.

**Owner role:** the repository owner (admin of `jwh3times/causet`).

**Why:** every landing on `main` is now a version. `release.yml` pushes the landing's `v*` tag
with the workflow's own token once the version's set has built and installed. The ruleset
**release tags are created by maintainers** (id `24768830`) lets only the admin role create a
`v*` tag, so that push is refused.

**Updated 2026-11-12:** the first version of this page added GitHub Actions to the ruleset's
bypass list. GitHub refuses that on a repository a personal account owns:

```text
"Actor GitHub Actions integration must be part of the ruleset source or owner organization"  (HTTP 422)
```

The owner chose to remove the ruleset instead. It existed because a pushed `v*` tag used to start
a publish; since #440 a pushed tag starts nothing, and the owner is the only collaborator.
**release tags are immutable** stays: nobody can move or delete a tag, the workflow's included.

**When:** before #443 lands.

## Prerequisites

- Admin access to `jwh3times/causet`, and `gh` authenticated as that admin (`gh auth status`).

## Steps

1. Confirm the IDs and names:

   ```bash
   gh api repos/jwh3times/causet/rulesets --jq '.[] | "\(.id) \(.name)"'
   ```

   Expected, among others: `24768830 release tags are created by maintainers` and
   `24768829 release tags are immutable`.
2. Delete the creation rule, and only it:

   ```bash
   gh api -X DELETE repos/jwh3times/causet/rulesets/24768830
   ```

   In the UI instead: **Settings → Rules → Rulesets**, open **release tags are created by
   maintainers**, and delete it (the delete action sits at the bottom of the ruleset's page or in
   its **⋯** menu). Do **not** touch **release tags are immutable**.

## Verify

```bash
gh api repos/jwh3times/causet/rulesets --jq '.[].name'
```

Expected: the two `main` rulesets and **release tags are immutable**, and no **release tags are
created by maintainers**. Comment that output on #441.

After #443 lands, its release run (Actions → **release**, triggered by `ci` on `main`) shows the
step **Tag the landing** pushing `v0.26.0`; link that run on #441 too.

## If it goes wrong

- **The wrong ruleset was deleted:** recreate it from the table in `docs/testing.md`,
  "Repository rules" (`v*` tags, no deletion and no update, no bypass).
- **#443 landed first and its release run failed at "Tag the landing":** nothing was published.
  Do the steps above, then re-run that run's failed jobs.
