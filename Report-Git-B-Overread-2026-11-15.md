# Report Git's %B overread on a commit with no message upstream

Procedure for [issue #453](https://github.com/jwh3times/causet/issues/453).
The issue is the record of ownership, status, and completion evidence; this page
is the execution instruction.

**Owner role:** the repository owner, or anyone willing to post to the Git
mailing list under their own name. An agent does not send outward posts.

**Why:** PR #452 (#417) compares `cst log --format` with `git log --format`
byte for byte. On a commit with no message, Git's `%B` printed different bytes
on every run. A commit with no message is one with no blank line after its
header, and Git accepts it. The commit shown alone prints nothing. The same
commit reached by a walk prints bytes from past the end of the commit's
buffer. causet prints nothing for it and documents the difference
(`docs/native-history/reading.md` §6), so nothing in causet waits on a fix.
Reporting it helps Git, which is still causet's substrate.

## Prerequisites

- A POSIX shell with `git`, `mktemp`, `od` and `grep` (Linux, or Git Bash on
  Windows), and the newest Git release you can install. Check with
  `git --version`.
- A mail client that can send **plain-text** mail (no HTML). The Git list
  rejects HTML mail.
- No subscription is needed to post to git@vger.kernel.org.

## Steps

1. **Check for an existing report.** Search the list archive at
   <https://lore.kernel.org/git/> for `%B` together with `no message`, and for
   `message_off`. If a report or a fix already covers this, link it on #453
   and skip to **Completion**.
2. **Run the reproduction** on the newest Git you have, on Linux if you can as
   well as Windows. Save this as `git-b-repro.sh` and run `sh git-b-repro.sh`.
   It works in a temporary directory and removes it.

   ```sh
   #!/bin/sh
   # git log --format=%B of a commit with no message prints bytes past its buffer
   set -e
   dir=$(mktemp -d)
   cd "$dir"
   git init -q
   tree=$(git mktree </dev/null)
   parent=""
   commit() { # $1 = message, empty for none
     {
       printf 'tree %s\n' "$tree"
       if [ -n "$parent" ]; then printf 'parent %s\n' "$parent"; fi
       printf 'author A <a@example.com> 1112911993 -0700\ncommitter C <c@example.com> 1112912053 +0530\n'
       if [ -n "$1" ]; then printf '\n%s\n' "$1"; fi
     } | git hash-object -t commit -w --literally --stdin
   }
   long=$(printf 'x%.0s' $(seq 1 60))
   for n in 1 2 3 4 5 6; do parent=$(commit "commit $n, long enough to fill a buffer: $long"); done
   empty=$(commit "")
   parent=$empty
   for n in 1 2 3 4 5; do parent=$(commit "later commit $n"); done
   git update-ref refs/heads/main "$parent"
   short=$(git rev-parse --short=12 "$empty")
   git --version
   echo "shown alone:"
   git log -1 --format='[%B]' "$empty" | od -c | head -2
   echo "shown by a walk, three times:"
   for run in 1 2 3; do
     git log --format='%h[%B]' --abbrev=12 main | grep -a "^$short" | od -c | head -2
   done
   cd /
   rm -rf "$dir"
   ```

   Expected on an affected Git: `[   ]  \n` when shown alone, and when shown
   by the walk bytes between `[` and `]`, different each time. Git
   2.55.0.windows.3 printed:

   ```text
   shown alone:
   0000000   [   ]  \n
   shown by a walk, three times:
   0000000   8   f   3   0   6   c   d   8   b   1   3   6   [   l   a   w
   0000020 261 276  \f       t 001   ]  \n
   0000000   8   f   3   0   6   c   d   8   b   1   3   6   [   l   a   L
   0000020   8 222 303 216 322 001   ]  \n
   ```

   If every run prints `[]` for the commit, it is not reproduced on that
   version and platform: record the version and platform on #453. If it is
   fixed on the newest release, skip to **Completion**.
3. **Send the report.** Send a plain-text mail to `git@vger.kernel.org`.
   Replace `<VERSION>` with the version from step 2 and `<OS>` with your
   system:

   ```text
   Subject: log --format=%B reads past the buffer of a commit with no message

   Hi,

   `git log --format=%B` prints bytes from beyond the end of the commit's
   buffer for a commit with no message, that is, with no blank line after its
   header. `git fsck` and every command accept such a commit. Shown alone it
   prints nothing; reached by a walk, it prints different bytes on each run.
   It reproduces on git <VERSION> (<OS>):

   <paste the script from step 2>

   Its output:

   <paste the output of step 2>

   I think it is pretty.c: with no blank line, parse_commit_header() stops at
   the terminating NUL and leaves message_off there, and the %B case prints
   from msg + message_off + 1, one past it. %s and %b come out empty, as
   expected, since they skip blank lines from message_off.

   We found this with differential tests in causet
   (https://github.com/jwh3times/causet/issues/453).

   Thanks,
   <your name>
   ```
4. **Check it arrived.** Within an hour or so the mail appears at
   <https://lore.kernel.org/git/>. Search for the subject.

## Completion

On #453, record:

- the Git version, platform and output of step 2;
- the lore.kernel.org link to the report, or to the existing report or fix
  from step 1;
- any reply that changes what causet should print.

Then remove `human-action-required` and close #453.

## If something fails

- **The mail bounces:** the list refuses HTML and some attachments. Resend as
  plain text, with the script inline.
- **It does not reproduce on Linux:** say in the report that you saw it on
  Windows only. The overread depends on what memory follows the buffer.
