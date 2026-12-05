# Instagram clips audit — @quality_values — Dec 5, 2026

**Question:** why do Quality Values clips get far less views, likes, comments and follows than other podcasts' clips, despite good content? What are the highest-leverage fixes that don't add much time per clip?

**Data:** live Instagram data pulled Dec 5, 2026 via the Instagram CLI (account insights, last 28 days Nov 7–Dec 4, 2026; 80 most recent posts; per-post insights for 11 reels). Facebook Page per-post metrics were unavailable through the CLI (all values returned null) and YouTube Shorts view counts could not be read by text fetch — those two comparisons are noted as gaps, not guessed. All numbers below are Jake's own data unless marked as an external source.

## The headline numbers

- **Account:** 239 followers (was 219 on Nov 16, 227 on Nov 22, 232 on Dec 3 — about +1/day), 99 following, 182 posts.
- **Last 28 days:** 11,082 content views from 6,735 viewers; 444 total interactions (4.0% of views); 330 likes, 22 comments, 30 saves, 20 shares; 215 profile visits; 12 bio-link taps.
- **Reach is 86% non-follower** (9,493 of 11,082 views). The Reels system *is* showing the clips to strangers — distribution isn't broken at the account level. The clips then fail to convert that cold traffic.
- **15 reels posted in the 28-day window.** Volume is not the problem.
- **The typical reel reaches ~425 accounts** (median of the 11 reels sampled in depth; mean 1,008, pulled up by two Bam Lionheart outliers at 3,364 and 3,670). The median reel gets 10 likes and 0 comments (all 52 videos on the account: median 10 likes, 0 comments).
- **Funnel:** 11,082 views → 215 profile visits (1.9%) → 12 bio taps (0.1% of views) → ~+20 followers in 3 weeks. Two leaks: viewers don't visit the profile, and the profile doesn't convert visitors to followers.

## What he's doing well (don't break these)

- **Consistent visual identity:** vertical 1080x1920, VQ logo, burned-in captions in every clip. The grid looks like one show.
- **Captions are well written:** a real hook line, a short gloss, a link CTA, two hashtags. Better than most small podcasts.
- **Real cross-platform system:** every clip goes to IG + TikTok + Facebook + YouTube. Most podcasts his size post to one platform.
- **Cadence is above the growth threshold:** Instagram's own best-practices note says the fastest-growing accounts post 10+ reels/month. He posted 15 in the last 28 days.
- **The content can travel.** The two Bam Lionheart clips (Oct 5: 3,364 viewers, 195 likes; Oct 24: 3,670 viewers, 145 likes) and the Quinn clip (Dec 2: 425 viewers, 14.7% like rate — the highest in the sample) prove the material is good enough. The problem is systemic, not the conversations.
- **Guests are the draw when they're allowed to be:** every clip that had a collaborator attached outperformed every clip that didn't (see Finding 1).

## Ranked findings (by leverage)

### 1. Collaborator invites are missing on most clips — the biggest single lever

**Evidence (per-post insights, Dec 5, 2026):**

| Clip | Collab attached | Viewers | Likes |
|---|---|---|---|
| Bam, Oct 5 | @primal.bam | 3,364 | 195 |
| Bam, Oct 24 | @primal.bam | 3,670 | 145 |
| Jackson, Dec 4 | @thornesthrows | 1,175 | 57 |
| Quinn, Dec 2 | @quinnstar98 + @game_changers758 | 425 | 66 |
| Womack, Oct 18 | none | 1,173 | 14 |
| Flop, Nov 23 | none | 794 | 3 |
| Antonio proprio, Dec 3 | none | 217 | 5 |
| Flop, Nov 11 | none | 109 | 0 |
| Tony Dina, Dec 3 | none | 65 | 1 |
| Antonio fascia, Dec 2 | none | 52 | 3 |
| Tony golden shadow, Dec 4 | none | 42 | 1 |

Collab clips: mean 2,158 viewers, median 2,270. No-collab clips: mean 350, median 109. That's roughly a **6x mean / 20x median** gap. Instagram's own best-practices text (returned by the CLI) says it plainly: when another account is a collaborator, "that content gets shared to a broader audience" — the reel appears on both accounts.

**Why it's missing:** Metricool only *records* the collaborator; the actual invite has to be added manually in Instagram after each post publishes (playbook §9). That step is a "standing gap" and it isn't happening reliably. The Dec 3 Tony Dina clip and Dec 4 Tony golden-shadow clip went out with no collaborator even though one was recorded in the planner. The Dec 2 Antonio fascia clip also shows no collaborator, although the playbook says an invite was sent Dec 2 and "still pending" Dec 3 — either it was never added or it was withdrawn.

**Fix (about 2 minutes per clip):** make the post-publish collab add a non-negotiable checklist item on publish day — same day, not later. Better: post the clip, then immediately add the collab in the same session. Even better: ask the guest to share the clip to their Stories when it goes live (one tap for them; it puts the clip in front of their whole audience). And when choosing which moments to clip, weight the guest's Instagram following and their willingness to collab/share — Bam Lionheart's clips are the account's two best ever, and the collab is a large part of why.

### 2. The first 3 seconds lose half to four-fifths of viewers

**Evidence:** Instagram's own Insights now surfaces a skip rate (share of viewers who leave in the first 3 seconds), and multiple 2026 algorithm guides rank it as the dominant reach signal — one analysis of Instagram's own Insights disclosures puts skip rate at 48.7% of reach impact vs 1.6% for like rate (InstantDM, 2026; third-party analysis, treat the exact split cautiously, but the direction matches Instagram head Adam Mosseri's own statements that watch time and sends are the top signals, and Meta's own best-practices text: "Share something funny, relatable or unexpected in the first 3 seconds of your reel to hook your audience"). Practitioner target: skip rate under 40%.

Jake's reels, Dec 5, 2026:

| Clip | Skip rate | Avg watch | Length | Viewers |
|---|---|---|---|---|
| Womack, Oct 18 | 27.9% | 28s | 58s | 1,173 |
| Quinn, Dec 2 | 48.8% | 36s | 73s | 425 |
| Antonio fascia, Dec 2 | 49.1% | 153s | 117s | 52 |
| Bam, Oct 24 | 49.3% | 9s | 28s | 3,670 |
| Bam, Oct 5 | 51.3% | 16s | 162s | 3,364 |
| Antonio proprio, Dec 3 | 51.8% | 14s | 67s | 217 |
| Flop, Nov 11 | 59.6% | 4s | 38s | 109 |
| Tony Dina, Dec 3 | 59.7% | 7s | 104s | 65 |
| Jackson, Dec 4 | 64.0% | 13s | 95s | 1,175 |
| Flop, Nov 23 | 74.5% | 4s | 54s | 794 |
| Tony golden shadow, Dec 4 | 81.4% | 3s | 67s | 42 |

Only one reel in eleven beats the 40% target. The worst clip (Tony golden shadow, 81.4% skip) reached 42 people — it never escaped the initial test pool. How Reels distribution works in 2026 (ContentStudio's 2026 algorithm guide, and Instagram's own documentation): a reel is first shown to a small sample of non-followers; if they watch through, replay or share, distribution expands; if they skip quickly, distribution stays limited and rarely recovers.

**What the first 3 seconds actually look like (frames sampled Dec 5):**
- Tony golden shadow, 0s: Tony mid-sentence, mouth half open, *no caption text on screen yet*. 3s: the caption finally appears — "AND WHAT HAVE WE" — a mid-sentence fragment with no context. A stranger has no idea what this is about or why to stay.
- Quinn purpose, 0s: Quinn mid-speech, eyes wide, speaking emphatically, caption *already on screen* ("WHAT WHAT"). 3s: "AND CHASE YOUR" — the hook line is landing. Same format, same account, same week — 48.8% skip vs 81.4%.

The Riverside exports cut clips at arbitrary points. The "hook" is wherever the export happened to start, not a designed opening.

**Fix (about 0 extra minutes — it's a selection decision, not an edit):** cut every clip so it starts *on* the strongest sentence — the line that makes someone tilt their head — with that line as bold on-screen text in frame 1. The four rules from the podcast-hook guides (QuickReel, 2026): open on the claim, not the run-up; put the hook on screen, not just in audio (75–85% of social video is watched muted, per Verizon Media/Sharethrough and Digiday estimates cited by QuickReel); create a gap the viewer has to keep watching to close; make it self-contained for a stranger. If the best line is 40 seconds into the moment, the clip starts at 39 seconds.

### 3. Nothing in the clip or caption triggers a save, a share, or a comment

**Evidence:** in the last 28 days: 30 saves and 20 shares across 11,082 views. Per 1,000 viewers, the best reels manage 7.7 saves and 7.7 shares (Jackson, Dec 4); most manage 0. Practitioner targets cited for 2026 are >10 saves and >5 shares per 1,000 views (SakSit Reels Optimization 2026 guide) — Jake's best clip is below the save target and most are at zero. Median comments across all 52 videos on the account: 0.

The algorithm's heaviest signals after watch time are saves and DM sends — a save means someone plans to return; a send means someone vouched for it to a specific person (Mosseri: sends are the most important metric for reaching new people). Likes are nearly worthless for distribution (1.6% of reach impact in the InstantDM analysis). Jake's captions never ask for anything except "Link in bio" — and that converts at 12 taps in 28 days.

The exception proves the rule: the Womack clip ("We are all gods") got 26 comments on 14 likes — a provocative, debatable claim. Comments come from statements people want to argue with, not from prompts. But there are no prompts either.

**Fix (about 1 minute per clip):** pick moments that contain either (a) a practical takeaway worth saving ("do this, not that"), (b) a debatable claim worth arguing about, or (c) a line worth sending to a specific friend. End the caption with one genuine question, not a link plea. And make the clip self-contained so it can be sent to someone who has never heard of the show. Don't do engagement bait ("comment X to...") — Instagram's own guidelines say it suppresses that.

### 4. Clips run long with the payoff buried — average watch is 3–16 seconds

**Evidence:** avg watch time as a share of clip length: Tony golden 0.04x, Tony Dec 3 0.07x, flop Nov 23 0.07x, Bam Oct 5 0.10x, flop Nov 11 0.11x, Jackson 0.14x, Antonio proprio 0.21x, Oct 24 0.32x, Quinn 0.49x, Womack 0.48x. Only the Antonio fascia clip loops (1.31x — average watch 2m33s on a 1m57s clip). Practitioner target is avg watch / length above 0.8x (SakSit 2026 guide). The clips are 39–104 seconds; the audience is gone in the first 15.

Shorter is not automatically better — the 28-second Bam clip did 3,670 viewers while a 38-second flop did 109 — but a 60–100 second clip whose payoff lands at 0:50 is a clip nobody finishes. The 20–35 second structure recommended for podcast audiograms in 2026 (HyperVids): 0–2s pattern interrupt, 2–6s context, 6–20s core insight, 20–30s expansion/example, 30–35s soft CTA. Komet Media's guide says the same: trim podcast clips to 45–60 seconds, one clear idea, end on a natural close.

**Fix (no extra editing — tighter selection):** cut to 30–45 seconds, one idea, end on the payoff line. A clip that ends where it begins loops, and looping is a strong signal (the fascia clip proves it — it just had no audience to loop it, see Finding 1). If a moment genuinely needs 60+ seconds, it has to earn every second with a new visual or verbal turn at least every 5 seconds.

### 5. The account doesn't convert reach into followers

**Evidence:** 215 profile visits in 28 days, 12 bio-link taps, roughly +20 followers in 3 weeks. The best single reel drove 9 follows (Bam, Oct 5); most drove 0–1. The bio reads: "🎙️What are your VALUES in the context of your story? 💎Conversations with QUALITY individuals. ↗️ Following previous guests.." — it asks a question instead of giving a reason to follow. No posting cadence ("new episode every…"), no "start here" pointer. The grid has no pinned intro reel, so a new visitor sees 182 similar-looking talking-head clips with no orientation. And the bio's first link is a YouTube playlist, not the latest episode — "Link in bio" points at a library, not the thing the caption just sold.

**Fix (one-time, about 15 minutes):** rewrite the bio as a value proposition with cadence ("Long conversations about what people actually value. New episode every [day]. 🎙️ Latest episode ↓"), make the first bio link the latest episode, and pin one short intro reel (Jake to camera, 30 seconds: what the show is, who it's for). That is the only clip where Jake himself should be the face — see Finding 8.

### 6. Posting is scattered, and the batch system misfired twice this week

**Evidence:** recent direct posts went out at 04:53, 06:37, 07:00, 07:02, 10:08, 11:04 and 13:32 PT — i.e. 08:53 to 17:32 AST, no consistent slot. The scheduled batch posts at 17:00 AST. Instagram's own follower-activity data for this account shows the audience is most online 09:00–14:00 (peaks: Mon 12–14, 88; Sun 12–14, 87; Thu 12–14, 87; Wed 9–11, 87) and least online 21:00–02:00 (38–46). The 17:00 slot is past peak but not terrible; the scattered direct posts are the bigger issue. (Caveat: with 86% non-follower reach, follower-online timing matters less than the first-hour signals — this is a low-leverage fix, ranked accordingly.)

**Bigger problem — two batch-1 clips are live days early. Verify before Dec 7:**
- The Tony golden-shadow clip (scheduled Dec 7, 5pm AST) is already live on the grid, posted Dec 4, 11:04 PT (15:04 AST): https://www.instagram.com/reel/DgiaVwtMVqW/ — 42 viewers, 1 like, no collaborator.
- The Antonio proprioception clip (scheduled Dec 11, 5pm AST) is already live, posted Dec 3, 11:04 PT (15:04 AST): https://www.instagram.com/reel/Dgf1lWOCA69/ — 217 viewers, 5 likes, no collaborator.
- Both captions match the batch-1 plan exactly, and both went out at the same minute (11:04 PT) on consecutive days — the signature of a scheduled job, not manual posting. The batch file says both were verified in the Metricool List view as scheduled for Dec 7 / Dec 11.
- **Risk:** if Metricool still has Dec 7 and Dec 11 posts pending, duplicates will go out on those dates. If the scheduled posts were the ones that fired early, Dec 7 and Dec 11 will be empty. Either way, check the Metricool List view before Dec 7 and remove or re-time as needed. This needs a browser check — it cannot be verified from the CLI.

### 7. Hashtags and search are nearly unused

Two hashtags per post; one is #QualityValues, his own tag with no audience. Instagram caps posts at five hashtags (Dec 2025 change); Mosseri has said generic tags do little for discovery, but specific topical tags help search. The first caption line is the guest's name, not the searchable phrase — Instagram search reads captions, so the searchable words ("fascia", "pain science", "UCL comeback") should lead.

**Fix (about 0 minutes):** up to five specific tags per reel (#Fascia #PainScience #StLucia #PodcastClips etc.), and put the searchable phrase in the first caption line.

### 8. No experimentation loop — and the host is invisible

- **No trial reels.** Instagram's own best-practices text: trial reels are shown to non-followers first and don't appear on the profile unless shared; "80% of creators who tried trial reels saw increased reels reach from non-followers." Jake's reach is already 86% non-follower, so trial reels are a natural fit — test two different first-3-seconds for the same clip without polluting the grid. Free.
- **No per-clip tracking.** Skip rate, viewers and follows-per-reel exist in Insights but nobody records them after posting. Add three columns to the clip log (viewers, skip rate, follows) and review monthly — the next batch should be chosen from what the numbers say, not from what felt good in the edit.
- **Jake is never the face.** Every clip is the guest talking. Meta's own guidance says showing your face builds the personal connection that drives interaction, and the top podcast accounts alternate guest clips with host-to-camera clips. One 30-second host clip per episode — Jake to camera with the one takeaway — costs one take and gives the account a recognizable face plus a second format to test.
- **Timing vs episode launch:** the two best recent clips (Quinn, Dec 2; Jackson, Dec 4) went out the same day their episodes published. The scheduled batches go out 3–25 days after the episode. One vendor guide claims clips posted within 24 hours of launch see 39% more cross-platform traffic (Komet Media, 2026 — vendor-reported, not verified). Cheap to test: post at least one clip per episode within 24 hours of the episode going live, then schedule the rest.

## Verdict on the B-roll hypothesis

**Directionally right, wrong priority, and the most expensive way to get the benefit.**

The clips are visually static — one locked shot, no cuts, no zoom, no B-roll, no reaction shots — and that does hurt retention *after* the hook. One vendor guide reports that podcasts with on-screen visuals (memes, charts, screenshots) see 28% higher retention past the halfway mark (Komet Media, 2026 — vendor-reported, not a controlled study). That's real but small next to the other levers, and it has a hard limit: **B-roll cannot fix the 50–81% of viewers who leave in the first 3 seconds, because they leave before any B-roll appears.** The binding constraint is the opening, not the middle.

Jake's own data proves a talking head can hold people: Womack (58s, one shot, 28s average watch, 27.9% skip, 26 comments), Quinn (73s, 36s average watch, 14.7% like rate), Bam's 2m42s clip (3,364 viewers). The face isn't the problem. The first sentence and the borrowed audience are.

**Cheaper substitutes that capture most of the benefit, roughly in order:**
1. **Jump cuts / zoom punches every 3–5 seconds** — a visual change without new footage. Automatable in CapCut (auto-cut on silence/beat) or Descript; no filming.
2. **Cut to Jake's reaction** (nod, laugh, lean-in) at the emotional beat — the Riverside footage already has it. The batch-2 clips are split-screen in places; use the switch as the pattern interrupt.
3. **One bold text hook overlay in frame 1** — the hook as a graphic, not just a caption.
4. **Real B-roll, but only as an experiment:** one clip per episode (the strongest one), not every clip. The Arthur drum clip posted Dec 5 is the perfect test case — the visual action is already in the footage. If it outperforms the account's median, expand; if not, drop it. Don't rebuild the whole workflow around B-roll before the hook and collab fixes are in place — those are worth 5–80x, B-roll is worth ~28% on retention.

## Changes ordered by impact per minute of extra effort

| # | Change | Impact | Extra effort per clip |
|---|---|---|---|
| 1 | Add the collaborator invite the same day every clip publishes; ask the guest to share to Stories | 6–20x viewers (Finding 1) | ~2 min, browser |
| 2 | Start every clip ON the strongest line, hook as bold text in frame 1 | Skip 81% → under 50% (Finding 2) | 0 min — selection, not editing |
| 3 | Cut to 30–45s, one idea, end on the payoff | Avg watch 3–16s → 25s+ (Finding 4) | 0 min — tighter selection |
| 4 | Pick moments with a saveable takeaway or debatable claim; end captions with one genuine question | Saves/shares from ~0 toward 10/5 per 1,000 views (Finding 3) | ~1 min |
| 5 | Bio rewrite + pinned intro reel + first bio link = latest episode | Profile visits 1.9% → higher; follows per reel 0–1 → more (Finding 5) | One-time ~15 min |
| 6 | Fix the Dec 7 / Dec 11 early-publish anomaly in Metricool before Dec 7 | Avoids duplicates / empty slots (Finding 6) | One browser check |
| 7 | Up to 5 specific hashtags; searchable phrase first in caption | Small discovery gain (Finding 7) | ~0 min |
| 8 | Trial reels for hook variants; log viewers + skip rate + follows per clip | Compounds everything above (Finding 8) | ~5 min per clip |
| 9 | One host-to-camera takeaway clip per episode | Gives the account a face; second format to test (Finding 8) | One 30s take |
| 10 | Real B-roll — one clip per episode as an experiment only | ~28% retention lift past halfway, vendor-reported (verdict above) | Significant — test before scaling |

## What the comparison with other podcasts actually means

Jake's hunch is half right and the comparison is half unfair. The big podcast accounts he sees have 10k–1M followers, so their reels start from a huge warm test pool and their floor is high. @quality_values has 239 followers: every reel starts cold, and the algorithm's first test is a tiny sample. The content isn't the gap — the Quinn, Jackson and Bam numbers prove that. The gap is the machinery around the clip: no borrowed audience (Finding 1), an opening that loses half the room in 3 seconds (Finding 2), and nothing engineered to earn a save, a share or a comment (Finding 3). Fix those three and the same clips, from the same conversations, should reach several times more people — without filming anything new.

## Data tables

### Per-reel insights (pulled Dec 5, 2026; "viewers" is Instagram's estimated figure)

| Clip | Published | Length | Viewers | Skip | Avg watch | Likes | Comments | Shares | Saves | Reposts | Follows | Collab |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Bam — primal movement | Oct 5 | 2m42s | 3,364 | 51.3% | 16s | 195 | 14 | 12 | 24 | 8 | 9 | @primal.bam |
| Bam — hidden cost of convenience | Oct 24 | 28s | 3,670 | 49.3% | 9s | 145 | 4 | 12 | 24 | 6 | 4 | @primal.bam |
| Womack — "We are all gods" | Oct 18 | 58s | 1,173 | 27.9% | 28s | 14 | 26 | 1 | 7 | 0 | 0 | none |
| Jackson — neuro devices | Dec 4 | 1m35s | 1,175 | 64.0% | 13s | 57 | 6 | 9 | 9 | 5 | 2 | @thornesthrows |
| Quinn — purpose, not icon status | Dec 2 | 1m13s | 425 | 48.8% | 36s | 66 | 3 | 0 | 1 | 13 | 1 | @quinnstar98 + @game_changers758 |
| Antonio — proprioception | Dec 3 | 1m7s | 217 | 51.8% | 14s | 5 | 0 | 0 | 3 | 0 | 1 | none |
| Flop — Nov 23 | Nov 23 | 54s | 794 | 74.5% | 4s | 3 | 0 | 1 | 0 | 0 | 0 | none |
| Flop — Nov 11 | Nov 11 | 38s | 109 | 59.6% | 4s | 0 | 0 | 0 | 0 | 0 | 0 | none |
| Tony Dina — "more capable" | Dec 3 | 1m44s | 65 | 59.7% | 7s | 1 | 0 | 0 | 0 | 0 | 0 | none |
| Antonio — fascia | Dec 2 | 1m57s | 52 | 49.1% | 153s | 3 | 0 | 0 | 0 | 0 | 0 | none |
| Tony Dina — golden shadow | Dec 4 | 1m7s | 42 | 81.4% | 3s | 1 | 0 | 0 | 0 | 0 | 0 | none |

### Account snapshot (last 28 days, Nov 7–Dec 4, 2026)

- Followers 239; content views 11,082; viewers 6,735; engaged accounts 319; total interactions 444; likes 330; comments 22; saves 30; shares 20; profile visits 215; bio-link taps 12; contact-button taps 0.
- Views by audience: 85.7% non-followers (9,493), 14.2% followers (1,572). Interactions: 351 non-follower, 53 follower.
- Audience: 69% US (165), 14 Australia, 11 Canada, 5 St. Lucia, 4 UK. Age 25–34: 72, 35–44: 64, 45–54: 46. Gender: 154 men, 37 women, 47 unspecified.
- Followers most online: 09:00–14:00 (peaks Mon/Sun/Thu 12–14, Wed/Thu 9–11); least online 21:00–02:00.
- Reels in window: 15. All 52 videos on the account: median 10 likes, 0 comments; mean 29.3 likes.

### What was unavailable

- Facebook Page per-post views/engagements: the CLI returned null for every post (Quality Values Page 1476061555592553). FB follower count also returned null (not zero — unavailable).
- YouTube Shorts view counts: the channel Shorts page returned no video data via text fetch. No Shorts comparison was possible without a browser session.
- Follower-count history: the CLI reported no daily history available for the last 7 days.
- TikTok metrics: not pulled — the same clips are cross-posted there via Metricool; worth checking TikTok analytics separately, since its algorithm is often kinder to small accounts.

## Sources

- Jake's own data: Instagram CLI, Dec 5, 2026 — account insights (28d), 80 recent posts, individual-post insights for 11 reels, creator best-practices feed (Meta's own guidance, returned by the CLI). Raw files: ~/workspace/audit-dec2026/ (ig-posts-50.json, ig-account-insights.json, insights-*.json, ig-best-practices.json, fb-posts.json).
- ContentStudio, "How the Instagram algorithm works in 2026" — https://ContentStudio.io/blog/instagram-algorithm (two-stage Reels distribution; watch time, replay rate, share velocity; saves weighted above likes; DM sends).
- Instagram head Adam Mosseri via Lynk Media, "Instagram Algorithm 2026" — https://lynk.co.il/en/blog/instagram-algorithm-2026/ (top signals: watch time, likes per reach, sends per reach; sends most important for new audiences; hashtags capped at five).
- InstantDM, "Instagram's 2026 Algorithm Just Changed Everything: Why Skip Rate Is Now the #1 Reach Factor" — https://instantdm.com/blog/instagrams-2026-algorithm-just-changed-everything-why-skip-rate-is-now-the-1-rea (skip-rate share of reach impact 48.7% vs like rate 1.6% — third-party analysis of Instagram's Insights disclosures; exact split should be treated cautiously).
- SakSit, "Instagram Reels Optimization 2026" (GitHub) — https://github.com/beer-sakthai/sak-family-agent/blob/HEAD/personas/saksit/skills/SakSit-instagram-reels-optimization-2026/SKILL.md (targets: skip <40%; completion 30–70% by length; saves >10 and shares >5 per 1,000 views; avg watch/length >0.8; practitioner targets, not Instagram-official).
- QuickReel, "Writing Podcast Reel Hooks That Survive 3 Seconds" — https://quickreel.io/blog/podcast-reel-hook-first-3-seconds (open on the claim; hook on screen in frame 1; 75–85% muted viewing).
- Komet Media, "Repurpose a Podcast into Instagram Reels" — https://www.kometmedia.com/tutorials/repurpose-a-podcast-into-instagram-reels (45–60s trims; hook overlay in first 3s non-negotiable; on-screen visuals +28% retention past halfway, vendor-reported; clips within 24h of launch +39% cross-platform traffic, vendor-reported).
- HyperVids, "How to Make a Podcast Audiogram for Instagram Reels in 2026" — https://hypervids.hub.elitecoders.co/learn/how-to-make-podcast-audiogram-for-instagram-reels (20–35s structure: pattern interrupt, context, insight, expansion, soft CTA).
- Podup, "How to Turn Your Podcast Into Instagram Reels" (Dec 3, 2026) — https://podup.com/blog/instagram-reels-for-podcasts (pick moments with a strong opening line, one idea, payoff; searchable first caption line; collabs put a Reel on both accounts).
