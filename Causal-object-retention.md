# Retain published causal history

New publications retain their required Git objects under `refs/vcs-lab/retention`.
Notes, retention, and new resolution refs publish in one checked transaction.
Branch deletion, operation abort, and Git garbage collection do not expire these
objects. Retained receipts prove coverage only when their attachments are
reachable from the selected target.

The lifetime policy is [ADR-0025](https://github.com/jwh3times/vcs-lab/blob/main/docs/adr/0025-retain-the-object-closure-of-published-causal-facts.md),
implemented by [PR #75](https://github.com/jwh3times/vcs-lab/pull/75).

## Existing repositories

Run the upgraded CLI in any worktree of the repository:

1. Inspect the existing facts with `vlab metadata validate --json`.
2. Preview backfill with `vlab metadata retain --dry-run --json`. Check eligible
   and quarantined record counts, dependency counts, and diagnostics. Preview
   creates no Git objects or refs.
3. Run `vlab metadata retain --apply --json`. `changed: true` means the shared
   retention root moved to retain the eligible facts. All linked worktrees share
   this root.
4. Repeat apply. With unchanged notes, it reports `changed: false` and leaves
   refs unchanged. Run metadata validation again to check the facts.

Quarantined records are reported, not repaired. Backfill returns exit status 1
when quarantine remains, including when it successfully retained other valid
facts. Restore missing objects from a trusted existing clone, backup, or validated
metadata envelope, then validate and retry. Backfill cannot reconstruct history
that no longer exists anywhere.

Do not delete the retention ref to reduce storage: it is the root that protects
published dependencies. Selective reclamation requires a future, separately
reviewed pruning contract. Unpublished private journals and forecasts are outside
this retention policy.

## Transfer between clones

Use `vlab metadata export <directory>` and `vlab metadata import <directory>
--dry-run`, followed by `--apply`. The envelope carries the accepted facts and
their required commits, trees, and independent blobs. It constructs its own
carrier instead of exporting the local retention chain. Import publishes local
retention with notes and resolution refs; repeated imports are no-ops.

Ordinary branch fetches do not transfer causal metadata. A manual notes-only
fetch does not provide the envelope's complete dependency guarantee.

[Back to Home](Home)
