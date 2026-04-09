# Roles and Permissions

## Purpose

This document defines who can access what, who can perform which actions, and who owns each critical business step in the platform.

The goal is to remove ambiguity before implementation across:

- Customer app
- Delivery app
- Restaurant-owner web
- Admin web
- Backend

## Permission Design Principles

- Every action must have a clear owner
- Sensitive actions must be role-restricted
- Business-critical changes must be auditable
- Staff should get only the minimum access needed
- Admin can intervene, but high-risk admin actions should be traceable
- No role should have confusing overlapping authority without clear rules

## Role List

- Customer
- Rider
- Restaurant Owner
- Restaurant Staff
- Admin
- Super Admin

## Customer

### Description

The customer browses restaurants, places orders, tracks them, receives them, and may raise issues afterward.

### Access Scope

- Own profile
- Own saved addresses
- Own cart
- Own orders
- Own reviews
- Own payment attempts

### Allowed Actions

- Sign up, sign in, sign out
- Sign in with Google
- Sign in with phone and OTP
- Update profile details
- Add, edit, delete saved addresses
- Browse restaurants and menus
- Add items to cart
- Apply voucher if eligible
- Choose delivery address
- Choose payment method
- Place order
- Pay with bKash
- Choose cash on delivery
- Track order progress
- Cancel order before allowed cutoff
- Contact support
- Submit review after delivery
- Reorder from previous order

### Restricted Actions

- Cannot view other customers' orders
- Cannot edit restaurant menu data
- Cannot directly assign rider
- Cannot mark order as preparing or ready
- Cannot cancel after restricted stage unless admin policy allows
- Cannot change paid amount or payment verification

### Verification Rules

- Customer must have a verified phone number before placing order
- If the customer changes phone number, the new number must be OTP-verified before it becomes usable for orders

### Order Responsibilities

- Provide correct address and contact details
- Place valid order
- Remain reachable by phone
- Receive the order
- Pay for COD order on delivery

### Escalation Path

- If payment fails: retry or contact support
- If restaurant delays or rejects: support/admin may intervene
- If rider issue occurs: support/admin may intervene

## Rider

### Description

The rider handles delivery fulfillment after assignment.

### Access Scope

- Own profile
- Own assigned deliveries
- Limited restaurant pickup details
- Limited customer delivery details for active orders only
- Own earnings and delivery history

### Allowed Actions

- Sign in and sign out
- Sign in with phone and OTP
- Go online or offline
- Accept or reject delivery task
- View pickup location
- View customer delivery location for active assigned order
- Call customer or restaurant for active order
- Mark arrival at restaurant
- Confirm pickup
- Mark arrival near customer
- Confirm delivery completion
- Report issue
- View own earnings summary

### Restricted Actions

- Cannot browse full customer database
- Cannot access unassigned orders
- Cannot modify restaurant preparation state
- Cannot change item pricing
- Cannot cancel customer order directly
- Cannot issue refund
- Cannot access admin tools

### Order Responsibilities

- Reach restaurant on time
- Pick up correct order
- Deliver to correct customer
- Handle COD collection if assigned business rule requires rider collection
- Mark delivery milestones accurately

### Escalation Path

- If restaurant is closed, delayed, or unavailable: report issue
- If customer unreachable: report issue
- If accident or delivery failure: admin/support handles next action

## Restaurant Owner

### Description

The restaurant owner controls business setup, menu, operations, staff, and order handling for their restaurant or multiple branches if the system supports it.

### Access Scope

- Owned restaurant profile
- Owned branches
- Owned menu and addons
- Owned orders
- Owned staff
- Owned business analytics
- Owned settlement information

### Allowed Actions

- Create and update restaurant information
- Submit restaurant profile for admin approval
- Configure opening hours
- Configure delivery serviceability details if allowed by business model
- Manage menu categories
- Manage menu items
- Manage addon groups
- Set item availability
- Set restaurant busy status if the platform supports it
- Accept order
- Reject order with reason
- Update order preparation state
- Mark order ready for pickup
- View order history
- View sales and settlement reports
- Add and manage restaurant staff

### Restricted Actions

- Cannot access other restaurants' private data
- Cannot change platform-wide fees unless allowed
- Cannot directly refund customer
- Cannot create admin accounts
- Cannot override payment verification
- Cannot directly complete delivery
- Cannot self-approve restaurant onboarding

### Order Responsibilities

- Respond to incoming order within service-level time
- Accept only fulfillable orders
- Prepare items correctly
- Keep stock availability updated
- Hand over order properly to rider

### Escalation Path

- If order issue occurs after acceptance: request admin support
- If rider is delayed: admin/dispatch handles
- If payment mismatch happens: admin/support handles

## Restaurant Staff

### Description

Restaurant staff assist with daily operations but should not automatically get full owner-level business control.

### Access Scope

- Assigned restaurant only
- Limited operational screens
- Limited order and menu access depending on permission level

### Recommended Staff Permission Types

- Manager
- Kitchen staff
- Order desk

### Allowed Actions By Default

- View active orders
- Accept or reject orders if granted
- Update preparation progress if granted
- Mark ready for pickup if granted
- Toggle item stock if granted

### Restricted Actions By Default

- Cannot edit payout or bank settings
- Cannot add or remove owner account
- Cannot access all financial reports unless granted
- Cannot change sensitive business identity details unless granted
- Cannot manage platform settings

### Recommendation

Restaurant staff permissions should be granular, not a single all-access role.

Recommended toggles:

- canManageOrders
- canManageMenu
- canManageStock
- canViewReports
- canManageStaff
- canManageStoreProfile

## Admin

### Description

Admin runs platform operations and can intervene when normal flows break.

### Access Scope

- All platform data necessary for operations
- Restaurants
- Riders
- Customers
- Orders
- Payments
- Support tickets
- Reports
- Zone and fee settings

### Allowed Actions

- View and search all orders
- Monitor live order statuses
- Cancel order under policy rules
- Reassign rider
- Suspend restaurant or rider if necessary
- View payment records
- Trigger refund workflow according to policy
- Handle disputes and support tickets
- Manage restaurant approvals
- Manage rider approvals
- Manage customer complaints
- Configure promotions if that becomes part of admin scope

### Restricted Actions

- Should not directly edit financial history records without audit logging
- Should not manually alter order totals without trace
- Should not delete critical business records permanently in normal operations

### Order Responsibilities

- Oversee exceptional cases
- Resolve delivery failures
- Resolve fraud or abuse cases
- Maintain operational continuity

### Escalation Path

- If business-critical incident happens, escalate to super admin or leadership

## Super Admin

### Description

Super admin has highest-level system and business authority.

### Access Scope

- Full platform control
- Admin management
- System-wide configuration
- Sensitive audit visibility
- Settlement and payout configuration

### Allowed Actions

- Create and manage admin accounts
- Configure platform-wide rules
- Manage global fee logic
- Manage settlement logic
- Access audit logs
- Access all business reports
- Lock or unlock critical entities
- Override certain policies in exceptional circumstances

### Restricted Actions

- Even super admin actions should remain audited
- Destructive actions should require confirmation and traceability

## Permission Matrix By Business Area

### Authentication and Profile

- Customer: own profile only
- Rider: own profile only
- Restaurant Owner: own business and own profile
- Restaurant Staff: own staff profile and assigned operational scope
- Admin: platform operational scope
- Super Admin: full scope

### Order Management

- Customer: place, track, limited cancel
- Rider: delivery milestones for assigned orders only
- Restaurant Owner: accept, reject, prepare, ready
- Restaurant Staff: order actions only if granted
- Admin: monitor, intervene, cancel, reassign
- Super Admin: full override with audit

### Menu Management

- Customer: view only
- Rider: no access
- Restaurant Owner: full owned menu access
- Restaurant Staff: partial or full based on permission
- Admin: view, limited moderation if needed
- Super Admin: full override

### Payments and Refunds

- Customer: initiate payment, view own payment result
- Rider: COD collection status if required by flow
- Restaurant Owner: view settlement-facing information only
- Restaurant Staff: usually no refund control
- Admin: refund workflow control
- Super Admin: full financial policy control

### Reports and Analytics

- Customer: own order history only
- Rider: own earnings and delivery history
- Restaurant Owner: own store performance
- Restaurant Staff: limited based on permission
- Admin: platform operations and reports
- Super Admin: all reports and strategic reporting

## Sensitive Actions That Must Be Audited

- Order cancellation after confirmation
- Refund initiation and completion
- Rider reassignment after pickup issue
- Manual payment reconciliation
- Restaurant suspension
- Rider suspension
- Admin account creation
- Staff permission changes
- Store bank or payout detail changes

## Recommended Access Model

Use role-based access control with scoped permissions.

Recommended structure:

```ts
type Role =
  | "CUSTOMER"
  | "RIDER"
  | "RESTAURANT_OWNER"
  | "RESTAURANT_STAFF"
  | "ADMIN"
  | "SUPER_ADMIN";

type Permission =
  | "order.read.assigned"
  | "order.read.owned"
  | "order.accept"
  | "order.reject"
  | "order.prepare.update"
  | "order.ready.mark"
  | "order.cancel.admin"
  | "menu.manage"
  | "store.manage"
  | "staff.manage"
  | "reports.view"
  | "payments.view"
  | "refund.manage";
```

## Production Recommendation

Do not rely only on frontend role checks.

Always enforce permissions in backend middleware and service layer:

- Frontend for UI visibility
- Backend for real security
- Audit logs for sensitive actions

## Notes For Future Documents

This permission model must stay consistent with:

- order lifecycle rules
- status transition rules
- payment and refund policies
- restaurant-owner web feature list
- admin operations design
