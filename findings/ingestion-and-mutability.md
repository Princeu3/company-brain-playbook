# Ingestion: thousands of documents that keep getting edited

Parsing and sync is where these projects die. Not retrieval, not the model. This file is the design that came out of our research, generalized.

## Curate the corpus; don't mirror the chaos

The default plan for a company knowledge system is: connect the whole document store, sync every file, mirror every permission. We almost built that. The audit of our own drive killed it: years of accumulated noise, a reorganization in progress, drafts and duplicates and one confidential file sitting in a folder it shouldn't be in.

The replacement: **one new, curated drive is the only ingestion root.** A small folder structure, an owner per folder accountable for freshness, a staging folder anyone can drop documents into, and a review-by-move flow where the owner moving a file into their folder *is* the approval. The ingestion service gets read access to that one drive and nothing else.

What this bought us:

- Most of the permission problem vanished. Contents are company-visible by construction; sensitive material never enters. A pipeline-level denylist (filename patterns, folder IDs) backstops human error, checked before any content is ever exported or parsed.
- No service account with org-wide document access. The blast radius of a compromised ingest credential is one curated drive.
- Quality became someone's job. A corpus nobody curates converges on garbage, and retrieval quality converges with it.

The tradeoff is honest: curation is an organizational habit, not code, and it can rot. We put folder staleness on an admin dashboard so the rot is at least visible.

## The mutability problem

Business documents get edited. Most RAG tutorials assume they don't. Two findings force the design:

- Embeddings cannot distinguish a superseded fact from a current one (measured at roughly chance in a 2026 study). Your index will happily serve last year's policy with full confidence.
- The trust-killer in every deployment postmortem is the bot answering from a stale document. Users forgive "I don't know." They don't forgive confidently wrong.

The design that falls out:

1. **Change feed, not crawling.** Poll the drive's changes API with a stored cursor (every couple of minutes is fine). Key everything on the stable file ID, never the path; someone will reorganize the folders mid-project.
2. **Content-hash before work.** Export, hash the canonical text, and no-op if unchanged. Document stores touch modification timestamps for non-content reasons constantly.
3. **Atomic replace per document.** Mark old chunks not-current and insert new ones in one transaction. Chunk-level diffing is cleverness you'll regret; at typical document sizes, replace-the-document is simpler and contextual prefixes depend on the whole document anyway.
4. **Supersede, never delete.** Old versions keep their rows with a superseded status. You'll want the audit trail the first time someone asks "what did the policy say in March?"
5. **Stamp and surface age.** Every chunk knows its document's last-modified date, and every answer cites it ("per the onboarding SOP, updated four months ago"). Cheap to build, and it converts silent staleness into a visible, fixable fact.
6. **Version the pipeline itself.** Store embedding model and parser version per chunk. When you change either, you can re-process incrementally and never compare vectors across models.
7. **Nightly reconciliation.** A job that checks invariants (every current document has current chunks, nothing modified is older than its index entry, no mixed embedding versions) and alerts on drift. Sync bugs are silent; make them loud.

## Parsing: route by difficulty

Choose parsers for your worst documents and route the rest cheaply:

- Native-format exports first. If your docs live in a suite that exports markdown, that's free and highest-fidelity. A shocking fraction of "PDF parsing" pain is self-inflicted by exporting to PDF first.
- An open-source layout parser (Docling was our pick: strong table accuracy, runs on CPU) for real PDFs and Office files.
- A paid parser only as fallback for scans and pathological layouts, flagged for review.
- Spreadsheets: consider skipping them. In-place-edited sheets go stale silently and chunk terribly. If the data matters, query it live as a tool instead of embedding it.

Videos are worth the lane if you have training content: transcribe with word timestamps, chunk along segments, and cite as "video @ 12:34" with a deep link. Answers that link into the exact minute of a training video are a wow feature that costs about $0.36 per hour of video.

## The uncomfortable summary

About 95% of this system is data engineering, and the model is the easy 5%. Budget accordingly, and put your best thinking into the pipeline, because that's what the answers are made of.
