# Stage: acceptance

Every line shown to the user is in their language.

Before handing back to the user, the journal holds what changed in this turn: new
decisions, and `Resume here` (one or two sentences a new session can act on) when the
next step changed; nothing changed, nothing to write. After a `/clear` or a closed
window, no turn is left to do it.

The green light before the pull request (a medium ticket's second). Show, in one message
of plain text, never inside a question tool's form (the text before a form can be
hidden), and wait for the user's answer as text:

- the goal, and the criteria with their proofs;
- the decisions the code made on its own, to settle;
- what the review found, what was fixed, what was left: from the reports in
  `reports=` (`JOURNAL key`), with each `Left unfixed:` line and its reason;
- if the change is visible: at most three points for the user to check (five for a
  medium ticket), and how to see them (the project file's `Run` command, a page, a
  command). When the project file's `Links` names an acceptance procedure, follow it to
  prepare them;
- each criterion proved by a check at acceptance, with how to check it, beyond that
  limit. Once the user accepts, tick each one with
  `JOURNAL set --tick "<words of the criterion>"`.

Record the answer with `JOURNAL stop`:

- accepted as is: `JOURNAL stop seen`, or `JOURNAL stop explained` after an explanation.
  That is the green light;
- a change no criterion has to name (a fix, a wording, a detail of the look, a small
  addition): `JOURNAL stop corrected --note "<what changes>"`, ending the note with
  `; green light given` when the same answer gave it for after the change ("fix it, then
  deliver"). Make the change here: the test first when it changes a behaviour, then the
  code, `Tests`, a commit (the user's own settings may ask for their agreement first),
  and one targeted pass (`review.md`, "A targeted pass"). Show the changed lines and
  what the pass found. Green light given and the pass's first run found nothing
  blocking: that answer is the green light; say so and move on. Otherwise (a blocking
  finding, even fixed, goes back to the user) ask again, and record the new answer the
  same way. Resumed here after such a stop: `Resume here` says where the change stands;
- a change that adds or changes a criterion, or changes the approach: the `corrected`
  stop, then `JOURNAL set --stage code` and read `code.md`. The flow comes back here
  through review, with a new message and a new stop.

Each decision to settle gets one more line, which keeps what the code chose beside
what the user made of it:
`JOURNAL set --decision "Settled: <decision> → kept"` (or `→ changed: …`).

Once accepted, move on, as the skill says.
