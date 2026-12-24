# n8n conveyor belt

Decision (Dec 23, 2026): n8n is the FIFOX conveyor belt. The brain is
interchangeable — Muse designs workflows and prompts, Ollama on Mother Hen
does free local drafting inside them. n8n moves approved work between apps.
It does not design websites, run ordering or payments, or publish anything
priced, allergen-related, or public without a human approval tap.

## Where it runs

- Self-hosted on Mother Hen (Windows, Docker Desktop). Free. No n8n cloud.
- Bound to `127.0.0.1:5678` only — reachable from Mother Hen itself, not
  from the internet. Do not port-forward it.
- PC off = belt pauses. Email waits in the inbox; the belt catches up on
  restart. A paid server is justified only by a paying customer.
- Credentials live only inside n8n, encrypted with `N8N_ENCRYPTION_KEY`.
  Workflow files in this repo contain no passwords. Back the key up offline;
  losing it means reconnecting every account.

## Belt 1 — FIFOX lead belt (built)

`workflows/fifox-lead-belt.json`

1. Email trigger (IMAP) watches capecurrent.org@gmail.com.
2. Normalize node extracts name, restaurant, phone, body, message ID.
3. Filter: subject contains `FIFOX founding pilot` (already the subject on
   the homepage draft's contact link).
4. Lead is logged once to a local SQLite table (`fifox-leads.db` in the n8n
   volume), deduplicated by message ID. No Google Cloud/OAuth setup needed.
5. Alert email goes to Winner immediately.
6. Ollama on Mother Hen drafts a reply using
   `prompts/fifox-lead-reply.md`. If Ollama is down, a fixed template is
   used instead — the alert already went out either way.
7. Draft packet is emailed to Winner only. Nothing is ever sent to the
   customer by the belt. Winner edits/approves/sends from Gmail.

`workflows/fifox-lead-followup.json` runs daily at 9:00 AM Eastern: any lead
still `New` after 48 hours with no follow-up nudge gets listed in one email
to Winner, then marked nudged so it does not repeat. To close a lead, update
its `status` in the SQLite table (any value other than `New` stops nudges).

## Install on Mother Hen (Winner's taps)

1. Install Docker Desktop (free) and start it.
2. Copy `infra/n8n/docker-compose.yml` and `infra/n8n/.env.example` to a
   folder on Mother Hen, e.g. `C:\fifox\n8n\`. Rename `.env.example` to
   `.env` and replace the encryption key placeholder with a long random
   string. Save that key offline too. Never commit `.env`.
3. In that folder run: `docker compose up -d`
4. Open `http://localhost:5678` on Mother Hen. Create the n8n owner login.
   That password is Winner's only; it never goes in chat or GitHub.
5. Create a Gmail app password for capecurrent.org@gmail.com (Google
   Account → Security → 2-Step Verification → App passwords). This requires
   2-Step Verification on that account. Paste the app password only into
   n8n credential screens.
6. In n8n create three credentials:
   - IMAP: host `imap.gmail.com`, port 993, SSL on, user
     capecurrent.org@gmail.com, password = the app password.
   - SMTP: host `smtp.gmail.com`, port 465, SSL on, same user/app password.
   - SQLite: database path `/home/node/.n8n/fifox-leads.db`.
7. Import `workflows/fifox-lead-belt.json`, then
   `workflows/fifox-lead-followup.json`. On each node flagged with a
   credential, pick the matching credential created above.
8. In the `Ollama Draft` node, confirm the model name in
   `Build Draft Prompt` matches a model actually pulled in Ollama
   (`ollama list` on Mother Hen). Default in the file: `llama3.1`.
   Ollama must be running; the belt reaches it at
   `host.docker.internal:11434`.
9. Activate both workflows.

## Fake-lead test (pass criteria)

Send an email to capecurrent.org@gmail.com with subject
`FIFOX founding pilot` and body:

```
Name: Test Owner
Restaurant: Test Restaurant
Phone: 555-0100
We want a website and specials help.
```

Pass = all four true:

- Alert email arrives to Winner naming Test Restaurant.
- Draft packet email arrives to Winner only, with a reply draft that
  invents no price, date, or promise.
- Sending the same email again does not create a second alert for the same
  message (dedupe by message ID).
- No email of any kind is sent to the "customer" address.

If a node errors, screenshot the error and send it to Muse. Muse fixes the
workflow file and returns a new version. Winner does not debug nodes.

## Belt 2 — website factory (next, after belt 1 repeats clean)

Proven on FIFOX and Cape Current first, then sold to restaurants:

- Intake answers (name, hours, menu, photos, colors) → n8n fills the site
  template → pushes to GitHub → preview link to Winner → approval tap →
  publish to GitHub Pages.
- Owner sends a special / photo / entertainment date → n8n drafts website
  update + social captions → one approval → website and socials update
  from that single approval. Prices and allergens never auto-publish.
- Ordering stays Toast/Lunchbox, linked or embedded. n8n never touches
  payments, kitchen printing, or the live busy signal.

## Operations

- Backup: the `n8n_data` Docker volume plus the encryption key. Export
  workflows to this repo after any change made in the n8n editor.
- Update: `docker compose pull` then `docker compose up -d`, only after a
  volume backup, and re-run the fake-lead test after.
- Public webhook (website form posting straight into n8n) waits until the
  site is live and a tunnel/server decision is made. Belt 1 needs no public
  endpoint; email is the intake.
