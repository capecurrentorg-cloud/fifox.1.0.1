# Semi-autonomous workflow

## Delivery to special to post

1. **Capture:** Staff photograph the delivery, labels, invoice, or packing slip.
2. **Extract:** FIFOX drafts supplier, items, quantities, units, costs, and expiry dates.
3. **Confirm:** Staff correct low-confidence fields. No silent inventory changes.
4. **Update:** Confirmed items enter the live inventory repository.
5. **Recommend:** FIFOX ranks surplus and expiring ingredients and proposes specials.
6. **Override:** Owner or chef may specify a different dish, ingredient, price, or no special.
7. **Approve:** Restaurant approves dish, description, price, allergens, availability, and photo.
8. **Publish menu:** Approved special updates the website menu.
9. **Draft promotion:** FIFOX prepares social posts and optional ad variants from real dish media.
10. **Approve promotion:** Restaurant approves copy, image, schedule, and paid budget if any.
11. **Publish and measure:** FIFOX posts through official connectors and records engagement, clicks, sales, waste, and sell-through.
12. **Learn:** Results adjust future special rankings and posting recommendations.

## Entertainment workflow

Event entered once -> website calendar updated -> announcement drafted -> reminder drafted -> day-of post drafted -> approval at each public step -> performance recorded.

## Live venue workflow

Parking-zone count + POS/reservation/kitchen signals -> confidence check -> staff-visible status -> optional public parking or wait range -> automatic expiry when data becomes stale.

## Approval gates

Human approval is required for:

- Inventory adjustments below the confidence threshold
- New or changed menu items, prices, and allergen statements
- Specials and limited-quantity claims
- Public social posts and paid advertisements
- Entertainment details and cover charges
- Public wait-time estimates
- Connector permissions and customer-data exports

## Failure behavior

- Stale inventory: label it stale; do not invent quantities.
- Connector failure: keep the last approved public content and alert staff.
- Low extraction confidence: ask for confirmation.
- Conflicting wait signals: hide the estimate or request host confirmation.
- Missing dish photo: use an approved existing asset or request one; do not fake the dish.
