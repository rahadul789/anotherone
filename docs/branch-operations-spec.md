# Branch Operations Specification

## Purpose

This document defines how branch-level operations work across the platform.

It answers:

- whether MVP should support branch-aware operations
- how branches affect orders, menus, staff, stock, and reporting
- how branch assignment should behave
- how branch-level permissions should work

This document is the branch operations source of truth.

## Main Recommendation

Use `branch-aware architecture` from the beginning, even if the first business launch starts with a small number of branches.

This is the safer direction because:

- food delivery operations are fulfilled by physical branches
- staff are usually branch-scoped
- menus and stock may differ by branch later
- serviceability and prep time are branch-sensitive

## MVP Decision

Recommended MVP:

- support branch-aware operations
- keep branch behavior simple
- use one active fulfillment branch per order
- keep menu mostly shared by restaurant, with branch-level overrides where needed later

## Branch As Operational Unit

Branch should own:

- order fulfillment
- operating hours
- serviceability coverage
- prep time
- branch-local staff assignment
- branch-level availability state

## Branch Core Concepts

Each restaurant may have:

- one branch in simple cases
- multiple branches in expanded operations

Each order must be assigned to exactly one branch for fulfillment.

## Branch Status Rules

Branch may have these operational conditions:

- active or inactive
- approved or not approved
- accepting orders or paused
- open or closed by schedule
- busy mode enabled or disabled

## Important Rule

A restaurant may be visible in browse flow only if at least one serviceable branch is currently fulfillable.

## Branch Assignment Model

## Recommended MVP Rule

When customer chooses a restaurant and checkout is validated:

- backend determines the serving branch
- one branch becomes the order fulfillment branch
- that branch is stored in the order snapshot

## Branch selection inputs

- customer location
- branch serviceability
- branch operating status
- branch prep time
- branch busy state

## Recommended selection priority

1. branch can serve customer location
2. branch is open and accepting orders
3. branch has better delivery suitability
4. branch has more appropriate prep time / load later if modeled

## Branch and Menu Model

## Recommended MVP Rule

Menu is primarily restaurant-level, but branch-level availability must be possible.

This gives the best balance:

- easier content management
- future branch flexibility
- less duplicate menu maintenance

## Menu ownership

- menu category: restaurant-level by default
- menu item: restaurant-level by default
- branch may override availability

## Future extension

Later, branch-specific pricing or branch-only menu items can be added if needed.

## Branch Stock and Availability

Branch should be able to control:

- whether branch accepts orders
- branch busy mode
- item stock availability for branch operation

## Recommended MVP Strategy

Keep a simple branch-level stock override system.

Example:

- item exists globally for restaurant
- branch can mark it unavailable locally

## Why This Is Better

- avoids copying full menu for every branch
- still supports real operational differences

## Branch Staff Model

Staff should be branch-aware by default.

## Recommended roles

- branch manager
- kitchen staff
- order desk staff

## Access rules

- staff should see only assigned branch orders unless granted wider access
- staff should manage only their branch stock and order operations unless granted wider scope

## Owner vs Branch Manager

### Restaurant Owner

- can view all owned branches
- can view all branch reports
- can manage branch staff

### Branch Manager

- can view only assigned branch by default
- can manage orders and stock for assigned branch
- may view branch-specific reports if granted

## Branch Reporting

Reports should support:

- restaurant-wide view
- branch-wise breakdown

## Recommended branch report metrics

- order count
- revenue
- average prep time
- rejection rate
- delayed orders
- top items

## Branch In Restaurant-Owner Web

Owner web should later support:

- branch selector in header or filters
- branch-aware orders filtering
- branch-wise hours management
- branch-wise availability view
- branch-wise reporting

## Recommended MVP UI rule

If restaurant has only one branch, do not force heavy branch selection UX everywhere.

Instead:

- default silently to the only branch
- reveal branch-specific controls only where useful

## Branch and Order Visibility

## Owner

- can see all branches under owned restaurant

## Branch staff

- should see only assigned branch orders by default

## Admin

- can see all branches platform-wide

## Branch and Pricing

Branch should influence:

- serviceability
- delivery estimate
- fulfillment source

Branch should not necessarily own:

- platform-wide fee rules
- platform-wide voucher rules

## Branch and Voucher Scope

For MVP:

- voucher scope is restaurant-level or global
- do not make vouchers branch-specific yet unless business requires it

This keeps the system simpler.

## Branch and Settlement

Settlement is usually restaurant-level in MVP, but branch reference should still be stored.

Reason:

- later you may need branch profitability
- later you may need branch performance comparison

## Branch and Support

Support tickets should store branch context when relevant.

Examples:

- branch closed unexpectedly
- branch repeated delay pattern
- branch-specific stock issue

## Branch Data Requirements

Branch data should include:

- id
- restaurantId
- name
- phone
- address
- lat
- lng
- acceptsOrders
- busyMode
- prepTimeMin
- approvalStatus
- isActive
- deliveryZoneIds

## Branch Operational Scenarios

## 1. Single-branch restaurant

- branch handling is mostly invisible in UI
- backend still stores branch reference

## 2. Multi-branch restaurant with same menu

- one shared menu
- different serviceability by branch
- different branch availability

## 3. Branch temporarily paused

- paused branch should not receive new orders
- if other branch can serve, customer may still order through restaurant

## 4. Branch closed unexpectedly

- admin or owner may pause branch
- serviceability updates accordingly

## API Direction

Future API contract should support:

- branch listing by restaurant
- branch detail update
- branch-scoped order filtering
- branch-scoped hours update
- branch-scoped availability update

## Dummy Data Impact

Dummy data should include:

- restaurants with one branch
- restaurants with multiple branches
- branch staff assigned to specific branch
- branch-level paused state
- branch-level item availability overrides

## Production Recommendations

- keep branch as fulfillment unit from day one
- keep menu mostly restaurant-level for MVP
- keep branch-specific availability and staff scope
- avoid branch-specific voucher complexity in MVP
- make branch filtering optional when only one branch exists

## Notes For Future Documents

This document must stay aligned with:

- `restaurant-owner-web-spec.md`
- `roles-permissions.md`
- `pricing-and-serviceability.md`
- `entities-relationships.md`
- future realtime and admin operations docs
