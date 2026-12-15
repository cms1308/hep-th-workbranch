# Harness history

The cases behind the user rules of [PROTOCOL.md](PROTOCOL.md) and the earlier wording of
rules that were replaced. This file is a historical record, not a set of instructions:
the rules in force are the text of PROTOCOL.md and [MEMORY.md](MEMORY.md). It is not read
at session start; follow a rule's `origin` link when the case behind the rule is needed.
The paper workflow before 2026-10-13 is in
[style/history-2026-10-13.md](style/history-2026-10-13.md).

The origins below stood in PROTOCOL.md next to their rules until 2026-12-15 and were
moved here word for word (user, 2026-12-15), so that PROTOCOL.md, which every session
reads, holds the rules, their dates and a link.

## Novelty claims

Rule: "Novelty claims require a literature search first" (user rule, 2026-08-18),
Knowledge protocol.

Origin: step 26 of ad-chains claimed a fermionic form as unremarked; it was Conjecture 1
of Foda–Zhu [1912.01896], caught by the user.

## Citation attribution

Rule: "Citation-attribution checks also go beyond the wiki" (user rule, 2026-08-26) and
its systematic form `/cite-check` (user rule, 2026-08-27), Knowledge protocol.

After the sentence "A correct value with a secondary source is a defect": origin: AMS
[1610.05311] cited for AD central charges that are Shapere–Tachikawa's [0804.1957,
0809.3238].

After that sentence and before the text on novelty claims: Origin: the
(A_1,D_6)/(A_1,A_5) Schur indices were first conjectured in Buican--Nishinaka
[1505.05884], visible only in the CS/BN primary texts.

## Methods chosen by the question

Rule: "The question chooses the methods; ease and availability do not" (user rule,
2026-11-10; restated 2026-12-01), Calculation discipline.

Origin: an analysis asked whether a fitted target is an explicit function of its inputs;
symbolic regression, the method that searches the form itself, was left out because it
needed a new package, fits from fixed libraries were run in its place, and the report
concluded that no short explicit formula exists. The first wording of this rule ("try a
broad set and report each outcome") took the number of methods for the defect, not the
priority given to the easy one, and was then cited as the ground for adding methods
(user, 2026-12-01, on schur-central-charges).

## Grounds of design choices

Rule: "Every choice of a design carries its ground; a choice without one is named as
such" (user rule, 2026-11-27), Calculation discipline.

Origin: schur-central-charges proposed 4,566 units per type, the size of the largest type
at hand, in a design whose stated principle was that every choice has a measured ground;
the user had to ask whether the number had one.

## Data the question needs

Rule: "The data the question needs are made" (user rule, 2026-11-27), Calculation
discipline.

Origin: schur-central-charges ran on the records of an earlier question under one cut,
called new algebras a later test and stopped at $D_6$ because one source prints its
tables that far; the user learned of it from the first page of the finished report.

## Physical meaning and cost

Rule: "Physical meaning orders the work; cost is no ground" (user rule, 2026-11-28),
Calculation discipline.

Origin: n1-landscape-statistics recommended a check of merged classes as inexpensive and
as the one open item that could bear on the dataset's counts; the user ruled that cost is
no ground for any next step.

## Briefings give the key points

Rule: "Briefings: the key points, all of them, and nothing that was not asked" (user
rule, 2026-11-27), Conventions.

Origin: the user did not know that schur-central-charges had made no new data, and its
report gave no ground for the selection of its data.

## Briefings understood without the files

Rule: "Briefings are understood without the files" (user rule, 2026-12-03), Conventions.

Origin: index-refactoring, 2026-12-03: the proposal for terms of W with more than one
gauge contraction was written with "exponent vector", "generic element of the contraction
space", "deformation" and "null canonical hash", none of them explained, and the user
understood none of it ("I do not read your plans and notes").

## Session recommendation

Until 2026-12-15 the rule chose between the two recommendations as follows:

> Prefer continuing for closely connected next steps and ongoing corrections/debugging.
> Prefer a new session after verification and checkpointing when the next task changes
> topic or method, or much irrelevant trial-and-error/tool output has accumulated.

Replaced on 2026-12-15 at the user's request: after a step that is completed and
checkpointed a new session is the default, and continuing is recommended only for a
correction or debugging that follows at once. The rest of the rule is unchanged.

## Budgets of DECISIONS and OPEN-QUESTIONS

Introduced on 2026-12-15 at the user's request ("a size budget as for STATE";
[MEMORY](MEMORY.md#size-budgets)). The number, 200 lines and 16 KB, is the one STATE has
had since 2026-09-08. It was taken over, not measured for these two files, and is a
choice without a ground of its own.

Sizes on that day, over the 22 projects that have the files: DECISIONS from 0.7 KB to
209 KB, median 37 KB, 7 within the budget; OPEN-QUESTIONS from 2.5 KB to 376 KB, median
75 KB, 4 within the budget; STATE from 1.5 KB to 16.0 KB, median 14.9 KB, all 22 within.
No project file was rewritten when the rule was introduced.

The one sweep, later the same day (user: tidy the projects to the new rule, one project
first, then judge the number again). Entries were moved whole and word for word, only
where the project's records show them resolved or replaced and no clause of them is still
in force; an entry of unclear status stayed. In the pilot, 3dN4ETA, DECISIONS stayed at
60.4 KB (every entry in force) and OPEN-QUESTIONS went from 79.0 KB to 75.9 KB. The number
is kept as a size reported to the user, not a target: no measurement gives another
number, and these files cannot reach it without moving what is in force. The backlog was
swept once; afterwards an entry moves in the edit that resolves or replaces it
([MEMORY](MEMORY.md#size-budgets)).

Swept, every DECISIONS and OPEN-QUESTIONS over the budget in: 02-nsvz, 3dN4ETA, ad-chains,
index-refactoring, landscape-db-rebuild, landscapeML, landscapeML-index, landscapeML-prune,
landscapeML-schur, n1-landscape-statistics, n4-rank0-bootstrap, n4-rank0-index,
rank0-quivers, schur-central-charges, susu-quiver. Moved: 96 open questions (160.8 KB of
these OPEN-QUESTIONS' 1,443.9 KB, 11 %) and 3 decisions (1.9 KB); each project's commit
names them. Not swept: classS-schur-db (a session at work on it), n1-chiral-bootstrap (its
session waiting on cluster jobs), su3-bmn-fortuity (the owner's repository; the user:
leave it). Already within the budget: f-term-rg-flows, index-inconsistency,
n1-landscape-ML, n2-converse-review.

Sizes after the sweep, over the same 22 projects: DECISIONS from 0.7 KB to 209 KB, median
37 KB, 6 within the budget (landscapeML-prune's, pulled from its remote that day, is 17.9
KB); OPEN-QUESTIONS from 2.5 KB to 291 KB, median 75 KB, 4 within; STATE 21 within (classS-schur-db's,
as pulled from its remote, is 36 KB).
