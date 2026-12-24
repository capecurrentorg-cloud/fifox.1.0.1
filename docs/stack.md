# FIFOX stack map

Decided Dec 23, 2026. Rule: every program is adopt, park, or skip, with the
trigger that earns it. No stack sprawl. Repository finalizes first; installs
follow in sequence, one repeatable belt at a time.

## Hard incorporate (Winner's call, Dec 23, 2026)

These are in the future build, in this order, each when its trigger hits:

1. **n8n** — conveyor belt. Belt 1 (lead capture, alert, Ollama reply draft,
   48-hour follow-up) is built in `workflows/`. Install on Mother Hen after
   the repository push verifies. See `docs/n8n-conveyor.md`.
2. **Tailscale** — private tunnel phone ↔ Mother Hen. Reach n8n and Ollama
   from anywhere; nothing exposed to the internet, no port-forwarding.
   Install with n8n.
3. **Umami** — self-hosted website analytics. Proof, in numbers, that a
   client's site and specials bring traffic. Trigger: first site live.
4. **Whisper** — local transcription. Cape Current captions, call notes,
   voice intake. Runs on Mother Hen; no per-minute fees. Trigger: first
   caption/content belt.
5. **Bitwarden** — password vault for client account credentials.
   Trigger: first client hands us logins. Until then credentials live only
   in n8n's encrypted vault and Winner's own accounts.
6. **Frigate** — local camera object detection for the live busy signal:
   people/car counts by zone (dining room, bar, waiting area, parking),
   aggregate only, no facial recognition, video stays in the building.
   Feeds the phone answer: busy level, table estimate, wait range with
   timestamp, waitlist/takeout offer, host override beats camera, stale
   feed = say so and offer a human. Trigger: client with readable camera
   feeds who buys the busy module. Demo earlier on recorded video.

## Adopt next

- **Uptime Kuma** — self-hosted watchdog beside n8n in Docker; alert Winner
  before a client notices a site or belt is down. Trigger: first site live.

## Parked, with triggers

- **Lunchbox** — ordering/marketplace aggregation into Toast POS. Already in
  `docs/architecture.md`. Trigger: real restaurant client + Toast location
  + verified Lunchbox pricing. Never promise before verification.
- **Cal.com** — founding-pilot call booking link in reply drafts.
  Trigger: first real leads arriving.
- **Tally** — intake forms (leads, menus, entertainment) feeding n8n.
  Trigger: FIFOX site live.
- **Twenty CRM** — lead pipeline. Trigger: lead log outgrows SQLite.
- **Supabase / Postgres** — multi-restaurant database, logins, storage.
  Trigger: second paying restaurant.
- **FFmpeg, rembg, Tesseract OCR** — local belt tools: video trim, food-photo
  background cleanup, delivery-receipt reading. One belt at a time.
- **Toast** — client POS core; **Google Business Profile, Facebook,
  Instagram, TikTok** — client accounts, native/API where approved.
  Existing reservation systems stay; FIFOX feeds them.

## Skip on purpose

- Make / Zapier — paid n8n clones.
- Dify / Flowise — second brain box; Ollama + n8n prompts cover it.
- VAPI — excluded by Winner; voice uses supported telephony/Toast partners.
- Square — until a non-Toast client pays us to care.
- Any monthly-fee marketing/review platform before revenue exists.
