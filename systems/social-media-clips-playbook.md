# How to post social media clips — Quality Values Podcast

Playbook written Dec 3, 2026, from how it was actually done that day: the Tony Dina
announcement clip posted to IG + Facebook, and 6 more clips (3 Tony Dina, 3 Antonio
Stecco) scheduled across Instagram, Facebook, and YouTube for Dec 7–27, 2026.
Follow this file next time instead of re-deriving the workflow.

## 0. The accounts

- Instagram (podcast): **@quality_values**, account-id `17841454611341837`
- Facebook Page: **Quality Values**, page-id `1476061555592553`
- YouTube: channel **JacobConlanShields**, channel-id `UCyyZ6pP3ZeL_SwugDBTMNzw`
- Metricool: free plan, 20 posts/month; blogId `6741889`, userId `5187361`.
  One post can cover IG + TikTok and counts as 1 post, not 2.
- Post time used throughout: **5:00pm AST** (UTC-4). 5pm AST = 21:00 UTC.

## 1. Identify the clip

Jake uploads MP4s. They are usually vertical 1080x1920, sometimes square 1080x1080
(the Dec 3 announcement clip was square, 1:44).

- Check duration + resolution: `ffprobe <file>`.
- Identify content by sampling frames — there is **no whisper/transcription on the VM**,
  so read the burned-in captions from stills:
  `ffmpeg -ss <seconds> -i <file> -frames:v 1 <out.jpg>` then read the image.
  Sample several timestamps (3s, 20s, 40s, 50s) until the topic and hook are clear.
- md5-check that the files are distinct; none of the 6 Dec 3 clips duplicated the
  square clip posted that morning.
- Do not invent claims in captions or hooks: gloss only what the frames verify.
  (Dec 3 example: the inflammation clip's hook stayed at "what it actually is — and
  what it isn't" because the exact claim wasn't visible in the frames.)
- Save frame stills under `~/workspace/clip-id/` (naming: `<short-hash>-<seconds>s.jpg`).

## 2. Verify handles before using them

- `instagram-cli account-search --account-id 17841454611341837 --query <handle>`
  (every instagram-cli command needs `--account-id`).
- Dec 3 correction: Jake typed `@tonydina.coch` — the real handle is
  **@tonydina.coach** (verified: full name "Tony Dina", id 17841441585899982;
  the clip overlay also reads TONYDINA.COACH). Flag such corrections to Jake.
- Antonio's field page: **@fascial_manipulation_official** (id 17841402628481743).
  Antonio has no verified personal IG — never tag a guessed personal handle.

## 3. Captions

Pattern established Dec 2–3. Draft them, show Jake, get his tap before posting
or scheduling — he edits wording precisely.

- **Instagram:** hook line, short gloss, `Full conversation — QV #XX. Link in bio.`,
  then two hashtags: `#QualityValues` + one topical
  (`#DepthCoaching` for Tony Dina, `#Fascia` for Antonio Stecco).
- **Facebook:** identical except the YouTube link replaces "Link in bio":
  `Full conversation — QV #XX: https://youtu.be/<id>`. Facebook text max 1,024 chars.
- YouTube Shorts titles (set in Studio, drafts arrive with only auto-generated
  filename text and no description): `{Guest}: {Hook} | Quality Values #XX`.
  Description: `Clip from Quality Values #XX: {Guest} — {Episode title}. Full episode: <YouTube URL>`.
- Save caption files under `~/workspace/drafts/` (Dec 3: `clip-fb-0N-<guest>-<hook>.txt`
  for Facebook; the full plan with all captions at
  `~/workspace/drafts/clip-schedule-dec2026.md`).

## 4. Cover images

- Extract a still from the video as the cover: `ffmpeg -ss 3 -i <file> -frames:v 1 <cover.jpg>`.
- Pick a frame where the **guest is speaking**, not Jake listening. (Dec 3: the
  inflammation clip used the 20s frame, not 3s, because 3s showed Jake.)
- The IG CLI **requires** `--cover` for video posts. Metricool also takes a cover.

## 5. Instagram — post now (CLI)

`instagram-cli post-feed --account-id 17841454611341837 --file <mp4> --cover <jpg> --caption '<text>'`

- Publishes a reel immediately. An approval card pops; after it clears, read back
  with `post --id <media_fbid>` and confirm `visibility: public` + the URL before
  claiming it is live. (Dec 3: https://www.instagram.com/reel/DgfW-m1usl8/)
- The CLI has **no scheduling option and no collaborator flag**.

## 6. Instagram — schedule (Metricool, browser task)

- Sign in via the Google button (jacobconlanshields@gmail.com) — no password needed.
- **Check the monthly cap first** (free plan, 20/mo). Dec 3 it was 0/20 before the 6.
- Schedule at 5:00pm AST. Confirm the scheduler's timezone is AST (UTC-4);
  convert if it shows another timezone.
- The planner offers a **collaborator field** — fill it, but note: Metricool only
  *records* the collaborator. The actual invite goes out after the post publishes
  (see section 9). Do not assume the invite is sent.
- **TikTok:** add TikTok as a second network on the same scheduled post — same
  date/time, caption, video, cover. Verify TikTok is connected in Metricool first;
  if it isn't, stop and report that. Do not change anything on the Instagram side
  (including the collaborator) when adding TikTok. (Added to the workflow Dec 3
  at Jake's request; verified done the same day — TikTok account "quality_values"
  is connected, all 6 posts show IG + TikTok, no duplicates.)
- `"Error saving post"` (IndexedDB "database connection is closing") can appear
  after scheduling — it is client-side; the post **is** saved server-side.
  **Do not retry blindly**: a retry created a duplicate Dec 7 post, which had to be
  found in List view and deleted. Verify in List view that each date appears
  exactly once.
- Metricool shows no numeric post ID or per-post URL — identify posts by
  date/time + caption in the List view:
  `https://app.metricool.com/planner/history?blogId=6741889&userId=5187361`.
- Direct CLI posts (section 5) do **not** count against the Metricool cap.

## 7. Facebook Page — post now and schedule (CLI)

Page-id `1476061555592553`.

- Post now: `facebook-cli pages posts create --page-id <id> --text '<text>' --privacy PUBLIC --file <mp4>`
  A single MP4 publishes as a Reel. Only `state: "published"` confirms it; show the
  returned `post_url`. (Dec 3: https://facebook.com/reel/2366910957462628/)
- Schedule: add `--scheduled-publish-time <unix seconds>` — window is **10 minutes
  to 29 days** ahead. 5pm AST = 21:00 UTC; compute with
  `date -u -d "YYYY-MM-DD 21:00 UTC" +%s`.
  The response returns `state: "scheduled"`, `scheduled_post_id`, `scheduled_for`,
  and `media_captions_verified: true` — check all of them.
- **Approval cards:** every post needs one tap. Most clear in seconds, but one
  Dec 3 card took ~32 minutes and the command timed out at 900s — that create
  never ran, so retrying it was safe (no duplicate). If a command times out,
  check whether the post was actually scheduled before retrying.
- Scheduling 6 posts: run them sequentially from a script
  (`~/workspace/schedule-fb-clips.py`, log at `~/workspace/schedule-fb-clips.log`),
  one CLI call per post, logging each result; continue past failures.
- **Avoid doubling up on the Page:** the FB repost series runs every **even** day
  at 5pm AST (Nov 16, 2026 – Jan 11, 2027). Schedule new clips on **odd** days.

## 8. YouTube — schedule the drafts (Studio, browser task)

- The clips arrive in YouTube Studio as **drafts** (Riverside exports). The browser
  task opens Studio > Content > Drafts and schedules each one.
- Match drafts by **duration + thumbnail speaker**. Two drafts can share a
  duration (Dec 3: two at 1:08) — tell them apart by the speaker:
  Tony Dina = gray hair, dark-rimmed glasses, blue bookshelves;
  Antonio Stecco = earbuds, plain wall.
- Durations in Studio may round **up 1 second** vs ffprobe (39s file showed 0:40,
  66s showed 1:07). Match by topic/speaker/elimination when that happens.
- Draft titles are auto-generated filename text and descriptions are blank — set
  the title and description per section 3, keep existing titles if a draft
  already has a real one.
- Studio timezone was `"(GMT-0400) Local Time"` = AST; confirm, convert if different.
- Schedule at 5:00pm AST. Each shows a "Video scheduled" confirmation; verify in
  Content > Shorts that all show as Scheduled.
- **Related video (Jake's rule, Dec 3, 2026): set the full episode as the related
  video for every Short.** The related video is always the full episode the clip
  came from. Dec 2026 batch: Tony clips → QV #88, https://youtu.be/etE7rvvQlMc;
  Antonio clips → QV #86, https://youtu.be/h5VU32igQCo. Set it in the Short's
  editor (Related video field) before scheduling.
- **Playlist (Jake's rule, Dec 3, 2026): add every podcast clip to the
  "Quality Values Podcast Clips" playlist.** Add it in the Short's editor when
  scheduling. If the playlist does not exist yet in Studio, create it with that
  exact name first, then add the clip.
- Leave unrelated drafts untouched (Dec 3: Antonio intro highlights 1:58 and Quinn
  intro highlights 1:14 were left as drafts).

## 9. Collaborator invites — after each post publishes

- The IG CLI cannot send them and Metricool only records them. Add them in the
  browser on instagram.com **after the reel is live**: open the reel > three-dot
  menu > Manage post > Edit > Add collaborators > search the exact handle >
  Done > save. The reel then shows "<handle> was invited to be a collaborator
  but hasn't accepted yet" until they accept.
- Proven Dec 2: @fascial_manipulation_official on the Antonio fascia reel;
  @quinnstar98 and @game_changers758 on the Quinn reel. (The Antonio and
  game_changers758 invites were still pending acceptance Dec 3.)
- **Standing gap:** after scheduling, a follow-up is needed on each publish date
  to add the invite. For the Dec 2026 batch the dates are Dec 7, 11, 15, 19, 23, 27
  (Tony clips → @tonydina.coach; Antonio clips → @fascial_manipulation_official).

## 10. Schedule pattern used Dec 3, 2026

Every 3–4 days at 5pm AST, alternating guests, strongest hooks first, on odd
days (no FB repost collision): Dec 7 (Tony, golden shadow), Dec 11 (Antonio,
proprioception), Dec 15 (Tony, gift), Dec 19 (Antonio, inflammation),
Dec 23 (Tony, attention), Dec 27 (Antonio, pioneer). Full plan:
`~/workspace/drafts/clip-schedule-dec2026.md`.

## 11. Verification discipline (applies to every send/post)

- After any send or post, verify in the thread / in Sent / read the post back
  **before** claiming it landed. A returned message_id or a run command is not
  delivery — check for a bounce or block notice (IG shows a reachability message
  when delivery is refused).
- Booking links sent in DMs render in-thread as MESSAGE_INLINE_SHARE — normal,
  not a failure.
- For Gmail replies: always reply to the **guest's** message, never to Jake's own
  sent copy, and verify the To header on the sent message.
- Approval cards expire (~30 min). If one expires, say so plainly and retry fast.
  Never retry a send Jake declined on a card without his explicit ask.
- If a card waits a long time, re-read the thread immediately before the send
  goes out — Jake may have replied himself in the meantime (Dec 3: the daily
  follow-up run duplicated the Christian Johnson booking link because its thread
  check was 3 hours stale and its card sat ~58 min).
