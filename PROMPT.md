# Net Planner — build prompt

Build me a live-synced cricket net session timer web app called "Net Planner", deployed on Vercel, in my existing Vercel project `net-planner` (currently at net-planner-roan.vercel.app). The current version has bugs (e.g. the password gate didn't advance on correct password), so rebuild it cleanly and test every flow end to end before telling me it's done.

## The session (Sunday Dec 20, 2026, 5:00–8:00 PM, two lanes)
- 11 girls, batting order: Jiya, Shreya P, Anika S, Anika V, Myesha, Ira, Nithya, Anaya, Arohi, Nivvi, Himali
- Net A = bowlers, Net B = bowling machine. Conveyor format: each girl does 10 min in Net A, then 10 min in Net B. Ira bats only, does not bowl.
- Timeline: 5:00–5:15 warm-up; twelve 10-minute batting slots from 5:15 with 1-minute changeovers; break 6:20–6:30; last slot ends 7:35; cool-down 7:35–7:50; buffer to 8:00. First slot Net B is empty; last slot Net A is empty.

## UI — keep it minimal, no instructional text
- Surfriders colour theme: deep navy #0A2A40, teal #00606E, aqua #008C96, burnt orange #D0622A, cream #F3EAD6, gold #EEBA40
- Main screen shows only: big countdown, three large cards — "NET A — BOWLERS" (current batter), "NET B — MACHINE" (current batter), "NEXT — PAD UP" (next batter) — one-line status, and essential buttons. Run sheet collapsed behind a toggle.
- Next card wording must be unambiguous: "Go pad up in X minutes" counting down to the pad-up moment, then "Pad up now — 3 minutes to changeover", then "Pad up now — 1 minute to changeover". Next card turns gold at the 3-minute alert.
- Alerts at 3 min before slot end, 1 min before, and at changeover: beeps + vibration (where supported) + screen flash + optional spoken announcement. Note iOS Safari has no vibrate API, so beeps/flash are essential there. Keep screen awake while running (Wake Lock).

## Live sync (the important part)
- I am the host. My host link has controls: Start, Pause, Resume, Skip, Back, Reset, Sync-to-clock. Every action writes session state to a backend; all viewer phones update within ~1 second and show identical countdown and cards.
- Viewer link is view-only (no controls), with an "Enable sound" button.
- Viewer link is password-protected server-side, password `1234`: page prompts once, remembers it, wrong/no password gets no session data at all. Host access is a separate secret key in the host link, required server-side for any state change.
- Demo mode `?demo=1`: opens already running mid-session (slot 2: Shreya P in Net A, Jiya in Net B, Anika S next) at 60× speed (1 second = 1 minute), clearly badged "DEMO", behind the same password, never touches shared state. This is what I send parents to preview.

## Editable schedules
- I must be able to change the batting order at runtime from the host view: drag/reorder girls, add or remove a girl, swap two girls — and viewers see the updated order and cards immediately. Reordering mid-session must not break the running countdown or girls who already batted.
- I must be able to create and save multiple schedules ahead of time for different dates (e.g. "Dec 20 — 11 girls", "Dec 27 — 14 girls"), each with its own date, start/end time, lane count, format (warm-up, slot length, changeover, break, cool-down) and batting order. Schedules persist on the backend, not just my phone.
- On the day, I pick which saved schedule to run; viewers automatically see the active one. Creating/editing schedules is host-only; viewers never see edit controls.
- Defaults when creating a schedule: 15-min warm-up, 15-min cool-down, 10-min slots, 1-min changeovers, a break in the middle, ample buffer at the end.

## Engineering requirements
- Countdowns derived from server timestamps, not ticking writes. Handle phone clock skew.
- Free tier only. State storage can be Vercel Blob/KV/Upstash — your choice, justify it.
- Test before delivering: correct password advances past the gate, wrong password rejected, host action appears on a second device/browser within ~2s, pause/resume/skip/reset all sync, runtime reorder syncs, creating a second schedule for another date works, demo runs through pad-up → 1-min → changeover, refresh mid-session recovers correct state. Leave the session reset to idle when done.
- Give me: viewer link, demo link, host link, and a one-paragraph explanation of how sync works.

## App feel
- It should feel like a full-blown phone app delivered over HTML: installable PWA (manifest, icon, standalone display, theme colour), app-like full-screen layout, smooth transitions, no browser-page look. Parents should be able to add it to their home screen and open it like an app.
- No ugly utility controls on the home page: no "Test buzz", no sound-test buttons, no toggles cluttering the main screen. Sound/vibration/voice settings live behind a small settings icon. The home screen is only: countdown, Net A / Net B / Next cards, status line, and the essential session buttons (host) or nothing extra (viewer).
