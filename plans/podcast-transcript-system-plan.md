# Podcast Transcript Knowledge System — Plan

Prepared Sat Nov 28, 2026. Full research report with sources: `~/workspace/research_notes/podcast-transcript-knowledge-system-2026-11-28/report.md`.

## The idea in one paragraph

One folder of `.md` transcript files is the whole system. Every other layer reads those files: Obsidian for manual searching and linking, a vector index for semantic search, a chatbot on your website for the public. Nothing holds the transcripts hostage — if any layer is replaced later, the files stay.

## The one decision everything hangs on

**Timestamps live in the text itself.** Every transcript is timestamped speaker turns:

```
**[00:14:32] Jake:** …
```

This is what makes every layer work: keyword search finds the moment, semantic search returns it, the bot can cite it, and a retrieved chunk maps directly to a clippable window (open YouTube at that second). If timestamps live only in a sidecar SRT or JSON, the manual layer can't see them.

Corpus size for cost math: ~100–120 episodes × ~1 hour ≈ 1.2–1.3M words. Chunked at ~500 words, that's ~2,000 chunks. Tiny by vector-database standards — which is why the whole thing runs at or near $0/month in services.

## Recommended stack

- **Manual layer: Obsidian.** Free app. The vault is the transcript folder. Backlinks give you the "referenced in" tracker for free: link `[[QV-085-Tony-Medrano]]` from a later episode and the earlier note shows it was referenced. Canvas arranges episode notes into thread maps for planning cross-episode clip compilations. Dataview (free plugin) runs live tables over frontmatter — episodes by views, by topic, by guest. Semantic search plugins exist that run locally with no API key (Smart Connections; Open Connections also exposes the vault's semantic index to an external AI agent). Sync is $4/mo if you want it on more than one device; the app itself is free.
- **Search layer: Cloudflare Vectorize + Workers AI.** Fits your existing stack (Cloudflare Pages, R2). Your corpus is ~1.5M stored dimensions — several times inside Vectorize's free tier, so $0. Embeddings via Workers AI cost fractions of a cent per episode. Chunk by speaker turn, capped ~300–500 words, with metadata per chunk: episode, guest, speaker, start/end seconds, YouTube video ID. Retrieval is hybrid: semantic top-10 + keyword top-10 merged, because semantic search misses exact names and quotes and keyword search misses meaning.
- **Public bot: a Cloudflare Worker (Pages Function) on jacobconlanshields.com.** It embeds the question, pulls the top 5–8 chunks from Vectorize, fetches the chunk text from R2, and has the LLM answer only from those chunks, returning citations (episode, guest, [mm:ss], YouTube link with `?t=` seconds). Cost at realistic traffic: ~$5–6/month total ($5 Workers Paid, the rest near zero; the free daily AI allocation covers ~290 answers/day). The "contextual research" layer is a separate, labelled corpus — answers must distinguish "a guest said…" from "the research says…".
- **Analytics: a separate `analytics.csv`, joined on episode number.** YouTube Analytics API gives per-video views, watch time, likes, comments (free, monthly pull). Spotify has no public analytics API — manual CSV download from the dashboard, monthly. Frontmatter holds stable identifiers only (episode, show, guest, date, YouTube ID, Spotify URL, duration) plus an optional views snapshot. Monthly snapshots are what make "what drives success" answerable. Honest caveat: ~100 episodes with confounded variables gives directional patterns, not causal proof.
- **Local alternative if Cloudflare ever feels wrong:** sqlite-vec — vectors in a single `.db` file, zero infrastructure, fine to ~50–100k vectors (your corpus 25× over). The `.md` files make switching cheap.

## What doesn't fit

- **NotebookLM / Gemini Notebook:** good for a one-afternoon experiment, wrong as the system. Notebooks are sealed silos with no cross-notebook search, 86 episodes exceed one notebook's 50-source cap, and there's no public embedding or API for the website bot.
- **Pinecone:** Standard plan is a $50/month minimum for no benefit at this scale.
- **Notion / Capacities / cloud note tools:** proprietary databases, export friction, monthly fees, no path to the public bot.

## Build order

- **Phase 0 — Decisions (1–2 hours, $0).** Fix the file format (`transcripts/<show>/QV-085-tony-medrano.md`), the frontmatter schema, and a small topic vocabulary (~15 tags to start). Check whether your Riverside Creator plan includes transcript download — the plan pages list it for Pro and above and Creator is unlisted.
- **Phase 1 — Backfill transcripts (the bulk of the work, mostly scripted, $0–$27).** Priority order: Riverside exports first (TXT with timestamps per speaker turn is the right starting point), YouTube auto-captions via yt-dlp second, local WhisperX for the gaps (free, word-level timestamps; one-command wrappers exist). One conversion script turns everything into timestamped `.md`. QA five episodes end to end, fix the script not the files. If transcripts must be generated from audio via API instead, the whole back-catalog is ~$27 one-time at current rates.
- **Phase 2 — Obsidian vault (immediate payoff, $0).** Vault = the transcript folder. Two habits carry the connections work: a `[[wikilink]]` whenever a later episode references an earlier one, and a "Resonance" section per episode with a `stuck_with_me: 1–5` frontmatter field for the conversations that stay with you.
- **Phase 3 — Analytics join (half a day, $0).** Monthly YouTube pull + manual Spotify CSV → `analytics.csv` + frontmatter snapshot refresh. First read on what drives success.
- **Phase 4 — Private RAG for you ($5/month).** Same `.md` files → R2 → chunk/embed/Vectorize → password-gated chat with citations. Test it against ~30 known-anecdote questions before trusting it. This is the "play with it myself" stage.
- **Phase 5 — Public chatbot (~$5–6/month total).** Same Worker, public endpoint, rate limiting, grounding guardrails, labelled research corpus. The eval set from Phase 4 becomes a standing regression check.
- **Phase 6 — Clip pipeline (no new infrastructure).** Search returns episode + start/end seconds → cut with ffmpeg or yt-dlp sections → assemble "common thread" compilations from shared tags or semantic clusters.

## Cost summary

One-time: $0–$27. Steady state: **~$5–9/month** ($5 Workers Paid, $0–4 Obsidian Sync optional). The expensive part is build time, not services.

## Scope — confirmed by Jake Nov 29, 2026
- **Priority: Quality Values Podcast** (~86 episodes). NSTP and The JCS Show (solo, no guest) come later.
- **Transcripts: partial.** Jake has some but not all. One is already on hand: `~/workspace/user/files/Tony_Medrano_Full_Episode_Transcript.txt` (QV #85, 596 lines) — timestamped ranges, but speakers are all "Unknown" (no diarization). Conversion must handle that format and the missing speaker labels.
- Inventory running Nov 29: YouTube caption availability across the QV playlist, NSTP + JCS Show episode counts and locations.

## Open questions for Jake

1. Where do the transcripts you already have live — Riverside downloads, your Mac, email? (Only one, Tony's, is in the workspace so far.)
2. Check in the Riverside dashboard whether the Creator plan lets you download transcripts. If it does, Phase 1 gets much shorter.
