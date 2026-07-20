# Buy vs build for a company brain, honestly

Most "we built our own AI knowledge assistant" stories skip the part where buying would have been fine. Here's the version with that part left in.

## The 2026 landscape, compressed

**Enterprise search suites (Glean and friends).** The most complete version of this product. Also priced and scoped for hundreds of seats; at ~60 people you won't get past the sales call, and you'd be paying tens of thousands a year for personalization primitives you still can't customize.

**ChatGPT Business.** The strongest "don't build" argument. Around $25–30/seat, indexed search over your drive and Slack, shared custom assistants, decent admin controls. If your requirements are "employees can ask questions about our documents," buy this and go home. What it doesn't have: team-level cumulative memory, deep admin-controlled personalization, or your CRM joined into the same brain as the documents.

**Claude for Work.** Excellent model, connectors are fetch-on-demand rather than indexed, so org-wide semantic search over your corpus isn't the shape of the product today. Its natural role in a build is the model and agent runtime, not the brain itself.

**Onyx (open-source, ex-Danswer).** The closest existing thing to the spec. We did a code-level teardown rather than trusting the marketing. Genuinely impressive scope, and the license split is file-precise (core is MIT, permission-sync and RBAC live in enterprise directories). What the teardown told us: no concept of a team/department anywhere in the schema, personas are agent-shaped rather than person-shaped, no incognito, no media transcription, updates overwrite rather than supersede. Adding our differentiators meant forking their hottest files, in a codebase around 30x the size of what we'd write, with an 11-container self-hosted footprint. Estimated effort to extend: about the same as building. That settled it.

**Notion AI / Guru / Copilot / Rovo.** Each is the right answer inside its own ecosystem. None fit a company whose knowledge lives across a document suite, a CRM, and Slack without being married to any one vendor's workspace.

## The three-differentiator test

Write down the things you need that no product sells. Be brutal; most "requirements" are commodity features wearing a costume. Ours came down to three:

1. **Team-level cumulative memory.** Each team's context grows from its members' conversations, with controlled promotion (see [memory-and-personalization.md](memory-and-personalization.md)). No product ships this.
2. **Admin-controlled personalization.** Layered, versioned context files (org → team → person) that admins own, with learned preferences underneath but never overriding.
3. **CRM in the same brain as the documents.** Not a bolted-on connector that fetches a record when asked, but live tool access with the same identity and context as document retrieval, so "what's the state of X" answers can join both.

If we'd only had one of the three, the honest answer was ChatGPT Business plus patience. Three unmet differentiators, plus a teardown showing the nearest open-source option couldn't be cheaply extended, is what "build" should have to look like on paper before you commit months.

The test generalizes: **if you can't name three things no vendor sells, buy.** And run the teardown before trusting your list, because the teardown is a day and the build is a season. Ours also corrected two things we'd gotten wrong from marketing pages alone, one in the product's favor.

## What building actually costs (our numbers, for scale)

- Runtime: roughly $150–300/month at ~60 users, dominated by chat generation, with prompt caching doing heavy lifting. Memory, embeddings, and reranking are rounding errors at this scale.
- Build: a 16-week solo plan with AI tooling. Realistically that's the number to double-check against "does the $25/seat product actually miss three things we need."
- The recurring cost nobody budgets: curation. Someone owns corpus quality forever, or the brain degrades no matter what you built.
