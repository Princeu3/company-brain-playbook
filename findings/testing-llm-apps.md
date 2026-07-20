# Testing LLM apps: determinism first, then judgment

An LLM chat app has two failure surfaces: the engineering (does the stream render, does auth work, does the pipeline sync) and the intelligence (are the answers good). Teams conflate them, then either skip e2e testing because "the output is nondeterministic" or burn money running live models in CI. Both are avoidable.

## Split the problem

**Engineering tests run against a fake model. Quality runs against the real one, nightly.**

The fake is about 150 lines: a stub HTTP server that speaks your LLM provider's API shape and returns canned streams. Point the backend at it with one environment variable. Now your e2e tests are deterministic, fast, and free, and they test everything except the model: retrieval, prompt assembly, streaming, citations, persistence, permissions.

The mistake we caught in research rather than production: if your retrieval calls an embedding or rerank API per query, the fake has to cover those too, or your "deterministic" suite quietly depends on a live vendor.

Live-model calls belong in two places only: a handful of nightly smoke tests, and the eval harness (below).

## The tests that matter most

**The stream contract test.** If your backend speaks a streaming protocol to your frontend (in our case the AI SDK v5 SSE message format), write one backend test that requests a chat and asserts the exact frame sequence and headers. Every surface you build depends on this contract; when it breaks, everything breaks confusingly. One precise test converts that into a clear failure.

**Browser e2e through real auth.** Playwright, Chromium only. The hard part is always auth; do it properly instead of stubbing it. Clerk (our auth) ships a testing package that mints real sessions for test users, stored once and reused across specs. CI uses development-instance keys, never production. For streaming UIs, anchor assertions on things that only exist after a stream completes (our feedback buttons render only on finished messages) instead of sleeping.

**Permission challenge tests.** If any content is restricted or denylisted, encode each restriction as a test: ask the questions that should never be answerable, as every test persona, and fail the build on any hit. Write these before the features. This is regression insurance for the one bug class you can't apologize your way out of.

**Sync invariant tests.** The ingestion pipeline's failure modes are silent: a stale chunk, a missed delete, mixed embedding versions. Encode the invariants as tests and also as a nightly reconciliation job in production. Same checks, two places.

## Evals are tests too, but different ones

The quality bar is a golden question set: 20–30 questions per team, written by the people who know the right answers, with pointers to the source documents. Categories matter more than volume; make sure they include questions whose correct answer is "that document is stale," "these two documents disagree," "I don't know," and "you're not allowed to know."

Two lanes:

- **Retrieval lane on every relevant PR.** No generation, just "did the right documents come back," scored as recall against the labeled sources. Cheap enough to run constantly, and it separates retrieval regressions from generation regressions, which is the diagnostic split you'll need weekly.
- **Full lane nightly.** Real model, real answers, judged by an LLM from a different model family than the generator (self-preference bias is real). Calibrate the judge against a few dozen hand-labeled answers before trusting it. The judge metrics that matter are per-category pass rates, not one blended score.

## Where an interactive browser agent fits

I use Claude's browser automation while developing: look at the page, poke at a broken state, check a deployed environment with real auth. The rule that keeps this honest: **if it should stay true, it becomes a Playwright spec or a golden question; if I just needed to see it, the browser session was enough.** Exploration is allowed to be ephemeral. Regressions protection isn't. An interactive agent has no place in CI.

## What we deliberately skipped, with revisit triggers

Visual regression (trigger: an actual design system), cross-browser matrix (internal tool, one browser), load testing (60 users), coverage gates (they measure motion, not safety), test sharding (suite is minutes long). Skipping with a written trigger beats skipping by forgetting.
