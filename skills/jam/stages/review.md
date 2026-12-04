# Stage: review

Every line shown to the user is in their language.

Before handing back to the user, the journal holds what changed in this turn: new
decisions, and `Resume here` (one or two sentences a new session can act on) when the
next step changed; nothing changed, nothing to write. After a `/clear` or a closed
window, no turn is left to do it.

At this stage, read `JOURNAL show --section Log`, each line's text after `<time> · `.

Back here from acceptance or follow-up (the last line that enters `code` starts with
`acceptance → code` or `follow-up → code`): the review is one targeted pass (below, the
sensitive pass included as it says), on the change asked: from acceptance, the note of
the last acceptance stop; from follow-up, the last decision starting with
`Asked by a reviewer:`.

Resumed with `review:` lines after the last line that starts with `code → review`:
those passes were made. Their reports are the highest-numbered `review-<run>.md`, one
per `review:` line: their `Pass:` lines (step 4) say which passes ran. Go on from their
findings (step 3); a commit after the last one's `HEAD:` that fixes one of its blocking
findings still waits for its targeted pass.

1. `git status --porcelain` must print nothing: the code stage commits before review.
   Otherwise show the diff to the user: a change the code stage did not make (one left
   by an interrupted review, say) is restored with `git restore`, never committed;
   commit the rest with their agreement, or stop. Never review an uncommitted diff. Then
   run the `reviewer` subagent once and wait for its answer: it may change and restore
   files to test them, so touch no file in the worktree and run nothing on it until it
   has answered. Give it, and nothing else (no tracker command to
   run; a review grid by its path, its steps never copied in):
   - the ticket's text, as the project file's `Read a ticket` command prints it, or
     the journal's `Goal` when no ticket is behind the branch;
   - the goal and the done criteria, from the journal;
   - the decisions from the journal, except those the code made on its own
     (`Decided by the code: …`) and those replaced: a criterion the user changed is
     judged as changed. Not the plan;
   - the diff to review: `git diff origin/<base>...HEAD`, with `<base>` the project
     file's `Base branch`;
   - the project file's `Tests` command;
   - the project file's `Review: project checks`, if any;
   - the paths under its `Links` that serve a review (agent instructions, a review
     grid).
2. When it has answered or stopped, run `git status --porcelain`. Anything listed comes
   from the review (a mutation left behind, files the tests wrote): show it to the user,
   and restore tracked files with `git restore` once they agree.
3. Check each finding in the code before acting on it. A finding is blocking only if it
   describes a concrete failure scenario or breaks a done criterion. Fix the blocking
   ones, run the tests again, commit. One the reviewer marked blocking that you judge is
   not: leave it unfixed only with your reason, appended to its report once saved (step
   4) as one line `Left unfixed: <finding>: <why>`; acceptance shows it to the user. A
   blocking fix gets a targeted pass (below). Repeat while a fix is blocking, three
   reviewer runs at most; then the user decides. The other findings, fixed or not, get
   no second pass.
4. After each reviewer run:
   `JOURNAL set --log "review: <blocking> blocking, <other> other"`, in exactly that
   form (the ticket's stats count it), and save its answer as it came to
   `<reports>/review-<run>.md` (`reports=` from `JOURNAL key`; `<run>` follows the
   highest number already there), its first line `HEAD: <the commit it reviewed>`, its
   second `Pass: <full, change, fix, conflicts or sensitive>`.
   A later session reads the findings there.
5. `Sensitive: yes` in the journal: once the loop has ended (nothing blocking, or the
   user decided), one more reviewer run, through steps 1 to 4, with the same brief and
   a focus on the areas listed under `Sensitive` that the diff touches: who can read or
   change what, what can be lost or exposed, what a migration does to existing rows.
   Its blocking fixes get targeted passes as in step 3, three runs at most for this
   pass.

Then move on, as the skill says.

## A targeted pass

One reviewer run on one change, not on the whole diff: a blocking fix (step 3), a
change asked at acceptance or by a human reviewer at follow-up, or the conflicts you
resolved when merging the base. Steps 1 to 4, with the same brief, except, in place of
the whole diff, the change (the finding, the user's request, or "the resolution of the
conflicts of the base's merge") and its diff:
- for the change asked, at the review stage back from acceptance or follow-up: from
  the commit its log line names (`from <commit>`, written by `JOURNAL set`); for a fix,
  or a change made on the spot at acceptance (even after an earlier return): from the
  last report's `HEAD:`. Without what merges of the base brought:
  `git log -p --first-parent --no-merges <commit>..HEAD`;
- for a merge, `git show --remerge-diff <merge commit>`, which shows every resolution
  (a plain `git show` hides one that kept a single side whole).
A sensitive ticket's extra pass (step 5) is targeted on the change too, only when the
change touches an area listed under `Sensitive`.
