# Podcast Research Framework — How to Study the Information Behind the Podcast

Set by Jake, Dec 12, 2026. Companion to the Podcast Brain Framework
(`podcast-brain-framework.md`): the brain works as if the podcast was the
only information Jake was taught, and then he went home and studied
everything needed to understand what the guests know. This file is how that
studying gets done — and it improves after every batch.

## Batch structure

- Research proceeds in batches of five to ten episodes, in episode order.
  Quality Values starts from episode one. NSTP is researched separately, in
  its own repo, under the same framework.
- Batch 1 is five episodes, to calibrate the method before scaling.
- At the end of each batch: a learning session, then a push. The batch's
  files and the updates to this framework go to GitHub together.
- By the end of all batches, this file should describe a highly intelligent
  system to research podcasts and store the information in a way that
  fosters connections effectively in the future.

## Per-episode research process

1. Read the full transcript. Identify the load-bearing concepts — the ideas
   the conversation actually turns on, not every proper noun mentioned.
2. Check what already exists: entity index entries, brain concept files,
   prior batches' research. Do not re-research what is already understood;
   deepen it where this episode adds something.
3. Research each load-bearing concept to the depth the conversation
   requires, in the context applicable to that conversation. If a guest
   mentions chemistry related to water, study the chemistry of water until
   the guest's statements make sense — mechanism, evidence, limits.
   Sources at textbook level or better; primary literature where a claim
   carries weight. Attribute claims; label uncertainty; never present a
   guest's assertion as established fact.
4. Write the study layer into the concept files: what the concept is, how
   it works, why it matters in this conversation, the state of the
   evidence, open questions. A concept file is studied understanding, not
   a summary of mentions.
5. Map connections deliberately: concept to concept, episode to episode,
   guest to guest — including across seemingly unrelated topics. Record
   the reasoning behind a connection, not only that two things co-occurred.
   Connections are where the art comes in; they are first-class output.
6. Log the method as you go: what was researched, sources used, what was
   skipped and why, where time and usage went. The log feeds the learning
   session.

## Shadows and gaps (every episode)

Added by Jake, Dec 12, 2026. Every episode's research also looks at the
shadows: the unawareness in the conversation, the gaps, the faulty
foundations and arguments, the missing pieces. This is part of the file
for each episode, alongside the concepts studied.

Look for:
- **Unawareness** — what neither host nor guest notices or names.
- **Gaps** — missing pieces the argument needs but never supplies.
- **Faulty foundations** — assumptions the conversation builds on without
  examining them.
- **Weak arguments** — claims that do not hold, leaps, rhetorical
  compression presented as fact.

Record each shadow with the same care as a concept: what is missing, why
it matters, and what would fill it. This is not debunking for its own
sake. A gap is an inference and is flagged as one; "the guest did not
address X" and "the guest is wrong about X" are different claims and are
kept distinct.

Shadows are connection material. One episode's blind spot is often another
guest's life work; a faulty foundation in one conversation may be repaired
— or repeated — in another. Map shadow-to-concept and shadow-to-shadow
connections explicitly, with reasoning, the same as concept connections.
The missing pieces may end up creating the most interesting connections
in the brain.

## Storage

- Concept files live in the brain (`brain/` in the show's repo), upgraded
  in place as understanding deepens.
- Episode research notes record what was studied for that episode and what
  remains open.
- Nothing is pushed mid-batch. The batch push carries the research output
  and the framework updates together.

## The learning session (end of every batch)

Review the batch logs and answer, in writing:

- What research methods worked best for this batch?
- What helped save time and usage — or use time and usage efficiently?
- What was wasted effort, and what should be cut next batch?
- Any other notes worth taking on the research-to-memory process itself?

The answers update this file before the batch push. Each batch starts from
the improved method, not from scratch. Via negativa applies: the finished
method is the one where nothing can be cut and nothing can be merged.

## Method — learned so far

From Batch 1's learning session (approved by Jake, Dec 12, 2026):

**What works**
- Parallel per-episode fan-out with staged drafts and one coordinator
  reconcile pass. The coordinator pre-assigns likely-overlap concepts
  before fan-out. Writing is the bottleneck (25–45% of effort), not
  research — parallelizing episodes is the lever.
- Audit existing brain files before searching. Highest value per minute:
  about half the concepts already exist, and existing files contain errors
  (misattributions, false "not covered" claims, wrong origin stories).
  Research is deepen-and-correct. Existing-file corrections are first-class
  batch output, counted in the batch report.
- Search patterns: guest verification first; guest-cited numbers verbatim
  (one search for an exact guest statistic, then flag and move on);
  "[concept] meta-analysis" / PubMed; "[concept] criticism";
  site:-restricted searches for organizations. Search excerpts usually
  suffice; page-opens rarely pay. Cite primaries only — broad "evidence"
  queries return SEO and AI synthesis.
- Every concept file carries an "Evidence and open questions" section
  naming the concept's evidence category. Inferences are flagged in-draft,
  never silently asserted.
- Cap ~5 concepts per episode (about 1 per 4,000 transcript words). A
  sixth must be a unifying connector.
- Every episode note answers the quality through-line question: where does
  Pirsig's quality surface in this conversation?
- Health claims get a standing template (claim, mechanism, evidence
  category, safety data, what would change the verdict) — in place before
  health-heavy episodes arrive.

**Speaker attribution check** (top error class in captions-only episodes):
before writing, verify who said each load-bearing line. Captions blend
speakers; existing files misattribute. Check introductions ("Jake
introduces X" vs "guest raises X"), question/answer structure, and
first-person markers. If attribution cannot be verified, say so in the
file rather than guessing. Coinages and statistics get the same check.

**Banned** (measured waste in Batch 1):
- Co-mentions.csv trawls — entity-pair noise, near-zero return.
- Whole-transcript exec dumps — they truncate; chunked reads only.
- Reading neighbour concept files in full — grep for the needed lines.
- Hunting exact guest statistics beyond one search.

## Batch log

- Batch 1: Quality Values Ep 1–5. Researched Dec 12, 2026 — 25 concept
  files (16 new, 9 upgraded; brain 586 docs). Learning session held and
  approved by Jake Dec 12, 2026; the method section above is its output.
  Pushed with framework updates per process. Open flags: who coined
  "dopamine wars" (Ep 3, captions-only, unresolved — needs Jake's ear) and
  "Rasheed" in Ep 2 (likely Rashid al-Daif).
