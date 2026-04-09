# Restaurant Owner Web Specification

## Purpose

This document defines the product scope, modules, pages, workflows, and UX expectations for the Restaurant-owner web application.

It answers:

- What the restaurant-owner web should do
- Which users will use it
- Which modules it should contain
- Which pages and routes it needs
- What each page should show
- Which actions are business-critical
- Which UI behaviors are expected

This document is a product and implementation planning specification, not a code document.

## Product Goal

The Restaurant-owner web should help restaurant businesses manage orders, menu, availability, staff, and performance efficiently.

The product should feel:

- fast
- modern
- easy to understand
- operationally reliable
- visually polished

## Primary Users

- Restaurant Owner
- Restaurant Manager
- Kitchen Staff
- Order Desk Staff

## Main Business Goals

- Respond to incoming orders quickly
- Prevent missed or late orders
- Keep menu and stock accurate
- Make daily operations simple
- Give the owner clear visibility into performance
- Reduce operational confusion for staff

## Product Principles

- Order handling must be obvious and fast
- Important actions should be available within one or two clicks
- UI should reduce stress during busy periods
- Data density should be balanced with readability
- The app should feel alive, modern, and trustworthy
- Motion should support understanding, not distract

## Access Model

The web app should support at least:

- Restaurant Owner
- Restaurant Staff with granular permissions

The UI should hide or disable actions based on permission scope.
However, backend must remain the final authority.

## Core Modules

1. Authentication
2. Dashboard
3. Orders
4. Menu Management
5. Inventory / Availability Control
6. Customers
7. Reviews
8. Reports
9. Staff Management
10. Store Settings
11. Notifications / Alerts

## Recommended MVP Scope

For the first operational version, prioritize:

1. Authentication
2. Dashboard
3. Orders
4. Menu Management
5. Availability Control
6. Reports
7. Store Settings
8. Staff Management

The following can be lighter in MVP:

- Customers
- Reviews
- Notifications center

## Navigation Structure

Recommended sidebar items:

1. Dashboard
2. Orders
3. Menu
4. Availability
5. Reports
6. Reviews
7. Staff
8. Store Settings

Optional later:

- Customers
- Campaigns
- Payouts / Settlements
- Support

## Route Map

Recommended routes:

```txt
/login
/forgot-password

/dashboard
/orders
/orders/:orderId

/menu
/menu/categories
/menu/items
/menu/addons
/menu/items/new
/menu/items/:itemId/edit

/availability

/reports
/reports/sales
/reports/orders
/reports/items
/reports/settlements

/reviews

/staff
/staff/new
/staff/:staffId

/settings
/settings/store-profile
/settings/hours
/settings/branch
/settings/payment-info
/settings/payouts
```

## Authentication Module

### Purpose

Allow restaurant owner and authorized staff to securely log in.

### Required screens

- Login
- Forgot password

### Required behavior

- Role-aware redirect after login
- Session persistence
- Proper unauthorized handling

### UI notes

- Clean and premium, not generic admin-looking
- Strong brand expression
- Simple and distraction-free

## Dashboard Module

### Purpose

Give a quick operational overview of the restaurant.

### Primary user need

- See what needs attention immediately
- Understand today’s performance
- Know if store is open, busy, or at risk

### Recommended dashboard sections

- Today summary cards
- Live order summary
- Quick actions
- Revenue snapshot
- Popular items
- Recent reviews
- Operational alerts

### Recommended dashboard cards

- Today orders
- Today revenue
- Average prep time
- Rejected orders
- Pending confirmation count
- Ready for pickup count

### Recommended quick actions

- Open / close store
- Mark busy mode
- Add item
- View incoming orders

### Important production requirement

Incoming order visibility should be strong and impossible to miss.

## Orders Module

### Purpose

This is the most critical module.
It manages incoming orders and active order operations.

### Main subviews

- All orders
- Pending confirmation
- Preparing
- Ready for pickup
- Completed
- Cancelled / rejected

### Recommended order list behavior

- Filter by status
- Search by order code or customer phone
- Sort by newest first for active flow
- Highlight urgent orders
- Show timers for pending confirmation and prep age

### Order card / row should show

- Order code
- Customer name
- Time placed
- Current status
- Payment method
- Total amount
- Item count
- Prep estimate
- Branch if multi-branch exists

### Order details page should show

- Full item list
- Addons and notes
- Customer snapshot
- Delivery address snapshot
- Payment info
- Timeline
- Rider info if assigned
- Action buttons based on current stage

### Critical actions

- Accept order
- Reject order with reason
- Mark preparing
- Mark ready for pickup

### Important production requirement

The order operations experience must be optimized for speed under pressure.

### UX recommendation

For active orders, prefer sticky action bar or clearly visible action panel.

## Menu Management Module

### Purpose

Allow restaurant to manage menu structure and pricing.

### Main subviews

- Categories
- Items
- Addons

### Category management

Should allow:

- create category
- rename category
- reorder category
- enable / disable category

### Menu item management

Should allow:

- add item
- edit item
- delete or archive item
- upload image
- set price
- set discount price
- attach category
- attach addon groups
- toggle availability

### Addon management

Should allow:

- create addon group
- add options
- set min and max selection
- set required vs optional
- toggle active state

### Important production requirement

Changes in menu and availability should reflect fast, but historical orders must remain unchanged because of snapshot strategy.

## Availability Module

### Purpose

Give fast controls for operational availability without editing full menu data.

### Main use cases

- open / close store
- enable busy mode
- toggle item stock quickly
- temporary stop accepting orders

### Recommended sections

- store availability controls
- quick stock control list
- out-of-stock items list
- scheduled pause if needed later

### Important production requirement

This page should be optimized for speed and low friction during high-pressure hours.

## Reports Module

### Purpose

Give restaurant owner business visibility.

### Recommended report sections

- sales summary
- order volume
- order status breakdown
- top-selling items
- low-performing items
- average preparation time
- rejection rate
- expected payout
- settlement on hold
- adjusted or refunded impact

### Recommended filters

- today
- last 7 days
- last 30 days
- custom date range

### Important production recommendation

For MVP, use practical charts and tables.
Avoid heavy analytics complexity too early.

## Reviews Module

### Purpose

Allow owner to monitor customer feedback.

### Recommended content

- rating summary
- latest reviews
- low-rating highlight
- order-linked review context

### Optional actions

- internal note
- support escalation shortcut

## Staff Module

### Purpose

Allow owner to manage restaurant staff access.

### Required capabilities

- add staff
- deactivate staff
- assign role title
- assign permissions
- view current staff

### Recommended permissions toggles

- canManageOrders
- canManageMenu
- canManageStock
- canViewReports
- canManageStaff
- canManageStoreProfile

### Important production requirement

Never make all staff full-admin by default.

## Store Settings Module

### Purpose

Manage business identity and operational settings.

### Recommended sections

- store profile
- branch details
- operating hours
- contact info
- delivery preparation defaults
- payout or payment-facing information if needed later

## Finance and Payout Visibility

### Purpose

Help restaurant owner understand what money is expected, on hold, or already paid out.

### Recommended MVP visibility

- expected payout summary
- paid-out summary
- on-hold settlement amount
- recent settlement entries

### Important rule

Restaurant owner should be able to view payout-facing information, but not control platform-side finance actions directly.

### Store profile fields

- restaurant name
- description
- cuisine tags
- logo
- cover image
- support phone

### Hours fields

- daily open / close
- closed day toggle
- special holiday override later

## Customers Module

### MVP recommendation

Keep this light in the first version.

### Possible content

- repeat customers
- recent customers
- customer order count

### Restriction

Do not expose more personal data than operationally needed.

## Notifications and Alerts

### Purpose

Help operators notice urgent events immediately.

### Must-have alerts

- new order received
- pending confirmation nearing timeout
- rider arrived
- support-worthy issue if integrated later

### UX notes

- use sound carefully
- use motion carefully
- strong visual emphasis for urgent orders
- avoid alert fatigue

## UI / UX Direction

### Design style

- colorful but disciplined
- premium modern restaurant-tech feel
- friendly and energetic
- high contrast for operational clarity
- soft rounded shapes
- card-driven layout with strong hierarchy

### Color direction

- bright, warm, appetizing palette
- avoid dull enterprise-only feeling
- use accent color intentionally for actions and alerts

### Typography direction

- clean but expressive
- modern hierarchy
- large enough for fast scanning

### Motion direction

- smooth page transitions
- subtle live-state pulses for urgent items
- delightful but quick transitions for toggles and confirmation states
- micro-animations on successful actions

### Important design rule

Beauty must support usability.
The busy order screen should always prioritize speed and clarity over decoration.

## Performance Expectations

### Frontend

- avoid rerendering whole order lists on small updates
- use store selectors carefully
- paginate historical data
- debounce search
- lazy-load heavier report views
- keep modal logic lightweight

### UX performance

- fast initial render
- instant-feeling interaction
- visible feedback for every action
- optimistic updates only where safe

## Recommended State Boundaries

Suggested frontend domains:

- auth
- dashboard
- orders
- menu
- availability
- reports
- staff
- settings

This separation will help reduce unnecessary rerenders later.

## Recommended Dummy Data Needs

To build this app with realistic fake data, prepare:

- restaurant profile
- branch info
- staff list
- menu categories
- menu items
- addon groups
- active orders
- order history
- dashboard stats
- review samples
- report aggregates

## Daily Operational Workflow

### Owner / manager typical daily flow

1. Login
2. Check dashboard summary
3. Confirm store is open
4. Monitor incoming orders
5. Accept or reject incoming orders quickly
6. Track preparation and ready state
7. Manage stock outages if needed
8. Review day performance
9. Adjust menu or hours if needed

### Kitchen / order desk typical flow

1. Login
2. Open orders module directly
3. Handle incoming orders
4. Mark preparing
5. Mark ready for pickup
6. Update stock if needed

## Critical MVP User Stories

- As an owner, I can log in and see today’s business summary
- As an owner, I can see incoming orders immediately
- As an operator, I can accept or reject an order quickly
- As an operator, I can mark an order as preparing and ready
- As an owner, I can manage menu categories and items
- As an owner, I can quickly mark items unavailable
- As an owner, I can view sales and order trends
- As an owner, I can manage staff permissions

## Out Of Scope For Initial Build

To keep MVP focused, these can wait:

- deep CRM tools
- complex marketing automation
- advanced finance dashboards
- multi-language content management
- very advanced branch orchestration

## Production Recommendations

- Build orders module first inside the web app
- Make incoming order handling the strongest UX path
- Treat availability controls as a first-class operational tool
- Keep menu editing flexible but not overcomplicated
- Use role-aware UI from the beginning
- Design with future multi-branch support in mind

## Notes For Future Documents

This spec should stay aligned with:

- `roles-permissions.md`
- `order-lifecycle.md`
- `order-status-rules.md`
- `entities-relationships.md`
- `payment-cancellation-refund.md`
