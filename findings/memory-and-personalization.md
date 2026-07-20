# Memory and personalization: the part nobody ships

Our requirement sounded simple: the brain should know who's asking. A person has their own accumulated context. Their team has shared context (what the team does, what it owns, what it has collectively told the assistant). The org has context everyone shares. Answers draw on all three.

We went looking for the product or paper that already does this. Finding: **nested memory scopes with controlled promotion between levels exist nowhere.** Memory products (mem0, Zep, Letta, LangMem) do per-user memory well and group memory partially. The academic literature covers agent memory and personalization separately. Person → team → org, with rules about how knowledge moves upward? You're designing it yourself. That was the moment build-vs-buy resolved for us.

## What the evidence forced into the design

**Store conversations verbatim; derive memory from them.** 2026 ablations show raw conversational text beats LLM-extracted "fact memories" by 15–22 points on memory benchmarks, and memories that get repeatedly rewritten by an LLM drift into confident wrongness. So the message log is the source of truth, and everything derived (facts, summaries, graph edges) is rebuildable from it. Deleting a source must propagate to everything derived, which means every derived fact carries a link back to where it came from.

**Distill in the background, not in the hot path.** A nightly job reads the day's conversations per person and extracts facts with validity windows. Both big consumer assistants converged on exactly this batch-distillation design, which told us the pattern is load-bearing. Extraction in the request path adds latency and cost to every message for facts you need eventually, not now.

**Time is a first-class dimension.** Facts stop being true. The temporal-knowledge-graph design (Graphiti/Zep style) handles this properly: a contradicted fact gets an invalid-from timestamp rather than being overwritten, so "what did we believe in March" stays answerable and the current view stays clean. This is also why embeddings alone can't run your memory: they measure similarity, and a stale fact is maximally similar to its replacement.

## The promotion gate

The failure mode that scared us most: one person tells the assistant something wrong, and it quietly becomes team truth that gets served to everyone.

Design rules that came out of the anti-poisoning research:

1. **Personal memory writes freely.** It only affects the person who said it. Wrong facts here are self-correcting.
2. **Team memory requires a gate.** A fact only gets promoted to team scope if the author has role authority for that team, or two people independently stated it, or the team's owner approves it from a weekly digest. Until then it stays a candidate.
3. **Provenance survives summarization.** The 2026 memory-poisoning literature is clear that write-time filters fail. The defense that works is carrying "who said this, when, with what authority" through every derivation, and rendering it in prompts: team facts show as "verified" or "unconfirmed, said by one member."
4. **Documents never write memory.** Retrieved content is data, not experience. If document text can become a memory, prompt injection graduates from annoyance to persistent compromise. We enforce this structurally (no code path from retrieval to memory writes) and grep for violations in CI.
5. **Admin context beats learned context.** There's a provenance ladder: admin-authored > user-authored > learned. Learning can propose a change to a higher tier; it can never make one.

## Personalization without the creepiness

The UX both major assistants converged on is also the right internal-tool policy: every person can **see** their memory summary, **edit** it, **delete** any of it, and open an **incognito** conversation that never writes memory. We adopted all four. For an internal tool the trust angle is sharper than consumer: employees who suspect the company bot is building a secret dossier on them will not use the bot, and adoption is the whole game.

Admin-configured personalization is the other layer: layered context files (org, then team, then person) injected at the start of every conversation. The org file says what the company is. The team file says what this team does, owns, and how it likes answers formatted. The person entry is thin: role, team, a few preferences. These are configuration, not learned state, and they're versioned like code.

## Costs, since everyone asks

At tens of users: background distillation on a cheap model runs tens of dollars a month. The memory graph at this scale is thousands of nodes, so a self-hosted single-container graph store is fine, and hosted options are around $100/month. This layer is not where the money goes. The money goes to chat generation, and prompt caching the stable context layers keeps that sane too.
