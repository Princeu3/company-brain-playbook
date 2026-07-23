# Build journal

Newest first. This file is where the plan meets reality.

## 2026-07-23 — Days three and four: live in production

- Milestone 3 of 8 done, milestone 4 nearly: 19 sessions, ~25 merged PRs total. The brain now runs in production with layered context files (org, then team, then person), an agentic tool loop (org lookup, CRM access, opt-in web search), tracing, a judged eval lane, and a web app behind real auth with citation deep links and feedback buttons.
- First full judged eval: 0.877 pass rate. We did not call the milestone done. The golden question set hasn't been expert-reviewed yet, and a score against an unreviewed benchmark is a vibe with decimals.
- Shipped the CRM integration dark: merged, deployed, kill switch off, until per-user auth landed. Risky integrations go to production disabled so the risky part is the flag flip, not the deploy.
- Wrote a spoofable identity header as a dev shortcut during the web-surface work, then deleted it and replaced it with real token verification before users touched it. Shortcuts that work are the ones that ship. Delete them while they're cheap.
- e2e tests now run through real auth (a Playwright setup project mints a real session, saved and reused). Four specs, all asserting DOM structure rather than answer text, because model output changes and interface contracts shouldn't.
- Verified the prompt-cache discount in production traces instead of assuming it. It was real. Assume nothing a trace can prove.
- Next: memory. The part nobody ships, and the reason this build exists.

## 2026-07-21 — Days one and two: ingestion is live, first tokens streamed

- Milestones 1 and 2 of 8 are done: 12 build sessions, 15 merged PRs since day zero.
- The curated library syncs for real: edit a document and it re-indexes within minutes. Training videos transcribe with timestamps. Deletions tombstone. A denylist blocks restricted files before they're ever parsed, and CI has tests that try to leak them.
- The org skeleton (people, teams, owners) is seeded from the HR export, and every team got its golden-question file.
- The first chat tokens streamed today. The very first chat code written was the protocol contract test (exact streaming frame sequence); the fake LLM gateway built on day one already spoke streaming, so the test needed zero new infrastructure. Determinism-first keeps paying.
- The evals-first bet paid off early: the retrieval eval lane existed before the chat endpoint did, and it caught a real bug in the blueprint's own reference SQL (a filter missing from one arm of the hybrid query) before it could ever serve an answer.
- The plan survived contact with reality, but not unchanged: seven blueprint-vs-code mismatches found and filed, one nightly job deleted as redundant before it was built, one fallback flag rejected as dead code. All of it lives in a parking-lot file instead of anyone's memory.
- The conventions file's gotcha ledger grew from 6 lines to ~25 in two days, one line per repeated agent mistake. This is the compounding habit, and it is visibly working.
- Next: context assembly and the layered soul files, then the web surface.

## 2026-07-19 — Day zero

- Ran the research phase: 10 parallel agents, 12 reports, ~40 papers, product teardowns, a code-level analysis of the closest open-source alternative (verdict: extending it would cost the same as building, on a codebase 30x the size).
- Locked the decisions in interactive rounds. The two I expect people to argue with most: no corpus-wide knowledge graph, and a curated library instead of permission-mirroring the whole document store.
- Wrote the blueprint (schemas, API contracts, memory design, deployment) and a 16-week execution plan of ~33 one-session tasks.
- Published this repo. Nothing is built yet. The next entry should say whether the ingestion core survived contact with real documents.
