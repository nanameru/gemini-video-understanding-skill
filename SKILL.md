---
name: gemini-video-understanding
description: Use Gemini (including Gemini Embedding 2 + multimodal Gemini models) to extract, index, and retrieve meaning from video/audio so Claude Code or OpenClaw workflows can do grounded video understanding. Trigger when users ask for video comprehension, clip summarization, timestamp QA, cross-video semantic search, or RAG over video transcripts/scenes.
---

# Gemini Video Understanding

Implement a practical video-understanding pipeline for OpenClaw/Claude Code using Gemini.

## Outcome

Produce: (1) timestamped transcript/scene units, (2) semantic index via embeddings, (3) retrieval + answer flow usable in agent tasks.

## Recommended Architecture

1. **Ingest**
   - Input: video file/URL
   - Extract audio track + shot/scene boundaries
2. **Understand**
   - Generate transcript + scene captions with Gemini multimodal model
   - Normalize into chunks: `{start_sec, end_sec, text, entities, tags}`
3. **Embed**
   - Create embeddings with Gemini Embedding 2 for each chunk
4. **Store**
   - Save chunks + vectors in vector DB (pgvector/Chroma/Weaviate/etc.)
5. **Retrieve**
   - Query embedding -> top-K chunks
   - Re-rank with metadata/time continuity
6. **Answer**
   - Build grounded response with timestamps + evidence snippets

## Minimal Data Schema

- `video_id`
- `chunk_id`
- `start_sec`
- `end_sec`
- `text`
- `scene_summary`
- `speaker` (optional)
- `embedding` (vector)
- `source_uri`

## Integration Notes (Claude Code / OpenClaw)

- Use this as a **RAG preprocessor skill** before asking coding/analysis agents.
- Return timestamped evidence blocks so downstream agents can cite exact moments.
- Keep chunk duration short enough (10-45s typical) to preserve semantic locality.

## Quality Rules

- Never answer from memory when retrieval is available.
- Always include evidence timestamps in final output.
- If confidence is low, return "insufficient evidence" and suggest re-chunking.
- Separate transcript errors from model inference; do not merge silently.

## Workflow Template

1. Parse task objective (summary, QA, anomaly search, trend extraction).
2. Build/update index from latest videos.
3. Run retrieval for query.
4. Produce answer with:
   - short conclusion
   - cited timestamps
   - uncertainty note
   - optional follow-up queries

## Example Use Cases

- "この動画の要点を3分で把握したい"
- "この発言は何分何秒？"
- "複数動画で同じテーマの箇所を横断検索したい"
- "配信アーカイブから炎上リスク発言を検出したい"

## Failure Handling

- If transcript quality is poor: re-run with smaller segments.
- If retrieval is noisy: tighten chunk size and add metadata filters.
- If latency is high: precompute embeddings asynchronously.
