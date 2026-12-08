# Quality Values — Podcast Systems

The external source of truth for the Quality Values Podcast systems:
how the show is described, clipped, scheduled, followed up, and planned.
One repo, one place — if a system changes, it changes here.

Hosted by Jacob Shields. Show links:
[YouTube](https://www.youtube.com/@JacobConlanShields) ·
[Spotify](https://open.spotify.com/show/5xzOcAP2agwcVVAdu7vztc) ·
[Website](https://jacobconlanshields.com/pages/podcast/)

## What's in here

- `systems/` — the operating systems, one file each. The description
  system, the social-media clips playbook, the guest follow-up
  cadence, the guest email addresses system, the hashtag system,
  the transcript data extraction playbook, and the agent operating
  guide (`working-with-claude.md`).
  Read these first; follow them instead of re-deriving the workflow.
- `episodes/` — episode records. The canonical title inventory
  (`title-map-v2.md`, current as of the Dec 3, 2026 rename), the
  Nov 21, 2026 Spotify and YouTube inventory snapshots (pre-rename
  records, kept as history), the Tony Medrano episode descriptions,
  and the Dave Nisbet audio-replacement plan.
- `clips/` — clip schedules: batch 1 (Dec 7–27, 2026) and batch 2
  (Dec 29, 2026 – Jan 7, 2027), with captions, covers, and results.
- `research/` — audits and research reports: the episode-description
  audit and IG clips audit (both Dec 5, 2026), the Nov 13, 2026
  analytics review, the RSS host migration report, and the transcript
  knowledge-system research report.
- `plans/` — longer-term plans. The transcript system plan, the
  podcast legit plan, and the personal brand plan (which covers the
  show as one spoke of the wider brand).
- `guests/` — guest briefs: public bio, verified links, angles, and
  questions for each guest, written before the recording.

## Status notes

- The legit plan (`plans/podcast-legit-plan-2026-11-13.md`) is a
  **proposal, not yet approved** — it is here as a plan document,
  not a decided system.
- The personal brand plan has open decisions in it (the one-liner,
  the channel name, the Spincline line) — see the file.
- The Nov 21 inventory snapshots predate the Dec 3 title renames;
  `episodes/title-map-v2.md` is the current title record.

## Curation — this repo is public

Everything here was checked before it was included. Guest briefs are
**sanitized public versions**: private contact info, the Riverside
studio access link, quoted private messages, internal scheduling
notes, and internal tracking were removed; the public bio, links,
angles, and questions remain. A few briefs were left out entirely
because they were mostly booking logs or rested on a private pitch
rather than public material (Arthur William, Quinn St Juste,
Tony Dina) — they can be rebuilt from a public bio when one exists.

Also left out, by design: outreach logs, engagement databases,
follow-up send logs, pitch/reply/reminder/thank-you drafts, internal
goal notes, Peace Corps files, and episode transcripts. Those live
locally and stay private.

What remains that looks internal but is safe: numeric account and
page IDs in the playbook and clip schedules (identifiers, not
credentials — they are needed to run the commands), and Jake's own
public email where a sign-in step names it. No passwords, tokens,
or private addresses are in this repo. If you spot one, remove it
and say so in the commit message.

## Updating

Local sources of truth:

- Systems: `~/memory/*.md` (description system, clips playbook)
  and `~/workspace/drafts/guest-followup-cadence.md`.
- Episode records, clip schedules, audits: `~/workspace/drafts/`.
- Plans: `~/workspace/your_files/`.
- Research reports: `~/workspace/research_notes/`.

When a system `.md` changes locally, update the copy here in the
same change, then commit and push. Small, dated changes beat big
rewrites — keep the history readable.

```sh
git add -A
git commit -m "Short description of what changed"
git push
```

New systems get their own file under `systems/` (one file per
system) and a line in this README if they change the folder map.
