# Podcast RSS Host Migration — Quality Values (from Spotify for Creators / Anchor)

**Show as given:** ~89 video episodes since Aug 2022, hosted on Spotify for Creators, RSS `anchor.fm/s/b0039390/podcast/rss`, distributed to Apple Podcasts and Spotify, video also manually uploaded to YouTube.
**Research date:** 3 December 2026. Prices are late-2026 (Nov–Dec 2026) and should be re-checked on the vendor pricing page before paying — Transistor in particular changed its limits between Oct and Dec 2026 (see §b).

## Summary

- **YouTube cannot be the show's RSS host.** YouTube only *ingests* an RSS feed (audio-first shows) and turns it into static-image videos on YouTube / YouTube Music. It publishes no RSS feed that Apple Podcasts or Spotify can subscribe to, and it explicitly will not distribute to other platforms.
- **Recommendation: Transistor, Starter plan — $19/month billed monthly ($190/year, 17% off annual).** It is the only one of the four that includes true one-upload video to Apple Podcasts (HLS 1080p), Spotify *and* YouTube on its cheapest plan, with unlimited audio storage, 200 GB of video storage, 40,000 downloads/month, CSV analytics export and an API, and no upload-hour meter. The main trade-offs vs the others: it is **not IAB-certified** (it follows IAB guidelines but does not pay for certification), and its RSS feed cannot use a custom domain (`feeds.transistor.fm` only).
- **The video trap is the biggest migration risk, for every host:** Spotify states videos uploaded in Spotify for Creators "aren't retained when you move to another host" — after the redirect episodes are audio-only on Spotify until video is re-uploaded. RSS import copies *audio only*; the ~89 video files must be re-attached one by one from the creator's own masters (Spotify has no bulk export — download episodes one at a time). Budget that work before redirecting, starting with the newest episodes.
- **If the creator's total video files exceed 200 GB, Transistor Starter will not fit** and the cost becomes Professional at $49/month (500 GB). Check actual file sizes first (see §b, "storage maths").

## Findings

### (a) Can YouTube host/provide an RSS feed that Apple Podcasts and Spotify can use?

**No. YouTube only ingests RSS; it does not emit one.**

- YouTube's own help, "Deliver podcasts using an RSS feed" (https://support.google.com/youtube/answer/13525207): "If you're an audio-first podcast creator that distributes your podcast using an RSS feed, you can upload your RSS feed to YouTube." YouTube "will create videos for each podcast episode… use your podcast's show art to create a static image video and upload it to your channel." And: "YouTube will not: Distribute your podcast to other platforms. Your podcast will only be available on YouTube and YouTube Music."
- Publish/disconnect help (https://support.google.com/youtube/answer/13973017): YouTube Studio → Create → New podcast → Submit RSS feed → verify by a code emailed to the address on the RSS feed → choose all existing episodes / episodes since a date / only future episodes. Episodes upload as private first; new episodes then auto-upload and eligible subscribers are notified.
- Exact limits, from the same YouTube pages:
  - **Audio-first only, static image:** the "video" YouTube creates is show art, not the creator's real video. A show that already has real video on YouTube must *not* use RSS ingestion for those episodes or it will create duplicate static-image versions.
  - **One-way:** no push back out to Apple/Spotify; no RSS URL is published for other apps to consume.
  - **No back-catalog notifications; no auto-updates:** YouTube will not notify subscribers when back-catalogue episodes are added via RSS, will not automatically update show-detail changes made in the RSS feed, and will not automatically update audio files re-uploaded to the feed (re-upload must be done in YouTube Studio, creating a new listing).
  - **No ads in RSS-ingested content** (YouTube Terms of Service); branded/host-read content must be declared.
  - **Geography:** RSS feed delivery is only available in listed countries/regions (https://support.google.com/youtubemusic/answer/14106258).
  - **Titles/descriptions:** no invalid characters / HTML (`<`, `>`).
- **Consequence for this show:** YouTube remains a *destination* (keep manually uploading real video, or let the new host auto-post video to YouTube — see Transistor/Buzzsprout below). It cannot replace Spotify for Creators as the RSS host, and it gives no cross-platform listener data — YouTube Studio analytics are YouTube-only.

### (b) Host comparison: Transistor vs Buzzsprout vs Captivate vs Libsyn

Prices verified 3 Dec 2026 on official pricing pages where the fetch rendered (Transistor, Buzzsprout, Captivate) and on Nov 2026 secondary checks of Libsyn's page (its official page fetch truncated the price table). All prices USD.

|  | **Transistor** | **Buzzsprout** | **Captivate** | **Libsyn** |
|---|---|---|---|---|
| **Cheapest plan that fits this show** | **Starter $19/mo monthly; $190/yr ($15.83/mo equiv.)** | **Audio + Video $30/mo monthly; $25/mo billed annually ($300/yr)** | **Personal $19/mo monthly; $17/mo billed annually ($204/yr) + $12/mo Apple-video add-on = $31/mo monthly / $29/mo annual** | **Advanced $25/mo (monthly billing only, no annual discount)** |
| **What that plan is metered by** | Monthly audio downloads: 40,000; video storage 200 GB total | Upload hours: 72 hrs/yr (6/mo); no download cap; unlimited episodes | Monthly downloads: 30,000; unlimited uploads/storage | New audio uploads: 540 MB/mo (~10 hrs at 128 kbps); video 100 GB/mo separate; no download cap |
| **Next tier** | Professional $49/mo ($490/yr): 200,000 downloads, 500 GB video | Multi-Podcast Audio+Video $60/mo monthly / $50 annual (15 hrs/mo, up to 5 shows) | Professional $49/mo monthly / $44 annual: 150,000 downloads | Max $150/mo: 3,000 MB (~55 hrs) audio; same video terms |
| **Free trial** | 14 days | Free plan: 2 hrs/mo, episodes deleted after 90 days, no video | 30 days, no free plan | 30 days free on every plan |
| **Video podcast** | **Included on every plan, incl. Starter.** One upload → Apple Podcasts (HLS 1080p, Transistor is an approved Apple partner), Spotify, YouTube, plus HLS in RSS (Pocket Casts, Amazon Music, iHeart etc.); audio version auto-made. File up to 30 GB. | **Audio + Video plan only.** 1080p, one upload → Apple, Spotify, YouTube. File under 60 GB. Spotify lists Buzzsprout as a supported video-distribution partner. | **Apple only, as $12/mo/show add-on** (720p; 1080p on request; incl. 1,000 HLS downloads/mo, extra bandwidth billed). **Spotify: upload video yourself in Spotify for Creators. YouTube: RSS import only (static-artwork video) — upload real video yourself.** | **Included on all plans; Spotify video from Advanced ($25).** YouTube distribution on all plans. **Apple HLS: "Coming Soon"** on Libsyn plans page (Dec 2026) — not live for self-serve plans. Video uploads up to 100 GB/mo (~50 hrs). |
| **Analytics — what you get** | Downloads by episode/day, apps, devices/OS, countries + states/provinces (US/CA/AU), episode comparison (first 30 days), averages at 7/30/60/90 days, estimated subscribers, video plays by app. | Downloads by day/week/custom range, apps/devices, locations to country + city, episode comparison, video performance. Download = ≥60 sec delivered. | Downloads, unique-listener estimate (IP + user agent), locations (city/country/province), apps/devices/listening tools, episode comparison, link + network analytics, web-player analytics, all-time downloads. | Basic ($12): per-episode, daily, all-time downloads only. **Advanced ($25): + geography, destinations (apps), devices/user agents, stats export.** |
| **IAB certification** | **No — follows IAB guidelines, does not pay for annual certification** (transistor.fm/features/podcast-analytics-software). Weakest for sponsor-grade proof. | **Yes — IAB Tech Lab certified, Podcast Measurement Guidelines v2.2** (buzzsprout.com/features/podcast-statistics). | **Yes — IAB certified; v2.3 certification announced 2 Nov 2026** (captivate.fm/features; podigee.com/blog/podigee-vs-captivate, 26 Nov 2026). | **Yes — "IAB Verified Stats", IAB Tech Lab v2.2 report published** (libsyn.com/plans; podigee.com/blog/podigee-vs-libsyn, 26 Nov 2026). |
| **Data export / API** | **CSV export from most Analytics sections** (any date range incl. All Time / custom) **+ API + MCP access on all plans** (support.transistor.fm, updated 21/11/2026). | CSV export of stats any time; can import per-episode download totals when moving in; public API (cumulative totals only — no daily/geo/retention endpoints, per community reports). | **CSV export at show and episode level; Legacy Analytics Importer** — upload old host's CSV so historical downloads appear in Captivate (unique among the four). API available. | Report downloads from Advanced: Total / By Episodes / By Country / By Destination / By User Agent, as **CSV, XLSB or PDF**, incl. All Time (five.libsynsupport.com). |
| **Retention / listening duration** | **None of the four hosts gives true retention.** All are download (file-delivery) analytics. Retention, completion, followers and demographics live only in Apple Podcasts Connect, Spotify for Creators and YouTube Studio. Buzzsprout says this explicitly (buzzsprout.com/features/podcast-statistics, FAQ 8). | Same. | Same (Captivate's "unique listeners" is an IP-based estimate, not retention). | Same. |
| **RSS control / custom domain** | **RSS feed: no custom domain** — always `feeds.transistor.fm` (support.transistor.fm, updated 02/11/2026). **Website: custom domain yes, included.** **301 redirect out: yes, free/permanent, stays after cancellation** (Settings → RSS Feed → Permanent Redirect). | RSS feed on `feeds.buzzsprout.com` — no custom-domain RSS. Website custom domain yes via CNAME on paid plans. 301 out: Settings → Podcast Settings → Redirect (downgrades to free plan at cycle end; keep account ≥3 weeks). | RSS feed on Captivate domain — no custom-domain RSS. Website (Captivate Sites) custom domain yes, included on all plans. 301 out: "Moving" option in cancellation flow. | RSS feed on Libsyn domain — no custom-domain RSS. Custom website domain yes. 301 out via dashboard/support request. |
| **Import / migration from Spotify for Creators (Anchor)** | Add Podcast → Import an Existing Podcast → paste `anchor.fm` RSS or search Apple → validation → **verification email to the `itunes:email` address in the feed** (Spotify doesn't always put your email in the feed — add it first) → imports details, artwork, episodes, audio, show notes (support.transistor.fm, updated 23/11/2026). | Sign up → "I Already Have a Podcast" → search show (copies a few episodes to preview) → upgrade → **"Copy your remaining episodes" imports all episodes without counting against monthly upload allowance** (buzzsprout.com/help/6-migration). Keep old host ≥2 weeks. | Add New Podcast → Switch Your Podcast to Captivate → paste RSS / search show. Imports episodes/audio/metadata; **transcripts and chapters are NOT imported** (not in public RSS); disable dynamic ads before import. **Legacy Analytics Importer** for old stats. | **Self-serve:** Settings → Feed & Sync Import → One Time Import → paste Anchor RSS. **Or support-assisted:** email support@libsyn.com with slug + RSS (help.libsynsupport.com). Redirect in Spotify; allow ~1 week for redirect, 3–4 weeks for all directories. |
| **Storage / download limits for ~90 hour-long video episodes** | **Audio: unlimited storage, no episode cap. Video: 200 GB total on Starter** (500 GB Pro, 1 TB Business). File ≤30 GB. **No monthly upload-hour cap** — the back-catalog video re-upload is limited only by total GB. See storage maths below. Downloads: 40,000/mo on Starter; no auto shut-off if exceeded (Transistor contacts you to upgrade). | **No total storage cap stated; meter is 72 upload hrs/yr.** Imported audio doesn't count, but **manually re-uploading ~89 hrs of video would exceed 72 hrs/yr** and incur overage billing ($4/hr monthly plan, $2/hr annual, per Podcasthostlab Nov 2026). Going forward, a weekly 1-hr show = ~52 hrs/yr, which fits — but only just, with no headroom for re-uploads/back-catalog work in the same year. No download cap. | **Unlimited uploads/storage on all plans; 30,000 downloads/mo on Personal.** No storage problem for 90 videos. But Apple-video bandwidth: only 1,000 HLS downloads/mo included in the $12 add-on; extra billed by usage. | **Audio meter is the constraint:** Advanced allows 540 MB/mo (~10 hrs) of *new audio* uploads; a weekly 1-hr show (~4–5 hrs/mo) fits. **Video is separate: 100 GB/mo (~50 hrs)** — re-uploading 90 hrs of video would take ~2 months at that cap (or need support help / a staged import). Archived episodes stay online and stop counting after the month flips. No download cap. |

**Storage maths for Transistor Starter (estimate — not a vendor figure, check real files):** a 1-hour 1080p H.264 export is typically ~1–2.5 GB depending on bitrate. At ~1.5 GB/hr × 89 episodes ≈ 135 GB — fits in 200 GB. At ~2.5 GB/hr × 89 ≈ 220 GB — does **not** fit Starter and needs Professional ($49/mo, 500 GB). Transistor's own video guide says "Past videos count toward your video storage. To keep files small, see What video export settings should I use?" — so measure the actual masters before choosing a tier; re-encoding to a lower-bitrate 1080p export is the lever if close to the cap.

**Pricing discrepancy to note (Transistor):** secondary sources checked Oct–early Nov 2026 quote Starter 20,000 downloads / 50 private subscribers and video only on Professional ($49). Transistor's own pricing page as crawled **3 Dec 2026** shows **40,000 / 200 private subscribers and video on every plan**. The limits were evidently raised in late Nov 2026. This report uses the 3 Dec official page; re-check https://transistor.fm/pricing/ at purchase. Captivate's official page likewise defaults to the yearly view ($17/$44/$90); monthly prices are $19/$49/$99. Buzzsprout's official page defaults to annual ($15/$25/$30); monthly is $18/$30/$36.

**"Own/control the RSS feed" — honest answer:** none of the four lets the *RSS feed URL itself* live on the creator's own domain. What the creator actually buys is (i) a host-controlled feed URL, (ii) a guaranteed permanent 301 redirect out, and (iii) (Transistor/Captivate/Buzzsprout/Libsyn) a custom-domain *website*. True feed-URL ownership would require self-hosting the feed on the creator's own domain (e.g. a feed proxy) — out of scope for these four, and not needed if the 301 is kept live. Register the show's own domain for the website/links regardless, and never publish the `anchor.fm` URL as the canonical link again.

### (c) Exact migration steps from Spotify for Creators to a dedicated host

Order matters: **import → verify → add video → redirect → update directories → wait → only then consider closing Spotify.** Do not publish anything new on the new host until the redirect is live, and do not delete the Spotify account first.

**0. Before you start (backup)**
1. In Spotify for Creators, export/download Spotify analytics (Overview tab → export each section as CSV — Spotify's own help says each section can be exported as CSV). Note: host-side download history does **not** transfer automatically (except Captivate's Legacy Analytics Importer, which takes an old-host CSV, and Buzzsprout, which can import per-episode download totals). Export now or lose the history.
2. Download your video masters locally. Spotify for Creators has **no bulk export**; episodes can be downloaded one at a time on the web (Episodes → ⋯ → Download episode). The RSS import will only bring the audio — the video files live only in Spotify and in your own files.
3. Make sure the RSS feed shows **your own email address** (`itunes:email`). Transistor's import guide warns Spotify "doesn't always add it to your feed" — follow Spotify's guide to add it, or the verification email will go nowhere. Check the feed is unlocked / RSS distribution is on (Settings → Availability → RSS distribution).
4. Note the current episode count (89), titles, GUIDs and publish dates; screenshot the Apple/Spotify listings.

**1. Import into the new host**
- Transistor: Add a Podcast → Import an Existing Podcast → search Apple Podcasts for the show, or "I'd rather enter my RSS feed directly" and paste `https://anchor.fm/s/b0039390/podcast/rss` → Next step: Validation → Send verification email and continue → click the link in the email → import runs; you are emailed when done (support.transistor.fm, updated 23/11/2026).
- Buzzsprout / Captivate / Libsyn: equivalent RSS-paste import (see table above).
- Verify: episode count = 89, titles/descriptions/artwork/publish dates correct, and — critically — **GUIDs unchanged**. Apple warns: "Make sure the original episode GUIDs are maintained and don't change. Altering the GUID may result in duplicate episodes being shown to listeners, misrepresentation of data in Analytics" (podcasters.apple.com/support/837). Use the host's feed import, never re-upload files by hand as new episodes. If a host cannot confirm GUID preservation, ask support before redirecting.

**2. Add the video back (before redirecting, newest first)**
- Transistor's guide is explicit and is the model for all hosts: "When you import your RSS feed, the episodes come in as audio only, so you'll need to add each video in Transistor… Import your podcast, but don't redirect your old feed yet… Add the videos to your episodes, starting with the most recent… Redirect your old feed once your videos are in place" (support.transistor.fm, updated 24/11/2026). Replace each episode's media file with its video; Transistor then sends it to YouTube, Spotify, Apple and the RSS feed without duplicating the Spotify/Apple listing.
- **YouTube duplicates:** if a video is already on YouTube manually, paste its YouTube URL into the episode's YouTube Video URL field *before* replacing the media file, so Transistor does not upload it again. Same logic applies on Buzzsprout (link/approve existing videos per platform).
- **Spotify video:** Spotify's official note: "Videos uploaded in Spotify for Creators aren't retained when you move to another host. After your redirect, your episodes will be audio-only on Spotify. You can re-upload any video files using this guide" (support.spotify.com, switching-away article). With Transistor, videos already on Spotify stay as they are when you turn on Spotify video, and are only replaced if you publish video for that episode; with Buzzsprout/Libsyn (Spotify video partners) the host sends video to Spotify directly; with Captivate you must re-upload each video manually in Spotify for Creators (episode ⋯ → Upload video) after the audio episode exists there via the feed. Re-uploading 89 videos to Spotify manually is a large job — prioritise recent/popular episodes and do the rest over time.

**3. Set the 301 redirect in Spotify for Creators (web only)**
1. In the new host, copy the new RSS feed URL (Transistor: Distribution tab → Your RSS Feed).
2. Log in at **creators.spotify.com on the web** (not the mobile app — redirect cannot be set there) → Settings → **Redirect your podcast** → paste the new RSS feed → Redirect.
3. If the show uses Spotify Subscriptions, disable them first in the Monetize tab (Spotify's instruction).
4. Spotify: "It can take up to 7 days for your redirect to complete." Do **not** delete the Spotify for Creators account until at least a week after redirecting (Spotify), and preferably keep the redirect live **at least 4 weeks** (Apple's guidance for the 301 + `<itunes:new-feed-url>` tag) — other hosts say 2–3 weeks minimum. The old `anchor.fm` feed must stay live for forwarding to work; deleting the account kills the redirect.

**4. Update Apple Podcasts Connect and Spotify (belt-and-braces)**
- **Apple:** in most cases the 301 redirect updates Apple automatically and no action is needed (podcasters.apple.com/support/3965). As a check/expedite: sign in to Apple Podcasts Connect → select the show → Edit next to the RSS feed URL → enter the new feed URL → Save. It usually updates within 24 hours (Captivate help). **Do not submit the show as a new podcast** — that creates a duplicate listing, splits reviews/ratings and is hard to undo (Transistor import guide).
- **Spotify:** the redirect should move Spotify too, but verify and update manually: in Spotify for Creators, claim the show if needed, then Settings → **Update** → paste the new RSS feed → confirm the hosting provider is the new host → Submit (support.transistor.fm, updated 08/11/2026). One host guide warns episode-level stats in Spotify for Creators may reset to 0 when the RSS URL is changed manually (show-level streams/listeners/followers are retained) — export Spotify stats before this step (lower-confidence, single secondary source: support.springcast.fm).
- **YouTube:** after the move, either keep manually uploading video, or connect the new host's YouTube distribution and link existing YouTube videos first (above). Do **not** connect the new RSS feed to YouTube Studio's RSS ingestion — it would create static-image duplicates of episodes that already exist as real video.

**5. What happens to existing subscribers and stats**
- **Subscribers/listings:** with a correct 301, existing subscribers in Apple Podcasts, Spotify, Overcast, Pocket Casts etc. follow automatically — no re-subscribe, no new listing, reviews/ratings stay on the existing listing. Apple states followers are "seamlessly migrated" and downloaded episodes / following status / play state remain intact.
- **Stats:** the new host starts counting from the move date. Historical download totals do **not** carry over automatically (Captivate's Legacy Analytics Importer and Buzzsprout's per-episode totals import are the exceptions). Spotify for Creators keeps showing Spotify-only plays/retention for the show (the account is free — Transistor explicitly advises keeping it), but its "Downloads" and "Plays & downloads" metrics exist only for Spotify-hosted shows, so that cross-platform number disappears from Spotify's dashboard after the move; the equivalent number now lives in the new host.
- **Publish a test:** after the redirect, publish one new episode on the new host only, and check it appears in Apple Podcasts, Spotify and the other apps (usually within 24 hours) before resuming the normal schedule.

**Risks / pitfalls**
- **Video loss on Spotify** (above) — the single biggest gotcha for a video show; plan the re-upload workload.
- **Redirect set too early / before import is verified** — subscribers get a feed with missing/wrong episodes. Verify count + GUIDs first.
- **Deleting/closing the Spotify account too soon** — kills the redirect; Spotify says contact support if this has already happened.
- **Re-submitting to Apple/Spotify as a new show** — duplicate listings.
- **GUID changes** — duplicate episodes in listeners' apps and corrupted analytics (Apple warning above).
- **Feed email / verification missed** — import stalls because the verification email goes to a hidden/Anchor address; reveal/add your own email in the feed first.
- **YouTube RSS ingestion duplicates** — connecting the new feed to YouTube Studio RSS import creates static-image copies alongside the real manual uploads.
- **Upload-hour / storage surprises on re-upload** — Buzzsprout 72 hrs/yr and Libsyn 100 GB video/mo caps bite when re-uploading 89 videos; Transistor's 200 GB total cap bites if files are large (see §b).
- **Transcripts/chapters don't migrate** (Captivate guide) — they aren't in the public RSS feed; re-add them in the new host.
- **Scheduled/draft episodes don't migrate** — publish or re-create them in the new host.
- **Spotify episode-level stats reset** on manual RSS change (reported, see step 4) — export first.

### (d) Recommendation

**Single best host for this show: Transistor, Starter plan.**

**Cost:** **$19/month billed monthly, or $190/year ($15.83/month equivalent) on annual billing** (17% saving; a Black Friday 20%-off-first-year annual offer was running 19 Nov–4 Dec 2026 per Podcasthostlab — check whether it is still live). If total video storage exceeds 200 GB, the cost is **Professional at $49/month ($490/year)** — measure first.

**Why Transistor wins for *this* show:**
1. **Video is the deciding factor, and it is included on the cheapest plan.** One video upload goes to Apple Podcasts (HLS 1080p), Spotify, YouTube and HLS in RSS, with an audio version auto-generated for audio-only apps. Buzzsprout matches this but costs $25/mo annual and meters upload hours; Captivate charges $12/mo extra for Apple video only and leaves Spotify/YouTube manual; Libsyn's Apple HLS is still "Coming Soon" and its audio meter is fiddly for an hour-long weekly show.
2. **No upload-hour meter.** A weekly hour-long show plus re-uploading 89 back-catalog videos is exactly the workload that breaks Buzzsprout's 72 hrs/yr and Libsyn's monthly caps. Transistor meters downloads (40,000/mo on Starter — ample for a show of this size unless proven otherwise) and total video GB, which is the right meter for this catalog.
3. **Analytics/data access is the step-change the creator asked for:** downloads across *all* apps (not just Spotify), geography to state/province, apps and devices, episode comparison and 7/30/60/90-day averages, video plays by app, **CSV export from most sections and a full API** on every plan. Spotify for Creators only ever showed Spotify plays plus (while hosted there) RSS downloads, with no cross-app breakdown.
4. **Clean exit:** free permanent 301 redirect out, custom-domain website included, unlimited shows/team members, 14-day trial to test the import before paying.

**What the creator gains vs Spotify for Creators (free):**
- Cross-platform download analytics (Apple, Overcast, Pocket Casts etc. — invisible in Spotify's dashboard), with CSV/API export instead of Spotify-only plays.
- A feed they control: their own show settings, `<itunes:new-feed-url>`/redirect handling, no dependence on Spotify's hosting decisions, and a portable 301 if they ever leave Transistor.
- One-upload video distribution to Apple/Spotify/YouTube instead of manual YouTube uploads + Spotify-only video.
- A built-in podcast website on their own domain, private-podcast options (200 subscribers on Starter), and API access.

**What they lose / must accept:**
- **$19/month** (was $0) and the loss of Spotify-hosted "Downloads / Plays & downloads" in Spotify's dashboard (replaced by Transistor's numbers).
- **No IAB certification** — if a sponsor later demands IAB-certified numbers, Buzzsprout ($25/mo annual) or Captivate ($29/mo annual incl. video add-on) would be the fallback; Transistor's numbers follow IAB guidelines but are uncertified.
- **No custom-domain RSS feed** (none of the four offers this) — control comes from the redirect, not the URL.
- **The video re-upload project** (~89 episodes, one by one) — unavoidable on any host, and the reason to start the trial/import now and redirect only once the newest videos are in place.

**Runner-up:** Buzzsprout Audio + Video at $25/mo billed annually — simplest interface, IAB 2.2-certified stats, and a Spotify video partner — if the creator values certification and simplicity over Transistor's storage/download model, and can live with the 72 hrs/yr upload cap (weekly hour-long show ≈ 52 hrs/yr, leaving little headroom). Captivate is the pick only if historical-analytics import and IAB v2.3 matter most and the creator accepts manual Spotify/YouTube video work.

## Could not verify
- **The show's actual download volume and video file sizes** — not in the mission materials and not public. Both decide Transistor Starter vs Professional (40,000 downloads/mo; 200 GB video). Measure the masters before paying.
- **Libsyn's exact current prices on its own page** — the official https://libsyn.com/plans/ fetch on 3 Dec 2026 truncated the price table; $8/$12/$25/$150 are from multiple Nov 2026 secondary checks of that page and should be re-confirmed live.
- **Whether the Anchor feed for this show currently exposes the creator's email / is unlocked** — depends on the account's Settings → Availability → RSS distribution; check before starting the import.
- **Spotify episode-level stats resetting on manual RSS update** — reported by one host guide (Springcast); not confirmed in Spotify's own docs.
- **Transistor's Black Friday 20%-off-first-year offer end date** — reported as 19 Nov–4 Dec 2026; may have expired by the time this is acted on.

## Sources
- YouTube help — Deliver podcasts using an RSS feed: https://support.google.com/youtube/answer/13525207
- YouTube help — Publish or disconnect episodes from an RSS feed: https://support.google.com/youtube/answer/13973017
- YouTube Music help — RSS feed delivery available locations: https://support.google.com/youtubemusic/answer/14106258
- Spotify support — Switching away from Spotify for Creators with a 301 redirect: https://support.spotify.com/us/creators/article/switching-away-from-spotify-for-creators-with-a-301-redirect/ (read via browser_open 2026-12-03)
- Spotify support — Understanding Overview analytics: https://support.spotify.com/bn-ms/creators/article/overview-analytics/
- Transistor pricing (official, crawled 2026-12-03): https://transistor.fm/pricing/
- Transistor — Podcast analytics software: https://transistor.fm/features/podcast-analytics-software
- Transistor support — What does each section of the Analytics tab show? (updated 21/11/2026): https://support.transistor.fm/en/article/what-does-each-section-of-the-analytics-tab-show-22cagb/
- Transistor support — Can I use a custom domain for my RSS feed? (updated 02/11/2026): https://support.transistor.fm/en/article/can-i-use-a-custom-domain-for-my-rss-feed-co7owl/
- Transistor support — How do I import my podcast from Spotify for Creators (Anchor)? (updated 23/11/2026): https://support.transistor.fm/en/article/importing-your-podcast-from-anchor-migration-instructions-x4h3hd/
- Transistor support — How do I add video to my existing podcast? (updated 24/11/2026): https://support.transistor.fm/en/article/ive-been-uploading-audio-only-podcasts-and-havent-been-uploading-to-youtube-and-i-want-to-upload-video-for-all-my-old-episodes-b6oz8s/
- Transistor support — How can I change my RSS feed on Spotify? (updated 08/11/2026): https://support.transistor.fm/en/article/how-can-i-change-my-rss-feed-on-spotify-1ttzvm4/
- Transistor support — How do I redirect my Spotify for Creators (Anchor) podcast feed? https://support.transistor.fm/en/article/how-to-forward-your-spotify-podcast-feed-301-redirect-1js4nx0/
- Transistor — Best podcast hosting platforms, prices checked Nov 2026: https://transistor.fm/best-podcast-hosting-platform/
- Buzzsprout pricing (official, crawled 2026-12-03): https://www.buzzsprout.com/pricing
- Buzzsprout — Podcast Statistics (IAB 2.2): https://www.buzzsprout.com/features/podcast-statistics
- Buzzsprout help — Moving your podcast to Buzzsprout: https://www.buzzsprout.com/help/6-migration
- Buzzsprout help — Transferring podcast from Buzzsprout (301 out): https://www.buzzsprout.com/help/9-transfer-away-from-buzzsprout
- Captivate pricing (official, crawled 2026-12-03): https://www.captivate.fm/pricing/
- Captivate features — IAB Certified Analytics, CSV export: https://www.captivate.fm/features
- Captivate help — Importing your podcast to Captivate, a complete guide: https://help.captivate.fm/en/article/importing-your-podcast-to-captivate-a-complete-guide-iwmsei/
- Captivate help — How to set up a 301 redirect (updated 30/04/2026): https://help.captivate.fm/en/article/how-to-set-up-a-301-redirect-1cdxude/
- Captivate help — How to manually update your RSS feed on Apple Podcasts and Spotify: https://help.captivate.fm/en/article/how-to-manually-update-your-rss-feed-on-apple-podcasts-and-spotify-eyf025/
- Captivate help — Analytics Data Dictionary (updated 27/10/2026): https://help.captivate.fm/en/article/captivate-analytics-data-dictionary-z8kcb5/
- Libsyn plans (official): https://libsyn.com/plans/
- Libsyn pricing, Nov 2026 checks: https://podcasthostlab.com/libsyn-pricing/ ; https://iconsofrealestate.com/blog/libsyn-vs-icons-podcast-hosting/
- Libsyn — How to Switch from Anchor to Libsyn: https://libsyn.com/how-to-switch-from-anchor-to-libsyn-podcast-hosting/
- Libsyn support — Migrate a Podcast from Anchor to Libsyn: https://help.libsynsupport.com/hc/en-us/articles/360041220091-Migrate-a-Podcast-from-Anchor-to-Libsyn
- Libsyn support — Download Stats Reports for Your Show: https://five.libsynsupport.com/hc/en-us/articles/6839052870299-Download-Stats-Reports
- Apple Podcasts for Creators — Change the RSS feed URL: https://podcasters.apple.com/support/837-change-the-rss-feed-url
- Apple Podcasts for Creators — Changing hosting providers: https://podcasters.apple.com/support/3965-how-to-change-hosting-providers
- Podigee comparisons, information as of 26 Nov 2026 (IAB versions, video add-ons): https://www.podigee.com/blog/podigee-vs-captivate/ ; https://www.podigee.com/blog/podigee-vs-libsyn/ ; https://www.podigee.com/blog/podigee-vs-buzzsprout/
- Podcast Host Lab — Transistor pricing, Nov 2026: https://podcasthostlab.com/transistor-pricing/
- Podcast Host Lab — How to Move Your Podcast Off Spotify for Creators (Nov 2026): https://podcasthostlab.com/how-to-move-off-spotify-for-podcasters/
- Podcast Host Lab — Which hosts support Apple Podcasts video (checked 30 Nov 2026): https://podcasthostlab.com/podcast-hosts-apple-podcasts-video/
- All Things Compared — Transistor facts, read 26 Nov–1 Dec 2026 (annual $190/$490/$990): https://www.allthingscompared.com/providers/transistor/
