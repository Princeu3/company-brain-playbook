# The process: from "we should have a company brain" to a build plan in one day

This is the part of the repo I'd actually copy. The findings elsewhere will age. The method won't, and none of it is specific to company brains. It's how I'd now approach any large build with AI tooling.

The whole thing ran inside Claude Code in one long working session, in four phases.

## Phase 1: parallel research agents (about 3 hours)

Instead of researching topics one at a time, I wrote one prompt per topic and launched 10 research agents in parallel. Each agent got the same context block (what we're building, the constraints, "present options with tradeoffs, the human makes the calls") plus its own scope:

1. What our company actually does, from internal sources only
2. What data exists to ingest (drive audit, CRM audit, prior internal tools)
3. Knowledge graphs and GraphRAG
4. Vector databases and mass ingestion
5. Reddit as a research channel, plus what practitioners there have learned
6. What AI practitioners on X/LinkedIn have learned building these
7. Web search and crawling APIs
8. Memory, personalization, and permissions
9. Academic papers, 2024–2026
10. The product landscape: buy vs build, plus interface architecture

Two design choices made this work:

**Each agent writes a full report to disk and returns only a 15-bullet summary.** The orchestrating session reads summaries, not reports. Without this, ten reports would blow out the main context window and the synthesis step would be working from fragments.

**Agents were told to present options, not conclusions.** "You are not deciding. Present tradeoffs; the human decides." This kept the reports honest. Three agents independently converged on the same retrieval architecture anyway, which is a much stronger signal than one agent asserting it.

Cost: meaningful (hundreds of thousands of tokens). Compare it to a week of solo reading, which is what this replaced.

## Phase 2: interactive decision rounds (about an hour)

The research surfaced around 15 decisions that were genuinely mine to make. I answered them in structured rounds, four questions at a time, each question with 2–4 concrete options and a stated recommendation.

What I learned doing this:

- **Batch related decisions.** Architecture calls in one round, privacy policy in another, external channels in a third. Context switches between decision types are where bad calls happen.
- **Push back on the framing, not just the options.** Twice I rejected the question itself ("why do we need web monitors at all?"), and both times the scope got smaller and better. An agent that has just spent hours researching web monitors will present you options for web monitors. Whether you need them is still your call.
- **Write the locked decisions into the plan document immediately**, with the reasoning. Two weeks from now, "why did we decide against per-file ACL mirroring?" needs a written answer, or the decision will get relitigated by accident.

## Phase 3: the design dossier (about 2 hours, mostly agent time)

Two agents in parallel:

**A blueprint agent** turned the locked decisions into a build document: schemas at the DDL level, API contracts, the memory design, deployment topology, cost model, and a milestone build order. The instruction that mattered: "an engineer should be able to open any section and start typing." Vision documents don't survive contact with an editor; schemas do.

**A teardown agent** did a code-level analysis of the closest open-source alternative, scored feature-by-feature against our locked decisions. This is the check on build-vs-buy: ours came back "extending it costs the same as building, on a codebase 30x the size, and every feature that justifies the project is absent from it." If it had come back the other way, we'd have extended instead, and the dossier would have been worth it for that alone.

Separately, two more research agents covered how to run the build itself (working method with a coding agent) and the testing infrastructure. Those became [findings/building-with-claude-code.md](findings/building-with-claude-code.md) and [findings/testing-llm-apps.md](findings/testing-llm-apps.md).

## Phase 4: the execution playbook

The blueprint's milestones got broken into ~33 tasks, sized so each one fits in a single fresh agent session. Each task has:

- a one-line goal
- the exact files/sections to read at session start (and nothing else)
- a "done means" line: the command to run and what it should show
- a flag if the task needs plan-mode review before code gets written

Between sessions, state lives in files, not chat history: a HANDOFF.md rewritten at every session end (what got done with evidence, what's next, what landmines were found), a per-milestone plan file with checkboxes, and a DEFERRED.md parking lot so cut scope stays findable. Session templates are in [templates/session-templates.md](templates/session-templates.md).

The rule underneath all of it: **fresh context beats long context.** One task per session. End with a handoff. Clear. Start the next task clean. The session that designed everything (this one) is not the session that builds anything.

## What I'd tell you to steal

1. Parallel research agents with report-to-disk, summary-to-context. This is the single highest-leverage trick.
2. Decision rounds where the human answers batched, concrete questions. Don't let an agent lock architecture.
3. A teardown of the nearest alternative before committing to build. Cheap insurance against the most expensive mistake.
4. A blueprint written at typing-level detail, then an execution plan sized in single-session tasks.
5. State in files. HANDOFF.md is worth more than any amount of scrollback.
