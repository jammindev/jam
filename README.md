# jam

**A workflow for product builders working with coding agents.** It starts with the
ticket: framed with you, tests before code, reviewed by a fresh agent, checked, then a
pull request. Its memory is a journal kept outside the conversation, so a ticket survives
`/clear`, compaction, and days between sessions. Built to fit any stack and any tracker.

> **Status: early.** The `/jam` command, its two review subagents, the journal
> script (tested) and the session-start hook are written. Small tickets have run on real
> repositories; the medium and sensitive ones are being tried. jam runs on Claude Code
> today.

## Where it is going

The ticket is the first piece. A ticket rarely stands alone: it belongs to a milestone or
a project in your tracker, and a decision made in one ticket binds the others. Next, jam
gives each ticket the context of its subject and the decisions already made there. Bug
hunting, support answers and new specifications will then draw on the same decisions.
See [docs/vision.md](docs/vision.md).

## How jam works

### The idea

A ticket can span several days and several conversations. A conversation forgets: `/clear` empties
it, compaction summarizes it. jam keeps what matters outside the conversation, in one
journal per ticket: the goal, what "done" means, the plan, every decision, and the next
thing to do. Every new session on the ticket starts from it.

jam hard-codes no tool. It runs the commands written in your repository's project file:
read a ticket, run the tests, open a pull request. To change tracker or stack, you change
that file.

### Setting up a repository: `/jam`

One command does everything: `/jam`. On a repository with no project file, it sets jam
up; `/jam init` runs the setup again later. It reads your repository to fill the project
file: your code host (GitHub, GitLab), your tracker, the branch you develop from, the
format of your branch names, the commands that run tests and lint, and links to the
files that already describe your project (`CLAUDE.md`, specs, tool configs, PR
templates). It links to them; it copies nothing.

It asks you where to keep the file and what is sensitive in your code, and only asks
about the rest when it hesitates, with what it detected as the recommended answer. It
runs none of the commands: the first ticket does, and a wrong one is fixed in the file.
Then it shows you the whole file and, once you confirm, writes it, either in the
repository (`.jam/project.md`, for you to commit and push on your base branch, since new
worktrees start from it on `origin`) or outside it (`~/.jam/<repo-id>/project.md`), as
you choose. It touches no permission setting: the session asks you before pushing and
opening the pull request.

It never commits, never pushes, never writes to your tracker or code host.

### Starting a ticket

From your main session (the one in your repository's main folder), `/jam 142` reads ticket 142, creates its branch and a
separate working copy (a git worktree), and gives you the command to open a session
there. All the work on the ticket happens in that session, which keeps the ticket's
journal; your main session keeps none. There, `/jam` creates the journal on the
first run, and later finds it from the branch, says where things stand in three
sentences, and waits for you.

If a tool of yours already creates worktrees and opens sessions in them, keep using it:
`/jam` follows what your `CLAUDE.md` says about it, or you create the worktree
yourself, on a branch named after the ticket (`fix/142-…`), and run `/jam` in its
session.

### What a ticket goes through

The session reads the ticket and the code, then proposes a size; you confirm it. The size
sets how much process the ticket gets.

A **medium** ticket, the usual case, goes through six stages:

1. **Framing.** You and the session agree on the goal, the done criteria (each one names
   the test, or the check at acceptance, that proves it), the product rules and the
   plan. Product questions come as short multiple-choice questions, recommended answer
   first, each with its cost. Three fresh agents review the framing at once, each from
   one angle (the ticket, the plan against the code, the proofs), then one checks the
   fixes, if any. You give the first green light: your explicit go-ahead.
2. **Code.** The session writes the tests first, checks that they fail, then writes the
   code, step by step along the plan; when the plan does not fit the code, it stops and
   asks you. It lists the decisions the code made on its own; you settle them.
3. **Review.** A fresh agent reviews the diff against the ticket, the criteria and your
   decisions. It never sees the conversation or the plan, so it judges the code by the
   ticket, not by what the session meant to do. Each finding is checked in the code
   before it is fixed. A finding is blocking only if it describes a concrete failure
   scenario or breaks a done criterion; one the session leaves unfixed is shown to you,
   with why. The loop stops when a pass finds nothing blocking, after three rounds at
   most (a starting value, to be tuned on real tickets); then you decide.
4. **Acceptance.** If the change is visible, you get at most five points to check and
   how to see them, prepared with your project's acceptance procedure if you link one
   in the project file. You give the second green light. A small change you ask for is
   made right away, reviewed by a fresh agent, and shown to you; if your answer said
   "fix it, then deliver", that was your green light. A larger change goes back to the
   code, then through review and acceptance again.
5. **Delivery.** The session pushes and opens the pull request, asking you first,
   unless your answer at acceptance already agreed to it.
6. **Follow-up.** The session watches CI and tells you its result. A comment from a
   human reviewer on the pull request sends the ticket back to the code. Once the pull
   request can be merged (CI green, required approvals given), the session offers to
   merge; you merge or let it. Once merged, the session brings the journal up to date
   (the done criteria ticked, the last decisions) and writes the ticket's lessons, from
   two questions: a trap in the code, and a friction with jam itself (both noted as they
   happen, during the whole ticket). A lesson about the code can be moved to `CLAUDE.md`
   or the project file, with your agreement; those about jam are how jam improves. What
   is still open is sorted by the session into issues or dropped, with one line why; one
   agreement creates the issues. Then the journal is archived and, with your agreement,
   the session removes the working copy.

Before each stage up to delivery, and right before the merge, the session checks whether
your base branch moved since the ticket's branch took it. If it did, the session brings
it in and, once the ticket has code, runs the tests again, and a fresh agent reviews any
conflict it resolved. A conflict resolved after your second green light is shown to you
before the push.

You never have to clear the conversation: the journal carries the ticket, so you can
`/clear` whenever the conversation gets long, then `/jam` to go on.

A **small** ticket gets three lines of framing (goal, done criterion, test). The session
writes the test, then the code itself; one quick review pass follows (and a targeted
one after a blocking fix); you check the change if it is visible, and give one green
light before the pull request.

A **large** ticket is not available yet.

A ticket touching what your project file lists as sensitive (money, accounts, personal
data, migrations…) is never small, and its review gets one more pass focused on security
and data.

### An example

Ticket 142 asks for a CSV export of a month's stock movements. The session reads it and
the code, and proposes *medium*, not sensitive: the export holds no personal data; you
confirm. During framing it asks one question: semicolon or comma as separator? You pick
semicolon. The done criteria name two tests. The framing review finds a gap (cancelled
movements), which you settle; first green light. The session writes both tests, sees
them fail, writes the export, and notes one decision it made alone: an empty month gives
a file with only the header. You accept it. The review finds nothing blocking. You get
three points to check, with the page to open; second green light. The session asks
before pushing, opens the pull request and watches CI, then offers to merge; you agree;
the session writes one lesson, and the journal is archived.

### What jam asks of you

On a medium ticket: confirm the size, frame it with the session, settle the decisions the
code made, give two green lights, decide when a loop reaches three rounds, agree to the
push and the pull request, to the merge, and to the issues opened for what remains.

At each pause, jam notes whether you accepted, corrected, or asked for an explanation. How
often you had to correct its work shows how well the workflow serves you.

When a ticket closes, its journal records the ticket's figures: elapsed time, time the
agents actually worked, how often you stepped in, review runs and findings, tokens per
agent and model, the size of the pull request, compactions and clears. Most are read
from Claude Code's own transcripts and from the journal, so no model is asked to count;
the size comes from your forge, through a command in the project file.
`journal.py stats` prints them at any time.

### Where things live

- `<repo-id>` is a name derived from the repository's `origin` remote, such as
  `acme-shop`.
- The project file: in the repository, or in `~/.jam/<repo-id>/`, as chosen.
- Journals: always in `~/.jam/<repo-id>/`, never in the repository. When a ticket
  closes, its lessons about jam itself are also copied to `~/.jam/jam-lessons.md`, one
  file across all your repositories. A journal lives only on the machine where you
  work, so product decisions are copied into
  the pull request.
- When a session starts or resumes, and after `/clear` or a compaction, a hook gives
  Claude a short summary of the current ticket from its journal. It blocks nothing and
  writes nothing.

## Install

In Claude Code:

```
/plugin marketplace add jammindev/jam
/plugin install jam@jammindev
```

`/plugin install` lets you choose where the plugin is enabled. Updates from a third-party
marketplace are not automatic: update from `/plugin`. Then, in a repository:
`/jam`.

Requirements: `git` 2.36 or later, `python3` 3.9 or later, and a CLI for your forge
(`gh` or `glab`) so that jam can read tickets, open pull requests and see when they are
merged. Jira and Linear have not been tried yet.

`JAM_HOME` moves `~/.jam` elsewhere.

## Trust

A project file is code, like a Makefile: jam runs the commands it lists. Do not run jam on a repository, or a branch, whose project
file you do not trust, as you would not run its `make test`.

## Limitations

- Tested with Claude Code only. The ticket figures read Claude Code's transcripts, whose
  format is not documented. A change that breaks the reading makes the figures say
  `unavailable` or `suspect`, and the close notes it in `~/.jam/jam-lessons.md`; a
  subtler change can make a figure drift without warning, and the figures name the
  Claude Code version they were read from, so the drift can be traced.
- Two sessions writing the same journal at the same time can lose one write.
- A journal is not shared between machines.

## Development

The journal script is `skills/jam/journal.py`, Python standard library only, with its
tests in `tests/`. Specs are in `docs/specs/`, decisions in `docs/decisions/`.

```
python3 -m pytest tests
ruff check .
```

## License

MIT
