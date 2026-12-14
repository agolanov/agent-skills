---
name: dual-consult
description: "Has Claude and Codex each study an open question independently, argue it out and write one decision file: a joint recommendation, the points they still disagree on, the questions only the user can answer and next steps, without changing the project. Use when a question, a vague idea, open follow-ups or a doubtful aspect of a project needs two independent views and a recommendation before the user decides."
---

# Dual Consult

Follow [Agoflow](../child-sessions/references/agoflow.md#entry) before preflight for `--init [project]`, inspection (`--help [ROLE]`, `--profiles`, `--show-profile NAME`, `--dry-run`) and settings (`--profile NAME`, `--no-profile` or inherited).

`dual-consult <question|file>... [--name slug] [--consultant codex,claude] [--consultant.codex.command COMMAND] [--effort medium]`

Use consult/consultant with both literal systems. Reject roleless explicit agent and suggest `--consultant codex,claude`. Resolve [consultant defaults](../independent-review/references/launch-settings.md#roles) (Claude `advanced/xhigh`, Codex `premium/high`) with global and per-system overrides. Keep each consultant’s own background (default) or window place and settings throughout exchanges. Use invocation-only name or derive the slug from the question.

1. **Role.** You orchestrate, whichever system you run on, and take no side. The consultants are one Claude and one Codex. Nothing in the project changes and nobody acts on the result: the user decides.
2. **Question.** Read what the user gave: text, files, a delivered task, a mix. Write the question down in a file outside the project: the question, where to look (paths, commit ranges, the task's documents), what the user has already decided. Give no answer of your own. Ask the user one question, and only when you cannot tell what is being asked.
3. **Positions.** Start both consultants with the same brief through [child-sessions](../child-sessions/SKILL.md), in parallel, each in its resolved place with its snapshot. A consultant that cannot be started stops the run: say so and write no file. Each studies the project alone and writes its position to a file: options, a recommendation with evidence, questions only the user can answer, next steps. They may run anything; they change nothing in the project and nothing outside this machine, and they ask nobody.
4. **Argument.** Give each consultant the other's position in its own conversation, to challenge and to answer with an updated position. Repeat until they agree, with no round limit. When both only repeat themselves on a point, close it: both decisions go into the file, no winner named, and the user chooses.
5. **Decision file.** Draft the decision outside the project with the sections Question, Options considered, Recommendation, Disagreements, Questions for you, Next steps. Add nothing of your own. Have both consultants confirm that it says what they concluded, correcting the draft until both do. Then write it as `docs/superpowers/decisions/YYYY-MM-DD-<slug>-decision.md` in the project, and their positions, in order, beside it as `YYYY-MM-DD-<slug>-transcript.md`, only when neither file exists yet. Never overwrite an existing file; commit nothing.
6. **Report.** Give the path and the recommendation in two sentences, and stop; if a file name was taken, give the recommendation and say that nothing was written.

Next steps name a skill and its argument where a skill performs the step ("turn this into a task: `planning-task-docs <this file>`"); for a follow-ups file each finding gets one of `delivering-task-follow-ups`' outcomes: fix, drop, brief, keep.
