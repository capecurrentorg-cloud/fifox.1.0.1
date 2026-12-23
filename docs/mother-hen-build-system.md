# Mother Hen build system

## Prime directive

Build **one repeatable, workable solution at a time**.

A solution is not done because an agent produced text or code. It is done when the same input reliably produces the same useful output, the failure path is known, a human approval gate protects anything public or consequential, and another operator can run it from the written procedure without guessing.

Every completed solution becomes part of the foundation. Each day we pick up one solution, make it stronger, test it again, document what changed, and only then move to the next one.

## Foundation qualities

Every FIFOX solution must preserve these qualities:

1. **Restaurant-owned:** The restaurant owns its data, media, menu, customer relationships, and export path.
2. **Semi-autonomous:** FIFOX prepares the work. A human approves public claims, prices, allergens, posts, ads, and operational changes.
3. **Local-first:** On-site Ollama models handle suitable reasoning and drafting. Deterministic code handles math, permissions, publishing rules, and audit records.
4. **Low ongoing cost:** Avoid per-token dependence for routine operations. Use rules, templates, cached data, and local models before paid APIs.
5. **Private by design:** Credentials, live inventory, sales data, and camera feeds never enter GitHub.
6. **Auditable:** Every important change records who or what proposed it, who approved it, when it happened, and what evidence supported it.
7. **Repeatable:** Inputs, steps, outputs, tests, and failure behavior are written down and versioned.
8. **Exportable:** A customer can leave with its menu, inventory, media metadata, and content history.
9. **Honest output:** Stale or low-confidence information is labeled or withheld. FIFOX never invents quantities, prices, wait times, or dish photographs.

## Service and reach map

The foundation supports these services, built in dependency order:

1. Inventory truth: delivery intake, confirmation, stock, expiry, cost, recipes.
2. Menu intelligence: surplus-first specials, food-cost estimates, servings, allergen flags.
3. Publishing: website menu, specials, entertainment calendar, social drafts, ad drafts.
4. Media: real dish photos, still-frame selection, crops, captions, rights notes.
5. Live venue signals: parking availability, occupancy, estimated wait range.
6. Integrations: Toast and other supported POS, social, reservation, and supplier connectors.
7. Operations: approvals, audit log, connector health, backup, export, restore.

Reach grows from the same approved source of truth: restaurant website, Google Business Profile, Instagram, Facebook, TikTok, email or SMS where the customer has permission, and in-house displays. One approved record feeds every channel; nobody retypes the special five times.

## Roles

### Winner

- Owns the vision, intellectual property, priorities, and final decisions.
- Approves spending, binding commitments, public claims, customer outreach, and major direction changes.
- Gives one mission at a time unless he explicitly orders a batch.

### Mother Hen

Mother Hen is the coordinating intelligence and quality gate.

- Converts Winner's direction into one clear mission card.
- Assigns the smallest capable agent or tool for the job.
- Sets the effort and token budget before work begins.
- Keeps exactly one active build mission unless Winner orders parallel work.
- Verifies evidence instead of accepting an agent's claim.
- Accepts or rejects the completion report.
- Relieves the agent of duty only after acceptance.
- Queues the next improvement or solution.
- Stops work that wanders, repeats itself, invents facts, or burns tokens without producing evidence.

### Build agents

An agent receives a mission card and works only inside it.

- Follow the specified inputs, outputs, files, tools, and stop conditions.
- Prefer deterministic scripts, tests, templates, and existing documents over fresh model reasoning.
- Record progress and blockers in the mission file.
- Stop at the budget, deadline, approval gate, or blocker named in the mission card.
- Submit a completion report with evidence.
- Remain responsible for corrections until Mother Hen accepts the report and relieves the agent of duty.

Agents do **not** work indefinitely merely because tokens remain. Every mission has a lease: a defined outcome, budget, checkpoint, and stop condition. Mother Hen may renew the lease when progress justifies it. This protects Winner's credits and prevents loops.

## Mission card

No build starts without these fields:

- **Mission:** One sentence naming the outcome.
- **Why it matters:** Customer value or foundation value.
- **Inputs:** Exact files, data, accounts, or decisions available.
- **Outputs:** Exact files, screens, records, or reports to produce.
- **In scope:** Work the agent may do.
- **Out of scope:** Work the agent must not touch.
- **Approval gate:** What Winner or the restaurant must approve.
- **Budget:** Small, medium, or large effort tier plus maximum attempts.
- **Tests:** How Mother Hen will verify the result.
- **Failure path:** What happens when data is missing, stale, or contradictory.
- **Stop conditions:** Done, blocked, budget reached, approval required, or direction changed.
- **Completion report:** Required evidence and file locations.

## The build loop

1. **Pick one solution.** Choose the smallest slice that creates visible value or unlocks the next slice.
2. **Write the mission card.** Define done before building.
3. **Build the smallest workable version.** No decorative extras.
4. **Test with demo data.** Include normal, missing, stale, and bad-input cases.
5. **Run the approval gate.** Winner reviews the output that matters, not every internal step.
6. **Document the repeatable procedure.** Inputs, steps, outputs, failure path, and operator notes.
7. **Commit the version.** Code, schemas, templates, tests, and docs enter GitHub. Secrets and live customer data do not.
8. **Submit the completion report.** Mother Hen verifies evidence.
9. **Relieve or return.** Accepted work closes. Rejected work returns with one specific correction list.
10. **Harden daily.** Each pickup adds one measured improvement: a test, edge case, speed gain, clearer approval screen, better ranking rule, or safer failure path.

## Definition of done

A solution is done only when all are true:

- It runs from documented inputs without hidden manual steps.
- It produces the specified output.
- Normal and failure cases have been tested.
- Public or consequential actions stop at a human approval gate.
- No secret, credential, or live customer data is stored in GitHub.
- The procedure is documented well enough for another operator or agent to repeat.
- Known limits are written plainly.
- Mother Hen has inspected the evidence and accepted the completion report.

## Completion report format

```text
MISSION:
STATUS: Complete / Blocked / Approval required / Budget stopped
OUTPUT PRODUCED:
FILES CHANGED:
TESTS RUN:
EVIDENCE:
WHAT FAILED OR REMAINS UNCERTAIN:
COST OR TOKEN NOTES:
NEXT RECOMMENDED MISSION:
DUTY RELEASE REQUESTED: Yes / No
```

Mother Hen replies with one of three decisions:

- **Accepted — relieved of duty.**
- **Returned — correct these specific items.**
- **Parked — blocked by a named decision, credential, or external dependency.**

## Token discipline

- One active build mission by default.
- Read only the files the mission needs.
- Reuse approved documents instead of regenerating them.
- Use scripts and tests for repeatable checks.
- Batch GitHub pushes after local verification.
- Do not spawn extra agents unless the mission card names them and the value exceeds the cost.
- Stop and report at the budget instead of silently continuing.
- A blocked item blocks itself only; Mother Hen may queue a different approved mission, but never expands scope on her own.

## Build sequence

### Priority override — own-business websites first (Winner, Dec 23, 2026)

Before selling FIFOX workflows to outside restaurants, we prove we can build and run our own websites. Our own businesses are the first customers. Each site uses the same repeatable website-factory procedure a paying restaurant would receive: intake brief, structured content, homepage approval, full-site preview, launch approval, live verification, version tag, and a completion report. No invented customers, testimonials, results, or funding claims. The finished own-business sites become the proof, the portfolio, and the training ground for every later customer site.

The website builder is part of the FIFOX business model, not a side service. The customer website and live menu are the entry wedge: a restaurant gets a fast site generated from approved structured data, then specials, entertainment, dish media, and social drafts update that same site through the approval pipeline. FIFOX does not sell one-off generic websites. It sells the publishing surface of a restaurant operations system, which is why the factory, templates, content schema, approval gates, and deploy checklist built for our own businesses become reusable intellectual property for every restaurant customer.

**Decision authority (Winner, Dec 23, 2026):** Mother Hen analyzes the work, chooses build order and scope, and guides direction so Winner does not have to guess what should be built first. Winner keeps final authority over money, binding commitments, public claims, launch, and major pivots. Inside those gates, Mother Hen decides and reports evidence.

**Decided order:** FIFOX first, Cape Current second, Legacy Calendars third, EDEN fourth.

- FIFOX first because the packet is already approved, the offer is clearest, and the site doubles as the reference build for the website factory and a founding-pilot lead page.
- Cape Current second because it is a different kind of site — media and partner showroom — which proves the factory repeats beyond one product page, and it can link and distribute the other businesses.
- Legacy Calendars third because it needs approved product images, pricing, and an order-interest path before a sales page can be honest; building it earlier would stall on missing assets.
- EDEN fourth because partner, land, cost, and housing claims need the most care; it benefits from the credibility and procedure proven by the first three.

One visitor action per site: FIFOX — start a founding-pilot conversation. Cape Current — watch, follow, or partner. Legacy Calendars — reserve or order interest. EDEN — request a partner conversation.

**Not yet:** No Surplus-to-Special engine, Toast integration, camera or wait system, social automation, paid hosting, custom domain purchase, or four simultaneous site builds until the FIFOX site is live and the factory has repeated once on Cape Current. Those are valuable, but they do not prove the first thing a customer or funder will check: that we can ship a credible public website.

#### Website-factory procedure

1. **Brief:** Business, audience, one visitor action, pages, provable claims, claims not to make, contact route.
2. **Structured content:** Headlines, services, proof, frequently asked questions, and calls to action stored separately from design so the same content can be reused across channels.
3. **Homepage draft:** One responsive page with working navigation, contact action, search and social metadata, and no placeholder text.
4. **Homepage approval:** Winner approves or corrects headline, look, offer, and main call to action before the rest is built.
5. **Full-site preview:** Remaining pages completed on a draft version; mobile layout, links, forms, images, and contact actions tested.
6. **Launch approval:** Nothing goes live, and no domain or paid service is bought, without Winner's explicit go.
7. **Publish and verify:** Free static hosting first. Verify the live address, mobile view, every button, form, email link, and page title after publication.
8. **Version and report:** Tag the launch version, record the live address and test evidence, submit the completion report to Mother Hen, and queue one hardening improvement.

Acceptance tests for every site: loads fast on a phone, readable without zooming, every link and button works, contact route works, no placeholder or invented claim, page title and description present, images have alt text, and the owner can explain in one sentence what the visitor should do next.

First artifact: FIFOX homepage draft at `~/workspace/fifox-site/index.html`, built Dec 23, 2026 from the approved FIFOX packet. Local draft only; not published.

### Mission 001 — Surplus-to-Special engine

The first repeatable solution. It proves the core FIFOX promise without needing Toast, social credentials, cameras, or a live restaurant.

**Input:** Demo inventory and recipe data: ingredient, quantity, unit, expiry, unit cost, par level, recipe ingredients, servings, allergens, and owner override.

**Output:** A ranked special proposal showing:

- Dish name and description draft
- Why this dish was selected
- Surplus or expiring ingredients used
- Estimated servings available
- Estimated food cost and suggested price range
- Allergen flags
- Missing ingredients or prep constraints
- Owner or chef override field
- Approve, edit, or reject decision

**Rules:**

- Expiring and surplus inventory rank first unless the owner specifies another ingredient or dish.
- Never propose a dish when a required ingredient is unavailable.
- Never hide allergen or quantity uncertainty.
- Deterministic math calculates servings and cost; a local model may draft description copy only after the dish is selected.
- Nothing publishes from this mission. It produces an approval-ready proposal.

**Tests:**

- Normal surplus case produces the expected top special.
- Expiring ingredient outranks a larger non-expiring surplus when waste risk is higher.
- Missing required ingredient removes the dish.
- Owner override beats the default ranking.
- Stale inventory produces a warning instead of a confident proposal.
- Cost and serving calculations match hand-checked demo values.

**Done when:** One command or one documented procedure turns the demo inventory into the same ranked proposal every time, tests pass, and Winner can approve, edit, or reject the result.

### Mission 002 — Delivery-photo intake draft

Photo or invoice in; draft inventory lines out with confidence scores. Staff confirm uncertain items before inventory changes. Output feeds Mission 001.

### Mission 003 — Approval board

One screen or generated report where the owner sees inventory changes, proposed specials, menu updates, and social drafts, then approves, edits, or rejects each item with an audit record.

### Mission 004 — Website and menu generator

Approved structured menu, specials, entertainment, hours, and location data generate a fast static restaurant website. No public change without approval.

### Mission 005 — Social draft pack

Approved specials and real dish media become Instagram, Facebook, TikTok, and Google drafts with captions, crops, schedule suggestions, and publishing receipts after approval.

### Mission 006 — Entertainment promoter

One event record generates the website listing plus announcement, reminder, and day-of drafts.

### Mission 007 — Parking and wait signal

Aggregate parking-zone counts combine with POS, reservation, waitlist, kitchen, and host signals to produce a timestamped status or wait range with confidence and stale-data cutoff.

### Mission 008 — Toast and connector hardening

Supported Toast extension or API integration, least-privilege credentials, connector health, audit history, backup, export, restore, and multi-location controls.

## Daily hardening rule

Every pickup must leave the system measurably stronger than it was found:

- One new test, or
- One failure path handled, or
- One manual step removed, or
- One approval made clearer, or
- One ranking or cost rule improved with evidence, or
- One document corrected to match reality.

No daily change is accepted on opinion alone. Show the before, after, and test.
