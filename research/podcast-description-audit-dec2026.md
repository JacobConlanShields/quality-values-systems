# Podcast description audit — Quality Values — Dec 5, 2026

**Question:** what is going well and poorly with the episode descriptions, on YouTube and on Spotify/Apple (RSS)?

**Data:** the live RSS feed (https://anchor.fm/s/b0039390/podcast/rss, fetched Dec 5, 2026 — all 90 episodes, #1–#90, parsed and scored programmatically; raw data in `~/workspace/audit-dec2026/rss-episodes.json`) and 8 YouTube video pages sampled live (old, middle, recent: #34, #49, #51, #67, #86, #87, #88, #89, #90 — #90 checked earlier the same day). 15 distinct URLs spot-checked for link health with curl. All numbers below are from those live sources unless marked otherwise.

## Rubric

Each description was scored on: hook (first 2 lines), guest context/credibility, what the conversation covers, the guest's best idea, chapters/timestamps, guest links ("Find X"), show links (YouTube playlist, website, Spotify show), subscribe/follow CTA, hashtags, length, searchable terms, and YouTube-vs-RSS consistency for the same episode.

## Headline numbers (RSS / Spotify / Apple side, 90 episodes)

| Element | Episodes with it | Episodes without it |
|---|---|---|
| "Find <Name>:" guest-links header | 13 (#76–#88) | 77 |
| Any guest/other external link (any format) | 62 | 28 |
| No external links at all | — | 20 (#1, 2, 3, 4, 6, 9, 36, 40, 43, 44, 46, 47, 48, 49, 50, 51, 57, 61, 66, 69) |
| Chapters (timestamp pattern) | 39 | 51 |
| "His/Her best idea" line | 12 (#67, 68, 69, 72, 83–#90) | 78 |
| "This conversation covers" | 4 (#14, #85, #88, #89) | 86 |
| "Full conversation on YouTube." line | 5 (#86–#90) | 85 — and the 5 that have it attach **no YouTube URL** |
| YouTube playlist link | 30 | 60 |
| Website (podcast page) link | 24 | 66 |
| Spotify show link | 28 | 62 |
| Hashtags | 55 | 35 |
| Subscribe/follow CTA (any form) | 20 | 70 |
| YouTube-style "LIKE, SUBSCRIBE & COMMENT" boilerplate | 15 (#26, #34–#38, #40–#47, #62) | — |
| Affiliate/promo content | 15 | — |
| "The JCS Show" (old show name) | 10 (#11, #13, #15, #16, #24, #25, #27, #28, #30) | — |
| Emoji in description | 37 | — |
| Median length | 1,799 chars / 241 words (min 298, max 3,938) | — |

## What's going well

- **The recent writing is genuinely good.** Episodes #66–#90 mostly open with a strong, concrete hook ("Shawn Sherman thinks exercise is making you worse." / "Loneliness is as deadly as 15 cigarettes a day." / "Jackson Thorne completely tore his UCL in a cold March game..."). The voice is dry, declarative, concrete — the show's voice, not podcast-marketing voice. Median length in the recent eras (2,900–3,500 chars) is substantial without bloat.
- **The current system (#86–#90) is nearly complete.** Hook narrative, "covers" paragraph, best-idea line, "Full conversation on YouTube.", Find guest, show links, hashtags, chapters. It is the template the rest of the catalog should be brought up to.
- **Chapters are detailed where they exist.** Recent episodes carry 25–50 timestamped chapters with real labels, not just "Intro / Outro".
- **Guest links are thorough where they exist.** The "Find X:" blocks on #76–#88 give 2–5 real links per guest (sites, socials, books, apps).
- **The claims disclaimer is a good habit.** "X's views and claims are his own account" / "Not medical advice" appears where it should (#67, #79, #83, #85, #86, #88, #89).
- **No dead links in the sample.** 15 distinct URLs spot-checked (old feed links, affiliate links, guest links, book/film links, sponsor links) — all returned HTTP 200. The links that exist work; the problem is the links that don't exist.
- **The #34 title typo fix stuck.** The RSS title now reads "Johns Hopkins" (verified Dec 5 in the fresh feed) — the Dec 4 fix held on Spotify as well as YouTube.

## What's poor

### 1. No growth CTA in the current system — the descriptions ask for nothing
0 of the last 15 episodes (#76–#90) ask the listener or viewer to subscribe, follow, or share. The only CTAs in the whole catalog are YouTube-flavored boilerplate from 2025 ("hit LIKE, SUBSCRIBE, and drop a comment", "tap the bell") — 15 episodes — which is the wrong ask on an audio feed, in the wrong voice, and absent from every recent episode. 70 of 90 descriptions have no subscribe/follow CTA of any kind. For a show whose goal is channel growth, the description is the one place every episode carries its own ask, and it currently carries none.

### 2. "Full conversation on YouTube." with nowhere to go
The 5 newest RSS descriptions (#86–#90) all carry the line "Full conversation on YouTube." — with no YouTube URL attached. On Apple/Spotify a listener reading that line has no link to tap. The YouTube-side equivalent ("Full conversation below.") is correct for YouTube, but the RSS version needs the actual video URL. This is the single cheapest fix in the catalog: 5 lines, 5 URLs.

### 3. Most of the catalog predates the system — 65 of 90 episodes have no current-system structure
The descriptions fall into eras, and the eras are visible at a glance:

- **Era 1, #1–#25 (median 629 chars):** no system at all. No chapters, no Find headers, no show links, mostly no hashtags, no CTA. 9 of these still say "The JCS Show" (the old show name). Several open with a link instead of a hook (#8 course link, #10 course checkout link, #11 book list, #12 resource list, #13 a link to the old show feed, #20/#24/#25 link blocks). #14 and #17 both start with "n this episode" — the leading "I" was cut off. #1 has "renown doctor" and "it's link" and ends "Enjoy :) -Jake".
- **Era 2, #26–#47 (median 2,010 chars):** experiments, no system. SEO title lines, one-off "Featuring/Host" blocks (#26), affiliate blocks, and the "LIKE, SUBSCRIBE & COMMENT" boilerplate in 14–15 episodes. Emoji-heavy (🔔👉). #35 says "Quality Value Podcast" (missing the "s"). #42 opens with a promo code ("Go to www.chriscornelison.com and use the code qualityvalues to get $5 off...").
- **Era 3, #48–#65 (median 1,797 chars):** transition. Hooks improve (#53, #55), but still no chapters for most, no Find headers, no best-idea lines, no CTA. #50–#54 open with affiliate discount blocks. #60/#61 switch to third person ("Jacob Shields sits down with...").
- **Era 4, #66–#75 (median 3,004 chars):** the voice arrives — strong hook-first narrative — but the scaffolding is missing: no best-idea lines except #67/#69/#72, no Find headers, chapters only on #72/#74/#75, no CTA.
- **Era 5, #76–#85 (median 3,489 chars):** near-complete. Find headers, chapters (except #85), show links, hashtags. Gaps: best-idea lines only on #83–#85, no CTA anywhere, #85 opens with a sponsor promo and has no chapters.
- **Era 6, #86–#90 (median 2,910 chars):** the current system (see "going well"). Gaps: no CTA; #89 and #90 have no Find guest links; #87's RSS Find Quinn block lacks the Spotify link the YouTube version has; RSS chapters are a short subset of the YouTube chapters.

### 4. YouTube and RSS have drifted apart
Of the 8 YouTube descriptions sampled, 6 differ materially from their RSS counterparts — and the direction is inconsistent:

| Episode | YouTube vs RSS |
|---|---|
| #89 Jackson | YouTube expanded: longer narrative, longer best-idea line, ~52 chapters vs ~24 in RSS, related episodes named. No Find Jackson links on either platform. |
| #88 Tony Dina | YouTube expanded: longer narrative, "Mentioned:" book list only on YouTube. Find Tony links on both (added Dec 4). |
| #87 Quinn | YouTube has the Spotify link in Find Quinn; RSS doesn't. YouTube chapters fuller. YouTube has "Mentioned: Zen and the Art of Motorcycle Maintenance"; RSS doesn't. |
| #86 Antonio | YouTube expanded: longer narrative, more chapters, "Mentioned: FM App" only on YouTube. Find Antonio on both. |
| #67 Shawn Sherman | Matches. Same narrative, chapters, Square One links, hashtags on both. |
| #51 James White | YouTube is a completely different, much stronger description (hook question first, "YouTube Timeline / Chapters", "Links Mentioned", keyword block). RSS #51 is affiliate-first, no chapters, no Find section. |
| #49 Dave Nisbet | YouTube is **only a code block of bare keywords** — no narrative, no chapters, no links. RSS #49 is a full description with chapters. Worst single description in the sample, and it's the episode Jake wants to re-edit for bad audio. |
| #34 Leo Horrigan | Matches — same old text on both, including the stale handle (see §5). |

Net: there is no single source of truth. A listener and a viewer reading "the same" episode get different descriptions, different chapter lists, and different links.

### 5. Stale branding and handles
- "The JCS Show" in 10 descriptions (#11, #13, #15, #16, #24, #25, #27, #28, #30).
- #13 links to the old show slug (`pod/show/jacob1482`); #24/#25 link the old Apple listing (`the-jcs-show/id1639708537`). Both links still resolve (200) — they point at the old identity, not the current show.
- #34 (both platforms): "Follow the podcast on Instagram: @thejcsshow" — **@thejcsshow does not resolve on Instagram** (0 profiles found Dec 5). Dead handle in a live description.
- #47: "link in bio" in an RSS description — wrong platform; audio listeners have no bio to tap.

### 6. Promo and links before the hook
13 episodes open with a link block, a promo, or an affiliate offer instead of the episode: #8, #10, #23, #29, #30, #31, #42, #50, #51, #52, #54, #55, #85. The first two lines are the only lines most people ever read; on these episodes they read a discount code or a link list. #85 is the worst recent case: it opens with the LongevityPlan 10%-off offer before a word about Tony.

### 7. Typos and voice slips
- #1: "renown doctor", "it's link", "Enjoy :) -Jake".
- #7: "spirutal guide".
- #14, #17: descriptions start "n this episode" (leading "I" missing).
- #35: "Quality Value Podcast" (missing the "s").
- #60, #61: third person ("Jacob Shields sits down with...") while the rest of the catalog is first person.
- 37 descriptions contain emoji; 9 contain Markdown bold (`**`) — both from the 2025 boilerplate era, both absent from the current voice.

### 8. Adjacent issues (not description text, flagged for the record)
- **#9 Miles 'Sully':** Spotify/RSS carries the 3:19 short version; YouTube has the full 57:49. The RSS description matches the short. The platforms disagree about what the episode *is*, not just how it's described.
- **Episode-number metadata field:** only 6 of 90 episodes have an `itunes:episode` value set in the RSS; #12's is wrong (11, not 12). The title-map note that #15 shows 14 could not be confirmed in the feed — no field is set for #15. Titles carry the numbering; the metadata field is mostly empty.
- **#90's RSS appearance lagged the publish:** a feed fetch at 14:28 UTC on Dec 5 returned a cached copy without #90; a cache-busted fetch moments later had all 90 items. Apple/Spotify apps may show new episodes late for the same caching reason — worth knowing, not fixable from the description side.

## Worst offenders (by name)

1. **#49 Dave Nisbet (YouTube)** — description is only a keyword code block. No narrative, no chapters, no links. Fix first on YouTube; RSS #49 is already a full description and is the base text.
2. **#51 James White (RSS)** — affiliate-first opening, no chapters, no Find section. YouTube #51 is the best-written description in the catalog; sync RSS to it.
3. **#85 Tony Medrano (RSS)** — opens with the sponsor offer, no chapters. Move the promo below the hook, add chapters.
4. **#1 Kieran Murphy** — shortest era, typos, no links, no structure. The catalog's front door for anyone browsing from the start.
5. **#34 Leo Horrigan** — dead Instagram handle (@thejcsshow) on both platforms, plus the LIKE/SUBSCRIBE boilerplate.
6. **#89 Jackson Thorne / #90 Arthur William (RSS)** — the two newest episodes have no Find guest links at all; #90 also has no "Mentioned" or guest links of any kind in either platform's description.
7. **#14 Parker Hallberg / #17 Dr. Prince Nesta** — descriptions start mid-word ("n this episode").
8. **#50–#54** — affiliate-first openings as a block.

## Highest-leverage fixes (in order)

1. **Add a CTA to the template and backfill it everywhere.** One line per platform. This is the only fix that touches growth on all 90 episodes, and it's a paste job, not a rewrite. (System file §9.)
2. **Put the YouTube URL on the "Full conversation on YouTube." line in RSS #86–#90.** Five lines, five URLs, ten minutes.
3. **Sync YouTube and RSS to one canonical text per episode** (system file §11). Start with the diverged recent ones where the good text already exists: use the YouTube text as the base for #86–#89, the RSS text as the base for #49, and the YouTube text as the base for #51.
4. **Rewrite the 8 promo/link-first openings** (#8, #10, #42, #50, #51, #52, #54, #85) so the hook leads. The promo/affiliate content moves below the show links, clearly labelled.
5. **Fix the stale identity in one pass:** "The JCS Show" in 10 descriptions, the old links in #13/#24/#25, the dead @thejcsshow handle in #34, "link in bio" in #47, the four typos (#1, #7, #14, #17, #35).
6. **Add chapters to the 51 episodes that lack them.** Chapters already exist as YouTube data for several episodes (e.g. #51, #67) — copy them into RSS rather than re-deriving. Where neither platform has chapters, they need to be written from the episode (the only genuinely time-consuming fix — batch it, oldest first, or accept a shorter chapter list for early episodes).
7. **Add Find guest blocks to the 77 episodes that lack the header.** For early episodes the links can be minimal (one Instagram + one website); the format matters more than the count.

## Update list

Status key: **R** = full rewrite to the new template (RSS); **T** = top-up (add missing sections to an otherwise sound description); **S** = sync YouTube and RSS to one canonical text; **F** = small fixes only (typos, stale handles, CTA line).

### RSS / Spotify / Apple — all 90 episodes need at least the CTA

**Full rewrite (R) — 65 episodes, #1–#65.** Era 1–3. No current-system structure. Priority within the group:
- First: #49 is already sound on RSS (T, not R — see below); #51 needs R on RSS only (YouTube text is the base).
- Typo/stale batch (fix in the same pass): #1 (renown/it's/Enjoy :)), #7 (spirutal), #14 + #17 (truncated "n this episode"), #35 ("Quality Value Podcast"), #60 + #61 (third person → first person).
- Stale-identity batch: #11, #13, #15, #16, #24, #25, #27, #28, #30 ("The JCS Show"); #13 (old feed link), #24 + #25 (old Apple listing), #34 (dead @thejcsshow handle), #47 ("link in bio").
- Boilerplate removal batch (delete the "LIKE, SUBSCRIBE & COMMENT" block and the bell language): #26, #34, #35, #36, #37, #38, #40, #41, #42, #43, #44, #45, #46, #47, #62.
- Promo-first openings to re-order (hook first, promo below show links): #8, #10, #42, #50, #51, #52, #54.
- Link-first openings to re-order: #23, #29, #30, #31, #55.

**Top-up (T) — 25 episodes, #66–#90.** Narrative is sound; add the missing sections:
- #66: add Find guest, chapters, CTA. #67: add Find header (Square One links exist — reformat under "Find Shawn:"), CTA. #68: add Find guest, CTA. #69: add Find guest, chapters, CTA. #70: add Find guest, best-idea line, chapters, CTA. #71: add Find guest, best-idea line, chapters, CTA. #72: add Find guest, CTA. #73: add Find guest, best-idea line, chapters, CTA. #74: add Find guest, best-idea line, CTA. #75: add Find guest, best-idea line, CTA.
- #76–#82: add best-idea line + CTA (Find, chapters, show links, hashtags already present).
- #83: add CTA. #84: add CTA. #85: add chapters, CTA; move sponsor promo below the hook.
- #86: add CTA; add YouTube URL to the "Full conversation" line. #87: add CTA; add the Spotify link to Find Quinn (YouTube has it); add YouTube URL to the "Full conversation" line; sync chapters to the fuller YouTube set. #88: add CTA; add YouTube URL to the "Full conversation" line; add the "Mentioned:" book list (YouTube has it). #89: add Find Jackson links, CTA; add YouTube URL to the "Full conversation" line; sync chapters to the fuller YouTube set. #90: add Find Arthur links, CTA; add YouTube URL to the "Full conversation" line.

### YouTube — 8 sampled, 82 unverified

- **Sync (S) — 6 sampled episodes diverge from RSS; use the better text as the canonical base:** #86, #87, #88, #89 (YouTube text is the base — longer narrative, fuller chapters, Mentioned sections); #51 (YouTube text is the base); #49 (RSS text is the base — YouTube is keywords only).
- **Fix in place (F):** #34 (dead @thejcsshow handle + boilerplate, both platforms).
- **Matches, no sync needed:** #67 (identical both sides).
- **Unverified — check in Studio before claiming status:** the other 82 videos. The RSS gaps above are the driver: any video whose RSS description is being rewritten should get the same canonical text in Studio at the same time. Do not assume the 82 match their RSS descriptions — the sampled 8 split 6/2 against that assumption.

### Out of scope for the description update (flagged, not counted above)
- #9: platform content mismatch (3:19 short on Spotify vs full 57:49 on YouTube).
- Episode-number metadata field: 84 of 90 episodes have no `itunes:episode` value; #12's is wrong (11).
- #90 feed caching lag (transient, observed Dec 5).

## Method and limits
- RSS parsed programmatically from the live feed (90 items, fetched Dec 5, 2026; a first fetch returned a stale cached copy without #90 — the cache-busted re-fetch is the canonical source; raw data in `~/workspace/audit-dec2026/rss-episodes.json`).
- YouTube sampled on 8 of 90 videos (the 5 most recent + #67 + #51 + #49 + #34). The other 82 YouTube descriptions were not read; their status is stated as unverified, not assumed.
- Link health: 15 URLs spot-checked with curl (all 200). No full link audit of every URL in all 90 descriptions was run.
- No Spotify for Creators dashboard access was used; the RSS feed is what Spotify and Apple show, so it is the correct source for the audio side.
- No descriptions were edited. Nothing in this file changes any live page.
