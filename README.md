# FIFOX

FIFOX is a restaurant-owned operations and visibility platform. It connects a restaurant's website and menu, delivery and inventory records, specials, dish photography, entertainment calendar, social accounts, and live venue signals into one semi-autonomous workflow.

The system prepares the work. The restaurant approves anything public, priced, or operationally consequential.

## Core loop

1. A delivery arrives.
2. Staff photograph the cases, labels, invoice, or packing slip.
3. FIFOX extracts a draft inventory update.
4. Staff confirm uncertain items, quantities, units, and expiry dates.
5. The live inventory repository updates.
6. FIFOX identifies surplus, expiring, high-margin, or strategically useful ingredients.
7. Unless the restaurant specifies another special, FIFOX proposes specials built around what the restaurant has most of.
8. The owner or chef approves the dish, price, allergens, dates, and quantity available.
9. FIFOX updates the website menu and drafts social posts and ads using real dish photography or selected still frames.
10. Entertainment, parking, occupancy, and estimated wait signals can be added to the website and social drafts.
11. Sales, waste, and post performance feed the next recommendation.

## Product principles

- Restaurant-owned agents and data; not a generic SaaS dashboard.
- On-site local models through Ollama where practical, coordinated through the FIFOX pipeline.
- Toast and other restaurant systems connect through supported extensions and APIs.
- No VAPI dependency.
- Human approval for specials, prices, allergen statements, public posts, paid ads, and wait-time claims.
- GitHub stores code, schemas, templates, and documentation.
- Live customer inventory, credentials, camera feeds, and private business data do not belong in GitHub.
- Every customer can export its menu, inventory, media metadata, and content history.

## Modules

- Customer website and live menu
- Social account connectors
- Delivery-photo and invoice intake
- Inventory repository
- Recipe and ingredient mapping
- Menu enhancer and specials engine
- Dish photo and still-frame library
- Social and ad draft publisher
- Entertainment calendar and promoter
- Parking, occupancy, and wait-signal estimator
- Approval, audit, and performance feedback layer

See `docs/architecture.md`, `docs/workflow.md`, and `docs/mvp-roadmap.md`.
Build system: `docs/mother-hen-build-system.md`. Conveyor belt:
`docs/n8n-conveyor.md` with importable workflows in `workflows/`, the lead
reply prompt in `prompts/`, and the Mother Hen install in `infra/n8n/`.
Program decisions (adopt / park / skip, with triggers): `docs/stack.md`.
Customer value, packaging, and build order: `docs/value-roadmap.md`.
Homepage draft: `site/index.html` (unpublished).
