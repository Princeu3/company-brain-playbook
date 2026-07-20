# The papers actually worth your time

Our academic sweep covered ~250 candidates and kept ~40. These are the ~15 I'd hand a colleague, each with the "so what" that made it survive. arXiv IDs included; a few 2026 IDs are recent enough that you should search the title if the ID moves.

## Retrieval

**RAG and Beyond: A Comprehensive Survey (2409.14924).** The survey worth reading first, mostly for its query taxonomy: explicit facts, implicit facts, interpretable rationale, hidden rationale. Map your real user questions onto it and you'll know which architecture tier you actually need. Most company-brain questions are tier one and two, which is why boring retrieval wins.

**Is GraphRAG Needed? (2606.25656)** and **Is Agentic RAG Worth It? (2601.07711).** The reality-check pair. Well-tuned hybrid retrieval wins most realistic query distributions; graph and agentic tiers pay off on narrow slices. Read before adopting either, then instrument your query log so the "narrow slice" argument becomes measurable instead of vibes.

**HippoRAG 2 (2502.14802).** If you do need graph-flavored retrieval, this is the design to study: passages stay in the graph, retrieval runs Personalized PageRank, and the structure updates incrementally instead of re-clustering the corpus. The memory-inspired framing is also just a good read.

**GraphRAG (2404.16130).** The paper that started the wave. Worth reading to understand what everyone else is reacting to, and to notice how much of its win comes from corpus-level summarization questions ("what are the main themes"), which may not be your workload at all.

## Memory

**MemGPT (2310.08560).** The foundational framing: treat the context window as RAM and manage memory hierarchies explicitly, like an OS. Everything since is a footnote to this metaphor.

**Zep: Temporal Knowledge Graphs for Agent Memory (2501.13956).** The bi-temporal design: facts carry both when-true and when-recorded, and contradictions invalidate rather than overwrite. This is the paper that convinced us memory is a temporal-graph problem even though corpus retrieval isn't a graph problem.

**Mem0 (2504.19413).** The extraction-pipeline school of memory, and honest benchmarks. Read alongside the 2026 ablations (2601.00821, 2603.02473) showing verbatim conversational chunks beating extracted fact stores by double digits. The tension between these two results is the most useful open question in the area: our resolution was raw-text-as-truth with derived facts as an index.

**LongMemEval (2410.10813).** The benchmark for assistant long-term memory, and the fastest way to stop grading your memory system on vibes. Its failure taxonomy (temporal reasoning is where systems die) predicted exactly what our design needed to handle.

**A stale-fact result worth knowing (2606.26511).** Embedding models score near chance at distinguishing superseded facts from current ones. One number (AUROC ≈ 0.59) that justifies an entire metadata architecture.

## Security and multi-tenancy

**Enterprise AI Must Enforce Participant-Aware Access Control (2509.14608).** The principle paper for internal assistants: access checks must apply to every derived artifact (summaries, graph edges, memories), not just source documents, because derivation launders permissions.

**Retrieval-pivot attacks (2602.08668).** Demonstrates vector-search-seeded graph expansion leaking content across permission boundaries. If you combine graphs with per-team permissions, this is your threat model.

**Memory poisoning (the MemPoison line of work, 2605-era).** Write-time filters fail against adversarial or merely confident-wrong inputs; provenance carried through derivation is the defense that holds. Directly shaped our promotion-gate design.

## Evaluation

**OHRBench (2412.02592).** OCR and parsing noise cascades through the whole RAG pipeline, and the damage is larger than most retrieval improvements. The strongest argument that parsing is stage zero, not a preprocessing detail.

**Judging the judges (2607.07302, plus GroUSE).** Automated RAG metrics correlate weakly with human judgment, and LLM judges have measurable family-preference bias. Practical consequences: judge with a different model family than you generate with, and calibrate against a hand-labeled set before trusting any number.

## One honest gap

Nothing in the literature covers nested memory scopes (person → team → org) with controlled promotion between levels. Closest primitives: MemOS-style permissioned memory units and the participant-aware access-control principle above. If you're an academic looking for a problem with an obvious industrial customer, this one's free.
