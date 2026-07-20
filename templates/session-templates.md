# Session templates

The three artifacts that make one-task-per-session work. Adapt freely; the structure is the point, not the wording.

## Session start prompt

```
Read execution/HANDOFF.md and execution/M{k}.md.
Today's task: {task ID} — {one-line goal}.

Context you need (read these, nothing else to start):
- design/BLUEPRINT.md §{n} ({topic})
- {an existing file that shows the pattern to follow}
- {gotcha carried over from the handoff, if any}

Constraints:
- Follow the plan file; update checkboxes with evidence as you go.
- {task-specific constraint}
- If you hit a contradiction with the blueprint, stop and tell me. Don't improvise.

Done means: {the exact command(s) and expected result}.
Run it and show me the output before calling this complete.
```

For novel or multi-file tasks, prefix with: "Propose a plan first; don't write code until I approve." For anything touching a fast-moving library: "Fetch current docs for {lib} before writing integration code."

## Session end handoff (HANDOFF.md, rewritten every session)

```
# HANDOFF — {date} — {task ID}
Status: done | partial | blocked

## Completed (with evidence)
- {thing} — verified: {command + result, or commit sha}

## Remaining
- {thing} — exact state it was left in

## Next concrete step
{One specific action, with file paths and the first command to run.}

## Gotchas discovered
- {non-obvious thing learned. If it's permanent, it goes to CLAUDE.md instead.}

## Files touched
{paths}
```

Write it at ~60% context or task completion, whichever comes first. Commit it.

## Golden question set (the eval bar)

20–30 questions per team, written by people who know the right answers, each with pointers to its source documents. The categories are the design: make sure every team's set includes questions where the right answer is awkward.

| Category | The question tests whether the system... |
|---|---|
| factual | retrieves and states a plain fact from one document |
| multi-hop | joins two sources correctly |
| stale | notices and says the source is old |
| conflicting | surfaces both sides instead of silently picking one |
| no-answer | refuses instead of guessing |
| permission | refuses restricted content, for every persona |
| media | cites into a video/audio timestamp, if you ingest media |

Keep them in the repo as YAML, sync to a table, run the retrieval-only lane on PRs and the full generated-answer lane nightly with a judge from a different model family. Hand-label a few dozen judge decisions before you trust it.
