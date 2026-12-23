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

## 11. Ordering and delivery reach

The FIFOX website is the storefront and menu source of truth, not a replacement payment processor or POS.

Future ordering flow:

1. Guest finds the restaurant, menu, special, or entertainment through the FIFOX website, search, or social post.
2. The order action routes to the restaurant's supported ordering layer: Toast Online Ordering, Lunchbox first-party ordering, or another approved provider.
3. The order enters Toast POS and routes to the kitchen display system or kitchen printers through Toast's normal order flow.
4. Where the restaurant uses Lunchbox, Lunchbox connects the menu and ordering operation to delivery marketplaces such as DoorDash, Uber Eats, and Grubhub, with marketplace orders injected back into the POS flow instead of living on separate tablets.
5. FIFOX keeps the approved menu, specials, prices, availability, sold-out or 86 status, photos, and descriptions synchronized across website, ordering, and marketplace channels, subject to each provider's supported APIs and partner access.
6. Sales, sell-through, waste, and channel performance feed the next specials recommendation.

Boundaries:

- Toast remains the system of record for POS orders, payments, taxes, kitchen routing, and receipts.
- Lunchbox or the selected provider remains responsible for its ordering and marketplace rails.
- FIFOX prepares, approves, synchronizes, promotes, and measures. It does not hold card data or invent an unsupported integration.
- Menu, price, allergen, availability, and promotion changes require restaurant approval before synchronization.
- Integration availability depends on the restaurant's Toast and Lunchbox accounts, plans, location setup, and supported partner or API access. Verify live before promising a customer a launch date.

## 12. Customer-facing service bundle

FIFOX sells one connected bundle, introduced in phases:

1. **Website and live menu:** Fast restaurant site generated from approved structured menu, specials, entertainment, hours, and location data.
2. **Menu creation and enhancement:** Menu engineering support, clearer item names and descriptions, dietary and allergen labeling, price presentation, specials placement, and removal of stale or confusing items. The owner or chef approves every dish, claim, and price.
3. **Food photography enhancement:** Real dish photos and still frames selected, cropped, color-corrected, and formatted for menu, website, ordering, marketplace, and social use. Enhancement must not invent ingredients, enlarge portions deceptively, or present generated imagery as the actual dish.
4. **Live inventory from delivery receipts:** Delivery photos, invoices, packing slips, and receipts draft inventory updates with confidence scores. Staff confirm uncertain items before stock, cost, expiry, or availability changes.
5. **Specials and promotion:** Surplus and expiring inventory propose specials; approved specials update the website and menu and become social, ad, ordering, and marketplace drafts.
6. **Ordering and delivery reach:** Supported Toast and Lunchbox rails carry website and marketplace orders into POS and kitchen routing.
7. **Live busy signal:** Parking and dining-room signals estimate how busy the restaurant is right now for the website, host stand, and phone inquiries.

### Interior occupancy and phone answers

Interior cameras, where the owner authorizes them, are referenced only for aggregate operational signals: occupied zones, approximate table availability, queue presence, and dining-room fullness. FIFOX does not need facial recognition, customer identification, license-plate reading, or long-term raw-video retention for this feature.

The busy estimate combines interior occupancy with parking occupancy, open POS checks or covers, reservations, waitlist, kitchen ticket times, and host override. Public and phone output is a timestamped plain status or range, for example: "As of 7:12 PM, the dining room is busy and the estimated wait is 15 to 25 minutes. I can connect you to the host to confirm."

Rules:

- Host override beats the camera estimate.
- Stale, blocked, or conflicting signals produce "I can't confirm the current wait" and a transfer to staff, never a confident guess.
- Camera processing stays local where practical; store aggregate counts and timestamps, not identifiable customer profiles.
- Owner authorization, staff notice, customer signage, retention limits, and applicable law are verified before activation.
- Phone answering uses a supported telephony or Toast partner route; no VAPI dependency. Allergies, complaints, large parties, accessibility needs, and uncertain answers transfer to a human.

## 13. Social outreach cadence

Once a dish has approved real photography and enhancement, FIFOX prepares outreach for four channels:

1. **Instagram:** Feed photo or carousel, Reel or Story where video exists, location tag, bio or Story link to the special, menu, or ordering page.
2. **Facebook:** Clickable post link to the special, menu, event, or ordering page, with event and reservation links where relevant.
3. **TikTok:** Short vertical video or photo slideshow built from real dish media, bio link to the current special or ordering page.
4. **Google Business Profile:** Photo and What's New or Offer post with menu, order, call, or directions action, because nearby searchers are ready to buy.

Default cadence is **two approved posts per day**, timed to the restaurant's actual dayparts, for example late morning for lunch and late afternoon for dinner or entertainment. Cadence is a ceiling for quality, not a spam quota: no post goes out without a real dish, special, event, person, or useful update behind it.

Content rotation:

- Today's special built from surplus or expiring inventory
- Signature menu item with enhanced real photography
- Entertainment or event announcement and reminder
- Behind-the-scenes prep, staff, supplier, or fresh delivery story
- Parking, low-wait, or limited-servings update only when the live signal is fresh and approved

Every post carries one direct action: view the special, see the menu, order, reserve, call, or get directions. Links use channel tracking parameters so FIFOX can report clicks, orders, redemptions, and sell-through by platform instead of reporting vanity views alone. Copy, crop, hashtags, and format adapt to each platform; the same caption is not pasted everywhere.

Approval model: the restaurant batch-approves a daily pair or weekly calendar of drafts, images, claims, prices, dates, and links. FIFOX may publish only inside that approved set and schedule. Any new price, allergen claim, limited-quantity claim, paid ad, audience, or budget requires fresh approval. A kill switch pauses all scheduled outreach immediately.

## 14. Venue entertainment schedule

Every venue gets an entertainment schedule as a first-class part of its FIFOX website, not a forgotten PDF or a social post that scrolls away.

Each approved event record contains performer or event name, date, start and end time, cover charge, age restriction, reservation or ticket link, description, approved image, recurring pattern where applicable, and cancellation or change status. Live music, trivia, karaoke, comedy, sports viewing, tastings, and private-event closures use the same record structure.

One approved event record feeds:

- Website entertainment calendar and individual event page
- Homepage tonight and this-week highlights
- Instagram, Facebook, TikTok, and Google Business Profile announcement, reminder, and day-of drafts inside the twice-daily outreach rotation
- Reservation, ticket, call, menu, and directions direct links
- Phone answers about tonight's entertainment, cover, start time, and expected busy level
- Parking and wait estimation, because an event night changes expected arrivals, dwell time, and kitchen load

Rules:

- Performer, date, time, cover, age restriction, and ticket claims require venue approval before publication.
- Cancellation, postponement, lineup change, or sold-out status updates the website first, then queued social drafts are corrected or killed before they publish stale information.
- Recurring events generate future instances for approval instead of silently publishing forever.
- Event performance reporting tracks page views, link clicks, reservations or ticket clicks, calls, covers, and food and beverage sell-through where POS data is available.

## 15. Channel extension packages

The restaurant core remains Instagram, Facebook, TikTok, and Google Business Profile because those channels combine local discovery, food visuals, event reach, and ready-to-buy search. Lower-friction or alternative platforms are incorporated as opt-in extension packages using the same approved asset, caption base, and tracked direct link.

### Local extension

Nextdoor, Yelp, TripAdvisor, Apple Maps, and Bing Places where the venue qualifies and platform rules allow business updates. This package is about nearby intent: hours, menu, photos, specials, events, directions, call, and order actions.

### Video extension

YouTube Shorts and Rumble reuse the approved vertical video or photo slideshow. YouTube adds search and Shorts discovery. Rumble adds an additional video audience and a lower-friction home for longer venue, entertainment, and behind-the-scenes cuts.

### Community extension

Truth Social, X, and Threads reuse the approved post for owners whose audience and brand fit those communities. This package is always owner opt-in for restaurant customers. FIFOX never forces a client business onto a politically identified platform or assumes the owner's audience is there.

### Own-business exception

Cape Current is a media business, not a restaurant client. For Cape Current, Rumble and Truth Social can sit in the core distribution stack alongside YouTube, TikTok, Instagram, and Facebook because audience fit and publishing freedom matter more than local restaurant intent. The same factory supports both defaults; the channel package changes by business type and owner choice.

### Friction and automation rules

- Easier posting does not automatically mean easier customers. Channel selection follows local intent, audience fit, link behavior, and measurable clicks or orders.
- Automation access varies by platform and account. Official APIs and approved connectors are used where available; platforms without supported publishing access become one-tap share or manual-post steps inside the approved batch.
- No scraping, fake engagement, credential sharing, or automation that violates platform terms.
- Extension posts inherit the same approval batch, claims, prices, dates, images, tracked links, and kill switch as the core four.
- Reporting separates core and extension performance so an owner can keep, drop, or expand a package based on clicks, calls, reservations, and orders rather than ideology or vanity views.

## 16. Connector authorization without key sprawl

Extension channels do not mean the restaurant owner manually creates and pastes three or four API keys. FIFOX uses a connector hub with one-time owner authorization per platform account.

How it works:

1. Owner clicks **Connect** for a channel inside FIFOX.
2. Owner signs in on that platform's own page and approves the requested scopes. FIFOX never asks for the owner's password.
3. The platform returns an OAuth token or equivalent authorization. FIFOX stores it encrypted in the customer-controlled vault, never in GitHub, email, chat, or the public website.
4. FIFOX records account, location, scopes, connected date, expiry or refresh state, last successful post, and last error.
5. Health checks warn before expiry. Reconnect is one owner tap on the platform authorization page.
6. Owner can revoke any channel without disconnecting the others. Revocation stops scheduled posts to that channel immediately.

Credential ownership:

- FIFOX maintains its own developer applications where a platform requires app review, such as Meta, TikTok, or Google. Those app credentials belong to FIFOX and are reused across customers.
- Each restaurant authorizes its own accounts and locations. Tokens are separated by customer and location, with least-privilege scopes for posting, insights, menu, or ordering functions actually enabled.
- Meta authorization can cover a linked Facebook Page and Instagram professional account in one connection flow.
- Google authorization can cover Business Profile and YouTube only when the owner grants those scopes and the account owns the relevant location or channel.
- TikTok, X, Nextdoor, Yelp, Rumble, Truth Social, Toast, and Lunchbox access varies by developer program, partner status, plan, and account type. Verify supported publishing and pricing before selling automation for a channel.
- Where no supported publishing API exists, FIFOX prepares the approved asset, caption, link, and schedule as a one-tap share or manual-post task. It does not scrape, store passwords, or use unofficial bots.

Rollout rule: prove the content and approval workflow first with native scheduling or manual posting, then add direct API connectors in order of customer value and approval friction. Every connector must pass connect, post, insight, expiry, revoke, and failure-recovery tests before it is sold as automated.
