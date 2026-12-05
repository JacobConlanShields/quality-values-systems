# Podcast description system — Quality Values

Formalized Dec 5, 2026, from the description audit (~/workspace/drafts/podcast-description-audit-dec2026.md). One canonical description per episode, applied identically to YouTube and to Spotify for Creators (RSS/Apple), with only the two platform-specific lines swapped. No description goes live without every section below, in this order.

## Canonical template

```
[HOOK — 1–2 lines. The strongest concrete line from the conversation. Never a link, a promo, or an affiliate offer.]

[GUEST CONTEXT — 2–4 sentences. Who they are, what they do, why they matter. Reputable labels, one or two specifics.]

[WHAT THE CONVERSATION COVERS — 2–4 sentences. Specific topics, in plain language, with searchable terms.]

[His/Her best idea is … — one line. The guest's best idea, in their words where possible.]

[CLAIMS NOTE — one line, only where the episode makes health, medical, or contested claims: "X's views and claims are his own account." Add "Not medical advice." where health claims are made.]

[PLATFORM LINE — see below.]

Find <First name>:
<Label>: <URL>
<Label>: <URL>

Mentioned:
<Title> by <Author> (book) / <Name> (<what it is>): <URL>
[Omit this section if nothing was mentioned.]

Quality Values Podcast:
YouTube playlist: https://youtube.com/playlist?list=PLcDYjJATsN-Nn0Fs5HLuIq5EIzDcA9tgg
More episodes: https://jacobconlanshields.com/pages/podcast/
Spotify: https://open.spotify.com/show/5xzOcAP2agwcVVAdu7vztc

[CTA — see below.]

#QualityValues #<Topical1> #<Topical2> #<Topical3>

Chapters:
0:00 <label>
1:23 <label>
...
```

## Platform-specific lines (the only differences between YouTube and RSS)

| Line | YouTube | Spotify for Creators (RSS/Apple) |
|---|---|---|
| Full-episode pointer | `Full conversation below.` | `Full conversation on YouTube: https://youtu.be/<video-id>` (the URL is mandatory — never the bare sentence) |
| CTA | `Subscribe — new episodes as they're ready.` | `Follow Quality Values for more conversations like this one.` |

Everything else is identical on both platforms, character for character — including the chapter list. If a section changes on one platform, change it on the other the same day.

## Section rules

1. **Hook.** First two lines, before any "more" fold. One concrete claim, scene, or number from the conversation. Never "On this episode my guest is…", never a link, never a discount. Examples that work: "Shawn Sherman thinks exercise is making you worse." / "Jackson Thorne completely tore his UCL in a cold March game, and by his account was back pitching about three and a half weeks later."
2. **Guest context.** Who they are now, not their whole biography. One or two reputable labels (employer, credential, book, record). No unverified employer, team, or credential — if it isn't verified, ask the guest or leave it out.
3. **Covers.** Specific nouns, not vibes. Name the topics a stranger would search for ("fascia", "Tommy John", "rhizophagy", "UCL comeback").
4. **Best idea.** One sentence, the guest's single best idea. Always present — it is the show's signature line and the easiest thing for a listener to repeat.
5. **Claims note.** Only where needed. Keep it to the one sentence; never editorialize about whether a claim is true.
6. **Find <Guest>.** Labelled links, one per line, in this order when available: Website, Instagram, LinkedIn, book/product, podcast appearances. Minimum one link. Verify every link resolves (HTTP 200) before publishing. Never link a handle that doesn't resolve — @thejcsshow was dead in #34 and stayed live for months.
7. **Mentioned.** Books, tools, papers, films named in the conversation, one per line with author/creator. Omit the section rather than padding it.
8. **Show links.** Exactly the three lines in the template, in that order, every episode. No other show links (no old Apple listing, no old feed slug, no "link in bio" — audio listeners have no bio).
9. **CTA.** Exactly one line, platform-specific (table above). Never the "LIKE, SUBSCRIBE & COMMENT" boilerplate, never "tap the bell", never an emoji CTA. The show does not publish on a fixed schedule, so never promise a day.
10. **Hashtags.** `#QualityValues` first, then 2–3 topical tags (guest's field, main topic, place where relevant: `#Fascia`, `#SaintLucia`, `#Baseball`). No more than 4 total. No generic tags (`#Podcast`, `#Podcasting`).
11. **Chapters.** Same full list on both platforms. Format `M:SS <short label>` or `H:MM:SS <short label>`. Labels are short noun phrases, not sentences. Include a "Where to find <First name>" chapter at the end. If the episode genuinely has no chapter data, write a short list from the recording (minimum 8 chapters) rather than shipping none.

## Link standards

- Full URLs with `https://`. No bare domains, no shortened links except `youtu.be` video links.
- Every link verified to resolve before the description goes live. Re-check guest links when backfilling an old episode — people change sites.
- Affiliate and sponsor links go **after** the show-links block, under a labelled line (`Affiliate:` / `Sponsor:`), never above the hook, never first. One sponsor block per episode, maximum. If the offer has expired, delete the block — don't leave a dead code in the catalog.
- Never link: the old show (`The JCS Show`, `the-jcs-show`, `pod/show/jacob1482`), a dead social handle, a "link in bio".

## Voice rules

- Jake's voice: dry, declarative, no hype, no exclamation marks, concrete over abstract. First person ("I sit down with…").
- No emoji anywhere in a description. No Markdown bold/italics. No "dive deep", "incredible", "amazing", "you won't believe".
- No third person ("Jacob Shields sits down with…"). No "In this episode of the Quality Value Podcast" — it is always "Quality Values".
- No "coming soon" for published episodes. No "link in bio" on audio. No engagement bait ("comment X to…").
- Typos to never repeat: "renown" (renowned), "it's" for "its", "spirutal", "Quality Value" (singular). Read the first two lines aloud before publishing — that is where the typos live.

## Maintenance process

**New episode (publish day):**
1. Draft the description from this template while editing the episode — not after.
2. Verify every link resolves. Verify the YouTube video ID in the RSS platform line.
3. Paste the canonical text into Spotify for Creators first, then into YouTube Studio, swapping only the two platform lines.
4. Read back both live descriptions and confirm they match except for those two lines. Check the chapter list rendered on both.
5. Log the episode in the title inventory (~/workspace/drafts/podcast-title-inventory/title-map-v2.md) with both URLs.

**Backfill (existing catalog):**
1. Work in era order, oldest first, in batches of 10. Priority: #49 YouTube (keywords only) and #51 RSS first, then the 8 promo-first openings, then the stale-identity batch, then the rest of #1–#65, then the #66–#90 top-ups. Full list: audit §"Update list".
2. For episodes where the YouTube description is already the better text (#86–#89, #51), use it as the canonical base and sync RSS to it. For #49, use the RSS text as the base and sync YouTube to it.
3. Chapters: copy the fuller set where one platform already has it; write from the recording only where neither has them.
4. After each batch, re-run the audit counts (RSS parse + YouTube sample) and confirm the numbers moved.

**Ongoing checks:**
- Quarterly: re-parse the RSS feed and re-score against this file's rubric; spot-check 5 YouTube descriptions against their RSS twins; re-verify the 3 show links and any affiliate/sponsor links still in the catalog.
- When a guest sends new links or a bio, update both platforms the same day.
- When a title changes, the description does not need to change unless it quotes the old title.

## What this system replaces
- The 2022–2024 no-system era (#1–#25): short paragraphs, links first, no chapters, no Find, no CTA.
- The 2025 boilerplate era (#26–#47, #62): "LIKE, SUBSCRIBE & COMMENT", bell language, emoji, affiliate-first openings.
- The platform-drift habit: YouTube and RSS edited separately, never synced. That ends with this file — one text, two platforms, two lines swapped.
