# Let GitHub Actions create release tags

Procedure for [issue #441](https://github.com/jwh3times/causet/issues/441), a follow-up of
[#440](https://github.com/jwh3times/causet/issues/440) (ADR-0048). The issue is the record of
ownership, status and completion evidence; this page is the execution instruction.

**Owner role:** the repository owner (admin of `jwh3times/causet`).

**Why:** every landing on `main` is now a version. `release.yml` pushes the landing's `v*` tag
with the workflow's own token once the version's set has built and installed. The ruleset
**release tags are created by maintainers** (id `24768830`) lets only the admin role create a
`v*` tag, so that push is refused until GitHub Actions is added to its bypass list.

**When:** before #440 lands.

## Prerequisites

- Admin access to `jwh3times/causet`.
- `gh` authenticated as that admin (`gh auth status`), for the API route and for verification.

## Steps

Either route works; the API route is exact, the UI route is easier to inspect.

### API route

1. Read the ruleset as it is now:

   ```bash
   gh api repos/jwh3times/causet/rulesets/24768830 --jq '{name, bypass_actors}'
   ```

   Expected: one bypass actor, `{"actor_id":5,"actor_type":"RepositoryRole","bypass_mode":"always"}`
   (the admin role).
2. Add the GitHub Actions integration beside it. `15368` is the GitHub Actions app's ID:

   ```bash
   gh api -X PUT repos/jwh3times/causet/rulesets/24768830 --input - <<'EOF'
   {
     "bypass_actors": [
       { "actor_id": 5, "actor_type": "RepositoryRole", "bypass_mode": "always" },
       { "actor_id": 15368, "actor_type": "Integration", "bypass_mode": "always" }
     ]
   }
   EOF
   ```

### UI route

The labels below are what the rulesets page showed for other bypass changes; if they differ,
look for the same choices.

1. Open **Settings → Rules → Rulesets** of `jwh3times/causet`.
2. Open **release tags are created by maintainers**.
3. Under **Bypass list**, choose **Add bypass**, and add **GitHub Actions** (listed among the
   apps). Leave **Repository admin** in the list.
4. **Save changes**.

Do **not** change **release tags are immutable**: tags stay immovable for everyone, Actions
included.

## Verify

```bash
gh api repos/jwh3times/causet/rulesets/24768830 --jq .bypass_actors
```

Expected: two entries, the admin role (`RepositoryRole`, `5`) and GitHub Actions
(`Integration`, `15368`). Then comment that output on #441.

After #440 lands, its release run (Actions → **release**, triggered by `ci` on `main`) shows the
step **Tag the landing** pushing `v0.26.0`; link that run on #441 too.

## If it goes wrong

- **`422` from the API, or GitHub Actions is not offered in the UI:** the integration cannot be a
  bypass actor here. Leave the ruleset as it was and say so on #441; the agent then switches
  `release.yml` to a GitHub App token, which needs an app of the owner's.
- **#440 landed first and its release run failed at "Tag the landing":** nothing was published.
  Do the steps above, then re-run that run's failed jobs.
