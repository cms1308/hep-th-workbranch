# Project memory

`STATE.md` is the authority for the current phase and the next action. It is a short
entry point, not the complete result archive. A project uses these files:

| File | Authority and update rule |
|---|---|
| PROJECT.md | The question the project currently answers (Problem, Success criteria), background and conventions. When a user decision changes the question, replace Problem and Success criteria in the same edit (see Changing the question); change conventions only when they change. |
| STATE.md | One Question (the current question in one or two sentences, linked to PROJECT's success criteria), one Status, one Current step, next action, critical constraints, links. Replace superseded status. Advisory budget: 200 lines and 16 KB. |
| RESULTS.md | Detailed result catalog with existing R/N IDs unchanged. Each new result records scope, evidence kind, assumptions, dependencies, note and run links. Mark superseded results with the replacement ID. |
| PLAN.md | Complete checklist, including completed steps and, for every open step, a `serves:` line (which success criterion it advances and which outcome would change the plan) and a predeclared `verify:` criterion. |
| DECISIONS.md | Current standing decisions about scope, notation, writing and ownership. Read in full before project edits. Replace an obsolete decision here after recording it in HISTORY.md with its replacement and reason. Advisory budget: 200 lines and 16 KB (Size budgets). |
| HISTORY.md | Past decisions, resolved open questions and dated changes. Historical evidence, not instructions overriding the current files. Do not read all history at startup. |
| OPEN-QUESTIONS.md | Detailed unresolved issues, failed approaches and operational gotchas. STATE links the blockers for the current task. Advisory budget: 200 lines and 16 KB (Size budgets). |
| notes/ | Permanent derivations and records of completed work. |

## Reading and writing

- Startup: read each project's short Status. For the selected project read PROJECT,
  STATE and DECISIONS in full and the latest project review (`notes/review-project-*`)
  if one exists, then STATE's task-specific required reading below.
- Solve: choose the next relevant open PLAN step, check its `serves:` line against
  PROJECT's success criteria, fix its verification criterion before calculation, record
  evidence, update RESULTS and PLAN, replace STATE's stopping point and required reading
  for the next action.
- Paper/revision: read DECISIONS and the relevant draft context and RESULTS; use an
  existing section outline when helpful. Follow PAPER-REVIEW.md for proportional scope.
  Record a new standing decision in DECISIONS in the same edit, history in HISTORY.
- Pause: flush WIP into notes; update the current files and run `node harness/cli.mjs check
  <slug>`. Measure DECISIONS and OPEN-QUESTIONS against their budgets (Size budgets).
  Do not move unresolved constraints to history merely to meet a size target.
- A failed calculation stays open. A completed or declined step records its date and
  evidence or rationale. Do not turn an unverified imported result into a verified one
  during a state migration.

## Changing the question

A user decision can change what the project is trying to answer: a new target quantity,
a new kind of result, or data, results and code built for one question reused for
another. Treat such a change as a formulation, not as the next step:

1. Rewrite PROJECT's Problem and Success criteria and STATE's Question in the same edit;
   move the old text to HISTORY with its date and source.
2. Write a note listing the inherited material the new question will rely on: each
   dataset, result and code path, the question and selection it was built for (ranges,
   cuts, enumeration, exposure, sources), whether that fits the new question, and what
   is missing. Link it from PROJECT.
3. Run a project review (`/research-review <slug> project`, by a reviewer who did not do
   the work) of the new formulation and the inventory.
4. Recheck the `serves:` lines of the open PLAN steps against the new success criteria;
   start no step for the new question before the user signs off the formulation.

## Required reading

STATE's `Required reading` is the dependency list for its next action, not an archive
index. It always includes PROJECT's success criteria and the latest project review, so
that every action is read against the question. Name the PLAN step, RESULTS IDs, note sections and open issues needed, with
links and a short reason for each. Use heading anchors or exact section titles;
require a whole note only when the next action needs the whole derivation. Include
assumptions, conventions, unresolved review findings and failed approaches that constrain
the task. Follow further dependencies when needed; this list is a starting point,
not a prohibition on reading more. Replace obsolete entries at every completed step
and pause instead of appending each new note.

Do not read notes merely because they are the most recent. If an older STATE has no
useful dependency list or lists the whole archive, locate the selected PLAN step and
its result/note references using headings and search, then read the relevant sections.
Preserve explicit project-specific prerequisites; narrow broad links only after checking
their scope. Record the resulting list when updating STATE.

Read the selected draft's outline for substantial paper work, a manuscript briefing,
or an explicit dependency when one exists. Do not create or fully maintain a paragraph
map for a local edit. A draft's existence does not require reading it or its outline
when resuming calculations.

## Keeping decisions current

DECISIONS contains current rules with their date, scope and source, not a session log.
When a decision is explicitly replaced or withdrawn, preserve its original text in
HISTORY with the replacement (if there is one), reason and source link before removing
it from DECISIONS. Keep the current decision and its provenance in DECISIONS.
Historical explanations belong in
HISTORY; derivations and results remain in notes and RESULTS. Do not archive a rule
merely because it is old, lengthy or concerns a different phase. Keep ambiguous or
unresolved constraints visible until resolved, and preserve existing link targets.

In the same edit, mark every paragraph of `notes/` that relied on the replaced or
withdrawn decision (user, 2026-12-15). The note's text stays as written; one line is
added at the head of the paragraph:

```
**Superseded <YYYY-MM-DD>:** relied on the decision of <date> (<what it fixed>), replaced by [<the new decision, with its date>](../DECISIONS.md).
```

For a withdrawal without replacement the line says "withdrawn" and links to the HISTORY
entry. Find the paragraphs by searching `notes/` for the decision's date, its wording and
the choices it fixed. Decisions replaced before 2026-12-15 left no marks: DECISIONS, not
the absence of a mark, shows what is in force.

## Size budgets

STATE, DECISIONS and OPEN-QUESTIONS each have an advisory budget of 200 lines and 16 KB
(the latter two: user, 2026-12-15; the number is STATE's, not measured for them, see
[HISTORY](HISTORY.md#budgets-of-decisions-and-open-questions)). `check` reports STATE's
size only; measure the other two at every pause. For these two the budget is a size
reported to the user, not one the file can be brought to: most of what they hold is still
in force (measured 2026-12-15, see HISTORY). Only what is no longer current moves out:

- A replaced or withdrawn decision goes to HISTORY as in
  [Keeping decisions current](#keeping-decisions-current).
- A resolved open question goes to HISTORY with its original text, the date and what
  resolved it. Its ID is not reused; OPEN-QUESTIONS keeps a line naming the moved IDs
  with a link (one line can name many).
- Move an entry in the edit that records its resolution or replacement. Older entries that
  the records showed as resolved or replaced were moved once, on 2026-12-15, from the files
  HISTORY lists; any other file is swept once, at the first pause that finds it over its
  budget. Otherwise a pause checks only the entries its session resolved or replaced.
  Never infer that an entry is obsolete.
- A project may keep the moved text in an archive file linked from HISTORY instead.

What is still in force is never moved, shortened or replaced by a link to meet a budget:
a standing decision, an unresolved question, and a failed approach or gotcha that still
applies stay in full, however old or long. An entry of unclear status stays. A file
still over its budget stays over it, and the pause report gives its size.

## Migration

The 2026-09-08 migration preserves the original STATE bytes under
`notes/state-before-2026-09-08.md` and records hashes in `notes/state-migration.json`.
Whole original sections are routed to the files above without deleting formulas,
result IDs or caveats. Legacy mixed chronological/current decision blocks remain
explicitly labelled in DECISIONS and must be read before edits. On that project's
next working resume, separate current rules from history using the procedure above;
preserve the original mixed block in HISTORY and keep all still-active constraints
in DECISIONS. A briefing-only resume does not require rewriting project files. Do not
guess the decisions during an infrastructure change. HISTORY
preserves the old Status and stopping-point record, including inconsistencies.
Each short STATE records its current summary separately and points to the full record.
Existing references to old STATE section names remain resolvable via stub headings.

Do not re-run migration over an already migrated project. On another computer, fetch
the individual project repository and offer a fast-forward pull; never migrate its old
STATE independently over changes already made elsewhere.
