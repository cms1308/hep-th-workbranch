---
name: resume-project
description: Cold-start into an ongoing research project — read its state files, brief the user on what the project is and where it stands, then continue. Use at the start of a new session or when the user asks where a project stands. (Named resume-project because /resume is a Claude Code built-in.)
---

## Shared memory and execution contract

Read `harness/MEMORY.md` and the project's PROJECT, STATE and DECISIONS before edits.
Detailed results live in RESULTS, the complete plan in PLAN, past decisions in HISTORY,
and detailed unresolved issues in OPEN-QUESTIONS. Follow the relevant linked notes.
For legacy projects without these files, use the corresponding STATE sections until migrated.
Commands below run from the harness root. Resolve the wiki with `node harness/cli.mjs paths`;
never assume an absolute path or a provider-specific tool name. At the end, queue and
flush only the files changed by this task as described in `harness/OPERATIONS.md`.


Input: optional project slug in $ARGUMENTS.

1. If no slug: `ls projects/`, read each `STATE.md` Status block; if more than one project
   is active, ask the user which one.
2. Read the project's `PROJECT.md`, `STATE.md` and `DECISIONS.md` in full, and the
   latest project review (`notes/review-project-*`) if one exists. Identify
   the requested task, or STATE's next action if none was specified. Follow the
   task-specific `Required reading`: the relevant PLAN step, RESULTS IDs, note
   sections and open issues, including their necessary dependencies. Do not load
   recent notes by default. For a missing or archive-wide list, use the fallback
   in `harness/MEMORY.md`; if the requested task differs from STATE, select its
   dependencies instead. Read an existing outline for substantial paper work, a
   manuscript briefing or an explicit task dependency; use the draft itself if absent.
3. Brief the user in Korean, concretely, in words understood without the project's
   files ([PROTOCOL](../../PROTOCOL.md#conventions), "Briefings are understood without
   the files"):
   - 이 프로젝트가 지금 답하려는 질문 (STATE의 Question, PROJECT의 success criteria)과,
     지금까지 쌓은 데이터·결과로 그 질문에 답할 수 있는지 — 최근 project review의 판단과
     그 뒤에 바뀐 것; review가 없거나 질문이 바뀐 뒤의 것이 아니면 그렇다고 말한다
   - 논문 작업이나 원고 브리핑이면 핵심 결과와 원고의 구성·진행 상태
   - 어디까지 했는지 — established results를 수식 포함해서
   - 지금 어느 단계이고 정확히 어디서 멈췄는지
   - 다음 할 일과 open questions
4. If the user asked to continue (or confirms), proceed directly with the `/solve`
   protocol for calculation, or the applicable paper workflow for manuscript work.
   On this working resume, distill any legacy mixed DECISIONS block as specified
   in MEMORY and refresh STATE's required reading for the selected next action.
   Otherwise stop after the briefing without rewriting project files.
