# MVP roadmap

## Phase 0 — Repository and demo

- Private GitHub repository
- Architecture, schemas, templates, and approval rules
- Fictional demo restaurant with menu, inventory, specials, entertainment, and social drafts
- No customer credentials or live data in GitHub

## Phase 1 — Website, menu, and social drafts

- Customer intake template
- Static restaurant website generated from structured menu data
- Specials and entertainment pages
- Dish photo library and still-frame selection
- Social captions and ad drafts with manual approval
- Instagram/Facebook/Google connector design

## Phase 2 — Delivery photo to inventory

- Photo and invoice upload
- Vision/OCR extraction with confidence scores
- Staff confirmation screen
- Ingredient catalog, units, expiry, par levels, and recipe mapping
- Surplus and expiring-inventory report

## Phase 3 — Specials engine

- Default surplus-first recommendation
- Owner/chef override
- Food-cost and servings estimate
- Approved special publishes to website
- Social and ad drafts generated from approved dish media
- Sales, waste, and sell-through feedback

## Phase 4 — Entertainment promotion

- Event calendar
- Website event pages
- Announcement, reminder, and day-of drafts
- Reservation and directions links

## Phase 5 — Parking and wait pilot

- Owner-defined parking zones
- Aggregate vehicle/space counting without facial recognition or plate reading
- POS, reservation, waitlist, and kitchen-signal inputs
- Timestamped parking status and wait range with confidence and stale-data cutoff
- Staff override at all times

## Phase 6 — Toast and multi-location hardening

- Supported Toast extension/API integration
- Role-based access and audit history
- Encrypted backup, restore, export, and deletion tools
- Multi-location inventory and menu controls
- Connector health alerts and publishing receipts

## Security and privacy baseline

- Secrets in a vault or environment store, never in GitHub
- Separate data and credentials for every restaurant
- Least-privilege OAuth scopes
- Audit log for inventory, menu, price, post, and permission changes
- Camera processing focused on aggregate counts; short retention; no facial recognition
- Clear signage and customer consent where cameras are used
- Allergen and alcohol-advertising review before publication
- Export and deletion path for customer data
