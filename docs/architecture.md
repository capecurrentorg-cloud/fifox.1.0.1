# FIFOX architecture

## 1. Customer website and menu layer

Each restaurant gets a fast public website generated from approved structured data:

- Home, menu, specials, entertainment, location, hours, and contact pages
- Dish photos, descriptions, prices, dietary labels, and allergen notices
- Reservation, ordering, gift-card, and directions links
- Search and social-preview metadata
- Optional live parking and estimated-wait display

The website is a publishing surface, not the operational database. Approved menu and content records generate the site.

## 2. Connector layer

Connectors are isolated adapters with least-privilege credentials stored outside GitHub:

- Toast POS and supported Toast extensions
- Instagram, Facebook, TikTok, and Google Business Profile
- Website deployment target
- Delivery invoices, supplier portals, email, or photo intake
- Camera or NVR system for parking-zone counts
- Optional reservation, waitlist, email, and SMS systems

Every connector records source, timestamp, account, permission scope, last successful sync, and failure state. A failed connector must never silently publish stale information as live.

## 3. Inventory repository

The live inventory repository is a database plus media storage, hosted locally or in customer-controlled infrastructure. It stores:

- Ingredient catalog and supplier SKUs
- Units and conversion rules
- On-hand quantity, par level, storage location, and expiry date
- Unit cost and supplier
- Recipes and bill of materials for every menu item
- Waste, spoilage, transfers, and manual adjustments
- Delivery photos, invoices, extraction confidence, and staff confirmation

Delivery-photo intake uses vision and OCR to draft line items. Low-confidence product names, quantities, units, prices, or dates require staff confirmation before inventory changes.

## 4. Menu enhancer and specials engine

Inputs:

- Surplus and expiring inventory
- Ingredient cost and target food-cost range
- Existing recipes and possible dish combinations
- Historical sales and waste
- Day, weather, local events, and entertainment schedule
- Owner-specified special or ingredient override
- Allergen, dietary, equipment, and prep constraints

Default rule: propose specials that responsibly use what the restaurant has most of, especially inventory at risk of waste. An owner or chef instruction overrides the default.

Each proposal includes dish name, description, ingredients, estimated cost, suggested price, servings available, prep notes, allergens, photo needs, and the reason it was selected. Nothing becomes a public special until approved.

## 5. Media library

- Original dish photos and videos remain customer property.
- FIFOX selects still frames from approved video.
- Crops and enhancements are generated for menu, Instagram, Facebook, TikTok, and Google formats.
- Several angles of the same dish can become a carousel or rotating special feature.
- Captions, alt text, dish tags, photographer/rights notes, and usage history travel with each asset.
- AI-enhanced or generated imagery must not be presented as a photograph of the actual dish.

## 6. Social and advertising publisher

FIFOX drafts:

- Special announcements
- Menu-item features
- Entertainment posts
- Parking or low-wait updates when confidence is sufficient
- Organic posts and paid-ad variants
- Captions, hashtags, calls to action, and tracked links

The restaurant approves voice, claims, price, dates, image, audience, and any paid budget. Publishing uses official platform APIs and records the resulting post ID and performance.

## 7. Entertainment module

Stores performer or event, date, start and end time, cover charge, age restriction, reservation link, description, image, and promotion schedule. Approved events update the website and generate social drafts automatically for review.

## 8. Parking, occupancy, and wait signals

A parking camera counts vehicles or occupied spaces inside owner-defined zones. FIFOX does not need facial recognition or license-plate reading.

Wait estimation combines available signals rather than pretending car count alone is exact:

- Parking occupancy and turnover
- Open checks or covers from POS
- Reservations and waitlist entries
- Kitchen ticket times
- Host-stand manual status
- Day, time, weather, and entertainment

Public output is a timestamped range or plain status such as “Parking available” or “Estimated wait: 15–25 minutes,” with a confidence threshold. If signals disagree or go stale, FIFOX hides the estimate or asks staff to confirm.

## 9. FIFOX pipeline

A coordinating queen routes work through a shared pipeline. Worker stages collaborate over the same customer state for intake, inventory, menu reasoning, media selection, copywriting, publishing, venue signals, and quality checks. Stages can request missing information or send work back for correction; they are not isolated one-job bots.

Local Ollama models handle suitable on-site reasoning and drafting. Deterministic code handles inventory math, permissions, publishing, audit records, and safety rules.

## 10. Hosting and data ownership

Recommended customer installation:

- Local mini-PC or server for Ollama, inventory, media processing, and camera counting
- SQLite for a single-site MVP or PostgreSQL for multi-site deployments
- Local or S3-compatible object storage for photos and documents
- Encrypted backups and export tools
- Tailscale or another private network for administration
- Static public website deployed separately

GitHub contains source code, schemas, templates, tests, and documentation. Secrets, live inventory, customer credentials, raw camera feeds, and private sales data stay outside GitHub.
