# Retrieval: what works, and when graphs actually help

## The stack that survived the research

For a corpus in the thousands-to-tens-of-thousands of documents range:

1. **Hybrid search in one SQL round trip.** Postgres full-text (tsvector) and pgvector, fused with reciprocal rank fusion (k=60). At this scale, dedicated vector databases buy you almost nothing: a few gigabytes of vectors is tiny by 2026 standards, and keeping vectors in the same ACID store as everything else means a document edit and its re-index are one transaction. Stale chunks become structurally impossible instead of operationally unlikely.
2. **A reranker on top.** Take the top ~40 fused results, rerank against the raw query, keep 8. Voyage's rerank free tier covers small-company volume entirely.
3. **Contextual chunk prefixes.** A cheap-model pass that writes a 50–100 token "this chunk is from X, about Y" prefix per chunk at index time. With prompt caching this costs about $1 per million document tokens, once.

Anthropic's published benchmark for this combination (hybrid + contextual + rerank) is roughly 67% fewer retrieval failures than naive vector search. Our academic sweep and the practitioner threads agreed with it independently, which is the kind of convergence worth trusting.

Chunking: boring recursive ~512-token chunks, heading-aware. Large 2026 reproduction studies found semantic and LLM-driven chunking don't beat it reliably, and overlap shows no measurable benefit. Tune the chunker and embedder together, then stop.

Metadata filtering matters more than raw recall quality. Our hardest requirement was "filter by team/permission inside the query." In SQL that's a WHERE clause. In several dedicated vector stores it's the weakest feature. Evaluate that first, not the ANN benchmarks.

## The GraphRAG reality check

The pitch is compelling: extract entities and relations, build a knowledge graph, answer multi-hop questions that vector search fumbles. Here's what the evidence says.

**Cost.** Graph construction runs $50–200 per 500 pages in LLM calls. Every corpus update re-taxes you: community summaries need recomputation, and incremental support across the ecosystem ranges from decent to none.

**Production reports.** The threads we mined describe 5–10x slower queries and a failure mode people call graph drift: the graph slowly diverges from the documents it was extracted from, and nobody notices until answers go strange. Several teams reported reverting to SQL plus plain retrieval within a few years.

**Academic reality checks.** "Is GraphRAG Needed?" (2606.25656) and "Is Agentic RAG Worth It?" (2601.07711) both find well-tuned hybrid retrieval wins most query distributions. Graph methods win on genuinely multi-hop questions, which are rarer in real query logs than in benchmarks.

**Our decision:** no corpus-wide graph. We added a plan-file trigger instead: if the query log ever shows real multi-hop failures, add a lightweight document graph (LightRAG-style, about 1/100th of the indexing cost of full GraphRAG) at that point. Deciding *when* you'd add the graph is much cheaper than adding it speculatively.

## Where graphs genuinely earn their place

Two places, and neither is "index the documents."

**1. The org structure, as a database, not an extraction.** Who owns what, who's on which team, which team handles which process: this data already exists, structured, in your HR system and CRM. Sync it into plain tables and give the model a lookup tool. Never LLM-extract what a join can answer. The extraction would be a worse copy of data you already have, and it's exactly the "who/which team" questions where vector retrieval embarrasses itself.

**2. Memory, as a temporal graph.** "What do we know about this person/team, and when did it stop being true" is a graph-shaped problem. The Graphiti/Zep design (bi-temporal edges, facts invalidated rather than overwritten, incremental by construction because it ingests episodes rather than re-clustering a corpus) fits it well. More in [memory-and-personalization.md](memory-and-personalization.md).

One cheap trick from the practitioner sweep worth knowing: a links table built with regex and deterministic rules (documents that cite each other, docs and the teams that own them) measurably lifts retrieval without a single LLM extraction call. If you want graph-ish behavior, start there.

## If you take one thing

Run the boring stack, measure on your own eval set, and make anything fancier beat it on your queries before it earns a place in production. A ranking-over-raw-text baseline is embarrassingly strong, and every architecture you add has to outrun it.
