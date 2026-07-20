# Running a long build with a coding agent

The research question: how do people successfully run multi-week, multi-milestone builds with Claude Code, versus the sessions that spiral? Sources ranged from Anthropic's own guidance to practitioner postmortems. The findings converged hard.

## Context is the resource

Everything else is downstream of one fact: agent output quality degrades as the context window fills, noticeably past roughly 60% utilization, badly by the time auto-compaction kicks in. The teams that ship treat context like memory in an embedded system: budgeted, monitored, never left to chance.

What that means in practice:

- **One task per session.** Size tasks so they finish within about half the context window. If a task can't, split the task, not the session.
- **Rotate from strength.** End a session by writing a handoff while there's plenty of context left, then clear. Never let auto-compaction decide what the next session remembers.
- **Two failed corrections and you clear.** If the agent got something wrong twice, the transcript now contains two wrong approaches and your two corrections, and that context poisons attempt three. Clear, write the lesson into the prompt, start clean. Arguing is the anti-pattern.

## State lives in files, not chat

The session that knows everything is temporary; files are permanent. The working set:

- **A blueprint** (the design, read-only during build sessions; contradictions get flagged, not improvised around)
- **A per-milestone plan file** with checkboxes the agent updates as it works, each item carrying its evidence ("done, verified: test output")
- **HANDOFF.md**, rewritten at every session end: what got done with proof, what's next, what landmines were discovered
- **CLAUDE.md**, the file the agent reads every session: commands, conventions, and a gotchas list that grows one line every time the agent repeats a mistake

That last habit is the compounding one. Every correction that becomes a CLAUDE.md line is a mistake the next hundred sessions don't make. Keep the file under ~150 lines and prune anything that wouldn't cause a mistake by its absence; a bloated conventions file is its own context tax.

## The session loop

Each session starts from a template, not improvisation: read the handoff, read the plan file, read the two or three design sections that matter for this task, and nothing else. State the task. State what "done" means as a runnable command. For anything novel or touching more than a couple of files, plan mode first: the agent proposes, the human approves, then it executes.

The most repeated advice across every source, including Anthropic's: **give the agent a way to verify its own work, and demand it show the output.** A task ends when its verification command ran and passed, not when the agent says it's done. The gap between claimed-done and verified-done is where long builds rot.

Review effort goes where leverage is: research gets reviewed hardest (a wrong conclusion becomes a wrong plan), plans get reviewed hard (a wrong plan becomes thousands of wrong lines), code gets reviewed normally (CI catches what the plan got right).

## Tool habits that held up

- CLIs over MCP servers where both exist (gh, deployment CLIs): dramatically cheaper in context.
- Current library docs fetched at point of use (Context7 or equivalent) for anything moving fast; training data is stale for every library that matters this year.
- Subagents for anything that reads a lot. Research, codebase surveys, and test-suite runs happen in a throwaway context that returns a summary; the main session is for decisions and diffs.
- Slash commands for the repeated rituals: session handoff, running the fast eval lane, the commit-push-PR dance. If you type the same instruction three times, it's a command now.
- Parallel work caps at two lanes for a solo dev, in separate git worktrees, and only when the lanes genuinely don't touch the same files.

## Anti-patterns, named

The kitchen-sink session (three unrelated tasks, one degrading context). The correction loop (arguing with a poisoned transcript). Plan drift (the plan file says X, the code says Y, nobody recompacted status at the boundary). The trust gap (accepting "done" without evidence). Ceremony overdose (research-plan-implement ritual for a 20-line fix; the ladder exists so small things stay small).

None of this is specific to one agent product. It's what managing a very fast, very literal collaborator with amnesia looks like, and honestly it made my own engineering habits better: the handoffs, the evidence discipline, and the write-down-the-gotcha reflex would improve most human teams too.
