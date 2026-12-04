# Spec: a ticket, from reading it to its pull request (`/jam`)

Status: draft · Target: first release, steps 1 (skeleton, the small ticket) and 2 (real
tickets, the medium and sensitive ones)

## Why

A ticket spans days and conversations. `/jam` runs it from reading it to its merged
pull request, keeps its memory in the journal (`docs/specs/journal.md`), and stops to ask
the developer only for the decisions that are theirs. The README, section "How jam
works", describes the workflow as the user sees it; this spec says what each stage does,
what it writes to the journal, and when it stops.

## Scope of this first version

The path of a **small** ticket, end to end: starting it from the main session; three
lines of framing, the test then the code, one review pass by a fresh agent (and a
targeted one after a blocking fix), one green light; delivery, follow-up and closing.
The roadmap's first criterion: a first small real ticket reaches its green light before
the pull request (`docs/vision.md`, step 1). Six real small tickets have run since.

The **medium** ticket, specified from what they showed, adds to that path: framing with
several criteria, the product rules and a plan, reviewed by fresh agents before the
user's first green light; up to five points to check. A **sensitive** ticket is a medium
one with one more review pass, focused on its sensitive areas. The roadmap's step 2 runs
them on real tickets.

Three choices of the maintainer, 2026-11-14, departing from what ADR 0019 and the README
first announced:

- **The session writes the code**, as on a small ticket. No real ticket has shown a need
  for an `implementer` subagent, which would add a plan hand-over format and a stopping
  protocol: the model that writes the plan carries it out, and a hand-over loses part of
  what it learned. The reviewer gets the ticket, the criteria, the user's decisions and
  the diff, never the plan or the conversation, which keeps the author's intent away
  from the review.
  Settled on 2026-12-04: the question opens again only if the figures show the coding
  session compacting its context.
- **The framing has its own reviewer**, `framing-reviewer`: reviewing a plan against the
  code and reviewing a diff by running tests and mutations are two different jobs. It
  runs as three passes in parallel, one per angle, then targeted passes on what the
  fixes changed (M5).
- **Acceptance stays in the conversation**, without a browser agent: browser tools differ
  from one machine to the next, and the user ran the acceptance of the small tickets
  without friction. A project that has an acceptance procedure links it.

Three more, 2026-12-04, from the 127 `jam:` lessons of real tickets gathered by then, 79
of them from one project of some fifty tickets:

- **No clear before review and acceptance** (see "Moving on").
- **The base branch is checked at every move**, by the script (see "Moving on").
- **A green light can carry a small change** (see "acceptance").

## How the skill is built

`init` showed the cost of one long skill: past a certain length, the model drops rules.
So:

- One command, `/jam`, for setting up and for every ticket: the user should not have
  to remember which command fits where, and typing `/jam:ticket` after each `/clear`
  was a friction the maintainer met on a real ticket. A plugin skill named after its plugin answers
  to `/jam`.
- `skills/jam/SKILL.md` is a short router. It finds where the ticket is, then reads
  **only** the file of the current stage, or `init.md` to set up.
- One file per stage, in `skills/jam/stages/`: `start.md`, `framing.md`, `code.md`,
  `review.md`, `acceptance.md`, `delivery.md`, `follow-up.md`. Each says what the stage
  does, what it writes to the journal, and when it stops. None names the next stage
  (see "Moving on"). The medium ticket's framing differs enough to live in its own
  file, `framing-medium.md`, which `framing.md` sends a medium ticket to; the other
  stages say in a line or two what changes for a medium ticket. A targeted review pass
  is described once, in `review.md`, and read from there by the stages that need one.
- Anything with one right answer comes from `journal.py`: key, journal path, whether the
  session is in the main worktree, stage, next stage, how far the base branch moved.
- `JOURNAL` below means `python3 "${CLAUDE_PLUGIN_ROOT}/skills/jam/journal.py"`,
  written in full in each command, never through a shell variable (zsh would not split
  it);
  "the project file" means the merged result of the shared and personal files.

### Requires from `journal.py`

`key` also prints `main_worktree=yes|no`, `yes` when the checkout is the repository's
main worktree (its git dir is the common git dir). The router uses it to refuse a ticket
branch checked out in the main worktree. `next --base` tells how far the base branch
moved, and `set` writes `from <commit>` on a return to `code` (see "Moving on" and
"review").

## The router: `/jam [<id> | init]`

The skill's argument (`$ARGUMENTS`) is `init`, a ticket id, or nothing.

1. `init`: read `init.md` (see `docs/specs/init.md`) and follow it. Otherwise,
   `JOURNAL key` gives the current branch, its key, `main_worktree`, and whether the
   journal exists or is archived. `key` fails (a detached HEAD, during a rebase for
   instance): say so and stop. No project file, or no `Base branch` in it: say that jam
   is not set up here yet and follow `init.md`, which asks before it writes anything;
   the ticket waits for the next `/jam`.
2. **On the project file's `Base branch`, in any worktree**: the main session. The
   branch decides, not the worktree: with a bare repository, the main session is in a
   linked worktree on the base branch. A test
   run on a bare repository routed its main session to framing, on a ticket named after
   the base branch.
   - with an id: `JOURNAL key --key <id>`. A journal exists: give the command to open its
     session (`Worktree` from `JOURNAL show --key <id>`), nothing else. Archived: say the
     ticket is closed. Otherwise: read `stages/start.md`;
   - without an id: `JOURNAL list`, and the project file's `List my tickets` if it has
     one, then ask which ticket to start or reopen.
   The main session never creates or writes a journal.
3. **On another branch, in the main worktree** (`main_worktree=yes`): say that tickets
   start from the base branch, each in its own worktree, and stop.
4. **On another branch, in a linked worktree**: the ticket's session.
   - with an id: `JOURNAL key --key <id>`; a `key=` that differs from the branch's:
     refused, the session works on its own ticket only; to start that ticket, run
     `/jam <id>` in a session on the base branch;
   - archived: say the ticket is closed, and stop;
   - no journal: read `stages/framing.md`;
   - a journal at `closed` (an archive move that failed): run `JOURNAL close` again, with
     the same options;
   - a journal: `JOURNAL show`, say where things stand in three sentences (goal, stage,
     `Resume here`), and wait for the user. On the go-ahead, read the file of the
     journal's stage. A merge of the base in progress was started at the end of the
     stage (or, at follow-up, right before the merge): it is finished as "Moving on"
     says, then the session goes on from there.

### Moving on

At the end of a stage: `git fetch origin` (a failure is said, and the check uses the
last fetched state), then `JOURNAL next --base <Base branch>`, then
`set --stage <next>`, then read that stage's file. At the end of delivery, `next`
without `--base`, and no base check: a merge of the base made after the push would stay
local, and follow-up checks the base right before the merge. Only going back is named in
a stage file: acceptance → code, follow-up → code. At `follow-up`, `next` answers
`closed`: never `set --stage closed`; the ticket ends with `JOURNAL close` once the PR
is merged.

**The base branch** (`base_behind` above 0) moved since the ticket's branch took it.
Before the next stage, the session merges it in, `git merge --no-commit <base_ref>`,
and, unless it was a fast-forward (the ticket has no commit yet, as at the end of
framing), resolves the conflicts, runs `Tests`, commits (the user's own settings may ask
for agreement), and logs it with `set --log "base merged: N commits, C conflicts"`.
Always a merge, never a rebase: a merge needs no forced push once the branch is pushed,
and leaves a commit whose resolutions a reviewer can read (`git show --remerge-diff`).
`--no-commit`, because a clean merge would otherwise commit on its own, past a user who
wants to agree to each commit.

Conflicts resolved get one targeted review pass (see "review") before the next stage,
unless that stage is a full review, whose diff holds them; a review back from acceptance
or follow-up is only targeted, so it does not. A resolution is code no reviewer has
seen. Before delivery, an agreement to push given at acceptance does not cover
resolutions made after it: delivery asks, with what the pass found. A clean merge gets
the tests only: they run the merged code. Two lessons asked for a review of files
changed on both sides even without a conflict; this version leaves that to the tests,
until a clean merge breaks something they missed. `base_behind` empty: the base could
not be compared, which the session says in one line.

Lessons of eighteen real tickets record the base moving during review, acceptance or
delivery, noticed late, by chance or because the user asked, up to three times on one
ticket; an acceptance was made on code that was not the code delivered.

**No clear.** No stage asks the user to run `/clear`. Review and acceptance of a medium
ticket used to start from an empty conversation, so that the session that wrote the code
would not judge it by what it meant to do. The judging is done elsewhere: by the
`reviewer`, a fresh agent that never sees the conversation, and by the user at the green
light. On real tickets, the clear cost a resume each time, and was worked around on
nine of them, seven by asking a fresh reviewer for a targeted pass from the same session
("the independence lies in the agent, not in the session"); two `Resume here` written
for a clear were wrong, one dropping the sensitive pass, the other planning past the
clear. No lesson reports a session setting aside a valid finding of its own review; the
two lessons on that point show sessions raising findings the reviewer had under-rated.
What the clear protected, the sorting of the findings, is now shown to the user: a
finding the reviewer marked blocking and the session left unfixed gets its reason
appended to the review's report, and acceptance shows it. The user may still clear at any
time, a long conversation being a good reason: the journal carries the ticket.

Going back to code, from acceptance (a change that adds or changes a criterion, or the
approach, see "acceptance") or from a human reviewer at follow-up, goes through review
and acceptance again. That review is one targeted pass on the change asked, not a review
of the whole diff.

**Before handing back to the user**, the journal holds what changed in the turn: new
decisions, and `Resume here` (one or two sentences a new session can act on) when the
next step changed; nothing changed, nothing to write. Every stage file of the ticket
session repeats this rule: a stale journal is the only way to lose work. It is tied to
the end of a turn, not to a `/clear`: after a `/clear` or a closed window the model
gets no turn, and no hook gives it one (`SessionEnd` runs a command, cannot block, and
the model never sees it).

**A decision that changes** is replaced, never written a second time beside the first:
`set --replace "<words of the old one>" --decision "<the new one>"`. The old one stays,
struck through. On real tickets, sessions edited the journal by hand so that the user
would not read both versions at the green light. Settling a decision the code made "to
settle" is not a change: it adds a `Settled:` line (see "acceptance").

**A long journal**: `show --section <title>` prints only the sections a step needs. The
largest real journals reach 41 000 characters without their log, five of them past the
30 000 a tool shows at once.

## Stages

### Still worth doing?

A ticket picked from the backlog may be done, blocked or outdated. Finding out after a
worktree, a new environment and a full test run wastes a session (seen on a real
ticket: six minutes of tests before anyone asked). So, right after reading the ticket,
reading only and on this ticket only:

- already done: a merged PR names it, or the code already does what it asks;
- blocked: it depends on a ticket still open;
- outdated: the code it names is gone, or a later ticket or decision replaced it.

Nothing points to done, blocked or outdated: one line, and the stage goes on without a
question. Any sign of one, proven or only suspected: one to three lines with what shows
it, and the user decides whether to go on.
This is a check inside start and framing, not a stage. When start ran, framing checks
again: a cheap repeat, kept for worktrees made without start, and because start may
read a base branch older than the worktree's. jam closes no ticket and sorts no
backlog: closing the ticket is the user's call.

### start (main session)

1. Read the ticket with the project file's `Read a ticket` command. No such command: ask
   the user for its title and content. Then **check that it is still worth doing** (see
   "Still worth doing?"), before any branch or worktree exists.
   Then look for work already started on this ticket, whatever created it: a branch
   whose key is the ticket's, or a worktree on it. Found: reuse it, create nothing, and
   say so. A real run had two main sessions start the same ticket three minutes apart;
   only one worktree survived, by luck.
2. Build the branch name from `Ticket branch`: `{id}` is the ticket's id without `#`,
   `{slug}` a few words of the title in lowercase ASCII joined by `-`, and `{type}`,
   when the format has it, the kind of change (`feat`, `fix`…) among those seen in the
   repository's branches. Announce the name and go on, without waiting. On six real
   tickets the proposed name was asked about and
   accepted six times out of six, once after a minute's wait.
3. Check with `JOURNAL key --branch <name>` (without `--key`, which would win) that it
   gives the ticket's key. If not, typically a tracker key such as `ENG-142` without a
   `Ticket pattern`, say so and propose either rerunning `/jam init` to add the pattern,
   or a branch named after the key itself.
4. When the project's own instructions (`CLAUDE.md`, the project's memory) say how to
   create a worktree or open a session, with a tool of the user's, follow them for this
   step and the next. jam names no such tool: the router only needs a ticket branch in
   a linked worktree, whoever created it. Otherwise,
   create the worktree next to this session's, at `<worktree>-<key>` (lowercased,
   `<worktree>` from `JOURNAL key`), from
   the project file's `Base branch`, after `git fetch origin`:
   - new branch: `git worktree add --no-track -b <branch> <path> origin/<base>`;
   - local branch already there: `git worktree add <path> <branch>`;
   - branch only on `origin`: `git worktree add -b <branch> <path> origin/<branch>`;
   - branch already checked out in a worktree (`git worktree list`): reuse that path.
5. Give the command that opens the ticket's session and starts framing:
   `cd <path> && claude "/jam"`: the ticket session finds the ticket from its
   branch, and the same command resumes it later. Say that jam must be enabled for that
   folder too: installed in user scope, or in project scope with `.claude/settings.json`
   committed on the base branch; not local scope. Write nothing else.

### framing

1. Read the ticket with `Read a ticket` (the id as the tracker writes it). No command:
   ask the user. A branch with no ticket behind it (`refactor/auth`): ask what it is for.
   Then check that it is still worth doing, as in start: the worktree may have been
   created by another tool, without start.
2. Read the code it touches. Propose a size with one sentence of reason, and say whether
   it is sensitive: it is when it touches an area listed under `Sensitive` in the
   project file. **Small** when one done criterion is enough, no product rule needs
   settling beyond one question, and the diff reads in one sitting; otherwise
   **medium**. A sensitive ticket is always medium and never runs as small: a user who
   disagrees disputes the sensitivity, not the size. The user confirms; a ticket the
   user wants small although it looks medium is run as small, and the decision is
   recorded once the journal exists. Steps 3 to 5 below are the small ticket's; a medium
   one follows "framing, medium" instead.
3. Agree with the user on three lines: the goal, one done criterion, the test that proves
   it. The agreement is the go-ahead to write code, and the question says so: on a real
   ticket, the session went from framing to code while the project wanted an explicit
   go-ahead first. A product question the code cannot answer is asked as a short
   multiple-choice question, recommended answer first.
4. `JOURNAL init --size small --sensitive no` with `--title`, `--goal`,
   `--done-when "- [ ] <criterion> · proof: <test id>"` and `--resume` (the next action,
   such as "Write the failing test of …"; with no ticket behind the branch, the goal
   holds what the user said it is for); then the size decision, if any, and each
   product answer with `set --decision`.
5. Run the project file's `Tests` once on the untouched branch, in the background, and
   read its result: on real tickets, the suite outlasted the ten minutes a foreground
   command gets. A failure is not the ticket's: record it with `set --log`, and agree
   with the user how to go on (a missing `.env` or dependency in the new worktree, a red
   base branch).

### framing, medium

`stages/framing-medium.md`. A ticket resumed at `framing` with a journal never runs
`init` again (it would refuse, and `--force` would erase the decisions): the router
sends a medium one there, which starts the base tests again (they ran in the closed
session), reads the ticket again, and goes on from the step `Resume here` names; a
`Stop at framing` already `seen` or `explained`, or `corrected` with a note ending in
`; go-ahead given`, means the green light was given.

M1. Start the project file's `Tests` on the untouched branch in the background, first,
    so that it runs during the framing: a base suite of six to twelve minutes, run in
    the foreground, blocked real sessions.
M2. Draft, without asking yet, the goal (with no ticket behind the branch: what the user
    said it is for); the done criteria, each naming its proof: a test, or a check at
    acceptance for what no test shows at a fair cost (a page's look, a deployment); what
    the ticket asks that this ticket leaves out; and the plan: the steps in order, the
    files they touch, the tests first.
M3. `JOURNAL init --size medium --sensitive <yes|no>` with the draft: `--title`,
    `--goal`, the criteria in `--done-when` (one `- [ ] … · proof: …` line each),
    `--plan` and `--resume`; each thing left out with `set --decision`. The journal
    exists before the first question, so that no answer is lost with the window.
M4. The product questions the code cannot answer, each a short multiple-choice
    question, recommended answer first, with what each answer costs; each answer
    recorded at once with `set --decision`, and the criteria or plan updated with `set`.
    The user agrees once, at M6, to a framing already reviewed: agreeing before the
    review too would ask twice for the same thing.
M5. Run three `framing-reviewer` passes at once, one per angle, and wait for all three
    answers. Each is given the same brief: the ticket's text as `Read a ticket` prints
    it (or the journal's `Goal` when no ticket is behind the branch), the goal, the done
    criteria, the plan, the decisions, the paths under the project file's `Links` that
    serve it (agent instructions, specs), and its angle:
    - `ticket`: each request of the ticket is covered by a criterion or left out by a
      decision; each product rule the plan or the criteria decide is among the
      decisions;
    - `plan`: each plan step against the code it names or relies on;
    - `proofs`: each criterion can be proved, its proof could not pass while the ticket
      is not done, and it is the smallest that suffices.
    Before anything else, even a question to the user, the three answers are saved, as
    they came, to `<reports>/framing-review-<run>.md` (the run following the highest
    already there, 1 the first time) and logged once, duplicates merged under the higher
    class: `set --log "framing review: N blocking, M other"` (the stats do not count it
    as a code review). A framing resumed after a `/clear` with reports already there
    reads the highest one instead of running the passes again; each report of the angle
    `changes` counts as a targeted pass made. Then each finding is checked in the code.
    A finding is blocking only if it shows a criterion no proof can show, or whose proof
    could pass while the ticket is not done, a plan step the code contradicts, something
    the ticket asks that no criterion covers and no decision leaves out, or a product
    rule the plan decides that is not among the decisions. The blocking ones are fixed,
    with the user when a product rule changes; each other finding is taken or set aside,
    in one line appended to the report, and shown at the green light. Then, if the
    framing changed, one targeted pass: one `framing-reviewer`, angle `changes`, given
    the brief as it is now and the last report, checks that the fixes hold and add no
    new defect; a blocking finding from it is fixed and gets one more targeted pass at
    most; then the user decides. Each pass is saved and logged the same way.

    Why three angles and a targeted pass: on three real tickets, the second and third
    full runs together found more real blocking findings than the first (10 against 6),
    and 8 of those 10 were in the framing from the start: a run that reads the whole
    framing does not go through every item. Replaying the first run of those tickets
    against the 14 real blocking findings present from the start: the current
    instructions found 7, one reviewer told to be exhaustive 9, three angles in parallel
    all 14, with no false blocking finding, but marked only 8 of them blocking (hence
    each other finding is taken or set aside) and gave 25 blocking findings to sort
    instead of 6, one of them disproportionate, for about three times the tokens of one
    run. The remaining 2 of the 10 were made by the fixes themselves, which only a pass
    on the changes can see. The proportion rule (the smallest proof that suffices; more
    tooling than a criterion needs is never blocking) comes from a real ticket whose
    three runs grew its proofs into tooling the user then asked to remove.
M6. Read the base tests' result (still running: wait), handled as in step 5. Then the
    first green light, in one message of plain text, as at acceptance: the goal, the
    criteria and their proofs, the product decisions and what is left out, the plan,
    what the framing review found and what changed, each other finding taken or set
    aside, and the base tests' result. The answer,
    awaited as text, is recorded with `JOURNAL stop` (at `framing`): `seen` or
    `explained` is the go-ahead to write code; `corrected --note` is applied with
    `set`, the changed lines shown, and the green light asked again, without another
    framing review; unless the same answer gave the go-ahead with the correction
    ("change this, then go"): the note ends with `; go-ahead given`, the correction is
    applied, the changed lines shown, and the session goes on. On a real ticket, asking
    again for a go-ahead already given served nothing.

### code

1. Write the test of the done criterion, run it, and check that it fails for the right
      reason. Then write the code until it passes. A medium ticket follows its `Plan`, one
   criterion at a time, test first; a criterion proved by a check at acceptance has no
   test to write. When the plan does not fit the code, the session
   stops, says what does not fit, and agrees the change with the user (`set --plan`,
   and a decision), instead of forcing its way.
2. Run `Tests` (in the background, then read the result) and `Lint` from the project
   file. A missing command: ask the user and
   offer to add it to the project file. A failure unrelated to the change: stop, show the
   end of the output, and agree a fix with the user.
3. Each decision the code made on its own:
   `set --decision "Decided by the code: … (to settle)"`.
4. When the test passes: `set --tick "<words of the criterion>"` (a test other than the
   one the criterion names: `set --done-when` with the proof corrected). Commit on the
   ticket branch in the repository's style; the user's own settings may ask for
   agreement.

### review

1. The working tree must be clean (the code stage commits before review); otherwise the
   diff is shown to the user: a change the code stage did not make (a mutation left by
   an interrupted review, found by a later session) is restored, never committed; the
   rest is committed with their agreement, or the stage stops. One pass by the
   `reviewer` subagent, waited for: the session touches nothing in the worktree
   until it answers, since the reviewer may change and restore files. It is given: the
   ticket's text as `Read a ticket` prints it (or what the user gave at framing), the
   goal, the done criterion, the decisions except those the code made on its own and
   those replaced, the diff `origin/<base>...HEAD`, the project file's `Tests` command,
   its `Review: project checks`, and the paths under its `Links` that serve a review
   (agent instructions, a review grid, by its path; its steps are never copied in). Not
   the plan, nor the code's own decisions: they are the author's intent, and the
   criteria carry what the review needs from them. The user's decisions are given: on a
   real ticket, a criterion the user had relaxed came back blocking as first written,
   since the reviewer could not see the agreement. Nothing else: on real tickets,
   sessions added "read the issue" or a project's review steps to the brief, which the
   reviewer's rules exclude, and it refused them; the ticket's text is now given
   instead.
2. Then `git status --porcelain` again: anything listed comes from the review (a
   mutation left behind by an interrupted reviewer, files the tests wrote); it is shown
   to the user, and tracked files are restored once they agree. The reviewer's own
   check only holds if it runs to the end; this one does not depend on it.
3. Check each finding in the code before acting on it. A finding is blocking only if it
   describes a concrete failure scenario or breaks the done criterion. Fix the blocking
   ones, rerun the tests, commit; one the reviewer marked blocking and the session
   judges is not stays unfixed only with its reason, appended to the report as
   `Left unfixed: <finding>: <why>` and shown at acceptance (see "Moving on", "No
   clear"). Not as a decision: decisions go to the next reviewer, and this one is the
   author's view. A blocking fix gets a targeted pass (below). Repeat while a fix is
   blocking, three reviewer runs at most (`docs/vision.md`, principle 7); then the user
   decides. On a real ticket, the fix of a blocking finding changed approach and went to
   the PR unreviewed. The other findings, fixed or not, get no second pass.
4. `set --log "review: N blocking, M other"`, once per reviewer run, the targeted pass
   included; and the reviewer's answer, as it came, saved to `<reports>/review-<run>.md`
   (`reports=` from `JOURNAL key`; the run number follows the highest already there,
   since a later session would otherwise start again at 1), its first line the commit
   it reviewed, its second the kind of pass (`Pass: full`, `change`, `fix`, `conflicts`
   or `sensitive`), so that a resumed session knows which one it was. A later session
   finds the findings there, and a later targeted pass on a fix takes its diff from the
   last report's commit.
5. A sensitive ticket gets one more reviewer run once the loop has ended (nothing
   blocking, or the user decided): the same brief, with a focus on the areas listed
   under `Sensitive` that the diff touches, their security and their data (who can read
   or change what, what can be lost or exposed, what a migration does to existing
   rows). Its blocking fixes get targeted passes as in step 3, three runs at most for
   this pass, and each run is logged and saved as in step 4.

**A targeted pass** is one reviewer run on one change, not on the whole diff: a blocking
fix (step 3), a change asked at acceptance, a change asked by a human reviewer at
follow-up, or the conflicts of a merge of the base (see "Moving on"). Steps 1 to 4, with
the same brief, except the change (the finding, the user's request, or the merge) and
its diff in place of the whole diff. For a fix, or a change made on the spot at
acceptance, the ticket's own commits since the last report's commit (for a change asked
on a return to code, see below), without what merges of the base brought
(`git log -p --first-parent --no-merges <commit>..HEAD`): a plain diff from that commit
would hold every ticket merged into the base meanwhile. For a merge,
`git show --remerge-diff <merge commit>` (git 2.36+): a plain `git show` hides a
resolution that kept one side whole, which is the one that silently drops a change. A
sensitive ticket's extra pass is targeted on the change too, only when the change
touches an area listed under `Sensitive`: on a real ticket, the extra pass on a change
of style and a layout test had nothing to look at.

Back from acceptance or follow-up (in `show --section Log`, the text after the time of
the last line that enters `code` starts with `acceptance → code` or `follow-up → code`;
decisions carry no time): the review is one targeted pass, the change being the one
asked (from acceptance, the last acceptance stop's note; from follow-up, the last
decision starting with `Asked by a reviewer:`). Its diff starts at the commit `set`
wrote on that line when the ticket went back to code (`from <commit>`), not at the last
report's: a pass on conflicts may have run in between, and its report's commit would
leave the change out. Detection reads that line, not "after the last `review:` line",
for the same reason.

A review resumed with `review:` lines after the last `code → review` line goes on from
its reports, the highest-numbered `review-<run>.md`, one per `review:` line: their
`Pass:` lines say which passes ran (the main loop's, the sensitive one's), and a commit
after the last one's `HEAD:` that fixes one of its blocking findings still waits for its
targeted pass. A pass on conflicts at the end of code is logged before `code → review`,
so it never counts as the review's own.

### acceptance

The green light before the pull request (a medium ticket's second), in one message of
plain text, never inside
a question tool's form, and its answer is awaited as text. On five real tickets out of
six the acceptance came as a form alone: the text before a form can be hidden, and the
user asked how to log in to check the change.

The message holds:

- the goal and the criteria with their proofs;
- the decisions made by the code, to settle;
- what the review found, what was fixed, what was left, from the saved reports, with
  each `Left unfixed:` line and its reason;
- if the change is visible: at most three points to check (five for a medium ticket),
  and how to see them (the project file's `Run` command, a page, a command); when the
    project file's `Links` names an acceptance procedure, it is followed to prepare them;
- each criterion proved by a check at acceptance, with how to check it, beyond that
  limit; ticked once the user accepts.

The answer is recorded with `JOURNAL stop`:

- accepted as is: `stop seen` (or `explained` after an explanation); that is the green
  light;
- a change no criterion has to name (a fix, a wording, a detail of the look, a small
  addition): `stop corrected --note "…"`, the note ending with `; green light given`
  when the same answer gave it for after the change ("fix it, then deliver"), so that a
  resumed session knows. The change is made here: the test first when it changes a
  behaviour, the code, `Tests`, a commit, then one targeted pass (see "review"). The
  session shows the changed lines and the pass's result. Green light given and the
  pass's first run found nothing blocking: that answer is the green light, and the
  session moves on, saying so. Otherwise, a blocking finding included even once fixed,
  it asks again, and records the new answer the same way;
- a change that adds or changes a criterion, or changes the approach: the `corrected`
  stop, then back to code (`set --stage code`, which logs the commit the targeted review
  will start from); the flow comes back here, through review, with a new message and a
  new stop.

Why: on real tickets, a correction of one line, or of seven lines of style, sent the
ticket to code, review and a new acceptance; green lights given in advance ("fix it,
run it again, then deliver") had no way through, and sessions recorded a stop the user
never saw, or asked twice for a decision already taken. Over fifteen lessons said so.

Each decision to settle gets one more line, which keeps what the code chose beside what
the user made of it:
`set --decision "Settled: <decision> → kept"` or `→ changed: …`.

### delivery

1. Ask the user once, for the push and, if there is none yet, the PR: two separate
   agreements were asked on a real ticket, for one decision. jam sets no permission
   rule: the skill itself asks. An answer at acceptance, seen in the same conversation,
   that already agreed to them ("then deliver", "then push and open the PR") is that
   agreement: on real tickets, asking again served nothing. Conflicts with the base
   resolved since (see "Moving on") are not covered: delivery asks, with what the pass
   on them found. A session resumed since asks too: the journal's note says a green
   light was given, not what it covered. The user's own settings may still ask before
   each push.
2. Push the branch: `git push -u origin <branch>`. No PR yet: open it with the project
   file's `Open a PR` command, adding a title and a body (`--title` and `--body-file -`
   reading stdin for `gh`, `--title` and `--description` for `glab`; never a body file
   inside the repository). The body follows the PR template under `Links` if there is
   one, and holds the goal, the criterion and its test, the product decisions, and
   `Closes #<id>` when the tracker is the forge's. Decisions live in the journal, on
   this machine only: the PR is where others see them. Then `set --pr <number>`, the
   bare number read from the command's output.
3. A PR already exists (back from follow-up): skip the PR, push only.

### follow-up

- Right after delivery, the PR's checks are watched in the background with the forge
  CLI (`gh pr checks <PR> --watch`, `glab ci status --live`), and their result is told
  to the user when they finish (no check reported yet: again a minute later). On two
  real tickets the user was the one who saw the CI fail, ten to twenty minutes after
  the PR. On resume or when asked: the checks again. A failing check is fixed on the
  branch, pushed with the user's agreement, and watched again. A project with no checks
  to watch (no forge, no CI) skips this in one line: on a project without a forge, this
  step was noted useless on nine tickets. The session sees it from the repository;
  no field in the project file says it.
- A human reviewer asks for a change:
  `set --decision "Asked by a reviewer: …"`, then `set --stage code`; the flow comes
  back through review, acceptance and delivery, which then only pushes. The prefix tells
  the request from the decisions the code adds meanwhile; it is not "to settle", since
  the change answers it.
- Once the PR can be merged (checks green, required approvals given), the session offers
  to merge, in one question, the way the project merges (its instructions, else the
  forge CLI's merge command with the method its recent PRs used); the user merges or
  agrees. On five real tickets out of six, the user asked the session to merge. Right
  before the merge: `git fetch origin` and `JOURNAL next --base <base>`; the base moved:
  it is brought in as "Moving on" says, pushed with the user's agreement (showing them
  what a pass on conflicts found), the checks are watched again, and the base checked
  again, until it has not moved. On real tickets, the base received other tickets
  between the last green suite and the merge, and the merged result had never run. Once
  merged, before closing, one pass on the journal:
  - tick each box of `Done when` whose proof holds now (`set --tick`); one that
    cannot be ticked is said to the user; if they decide to close anyway, its reason
    goes in with `set --decision`, then, at the close below,
    `--force --pending "<the box>"`;
  - the decisions taken since delivery (a merge order changed), and a red CI fixed
    with `set --log`;
  - **lessons**, with `set --lesson`, starting from those already noted during the
    ticket (`set --lesson` cannot take one back), from two separate questions. About the
    code or the project: a trap met on this ticket, which may be promoted, with the
    user's agreement, to `CLAUDE.md`, to the project file's `Review: project checks`, or
    to a linter rule. About jam: an instruction that failed, had to be worked around, or
    served no purpose, each lesson starting with `jam:`; none at all is written
    `jam: nothing to report`. At close, `journal.py` copies the others to
    `$JAM_HOME/jam-lessons.md` for the maintainer: removing a rule is as valid an
    outcome as adding one. The jam question recommends no answer: offered "nothing to
    add" as the recommended one, a session lost a friction the user had just met. A
    single question about "a friction in the workflow" was tried on the first real
    ticket: the session wrote only lessons about the code, while jam had failed four
    times. They are asked here, not at delivery: on a later ticket, the session closed
    straight after the merge, with the done criterion still unticked, and missed what
    follow-up had taught (a red CI, a merge order changed), then edited the archive by
    hand.
  - **what remains open** outside the code (code review findings left aside, in the
    `review-*.md` reports; the framing review's were sorted at framing; decisions still
    "to settle"; remarks out of the ticket's scope): the session sorts each one itself,
    as an issue (a defect, a decision someone must take, something to watch) or as
    dropped, with one line why. One question shows the list, the issues' titles and what
    they say; one agreement creates them all with the CLI the project file's commands
    use (none: the drafts go to the user), each logged `issue <id>: <title>`, and each
    dropped item recorded once agreed, with `set --decision "Dropped: … (why)"`. Apart
    from a done box closed with `--force`, nothing is left pending in the journal. On a
    real ticket, two errors found by the review left as pending were never followed up;
    on later ones, the user asked for the issues to be created without being asked one
    by one, and for nothing to stay in the journal.

  Then `JOURNAL close`. An archive is never edited: what was forgotten is told to the
  user. `close --force` only on the user's explicit request. Then the worktree and the
  branch are removed, from this session, once the user agrees, as its last action: the
  way the project's own instructions say (as in start, step 4), else, with
  `<main worktree>` read first from `git worktree list` (it fails once the session's
  folder is gone), in one command:
  `git -C <main worktree> worktree remove <path> && git -C <main worktree> branch -D <branch>` (`-D`, since a squash merge leaves it
  unmerged locally). Modified or untracked files, not ignored ones, make
  `worktree remove` refuse: they are shown, and `--force` waits for the user's
  agreement. The commands used to be given to the user, to run from the main session:
  on six real tickets out of six, the user handed the task back to the ticket session.

## The `reviewer` subagent

`agents/reviewer.md` in the plugin.

- Fresh context: it receives only what the review stage gives it, never the conversation.
  The ticket's text comes in that brief: the reviewer runs no tracker command.
- Tools: `Read`, `Grep`, `Glob`, and `Bash`, to read git and to run the project's tests.
  It may prove that a test guards a line by changing it, running the tests that cover
  it and restoring the file with `git restore`: one mutation at a time, only on a clean
  working tree, tracked files only, and only if the tests run on the worktree's own
  files. It never commits, pushes, switches branch, starts anything beyond the `Tests`
  command, or runs `git clean`, `git stash`, `git reset`, `git checkout` or `git add`
  (a model told to leave the tree clean could reach for them, discard work, or with
  `git clean -x` delete `.env` or `.venv`); what remains at the end is listed, never
  deleted. `Bash` itself is not
  restricted. Limiting it to `git diff`
  and `git log` was tried first: on a real ticket it ran none of the tests and
  mutations it was asked for and deduced them instead, and the session had to replay
  them. Each finding says whether it was proved by running something or deduced, and
  the answer ends with the tests and mutations run and the last `git status`.
- `model: opus`, `effort: xhigh`: review is where judgment is needed (`docs/vision.md`,
  principle 10). The alias follows the latest Opus.
- It returns a list of findings, each with file and line, the failure scenario or the
  broken criterion, and `blocking` or `other`; or says there is none. No style remarks
  the linter already covers.

## The `framing-reviewer` subagent

`agents/framing-reviewer.md` in the plugin.

- Fresh context: only what framing gives it (M5), never the conversation.
- Tools: `Read`, `Grep`, `Glob`. It reads the code the plan touches; it runs nothing and
  changes nothing: no test proves a plan.
- `model: opus`, `effort: xhigh`, like the reviewer: a plan is where a wrong turn costs
  the most.
- It returns findings, each with the criterion, plan step or product rule concerned,
  what in the code or the ticket shows the problem (file and line when there is one),
    and `blocking` or `other`, by the rule of M5, after its checklist: it reviews the
  angle it is given and goes through every item of it, one by one, with a verdict for
  each, even "nothing to report". With the angle `changes` and the last report, it
  reviews only what changed in the framing to answer the findings, and what it
  touches.

## Also in this version

- A subagent may come back as a notification rather than in the same turn: the session
  waits for it and schedules no wake-up. On one real ticket, the session scheduled
  wake-ups that came back as messages the user did not write; on another, it noted
    that the old instruction "in the foreground" could not be followed.
- The session-start hook, exactly as the journal spec defines it.
- Journal content in the user's language; field names and section titles in English.
  Everything shown to the user is in their language, short status lines included: the
  skill's files are in English, and on six real tickets out of six the first line the
  user saw was English ("No journal: framing stage."). The router says it, and every
  stage file repeats it in its first line, start included.
- Nothing is written to the tracker, except what the PR's closing line does on merge,
  and the issues the user agrees to (see follow-up, what remains open).
- A jam instruction that fails, is worked around or serves no purpose is recorded at
  once as a `jam:` lesson, in any stage: by the close it would be forgotten. A trap met
  in the project's code is recorded at once too, without `jam:`: with a single channel,
  a session filed a code trap under `jam:`, and `set --lesson` cannot take it back.

## Out of scope for this version

- The large ticket; the level above the ticket.
- An `implementer` subagent (settled, see "Scope") and a browser acceptance agent.
- Copying decisions to the ticket in the tracker (the PR carries them).
- Reading past lessons at framing.
- Reviewing someone else's PR; a PR closed without merge.

## Done when

On a real repository with a project file:

- `/jam <id>` from the main session creates the branch and the worktree and gives
  the command to open the session; it writes no journal;
- in that session, a small real ticket goes through framing, code, review and acceptance
  to its green light, then delivery opens the PR after the user's agreement;
- a `/clear` in the middle, followed by `/jam`, resumes at the right stage from
  the journal alone;
- the journal holds the goal, the criterion and its test, the decisions, at least one
  lesson, and one stop line;
- after the merge, `close` archives the journal;
- a real medium ticket and a real sensitive one go through the framing review and the
  first green light, code, review (with the extra pass for the sensitive one),
  acceptance and delivery, with no `/clear` asked; a `/clear` or a closed window at any
  point, followed by `/jam`, resumes at the right stage from the journal alone;
- on a ticket whose base branch moves before acceptance, `next` shows it, the base is
  brought in and tested before the acceptance, and a conflict resolved gets a targeted
  pass;
- a small change asked at acceptance together with the go-ahead ("fix it, then
  deliver") is made, reviewed by one targeted pass, and delivered without a new
  question.
