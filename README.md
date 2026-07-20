# The company brain playbook

I'm an AI engineer at a ~60-person company, and I'm building our internal "brain": a chat system any employee can ask about who we are, what we do, and how our systems work, with answers personalized to the person and the department asking.

Before writing any code, I spent a full day on research: 10 parallel research agents, 12 reports, about 40 papers, teardowns of the products we could buy instead, and a code-level analysis of the closest open-source alternative. Then I locked the decisions, wrote a build blueprint, and broke it into a 16-week execution plan.

This repo is the sanitized version of that work. It contains none of my company's data or internals. What it does contain: the findings, the process that produced them, and the templates you can reuse. I'll keep updating it as the build progresses and reality corrects the plan.

## The ten findings that changed our design

1. **Boring retrieval wins.** Hybrid search (Postgres full-text + pgvector fused with reciprocal rank fusion), then a reranker, then contextual chunk prefixes. Anthropic benchmarked this stack at roughly 67% fewer retrieval failures. Papers titled "Is GraphRAG Needed?" and "Is Agentic RAG Worth It?" reached the same answer as the practitioner threads on Reddit: usually, no.
2. **GraphRAG is the wrong default.** Corpus-wide graph construction costs $50–200 per 500 pages to index, degrades under daily edits (people call this "graph drift"), and pays off only for genuinely multi-hop questions. Details in [findings/retrieval-and-graphrag.md](findings/retrieval-and-graphrag.md).
3. **Graphs do earn their keep in one place: memory.** Temporal knowledge graphs in the Graphiti/Zep style, with bi-temporal fact invalidation, are the best published fit for "what the assistant remembers about a person or a team over time."
4. **Embeddings can't detect staleness.** A 2026 paper measured embedding models distinguishing superseded facts from current ones at AUROC around 0.59, which is chance. If your documents get edited, supersession metadata is structural, not optional.
5. **Verbatim text beats extracted "fact memories" by 15–22 points** in 2026 ablations, and memories that get continuously rewritten by an LLM drift into being wrong. Store raw text as truth. Treat graphs and summaries as rebuildable indexes.
6. **Nobody ships nested memory scopes.** Person, then team, then org, with controlled promotion between levels: we found it in no product and no paper. If you need it, you're designing it yourself. That gap turned out to be our entire justification for building.
7. **The pipeline is the product.** Every postmortem we read agrees: about 95% of the effort is data engineering (parsing, sync, permissions, freshness) and about 5% is the LLM.
8. **Curate the corpus instead of mirroring the chaos.** We almost built continuous permission-mirroring against our whole document store. Instead we created one clean, curated drive as the only ingestion root. Most of the access-control problem disappeared by construction.
9. **Access control belongs inside the retrieval query.** Filter before fetching, server-side, fail closed. Filtering after fetching means unauthorized chunks were already retrieved, and 2026 security papers show graph expansion can leak across permission boundaries.
10. **Buy-vs-build has a sharp test.** For us, building was only justified by three things no product sells together: team-level cumulative memory, admin-controlled personalization, and our CRM joined into the same brain as the documents. Everything else is a $15–25/seat commodity. Write your three down before you write code. If you can't name three, buy.

## The architecture we landed on

```mermaid
flowchart LR
  subgraph Sources
    LIB[Curated library drive<br/>docs + videos, change-feed poller]
    CRM[CRM via live tool calls<br/>never bulk export]
    GH[Code repos<br/>nightly summary cards]
  end
  subgraph Brain[One API service + one worker]
    ING[Ingest: parse route / transcribe<br/>chunk + contextual prefix<br/>content-hash diff, atomic replace]
    IDX[(Postgres: pgvector + tsvector<br/>supersession stamps)]
    ORG[(Org skeleton: people, teams<br/>synced, never LLM-extracted)]
    MEM[(Temporal memory graph<br/>person / team / org scopes)]
    CTX[Context assembly:<br/>layered context files, then memory,<br/>then hybrid retrieval + rerank]
  end
  subgraph Surfaces
    WEB[Web chat]
    SLK[Slack bot]
  end
  LIB & GH --> ING --> IDX
  IDX & ORG & MEM --> CTX --> WEB & SLK
  CRM --> CTX
```

Both surfaces are thin renderers of one SSE stream. Identity joins on work email. Conversations are the episodic memory store; a nightly job distills them into scoped facts with provenance, and team-level memory requires a promotion gate (role authority, independent corroboration, or owner approval) so one person's wrong claim can't quietly become team truth.

## What's in this repo

| File | What you'll learn |
|---|---|
| [process.md](process.md) | The meta-method: parallel research agents, interactive decision rounds, a design dossier, session-based execution. Reusable for any large build. |
| [findings/retrieval-and-graphrag.md](findings/retrieval-and-graphrag.md) | The retrieval stack that works, when graphs help, and when they don't |
| [findings/ingestion-and-mutability.md](findings/ingestion-and-mutability.md) | Ingesting thousands of documents that keep getting edited |
| [findings/memory-and-personalization.md](findings/memory-and-personalization.md) | Memory systems compared, the nested-scope gap, anti-poisoning design |
| [findings/buy-vs-build.md](findings/buy-vs-build.md) | The 2026 company-brain product landscape and the three-differentiator test |
| [findings/testing-llm-apps.md](findings/testing-llm-apps.md) | Deterministic e2e for LLM apps: fake gateways, SSE contract tests, Playwright through auth |
| [findings/building-with-claude-code.md](findings/building-with-claude-code.md) | Running a 16-week solo build with a coding agent: context hygiene and session discipline |
| [findings/papers.md](findings/papers.md) | The ~15 papers actually worth your time, each with a "so what" |
| [templates/](templates/) | CLAUDE.md skeleton, session start and handoff prompts, eval question categories |
| [CHANGELOG.md](CHANGELOG.md) | The build journal. Updated as execution teaches us what the research got wrong. |

## How to use this

Considering a company brain? Read [findings/buy-vs-build.md](findings/buy-vs-build.md) first and write down your three differentiators.

Building one? [process.md](process.md) is the part I'd copy. The findings will age; the method of getting them won't.

Just want better RAG? Findings 1, 4, 5, and 9 are the ones I see teams get wrong most often.

I'm publishing this before the build instead of after, which means some of it will turn out to be wrong. That's partly the point. If you've built something like this and disagree with a decision here, I want to hear it: open an issue.
