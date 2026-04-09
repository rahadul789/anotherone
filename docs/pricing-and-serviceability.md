# Pricing and Serviceability

## Purpose

This document defines how serviceability and pricing rules work for food delivery orders.

It answers:

- which restaurants a customer can order from
- how delivery eligibility is decided
- how delivery fee is calculated
- how minimum order rules apply
- how busy or exceptional conditions affect pricing visibility

This document is the pricing and delivery-coverage source of truth for checkout validation and restaurant discovery.

## Core Principles

- restaurant visibility must respect real serviceability
- backend must calculate final fees
- pricing rules must be predictable and explainable
- customer should see fee estimates early
- final checkout must revalidate everything

## Main Business Decision

For MVP, use `branch-based` serviceability with distance-calculated delivery fee and configurable voucher rules.

This is better than full navigation API dependency for the first version because:

- easier to operate
- easier to debug
- no external routing API dependency
- enough for your current scale

## Serviceability Model

## Operational Unit

Serviceability should be determined at `branch` level, not only restaurant level.

Reason:

- orders are fulfilled by branches
- hours are branch-specific
- prep times are branch-specific
- delivery coverage may differ by branch

## Customer Location Input

Customer selects location from map and every delivery address stores:

- lat
- lng
- addressLine
- area
- city

## Branch Serviceability Conditions

A branch is serviceable only if all are true:

- branch is active
- branch is approved
- branch accepts orders
- branch is open by schedule or allowed override
- customer location belongs to one of the branch delivery zones
- order meets minimum order rule if defined

## Restaurant Discovery Rules

Customer should see a restaurant as orderable only when:

- at least one branch can serve the selected location
- the branch is currently operational
- the restaurant is not suspended

Customer may still see non-orderable restaurants in browse mode later if product wants, but they must be clearly marked.

## Delivery Zone Model

## Recommended MVP Shape

Each branch is linked to one or more delivery zones.

Each delivery zone defines:

- zone name
- city
- serviceability area reference
- delivery fee rule
- minimum order amount
- estimated delivery range
- isActive

## Recommended Rule

Use delivery zones primarily for serviceability and admin control.
Use formula-based delivery fee for the actual price calculation.

## Delivery Fee Strategy

## Recommended MVP Rule

Use `distance-based delivery fee` with your fixed rule:

- up to 2.0 km: `25 BDT`
- after 2.0 km: every additional `500 meters` adds `5 BDT`

### Formula

```txt
if distanceKm <= 2:
  deliveryFee = 25
else:
  extraMeters = (distanceKm - 2) * 1000
  extraSteps = ceil(extraMeters / 500)
  deliveryFee = 25 + (extraSteps * 5)
```

Example:

- 1.8 km -> 25 BDT
- 2.1 km -> 30 BDT
- 2.5 km -> 30 BDT
- 2.6 km -> 35 BDT
- 3.4 km -> 40 BDT

## Distance Calculation Method

Since you are not using a direction API right now, recommended distance strategy:

1. calculate straight-line distance using Haversine formula
2. apply a small route adjustment factor to better approximate real cycling path

### Recommended route adjustment

- base formula: Haversine
- adjustment factor: `1.15` to `1.25`

### Recommendation

Use `1.2` as the initial cycling adjustment factor.

Reason:

- cyclists rarely travel exact straight lines
- this keeps the estimate more realistic
- still simple and fast to compute

### Final fee distance

```txt
adjustedDistanceKm = haversineDistanceKm * 1.2
```

### Important note

This is still an approximation, not exact road distance.
Later, if you adopt a routing API, you can switch the distance source without changing the fee policy itself.

## Future Option

Later you may extend to:

- surge fee
- peak-hour delivery fee
- free-delivery campaign overrides
- exact road-route distance

But do not start there.

## Minimum Order Rule

Each delivery zone may define a minimum order amount.

### Example

- Zone A minimum order: 150 BDT
- Zone B minimum order: 250 BDT

### Behavior

- if cart subtotal does not meet minimum order, checkout is blocked
- customer should see this requirement early in restaurant page and cart

## Fee Components

For MVP, pricing breakdown can include:

- subtotal
- item discount
- delivery fee
- service fee if business decides to keep one
- voucher discount
- final total

## Recommended Simplicity Rule

If service fee is not business-critical from day one, consider keeping it disabled in MVP.

Reason:

- fewer customer complaints
- simpler checkout understanding
- fewer pricing disputes

I recommend:

- `deliveryFee` yes
- `serviceFee` optional, better to delay unless you already know you need it

## Pricing Calculation Order

Recommended backend calculation order:

1. calculate item subtotal
2. apply item-level discounts if applicable
3. apply voucher rules if valid
4. determine delivery zone
5. calculate delivery fee
6. add service fee if enabled
7. calculate final total

## Important Rule

The backend must be the final authority for total calculation.

## Voucher System

Your platform will support multiple voucher types.

### Supported voucher types

- `FLAT`
- `PERCENTAGE`
- `FREE_DELIVERY`
- `RESTAURANT_FLAT`
- `RESTAURANT_PERCENTAGE`

You may later add more, but these cover the current business need well.

### Voucher fields should support

- code
- type
- value
- threshold or minimum order
- max discount
- total usage limit
- per-user usage limit
- valid from
- valid to
- applicable scope
- active status

### Voucher scope

Admin can create vouchers for:

- all restaurants
- specific restaurants

### Voucher examples

- `WELCOME100`: flat 100 BDT off above 500 BDT
- `SAVE20`: 20% off up to 120 BDT above 300 BDT
- `FREEDEL`: free delivery above 250 BDT
- restaurant-specific code for one store only

## Voucher Interaction Rules

Recommended rules:

- voucher may apply on subtotal
- voucher does not reduce minimum order threshold by default
- voucher does not change serviceability
- `FREE_DELIVERY` voucher removes delivery fee fully or by configured cap
- `PERCENTAGE` voucher must respect `maxDiscount`
- restaurant-specific voucher must validate restaurant scope
- voucher use must respect total usage limit
- voucher use must respect per-user usage limit if configured

## Voucher Validation Order

Recommended backend validation:

1. voucher exists
2. voucher is active
3. current time is within validity
4. voucher scope matches restaurant or global scope
5. cart meets threshold
6. usage limit not exceeded
7. per-user usage limit not exceeded
8. calculate discount by type

## Voucher Discount Calculation

### `FLAT`

- subtract fixed amount from eligible subtotal

### `PERCENTAGE`

- calculate percentage discount
- apply `maxDiscount` cap if configured

### `FREE_DELIVERY`

- delivery fee becomes `0`, or reduced by configured cap if future rule requires

## Busy Mode Pricing

## Recommended MVP Rule

Busy mode should affect:

- delivery estimate
- restaurant visibility messaging

Busy mode should not automatically change delivery fee in MVP.

Reason:

- simpler operations
- less customer confusion
- easier reporting

## Delivery Estimate Rules

Estimated delivery time shown to customer should consider:

- branch prep time
- zone delivery range estimate
- current operational state
- rider availability later if realtime estimate improves

## Important Note

Estimate shown in browse mode is informative.
Final estimate should still be revalidated at checkout and post-order tracking.

## Out-of-Range Handling

If customer location is outside serviceable zones:

- restaurant should not be orderable
- customer should see clear messaging

Recommended message direction:

- "This restaurant does not currently deliver to your selected location"

## Branch Selection Rule

If multiple branches of the same restaurant can serve a customer:

Recommended backend selection priority:

1. branch with best serviceability match
2. branch with lower delivery estimate
3. branch with active operational availability

For MVP, if this becomes too complex, keep branch assignment explicit and simple.

## Pricing Edge Cases

## 1. Restaurant became unavailable after cart build

- checkout fails revalidation
- customer must review alternatives

## 2. Zone fee changed before checkout

- checkout uses latest backend-calculated fee
- customer should see updated price before final confirmation

## 3. Minimum order not met after item change

- checkout blocked until subtotal qualifies

## 4. Voucher invalid after revalidation

- voucher removed
- customer informed before final order submission

## 5. Address coordinates invalid or missing

- checkout blocked

## Recommended Data Points

Branch serviceability-related fields may include:

- `deliveryZoneIds`
- `acceptsOrders`
- `prepTimeMin`
- `busyMode`

Delivery zone fields may include:

- `id`
- `name`
- `city`
- `deliveryFee`
- `minOrderAmount`
- `etaMin`
- `etaMax`
- `isActive`

Voucher fields may include:

- `id`
- `code`
- `type`
- `value`
- `threshold`
- `maxDiscount`
- `usageLimit`
- `perUserLimit`
- `usedCount`
- `scopeType`
- `restaurantIds`
- `validFrom`
- `validTo`
- `isActive`

## Customer-Facing Display Rules

Customer should see:

- estimated delivery fee
- estimated delivery time
- minimum order message if relevant
- unavailable or out-of-range state clearly

Customer should not see:

- raw internal zone codes
- raw branch assignment logic

## Restaurant-Owner Impact

Restaurant-owner web should show:

- branch delivery zones
- configured minimum order
- expected delivery fee setup visibility if owner is allowed to view it

For MVP, owner may view serviceability summary without controlling all platform fee logic.

## Admin Impact

Admin should control:

- delivery zones
- fee rules
- minimum order rules
- serviceability toggles
- operational overrides
- global vouchers
- restaurant-specific vouchers

## API Direction

Later API contract should support:

- delivery estimate by address
- serviceable restaurant listing by selected address
- checkout revalidation with final fee breakdown

Recommended examples:

- `POST /api/v1/discovery/restaurants/by-location`
- `POST /api/v1/checkout/revalidate`
- `GET /api/v1/admin/delivery-zones`
- `POST /api/v1/admin/vouchers`
- `PATCH /api/v1/admin/vouchers/:voucherId`
- `POST /api/v1/vouchers/validate`

## Dummy Data Impact

Dummy data should include:

- multiple branches with different zones
- out-of-range restaurants
- different minimum order requirements
- different delivery distances and resulting fees
- busy branches
- global vouchers
- restaurant-specific vouchers
- vouchers with threshold and usage-limit edge cases

## Production Recommendations

- use Haversine with a `1.2` cycling adjustment factor initially
- keep the fee policy fixed at `25 BDT up to 2 km`, then `+5 BDT per 500 m`
- keep serviceability branch-driven
- keep final fee calculation on backend
- revalidate all pricing at checkout
- avoid surge pricing in MVP unless business absolutely needs it

## Notes For Future Documents

This document must stay aligned with:

- `entities-relationships.md`
- `checkout-and-payment-orchestration.md`
- `order-lifecycle.md`
- `restaurant-owner-web-spec.md`
- future settlement and admin operations docs
