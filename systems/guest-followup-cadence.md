# Guest follow-up cadence — research + rules (set up Nov 19, 2026)

> Public version of this file: the system and rules below are unchanged from the working copy. Per-person follow-up state, dated case notes, and private correspondence were removed — this file holds the system, not the state. That state lives in the Outreach Log.

## What the research says
- **Warm leads who already said yes but haven't booked:** meeting-scheduling sources converge on a fast first nudge — 24–48 hours after the link goes out, then 3–4 days later, then a closing note at 7–10 days, capped at 3–4 touches. The link just got buried; a short nudge floats it back up.
- **Cold invites with no reply at all:** podcast-specific sources converge on 2 follow-ups max — first at day 3–7, second (closing) at day 7–14, then stop and snooze 3–6 months. More than that costs goodwill.
- **Data points:** Podseeker's State of Podcast Pitching 2026 (6,546 pitches) — 22.6% of bookings came only after at least one follow-up; half of first replies arrive within 2 days, 90% within 28 days. Belkins' 16.5M-email study — one follow-up lifts replies up to 49%, but returns fall fast after the second and 4+ touches more than triples spam complaints. Backlinko (12M emails) — a single follow-up lifts replies 65.8%. Waiting 3 days before the first follow-up produces ~31% more replies than shorter gaps; next-day follow-ups reduce replies ~11%.

## The cadence Jake uses
Two tracks, counted from the last outbound touch (invite sent, link sent, or last nudge):

| Track | Nudge 1 | Nudge 2 | Nudge 3 (closing) | After that |
|---|---|---|---|---|
| Said yes, link sent, no booking | Day 3 | Day 10 | Day 21 | Dormant — revisit in 3 months only with a new reason |
| Invite sent, no reply | Day 7 | Day 14 (closing) | — | Dormant — snooze 3–6 months |

- Never more than one nudge per person per day; if several steps are overdue, send only the next one in sequence.
- Max 3 nudges per day across everyone, warm (said-yes) group first.
- Nudges go in the same thread (IG DM from the account that sent the original; Gmail reply in-thread for email contacts). Short, in Jake's voice, no hype. Yes-group nudges re-share the booking link; no-reply nudges do not include the link (link stays held until they say yes).

## Stop rules — never nudge if:
- They said they'd get back at a later date — use that date instead; nudge only after it passes, plus 3 days.
- Anything in the conversation implies they need longer (travel, busy season, a named future window). Example: Cal Dietz named the week of Dec 14 — no nudge until that week has passed without a booking.
- An active timing negotiation is open (e.g. Chris Korfist — Jake replied himself Nov 17; flag to Jake rather than nudging).
- They booked, recorded, declined, or replied since the last check.
- They've already had the max nudges for their track.
- The last touch is newer than the cadence gap.

## Mechanics
- Daily cron `guest-followup-daily`, ~7:11am AST. Each run re-verifies the thread/email at send time before sending (scheduled_guest_send_guard). **AUTO-SEND from Nov 22, 2026 (Jake's typed direction): nudges go out automatically with no approval card, ONLY if the send-time thread check finds nothing signifying a different follow-up schedule (any reply, named later date/window, travel/holiday, open negotiation, booking, decline — when in doubt, skip and flag to Jake). The lasting send permission for the task is granted by Jake on the approval card or in Settings — it cannot be flipped from chat; until it takes effect, a send that still asks for a card follows the old rule (if it expires untapped, do NOT retry that day — the person stays due for tomorrow).**
- After each sent nudge, record it in the Outreach Log Notes column ("Nudge 1 sent Nov 22") so the count survives across runs.
- Daily report to the main chat: who was nudged (exact text), who is due tomorrow, who is under a stop rule and why, any new replies/bookings found. Silent if nothing was due and nothing new.

## Status
- **Confirmed live by Jake, Nov 20, 2026** (typed confirmation), including the cold-invite track.
- Metrics are tracked in the Follow-up Metrics tab of the JCS Goals Tracking sheet: one row per nudge sent, outcomes updated as observed (sent / replied / booked / no response, with reply and book rates per track and nudge number).
- **Lesson (Nov 20, 2026):** a nudge was once sent by replying to Jake's own sent message, so Gmail addressed it to Jake himself and the guest never saw it. Always reply to the guest's message, never to Jake's own sent copy — verify the To header before claiming delivery.
- Custom holds (a named later date for one guest only, e.g. a 3-week hold instead of the normal day 3 / 10 / 21 cadence) are recorded in the Outreach Log Notes for that guest — this file holds the system, not the state.
