# Podcast Transcript Knowledge System — Research Report
**For:** Jake Shields (Quality Values Podcast, ~86 episodes; co-host, Nervous System Training Podcast)
**Date:** 2026-11-28
**Scope:** transcript database in .md, searchable by anecdote with timestamps for clipping, cross-episode connections (manual + AI), analytics cross-reference, and eventually a public RAG chatbot on jacobconlanshields.com (Cloudflare Pages, plain HTML/CSS/JS, no build step).
**Principle followed:** high quality, low long-run cost, custom where it matters, hands-off once built.

---

## 0. The one design decision everything else hangs on

**Put timestamps in the text itself.** Every transcript file should be written as timestamped speaker turns, e.g.:

```
**[00:14:32] Jake:** ...
**[00:15:04] Guest:** ...
```

This single choice makes every layer work: Obsidian keyword search finds "14:32", Smart Connections surfaces it, an LLM reading the file can cite it, and the vector index can return the exact moment for clipping. If timestamps live only in a sidecar file (SRT/JSON), the manual layer can't see them. **Timestamped text is the source of truth; everything else is derived from it.**

Corpus size, for cost math below: ~100–120 episodes × ~1 hour ≈ 9,000–10,000 words each ≈ **~1.2–1.3M tokens of transcript**. Chunked at ~500 words with overlap → **~2,000 chunks**. This is a tiny corpus by any vector-database standard, which is why the whole system can run at or near $0/month.

---

## 1. Obsidian as the manual layer

### Fit: very good
Obsidian is a local-first app whose vault is a plain folder of `.md` files — no database, no lock-in, no export step. That matches the requirement exactly: the `.md` files *are* the database, and every other system reads the same files.

- **Backlinks + graph view (built in):** link `[[QV-085-Tony-Medrano]]` from a later episode note and the earlier note automatically shows "referenced in". This is the native mechanism for tracking which conversations Jake references in later ones (requirement 6).
- **Canvas (built in):** infinite whiteboard for arranging episode notes into thread maps (e.g. "speed / nervous system" across Korfist, Dietz, Fichter). Good for planning cross-episode clip compilations.
- **Dataview (community plugin, free):** SQL-like queries over YAML frontmatter. E.g. a live table of all episodes sorted by YouTube views, or all episodes tagged `#thread/fascia`. This is the analytics-join view (see §5).
- **Bases (native core plugin, shipped 2025–26):** turns frontmatter into filterable tables/cards/kanban without writing queries — the lower-friction version of Dataview for the same job. Sources: Obsidian review, 2026 — https://www.aicentralresources.com/tool/obsidian ; https://stackmatchup.com/notion-vs-obsidian/
- **Tags:** `#thread/<topic>` per episode or per section gives a manual cross-episode index that survives any tool change.

### Semantic search inside Obsidian
- **Smart Connections** (community plugin, by Brian Petro): ships a local embedding model, no API key, indexes the vault automatically, shows semantically related notes in a Connections view and has a Lookup view for ad-hoc semantic search. Core is free and source-available; inline badges and some advanced features are Pro. It works at note/block level — it will find *the episode*, and if the timestamp is in the text it surfaces the moment. Sources: https://community.obsidian.md/plugins/smart-connections ; https://www.everydev.ai/tools/smart-connections
- **Open Connections** (community plugin, free): same idea, local Transformers.js embeddings with WebGPU, SQLite cache, plus MCP support — meaning an external AI agent can query the vault's semantic index directly. That MCP angle is relevant to requirement 2 (agent-usable). Source: https://github.com/xia-ataraxia/obsidian-open-connections/blob/HEAD/README.md
- **Omnisearch** (community plugin, free — widely used, not separately verified here): faster fuzzy full-text search than Obsidian's built-in search; worth adding.

### Limits — be honest about these
- Obsidian search is **note/block-level, not word-timestamp-level**. It finds the episode and the passage; the timestamp comes along only because it's written in the text.
- Semantic plugins rank by meaning; an exact-phrase anecdote search is still better done with plain keyword search. Use both: keyword for "find the story about X", semantic for "what else is connected to X".
- Obsidian is local-first. Multi-device needs Sync ($4/mo billed annually, $5 monthly; 1 GB, 1 vault) or a DIY sync (git, iCloud, Syncthing — free, but merge conflicts are Jake's problem). Obsidian Publish is $8/mo/site if he ever wants the vault itself public — he doesn't need it for the chatbot plan. Sources: https://stackmatchup.com/notion-vs-obsidian/ ; https://www.toolpilot.dev/tools/saas/obsidian/
- The graph view gets noisy past ~100 nodes; it is a browsing aid, not the retrieval mechanism. Dataview + tags + semantic search do the real work.

**Verdict:** Obsidian is the right manual layer. It is free, the files are the database, and nothing about it blocks the AI layers.

---

## 2. Transcript sourcing

### Priority order
1. **Riverside (already recorded there)** — best source, has speaker labels.
2. **YouTube auto-captions (yt-dlp)** — free fallback for episodes whose Riverside transcript is gone or unusable. No speaker labels, lower quality.
3. **Whisper (local or API)** — for anything with no usable transcript at all, or where word-level timestamps are needed for precise clipping.

### Riverside
- Transcripts export as **TXT** (paragraphs, timestamp each time a new speaker begins) and **SRT** (short lines with frequent timestamps, for captions). The TXT format is the right starting point for the .md conversion; SRT gives finer timestamps.
- Downloading a transcript is a **paid-plan feature**. Third-party review of Riverside's own plan pages (Nov 2026) lists download for Pro, Grow, Webinar and Business. **Jake is on the Creator plan — I could not verify whether Creator includes transcript download.** Check in the Riverside dashboard before assuming; if it doesn't, the fallback is the free Riverside transcription tool (upload audio, download TXT/SRT, but all text assigned to one speaker) or yt-dlp/Whisper below.
- **Riverside API** (`GET /v1/recordings/{id}/transcript`, returns segments with `start_seconds` + speaker) is **Business plan only** — not available on Creator. Manual dashboard download is the path unless he upgrades. A community CLI (`riverside-fm-cli`) bulk-downloads via browser cookies without the API; it works but is unofficial and fragile against Riverside changes — use only as a one-off backfill aid, not a dependency.
- Sources: https://parrotnotes.app/blog/riverside-transcription-review ; https://riverside.com/university-videos/transcribe-video ; https://github.com/servosity/msp-skills/blob/HEAD/skills/riverside-fm/guide.md

### YouTube auto-captions via yt-dlp (free)
- `yt-dlp --skip-download --write-subs --write-auto-subs --sub-langs en --sub-format ttml --convert-subs srt <url>` pulls captions without the video. Two traps, both verified in 2026 write-ups: (a) default VTT auto-captions duplicate lines because of YouTube's scrolling format — `srv1` or `ttml` avoids this; (b) `--sub-langs en` misses the `en-orig` auto track — use `en.*`. No speaker labels, and quality is YouTube ASR, a step below Riverside/Whisper. Good enough as a backfill source; plan to spot-check.
- Sources: https://www.tbd.yt/blog/download-youtube-subtitles-srt/ ; https://www.charj.it/blog/yt-dlp-subtitles ; https://github.com/miguelarios/agent-skills/blob/HEAD/skills/yt-dlp/SKILL.md

### Whisper — API vs local
- **API (OpenAI):** `gpt-transcribe` is the current recommended model at **$0.0045/min ($0.27/hr)**; `whisper-1` is $0.006/min ($0.36/hr) but **deprecated Aug 26, 2026 and removed from the API Feb 26, 2027** — do not build on it. `gpt-4o-transcribe-diarize` (speaker labels) is also removed Feb 2027. As of Nov 5, 2026, OpenAI's docs do **not** document speaker labels or subtitle formats on `gpt-transcribe`, so do not count on it for diarization or word timestamps. Cost for the whole back-catalog (~100 hrs): **~$27 one-time** on gpt-transcribe.
- Sources: https://www.cartesia.ai/learn/openai-whisper-api-pricing ; https://saynota.com/blog/openai-transcription-cost-per-hour
- **Local (free):** `faster-whisper` (CTranslate2 reimplementation, same weights, 4–6× faster on CPU, ~20× realtime on GPU) + **WhisperX** (adds word-level timestamps via alignment) + **pyannote.audio 3.1** for speaker diarization. One-command wrappers exist (`voxscriber`, `wishcribe` on PyPI) that do transcription + diarization + SRT/VTT/MD output locally. Needs: Python, ffmpeg, a Hugging Face account + one-time license acceptance for pyannote, ~4 GB of model downloads, and a machine with a GPU or Apple Silicon (MLX Whisper on M-series Macs runs ~0.1–0.15× realtime). Jake has a Mac — if it's Apple Silicon, local transcription is fast and free; on CPU it still works, just slower.
- Sources: https://pypi.org/project/voxscriber/0.2.0/ ; https://pypi.org/project/wishcribe/1.1.0/ ; https://www.bigiron.cc/guides/speaker-diarization-for-the-family-archive-whisperx-and-pyannote
- **Recommendation:** Riverside TXT/SRT first; yt-dlp captions second; local WhisperX for the gaps and for any episode where clip-precision (word timestamps) matters. Reserve the OpenAI API only if local proves too slow. Diarization quality note: for a 2-person podcast, Riverside's per-track recording is a better speaker signal than any diarization model — if Riverside gives speaker turns, use them and skip pyannote.

---

## 3. Semantic search / vector layer

### The decision, in one line
**Cloudflare Vectorize + Workers AI embeddings is the cheapest correct choice for this corpus, because Jake already lives on Cloudflare and the corpus fits inside the free tier several times over.** The local option (LanceDB/sqlite-vec) is the right *private* complement, not a competitor — same chunk format, same .md source.

### Cloudflare Vectorize (verified pricing, Nov 2026)
- GA since April 2026. Billed per **dimension**: queried dimensions = (monthly queries + stored vectors) × dimensions; stored dimensions billed separately.
- **Free:** 30M queried dims/mo, 5M stored dims. **Workers Paid:** 50M queried / 10M stored included, then $0.01 per million queried dims, $0.05 per 100M stored dims.
- Jake's corpus: ~2,000 vectors × 768 dims (Workers AI `bge-base-en-v1.5`) = **~1.5M stored dims** (free tier is 5M). At 1,000 public queries/mo: (1,000 + 2,000) × 768 ≈ **2.3M queried dims** (free tier is 30M). **Vectorize cost: $0.** Even at 10× that traffic it stays inside the Paid included allowance.
- Limits: max 1,536 dims/vector, 20M vectors/index, metadata fields are limited (order of 5–10 per index — keep metadata lean: episode, guest, start_s, end_s, speaker). No charge for idle indexes, CPU, or egress.
- Sources: https://kaylog.io/en/cloudflare/vectorize/ ; https://developers.cloudflare.com/vectorize/ (via https://andrew.ooo/answers/akamai-vs-cloudflare-enterprise-ai-semantic-search-2026/ , verified Nov 8, 2026)

### Workers AI embeddings
- `bge-base-en-v1.5` (768 dims) runs on Workers AI; embedding cost is Neurons, effectively fractions of a cent per episode. (Per-model Neuron rates are on the Workers AI pricing page; embedding is the cheapest model class there.)
- Alternative: OpenAI `text-embedding-3-small`, **$0.02 per 1M tokens** ($0.01 via Batch API), 1,536 dims. Embedding the whole corpus once ≈ 1.4M tokens ≈ **$0.03**. Either is fine; Workers AI keeps everything inside Cloudflare with no second vendor. Note: Vectorize max dims is 1,536, so OpenAI small fits too, but bge-base at 768 dims halves storage and is free-tier friendlier.
- Source: https://www.activepieces.com/blog/openai-embeddings-api-pricing-in-2026-dated-and-checked

### Local / self-hosted alternatives
- **sqlite-vec**: SQLite extension, vectors in the same `.db` file as everything else, query with SQL, zero infrastructure. Brute-force KNN only (no ANN index in released versions) — fine to ~50k–100k vectors, which covers this corpus ~25× over. **The right local default.** Source: https://dreaming.press/posts/sqlite-vec-vs-lancedb-vs-chroma-embedded-vector-store-solo-builder.html
- **LanceDB**: embedded (no server), ANN indexes (IVF_PQ/HNSW), built-in full-text + hybrid search with reranking, versioned data. The pick if the corpus ever grows past RAM or hybrid search matters locally. Source: https://www.recal.so/blog/local-vector-database-rag-tier-list-2026
- **Chroma**: nicest API, HNSW, but the index must fit in RAM and it's a directory store, not a single file. Fine for prototyping.
- **Pinecone (managed):** Starter free (2 GB storage, 1M reads/mo) would fit this corpus, but Standard carries a **$50/mo minimum** and read cost scales with namespace size. At Jake's scale it is $0 on Starter or $50 on Standard — either a free tier with no need for it, or 10× the cost of the Cloudflare path for no benefit. **Not recommended.** Sources: https://embeddingcost.com/pinecone ; https://www.budgetforge.dev/tools/pinecone-pricing-2026

### Chunking for clip-finding (the important design detail)
- **Chunk by speaker turn, capped at ~300–500 words (~2–3 min), with ~1-sentence overlap.** Each chunk carries metadata: `episode_id`, `episode_number`, `show`, `guest`, `speaker`, `start_seconds`, `end_seconds`, `youtube_video_id`.
- A retrieved chunk therefore maps to a clippable window: open the YouTube video at `start_seconds`, cut to `end_seconds`. For exact clip boundaries, use the word-level timestamps from WhisperX on the retrieved segment — but for finding *which* moment, chunk-level is enough.
- **Hybrid retrieval:** pure semantic search misses exact names/quotes. Vectorize supports metadata filtering; pair it with a keyword pass (or use LanceDB's built-in hybrid locally). Minimum viable version: semantic top-10 + keyword top-10, merged, deduped. That covers both "the story about the foot" and "the word 'Bullyproof'".

---

## 4. Public RAG chatbot on a static Cloudflare Pages site

### Architecture (fits the existing stack, no new vendor)
```
R2 (transcript .md files, source of truth)
        │  build-time ingest (script, runs on publish or on demand)
        ▼
Workers AI (bge-base-en-v1.5) → embed chunks
        │
        ▼
Vectorize (index: episode/guest/start_s/end_s/speaker metadata)
        │
        ▼
Cloudflare Worker (Pages Function) — the chatbot API
   1. embed the question (Workers AI)
   2. Vectorize top-k (k=5–8) + metadata filter
   3. fetch the chunk text from R2/D1
   4. Workers AI LLM (Llama 3.1 8B fp8-fast) answers ONLY from the chunks
   5. return answer + citations: episode title, guest, [mm:ss], YouTube link with &t= seconds
        │
        ▼
Static page on jacobconlanshields.com (plain JS fetch to the Worker)
```

### LLM cost (verified, Cloudflare Workers AI pricing page)
- Workers AI bills **$0.011 per 1,000 Neurons** above a free allocation of **10,000 Neurons/day** (both Free and Paid plans).
- Llama 3.1 8B fp8-fast: $0.045 per 1M input tokens, $0.384 per 1M output tokens. A typical RAG answer (~4,000 input tokens of retrieved chunks + ~500 output) costs ≈ **$0.0004**. The free daily Neuron allocation covers roughly ~290 such answers/day. At 1,000 answers/month the LLM cost is **under $0.50**.
- If answer quality matters more than the last cent, Llama 3.3 70B fp8-fast is $0.293 / $2.253 per 1M tokens — ~6× the 8B cost, still ~$0.002–0.003 per answer. Or route through the same Worker to OpenAI/Anthropic via API key if he prefers their models — but that adds a second bill and the quality gain for grounded Q&A is small.
- Source: https://developers.cloudflare.com/workers-ai/platform/pricing/

### What it costs per month, at realistic traffic
| Item | Cost |
|---|---|
| Workers Paid plan (needed for production use) | $5/mo (includes 10M requests, 30M CPU-ms) |
| Vectorize | $0 (inside free tier at this scale) |
| Workers AI (embeddings + LLM, ~1k–3k answers/mo) | $0–$1 |
| R2 (transcript storage, ~50 MB) | $0 (first 10 GB free) |
| **Total, public chatbot live** | **~$5–6/mo** |

### Grounding + guardrails (non-negotiable for a public bot)
- **System prompt constrains the model to the retrieved chunks only**, with an explicit "I don't know — that's not in the conversations" fallback. No retrieved chunk = no answer, not a guess.
- **Citations are structural, not asked-for:** the Worker formats every answer with episode + guest + timestamp + a YouTube link with `?t=<seconds>`. The model doesn't invent timestamps; the Worker attaches them from chunk metadata.
- **"Contextual research" layer:** Jake wants the bot to combine transcripts with relevant outside research. Do this as a **separate, labelled corpus** — a small set of curated notes (books, papers, articles he endorses) embedded into the same index with `source_type: research` vs `source_type: transcript`. Answers must distinguish "Jake's guest said…" from "the research says…". Do not let the model blend them silently. This is a design rule, not a technical limitation.
- **Abuse controls:** rate-limit per IP (Cloudflare Rate Limiting or a Durable Object counter), a max input length, no free-form web browsing for the bot, and a short blocklist of off-topic/prompt-injection patterns. Keep the bot's knowledge closed to the corpus — that is itself the main guardrail.
- **Quality note:** a RAG bot is only as good as retrieval. Before going public, run a fixed set of ~30 test questions (anecdotes he knows exist) and check the bot finds them. That eval set is part of the build, not an afterthought.

### The managed shortcut (Cloudflare AI Search)
- AI Search is Cloudflare's managed RAG: point it at an R2 bucket (or a site crawl), it chunks, embeds, indexes and answers. Billing started Dec 1, 2026: free allowance 5M ingestion tokens, 10 GB-month storage, 1,000 semantic + 1,000 full-text queries/mo; beyond that $0.75 per 1M ingestion tokens, $2/GB-month, $0.75 per 1,000 semantic queries. At Jake's scale it would also be ~$0–$5/mo.
- **Trade-off:** faster to stand up, but less control — chunking, citation format and grounding prompts are Cloudflare's, not his. For a bot whose whole value is "episode + timestamp citations", the hand-built Vectorize path is the better fit. Use AI Search only as a prototype to test whether the idea works before building the real one.
- Source: https://andrew.ooo/answers/akamai-vs-cloudflare-enterprise-ai-semantic-search-2026/ (pricing verified Nov 8, 2026 — re-check before budgeting, billing began Dec 1, 2026)

---

## 5. Analytics cross-reference

### What data is actually available
- **YouTube:** the Analytics API (`reports.query`) gives views, watch time, likes, comments, average view duration per video, with OAuth (`yt-analytics.readonly` scope). Free; default quota 10,000 units/day, which is ample for a monthly pull of ~100 videos. YouTube Studio also exports CSV (Advanced Mode) with video-level metrics — but it **caps at the top 500 videos**, fine for ~100 episodes. Sources: https://developers.google.com/youtube/analytics/reference/reports/query ; https://youtubetoolkit.com/blog/how-to-get-my-youtube-channel-data-as-csv
- **Spotify:** **there is no public podcast-analytics API.** Spotify for Creators has a web dashboard with a CSV download (web only). This is a manual monthly export, not something to automate — accept that. Source: https://canopticon.com/p/ancaster-publisher-profile-build-it-from-public-signals-verify-it-with
- **Apple Podcasts Connect** exists but is Apple-only; skip unless Apple numbers matter to him.

### Recommended approach: separate analytics store, joined on episode number
- **Do not put live analytics in frontmatter as the primary store** — numbers change monthly and frontmatter rewrites create git noise. Instead:
  - One file, `analytics.csv` (or a D1 table if he wants it queryable from the Worker): columns `date, show, episode_number, youtube_video_id, yt_views, yt_watch_hours, yt_avg_view_duration, yt_likes, yt_comments, spotify_plays, spotify_starts`.
  - One row per episode per snapshot date (monthly). A snapshot history is what makes "what drives success" answerable — a single current number can't show trajectories.
  - Frontmatter in each episode note holds **stable identifiers only**: `episode`, `show`, `guest`, `date`, `youtube_id`, `spotify_url`, `duration_min`. Optionally a `views_yt` + `views_as_of` snapshot pair, refreshed by the same monthly script — acceptable, because it's derived data with a date on it.
- **The monthly job (script, ~30 lines):** pull YouTube Analytics API per video ID → append snapshot rows to `analytics.csv`; Spotify CSV downloaded by hand → same file. Then a Dataview/Bases view in Obsidian joins episodes to their latest snapshot (Dataview can read a CSV via `dv.io` or the numbers can be copied into frontmatter by the script — the script-copying route is simpler and more robust).
- **What "what drives success" can actually answer:** with ~100 episodes and per-episode topic tags + guest attributes in frontmatter, he can correlate (views vs guest follower count, vs topic tag, vs episode length, vs title pattern). Be honest: n≈100 with confounded variables gives directional patterns, not causal proof. The valuable output is "episodes tagged X average 3× the views of episodes tagged Y" — a programming signal, not a law.

---

## 6. Alternatives to Obsidian, and why Obsidian still wins

| Option | Verdict for this use case |
|---|---|
| **Obsidian** | Best fit. Files are the database; Dataview/Bases for structure; Smart Connections for semantic search; graph + Canvas for threads; free. |
| **Logseq** | Open source, local `.md`, outliner-first, good structured data. Weaker plugin ecosystem for semantic search; sync ~$5/mo (beta). Loses on ecosystem, not on files. If Jake prefers outlining to long-form notes, it's a genuine alternative — but the transcript use case is long-form, so Obsidian fits better. |
| **Plain markdown + ripgrep** | The zero-tool floor: `rg "phrase" transcripts/` finds any anecdote instantly, with timestamps in the text. Actually the right *complement* to Obsidian (scripting, bulk QA), not a replacement — no graph, no semantic search, no Dataview. Every other tool here sits on top of this layer, so keep ripgrep in the toolkit regardless. |
| **NotebookLM (now Gemini Notebook)** | Free, 100 notebooks, 50 sources/notebook, 500k words/source, cited answers, Audio/Video Overviews. **Good for a one-afternoon experiment; wrong as the system.** Each notebook is a sealed silo (no cross-notebook search), 86 episodes don't fit one notebook's 50-source cap, no public embedding/API for the website bot, data lives on Google's servers, usage caps refresh every 5 hours. Use it once to feel what grounded Q&A is like; don't build on it. Sources: https://www.nlmtools.com/blog/is-notebooklm-free ; https://ai-alternative.com/tool/notebooklm |
| **Notion / Capacities / Any.do-style cloud tools** | Wrong direction: proprietary databases, export friction, monthly fees, and none of them gives timestamp-aware transcript search or a path to the public bot. Skip. |

---

## 7. Build order (phases) and costs

### Phase 0 — Decisions (1–2 hours, $0)
- Fix the file format: one `.md` per episode, `transcripts/<show>/QV-085-tony-medrano.md`, frontmatter schema (episode, show, guest, date, duration, youtube_id, spotify_url), timestamped speaker turns in the body.
- Decide the topic-tag vocabulary (`#thread/fascia`, `#thread/speed`, etc.) — start with ~15 tags, grow organically. Tags are cheap to add later; a bad taxonomy is expensive to fix.
- Verify in the Riverside dashboard whether the Creator plan includes transcript download (§2 — unverified).

### Phase 1 — Backfill transcripts (the bulk of the work; mostly scripted)
- Download Riverside TXT/SRT for every episode that has one; yt-dlp captions for the rest; local WhisperX for gaps.
- One conversion script: SRT/TXT → timestamped-speaker-turn `.md` + frontmatter. Run over the whole archive in one pass.
- QA: spot-check 5 episodes end-to-end (timestamps sane, speakers right, no missing chunks). Fix the script, not the files, when something's off.
- **Cost: $0–$27** (Whisper API only if local is too slow). Time: an afternoon of scripting + unattended runs.

### Phase 2 — Obsidian vault (immediate payoff, $0)
- Vault = the transcript folder. Install Dataview, Smart Connections, Omnisearch. Add a Bases view of all episodes.
- Start the two manual habits that make requirement 6 work: (a) when a later episode references an earlier conversation, add a `[[wikilink]]`; (b) a short "Resonance" section per episode note — `stuck_with_me: 1–5` in frontmatter + a line or two on why. The graph and backlinks then *are* the reference tracker.
- **Cost: $0** (Sync $4/mo optional, only if he wants phone + laptop in sync).

### Phase 3 — Analytics join (half a day, $0)
- Monthly script: YouTube Analytics API pull + manual Spotify CSV → `analytics.csv` + frontmatter snapshot refresh.
- Dataview views: top episodes by views/plays, views by topic tag, views by guest type. First "what drives success" read.
- **Cost: $0.**

### Phase 4 — Private RAG for Jake (the AI layer, for his use first)
- Same `.md` files → R2. Ingest script: chunk (speaker-turn, ≤500 words), embed with Workers AI, upsert to Vectorize with metadata.
- A Worker with a simple chat UI (password-gated), answers with episode + timestamp + YouTube `?t=` citations.
- Test with ~30 known-anecdote questions; fix chunking/retrieval until it finds them.
- **Cost: $5/mo** (Workers Paid). This is the "play with it myself" stage from the brief.

### Phase 5 — Public chatbot (only after Phase 4 works)
- Same Worker, public endpoint on jacobconlanshields.com: rate limiting, the grounding guardrails from §4, and the labelled `source_type: research` corpus for contextual research.
- Add the eval set as a standing regression check (re-run on every ingest change).
- **Cost: ~$5–6/mo total.** No new vendor.

### Phase 6 — Clip pipeline (enabled by everything above)
- Search (Obsidian or RAG) returns episode + `start_seconds`–`end_seconds` → cut the clip from the YouTube video (`yt-dlp --download-sections`) or the Riverside export (ffmpeg). Assemble "common thread" compilations from chunks sharing a tag or a semantic cluster.
- This phase needs no new infrastructure — it's a consumer of the timestamps Phases 1–4 already produce.

### Cost summary
| | One-time | Monthly (steady state) |
|---|---|---|
| Transcripts (backfill) | $0–$27 | $0 (new episodes: Riverside export, ~10 min each) |
| Obsidian (+ optional Sync) | $0 | $0–$4 |
| Private RAG (Phase 4) | build time only | $5 |
| Public chatbot (Phase 5) | build time only | $5–6 total |
| **Total** | **$0–$27 + build time** | **~$5–9/mo** |

The expensive part is build time, not services. Nothing in this design has a per-seat fee, a $50/mo minimum, or a vendor that can hold the transcripts hostage — the `.md` files are the system, and every layer above them is replaceable.

---

## What I could not verify
- Whether Riverside's **Creator** plan includes transcript download (plan pages list Pro/Grow/Webinar/Business; Creator is unlisted). Check the dashboard.
- Exact episode count for the Nervous System Training Podcast (assumed ~20–40; the sizing math is insensitive to it).
- Whether Riverside's API transcript segments include word-level timestamps (segment-level `start_seconds` confirmed; word-level not confirmed).
- Whether `gpt-transcribe` supports word timestamps / diarization (OpenAI docs, as of Nov 5, 2026, do not document it — assume no).
- Cloudflare AI Search exact pricing (sourced from a Nov 8, 2026 comparison; billing began Dec 1, 2026 — re-check before budgeting).
- Cloudflare D1 pricing specifics (not needed for the recommendation; D1 is optional metadata storage, Vectorize + R2 carry the system).

## Sources (all accessed Nov 28, 2026)
- Obsidian: https://community.obsidian.md/plugins/smart-connections · https://github.com/xia-ataraxia/obsidian-open-connections/blob/HEAD/README.md · https://www.aicentralresources.com/tool/obsidian · https://stackmatchup.com/notion-vs-obsidian/ · https://www.toolpilot.dev/tools/saas/obsidian/
- Riverside: https://parrotnotes.app/blog/riverside-transcription-review · https://riverside.com/university-videos/transcribe-video · https://github.com/servosity/msp-skills/blob/HEAD/skills/riverside-fm/guide.md
- Whisper: https://www.cartesia.ai/learn/openai-whisper-api-pricing · https://saynota.com/blog/openai-transcription-cost-per-hour · https://pypi.org/project/voxscriber/0.2.0/ · https://pypi.org/project/wishcribe/1.1.0/ · https://www.bigiron.cc/guides/speaker-diarization-for-the-family-archive-whisperx-and-pyannote
- YouTube captions: https://www.tbd.yt/blog/download-youtube-subtitles-srt/ · https://www.charj.it/blog/yt-dlp-subtitles
- Cloudflare: https://kaylog.io/en/cloudflare/vectorize/ · https://developers.cloudflare.com/workers-ai/platform/pricing/ · https://developers.cloudflare.com/workers/platform/pricing/ · https://andrew.ooo/answers/akamai-vs-cloudflare-enterprise-ai-semantic-search-2026/
- Embeddings/vector DBs: https://www.activepieces.com/blog/openai-embeddings-api-pricing-in-2026-dated-and-checked · https://embeddingcost.com/pinecone · https://www.budgetforge.dev/tools/pinecone-pricing-2026 · https://dreaming.press/posts/sqlite-vec-vs-lancedb-vs-chroma-embedded-vector-store-solo-builder.html · https://www.recal.so/blog/local-vector-database-rag-tier-list-2026
- Analytics: https://developers.google.com/youtube/analytics/reference/reports/query · https://youtubetoolkit.com/blog/how-to-get-my-youtube-channel-data-as-csv · https://canopticon.com/p/ancaster-publisher-profile-build-it-from-public-signals-verify-it-with
- NotebookLM: https://www.nlmtools.com/blog/is-notebooklm-free · https://ai-alternative.com/tool/notebooklm
