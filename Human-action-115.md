# Scope the project board's auto-add workflow to this repository

Procedure for [issue #115](https://github.com/jwh3times/vcs-lab/issues/115).
The issue is the record of ownership, status, and completion evidence; this page
is the execution instruction.

**Owner role:** the project owner (`jwh3times`). Project workflows are not
readable or editable through the GraphQL API, so no agent can do this step.

**Why:** the vcs-lab board is the single tracker `AGENTS.md` points every reader
at. Its **Auto-add to project** workflow is enabled with a filter that is not
scoped to this repository, so issues from `jwh3times/valleys-at-ashebrook-hoa`
join the board whenever they are updated. On 2026-09-20 this had put 20 foreign
items on a 67-item board.

## Prerequisites

- Owner access to [vcs-lab (project 7)](https://github.com/users/jwh3times/projects/7).
- A browser. The GitHub Projects workflow editor is UI-only.
- Optional, for verification: `gh` with the `project` scope. Check with
  `gh auth status` and look for `project`, not `read:project`; fix with
  `gh auth refresh -h github.com -s project`.

## Steps

1. Open [project 7](https://github.com/users/jwh3times/projects/7).
2. Open the **⋯** menu at the top right, then **Workflows**.
3. Select **Auto-add to project** in the left-hand list.
4. Read its filter. It should restrict to this repository — a filter of the form
   `is:issue is:open repo:jwh3times/vcs-lab`, or the equivalent repository
   selector the UI presents.
5. If it names another repository, or names none, set it to
   `jwh3times/vcs-lab` and **Save**.
6. Select **Auto-add sub-issues to project** and check it the same way. A
   sub-issue of a foreign parent would otherwise arrive by the same route.

If neither workflow can be scoped as needed, disabling **Auto-add to project**
is an acceptable outcome. Every vcs-lab issue on this board was added
deliberately with `gh project item-add` as part of filing it, so the workflow is
a convenience rather than a dependency. Record which option you chose on the
issue.

## Verification

1. Update any open issue in `jwh3times/valleys-at-ashebrook-hoa` — adding and
   removing a label is enough to move its `updatedAt`.
2. Confirm it did **not** appear on project 7:

   ```bash
   gh project item-list 7 --owner jwh3times --format json --limit 100 \
     | jq -r '[.items[] | select(.content.url) | (.content.url | capture("github.com/(?<r>[^/]+/[^/]+)/").r)] | group_by(.) | map({repo: .[0], n: length})'
   ```

   Expected: a single entry, `jwh3times/vcs-lab`.

3. If a foreign item is present, confirm it is on its own board before removing
   it, so nothing is lost:

   ```bash
   gh project item-list 7 --owner jwh3times --format json --limit 100 \
     | jq -r '.items[] | select(.content.url and (.content.url | contains("/vcs-lab/") | not)) | "\(.id) \(.content.number) \(.content.url)"'
   gh project item-delete 7 --owner jwh3times --id <item-id>
   ```

## Failure handling

- **The Workflows menu is absent.** You are viewing the project as a
  collaborator rather than its owner. Workflows are owner-only.
- **Saving the filter appears to do nothing.** Reload the project and re-open
  the workflow; the editor does not always show a save confirmation.
- **Foreign items keep arriving after the filter is corrected.** Check project 6
  (Ashebrook) and project 8/9 for a workflow that targets project 7, and note
  what you find on the issue before changing anything else.

## Completion evidence

Attach to [#115](https://github.com/jwh3times/vcs-lab/issues/115):

- which workflow was changed, and to what — or that it was disabled;
- the `gh project item-list` grouping output showing one repository;
- the number of the Ashebrook issue you touched for the verification step.

Then remove the `human-action-required` label and set the board card to `Done`.
