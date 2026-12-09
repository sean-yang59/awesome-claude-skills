---
name: shijian
description: Retrieve verifiable verbatim passages from a local private EPUB index. Use when the user wants to quote a book, verify which chapter a sentence comes from, or needs the original textual evidence for a claim instead of a model-written summary.
---

# shijian

A retrieval-only CLI for EPUB libraries. It returns the source passage plus locator metadata (heading path, block index within the chapter, code-point offsets, anchor text). It never generates, summarizes, or rewrites text.

## When to Use This Skill

- The user wants an exact quote from a book, or asks which chapter a sentence appears in.
- A claim needs its original evidence rather than a model answer from memory.
- The user asks "what does the book say about X" and expects a passage, not a synthesis.
- You must hand verified passages to an agent that composes the final answer.

## What This Skill Does

1. **Indexes a book**: parses EPUB2/3 navigation (NCX or nav), validates the nav→spine projection, and chunks whole chapters into ≤512-token windows with 64-token overlap.
2. **Retrieves evidence**: dense BGE-M3 embeddings plus Chinese FTS, fused with Reciprocal Rank Fusion; returns up to 30 passages per query.
3. **Locates precisely**: every result carries `heading_path`, `block_index_in_chapter`, `chapter_relative_offset` / `end_offset`, and a 16-character `anchor_text` that is guaranteed to be a substring of the original text.
4. **Refuses to guess**: an empty recall returns `[]` with exit code 0. The skill must report "not found" rather than answer from memory.

## How to Use

### Basic Usage

```bash
shijian index /path/to/book.epub --book my-book --embedder bge-m3
shijian query "how is trust built" --book my-book --embedder bge-m3
```

stdout is always a single JSON document; logs and errors go to stderr with `{"error_code","message"}`.

### Advanced Usage

```bash
shijian index book.epub --book my-book --dry-run        # inspect structure, write nothing
shijian query "communication and trust" --book my-book --fts       # add Chinese FTS + RRF
shijian query "communication and trust" --book my-book --context   # attach neighbouring anchors
```

## Example

**User**: "What does the book say about how trust is built? Quote it."

**Output**:

```json
{
  "chunk_id": "guanxi-chongjian-c0089",
  "heading_path": ["第3节 如果你想改善沟通方式", "对他人的内在态度", "同理心的力量"],
  "block_index_in_chapter": 2,
  "chapter_relative_offset": 817,
  "end_offset": 1634,
  "anchor_text": "·尊重他人的需求、权利和感受，这",
  "text": "·尊重他人的需求、权利和感受，这些是属于他们的。……",
  "score": {"value": 0.65352, "source": "dense"},
  "confidence_tier": "high"
}
```

## Requirement

This skill drives a local CLI (`pip install` + a one-line installer). It needs Python 3.11+ and, for real semantic retrieval, the BGE-M3 weights (~2 GB). Without the CLI the agent must hand the user the installer command and stop — never fabricate citations.

Install:

```bash
curl -fsSL https://raw.githubusercontent.com/sean-yang59/shijian/main/scripts/bootstrap.sh | bash
```

## Tips

- Pass the user's question verbatim. Do not rewrite or expand it — retrieval quality and reproducibility both depend on the original wording.
- Quote `text` character for character; do not normalize punctuation or full-width/half-width forms.
- Context anchors marked `context_only: true` are for understanding only and must never be cited.
- `confidence_tier` is a reliability hint, not a truth verdict. A low tier does not mean the passage is wrong.

## Common Use Cases

- Citing a passage while writing an essay, newsletter, or research note.
- Checking whether an AI-generated quote actually exists in the book.
- Building an agent that answers strictly from a private library, with traceable references.
