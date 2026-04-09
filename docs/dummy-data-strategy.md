# Dummy Data Strategy

## Purpose

This document defines how dummy data should be structured and managed before real backend APIs are connected.

It answers:

- Which dummy data files should exist
- How data should be named
- How entities should reference one another
- How all applications should share the same fake data model
- How realistic the dummy data should be
- How to avoid later refactor pain when APIs replace local data

## Core Principle

Dummy data is temporary, but its structure should be production-minded.

That means:

- same business entities as the future backend
- realistic IDs and references
- realistic status combinations
- realistic edge cases
- consistent naming across all apps

## Main Goals

- Build UI fast before backend is ready
- Keep all apps aligned on one data model
- Simulate real operational cases
- Reduce later integration refactor
- Make testing and demos more realistic

## Recommended Strategy

Use one shared global dummy data layer for the whole platform.

Do not create unrelated fake data separately inside each app.

Instead:

- keep shared data definitions
- keep shared entity naming
- keep shared IDs
- keep shared status values
- let each app consume the same source in its own format if needed

## Recommended Folder Direction

Later, when coding starts, use a shared structure similar to:

```txt
/shared
  /dummy-data
    users.json
    customers.json
    riders.json
    restaurants.json
    restaurant-branches.json
    restaurant-staff.json
    menu-categories.json
    menu-items.json
    addon-groups.json
    vouchers.json
    orders.json
    order-events.json
    payments.json
    delivery-assignments.json
    reviews.json
    support-tickets.json
    dashboard-stats.json
    notifications.json
```

If monorepo sharing is not ready yet, keep the same structure conceptually so migration later is easy.

## Recommended File List

## Core identity and access

- `users.json`
- `customers.json`
- `riders.json`
- `restaurant-staff.json`

## Restaurant domain

- `restaurants.json`
- `restaurant-branches.json`
- `restaurant-hours.json`
- `delivery-zones.json`

## Menu domain

- `menu-categories.json`
- `menu-items.json`
- `addon-groups.json`

## Commerce domain

- `carts.json`
- `vouchers.json`
- `orders.json`
- `order-events.json`
- `payments.json`
- `delivery-assignments.json`

## Support and engagement

- `reviews.json`
- `support-tickets.json`
- `notifications.json`

## Aggregated or screen-oriented fake data

- `dashboard-stats.json`
- `report-summaries.json`

## Naming Conventions

### File naming

- use lowercase
- use kebab-case
- use plural collection-style file names

Examples:

- `menu-items.json`
- `delivery-assignments.json`
- `support-tickets.json`

### ID naming

Use string IDs with stable prefixes.

Examples:

- `usr_001`
- `cus_001`
- `rid_001`
- `res_001`
- `br_001`
- `cat_001`
- `itm_001`
- `addg_001`
- `ord_001`
- `pay_001`
- `evt_001`

### Status naming

- use exact enum-style values from documentation
- do not invent UI-friendly strings inside raw data

Example:

- use `PENDING_RESTAURANT_CONFIRMATION`
- do not store `"Waiting for restaurant"`

## Shared Entity Rules

- Each entity must have a stable `id`
- Foreign keys must use matching IDs from other files
- Dates should use ISO strings
- Money values should use numeric BDT amounts
- Enum values should match the documented business states exactly

## Recommended Data Shapes

Use collection arrays, not deeply nested giant objects.

Example:

```json
[
  {
    "id": "res_001",
    "name": "Spice Route Kitchen",
    "ownerUserId": "usr_010"
  }
]
```

This keeps the structure close to backend collection responses.

## Cross-App Sharing Rules

## Customer app

Needs:

- restaurants
- branches
- menu categories
- menu items
- addon groups
- vouchers
- carts
- orders
- payments
- notifications
- reviews

## Delivery app

Needs:

- riders
- delivery assignments
- orders
- order snapshots
- notifications

## Restaurant-owner web

Needs:

- restaurants
- branches
- staff
- menu categories
- menu items
- addon groups
- orders
- order events
- dashboard stats
- report summaries
- reviews

## Admin web

Needs:

- all major collections
- support tickets
- payments
- delivery assignments
- audit-like order events

## Backend contract draft

Should assume the same entity naming and relationships from dummy data.

## Snapshot Rules In Dummy Data

Because historical correctness matters, `orders.json` should already contain snapshots.

Order snapshot fields should include:

- customer name
- customer phone
- address used in the order
- restaurant name
- branch name
- item names
- item prices
- addon names
- final pricing breakdown

Do not depend on live menu data to render past orders correctly.

## Realistic Sample Coverage

Dummy data should not contain only happy-path examples.

Include these order cases:

- newly placed order
- pending restaurant confirmation
- restaurant confirmed
- preparing
- ready for pickup
- rider assigning
- rider assigned
- picked up
- on the way
- delivered
- restaurant rejected
- customer cancelled before confirmation
- auto-cancelled
- refund pending
- refunded
- COD delivered and paid
- bKash paid then cancelled
- free-delivery voucher applied
- percentage voucher capped by max discount
- restaurant-specific voucher accepted
- expired voucher rejected
- voucher usage limit exceeded

## Realistic Restaurant Cases

Include restaurants that are:

- open
- closed
- busy
- temporarily paused
- low-stock on some items
- different cuisines

## Realistic Menu Cases

Include:

- items with addons
- items with variants
- items without addons
- discounted items
- unavailable items
- popular items
- long item names
- special notes examples

## Realistic User Cases

Include:

- new customer
- repeat customer
- customer with multiple addresses
- active rider
- offline rider
- restaurant owner
- restaurant staff with different permission combinations

## Realistic Reporting Cases

Prepare aggregate fake data for:

- today sales
- weekly sales
- order count by status
- top-selling items
- average prep time
- rejection rate
- voucher usage breakdown

This helps build report screens before analytics APIs exist.

## Data Volume Recommendation

For UI design and operational realism, do not keep the dummy dataset too tiny.

Recommended starter volume:

- users: 20 to 40
- customers: 10 to 20
- riders: 8 to 15
- restaurants: 4 to 8
- branches: 4 to 12
- menu categories: 20 to 40
- menu items: 80 to 180
- addon groups: 20 to 40
- orders: 60 to 150
- order events: 200 to 500
- payments: 40 to 100
- staff: 8 to 20
- reviews: 20 to 60

This is enough to reveal layout and filtering issues early.

## Environment Strategy

Use three levels of fake data thinking:

## 1. Global source data

The main raw JSON files shared across apps.

## 2. Selectors or adapters

App-specific mappers that shape data for screens.

## 3. Screen fixtures only when necessary

Use screen-specific data only for highly visual prototype cases.

Do not let screen fixtures become the main data source.

## Dummy Data Ownership Rules

- Shared dummy data must remain the source of truth
- App-specific transformations should never mutate shared source objects
- If a screen needs derived fields, compute them in adapter functions

## Optimistic Update Simulation

Since you want optimistic update where needed, dummy data strategy should support rollback simulation.

Examples:

- menu item availability toggle
- favorite toggle
- cart quantity change
- store open / close switch

For sensitive flows, simulate success and failure cases:

- order accept
- order reject
- mark ready
- payment verification
- voucher validation

## Error-State Simulation

Prepare fake failure examples for:

- payment failed
- refund pending
- rider unavailable
- restaurant timeout
- missing item complaint
- support ticket open
- voucher expired
- voucher threshold not met
- voucher usage limit exceeded

This helps build resilient UI, not just pretty UI.

## Dummy Data and Performance

To support fast UI during development:

- keep arrays flat and queryable
- avoid huge nested objects
- create derived selectors instead of repeated filtering in many components
- paginate or segment large historical lists in screen adapters

## Versioning Recommendation

As documentation evolves, keep dummy data version-aware conceptually.

Example:

- `status` values should update when business rules change
- remove old fake values early before UI depends on them

## Recommended Dummy Data Utilities Later

When coding begins, create utilities like:

- `getOrderById`
- `getOrdersByRestaurant`
- `getOrdersByStatus`
- `getMenuByRestaurant`
- `getRestaurantDashboardStats`
- `getAssignmentsByRider`

These utilities should wrap shared JSON and mimic backend query behavior.

## Production-Minded Warning

Do not create fake data that is easier than reality.

Bad dummy data causes:

- weak UX decisions
- hidden edge-case bugs
- misleading confidence before backend integration

## Recommended MVP Rule

For the first phase:

- keep data local
- keep it global
- keep it realistic
- keep schema stable
- keep IDs and relations consistent

## Notes For Future Documents

This strategy should stay aligned with:

- `entities-relationships.md`
- `order-lifecycle.md`
- `order-status-rules.md`
- `restaurant-owner-web-spec.md`
- upcoming `api-contract-draft.md`
