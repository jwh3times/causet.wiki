# Set up npm publishing for vlab

Procedure for [issue #139](https://github.com/jwh3times/vcs-lab/issues/139). The issue is the
record of ownership, status and completion evidence; this page is the execution instruction.

**Owner role:** whoever will own the npm packages, normally the repository owner (`jwh3times`).
npm accounts, two-factor authentication and package ownership belong to a person, so no agent can
do this.

**Why:** the [standalone Rust CLI program](https://github.com/jwh3times/vcs-lab/issues/136) ends
with `vlab` installed through `npm install -g`, published from CI in
[#150](https://github.com/jwh3times/vcs-lab/issues/150). CI publishes through npm's
**trusted publishing**, using GitHub's OIDC identity, so no long-lived npm token is ever stored as a
repository secret. npm attaches provenance attestations to trusted publishes automatically.

**When:** the **names are already decided** (`causet`, the `@causet/` scope, command `cst`; owner
decision 2026-09-27, ADR-0038 §4). Steps 1–3, the account, the organization and the placeholder
publish of **`causet` and the first-release platform packages**, can and should be done **now**:
a name is only ours once it is published, and it is permanent. Step 4, trusted publishing, waits
for #150's workflow filename.

## Prerequisites

- A browser, and an email address for the npm account.
- An authenticator app or security key for npm two-factor authentication.
- Node.js 22.14 or later and npm 11.5.1 or later, for the one manual publish in Step 3. Check with
  `node --version` and `npm --version`; upgrade npm with `npm install -g npm@latest`.
- From the accepted #138 ADR:
  - the **main package name**;
  - the **scope** (for example `@<scope>`), if platform packages are scoped;
  - the **platform package names**;
  - the **release workflow filename** under `.github/workflows/`.

  Copy these into the table below before starting.

| Value from #138 | Fill in |
| --- | --- |
| Main package name | `causet` (owner decision, 2026-09-27) |
| Scope / organization | `causet` (packages `@causet/…`); fallback: unscoped names |
| Platform package names | `@causet/cli-win32-x64`, `@causet/cli-linux-x64-gnu` for the first release; later `@causet/cli-linux-arm64-gnu`, `@causet/cli-win32-arm64`, `@causet/cli-linux-x64-musl`, `@causet/cli-darwin-arm64`, `@causet/cli-darwin-x64` (exact list per the accepted ADR-0038) |
| Release workflow file | `<workflow>.yml` (named by #150) |
| GitHub environment (optional) | `<environment>` (or "none") |

## Steps

### Step 1: account and two-factor authentication

1. Sign in at <https://www.npmjs.com/login>, or create an account at
   <https://www.npmjs.com/signup>.
2. Open your avatar → **Account** → **Two-Factor Authentication** → **Enable 2FA**. Choose
   **Authorization and writes**.
   - **Expected:** the Account page shows two-factor authentication as enabled for
     authorization and writes.

### Step 2: the scope, if #138 chose one

3. If platform packages are scoped under an npm organization:
   - open your avatar → **Add Organization**;
   - create `<scope>` (the free plan allows public packages);
   - **Expected:** `https://www.npmjs.com/org/<scope>` exists and lists you as owner.

   If #138 chose an unscoped layout, skip this step.

### Step 3: create each package with one manual publish

npm configures a trusted publisher on a package's settings page, so each package must exist first.
Create each one by publishing a placeholder from your own machine. Everything after this goes
through CI.

4. Check each name is free:
   - `npm view <name>` should report `404 Not Found` for every package in the table;
   - if a name is taken, **stop** and record it on #139, because #138's naming decision must
     change.
5. For each package name, in an empty temporary directory, run:

   ```bash
   npm login
   npm init -y
   npm pkg set name=<name> version=0.0.0 description="Placeholder; real releases are published from CI."
   npm publish --access public
   ```

   - **Expected:** `+ <name>@0.0.0`, and the package page exists at
     `https://www.npmjs.com/package/<name>`.
   - Delete the temporary directory afterwards.

### Step 4: trusted publisher and lock-down, for each package

6. Open `https://www.npmjs.com/package/<name>` → **Settings** → **Trusted Publisher** →
   **GitHub Actions**, and enter:
   - **Organization or user:** `jwh3times`
   - **Repository:** `vcs-lab`
   - **Workflow filename:** `<workflow>.yml` (the filename only, not the path)
   - **Environment name:** `<environment>`, or leave it empty if #138 names none
7. Save.
   - **Expected:** the Trusted Publisher section shows `jwh3times/vcs-lab` and the workflow
     filename.
8. In the same **Settings** page, under **Publishing access**, choose **Require two-factor
   authentication and disallow tokens**, then save.
   - After this, only the trusted workflow can publish, and it needs no token.

## Verification

- For every package in the table:
  - `npm view <name> versions` lists `0.0.0`;
  - the settings page shows the trusted publisher for `jwh3times/vcs-lab` and `<workflow>.yml`;
  - publishing access is set to disallow tokens.
- **Pass:** all packages meet the checks above.
- **Partial:** some packages are set up. Record which ones on #139, and leave the label in place.
- The first CI publish in #150 is the end-to-end check. Trusted publishing requires the workflow to
  have `permissions: id-token: write` and npm 11.5.1 or later; #150 owns that side.

## Failure handling

- **A name is taken, or npm rejects it as too similar to an existing package.** Stop. Record the
  name and npm's message on #139. #138 must pick another name before continuing, and packages
  already created can stay as placeholders or be deprecated.
- **`npm publish` returns E403 or E402.** A scoped package defaults to private; rerun with
  `--access public`.
- **A later CI publish fails with an OIDC or authentication error.** Check four things:
  - the workflow filename in the trusted-publisher settings matches the file exactly;
  - the repository owner and name are spelled exactly;
  - the environment name matches, if one is set;
  - the workflow has `id-token: write`.

  Do not work around it with a token.
- **Never** put an npm token, a recovery code or an OTP in an issue, wiki page, commit or CI log.

## Completion evidence

Attach to [#139](https://github.com/jwh3times/vcs-lab/issues/139):

- the package names, with links to their npm pages;
- for each package, confirmation that the trusted publisher names `jwh3times/vcs-lab` and the
  workflow file, and that publishing access disallows tokens (a screenshot or a written statement);
- no secrets.

Then remove the `human-action-required` label from #139, set its board card to **Done**, and mark
this page's row on [Human TODO](human-todo) as done.
