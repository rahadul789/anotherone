# Support and Dispute Operations

## Purpose

This document defines how complaints, disputes, and exceptional operational issues are handled across the platform.

It answers:

- what support issue types exist
- who can raise which issues
- who owns investigation and resolution
- how SLA expectations should work
- when refund, compensation, or adjustment may apply

This document is the support operations source of truth for admin workflow and post-order issue handling.

## Core Principles

- support flow must be structured, not ad hoc
- every issue should have a clear owner
- operational exceptions must be traceable
- customer trust depends on fast and fair resolution
- dispute outcomes must align with payment and settlement rules

## Main Actors

- Customer
- Rider
- Restaurant
- Admin / support operations
- Finance operations when money is involved

## Support Ticket Purpose

Support ticket exists to track:

- customer complaints
- rider-reported delivery issues
- restaurant-reported operational issues
- admin investigation and resolution

## Who Can Create Support Tickets

### Customer

Can create tickets for:

- order not received
- delayed order
- wrong item
- missing item
- damaged order
- payment issue
- rider behavior issue
- restaurant quality issue

### Rider

Can create or trigger issue reports for:

- customer unreachable
- wrong address
- restaurant closed
- restaurant delayed
- unsafe delivery condition
- vehicle problem

### Restaurant

Can create or trigger issue reports for:

- rider not arriving
- item shortage after acceptance
- operational emergency
- abusive customer behavior
- payment mismatch concern

### Admin

Can create internal tickets for:

- fraud review
- financial adjustment
- repeated abuse
- dispute escalation

## Ticket Categories

Recommended core categories:

- `ORDER_DELAY`
- `ORDER_NOT_DELIVERED`
- `WRONG_ITEM`
- `MISSING_ITEM`
- `DAMAGED_ORDER`
- `PAYMENT_ISSUE`
- `REFUND_REQUEST`
- `CUSTOMER_UNREACHABLE`
- `WRONG_ADDRESS`
- `RIDER_ISSUE`
- `RESTAURANT_ISSUE`
- `QUALITY_COMPLAINT`
- `FRAUD_REVIEW`
- `SETTLEMENT_DISPUTE`

## Ticket Priority Model

Recommended priorities:

- `LOW`
- `MEDIUM`
- `HIGH`
- `CRITICAL`

## Priority Guidance

### `LOW`

- informational complaint
- non-urgent review request

### `MEDIUM`

- missing item
- wrong item
- delayed order complaint after delivery

### `HIGH`

- undelivered paid order
- COD collection dispute
- rider cash issue
- restaurant operational breakdown

### `CRITICAL`

- safety issue
- fraud risk
- active delivery emergency
- major payment conflict

## Ticket Status Model

Recommended status values:

```ts
type SupportTicketStatus =
  | "OPEN"
  | "IN_REVIEW"
  | "WAITING_FOR_INFO"
  | "RESOLVED"
  | "REJECTED"
  | "ESCALATED";
```

## SLA Recommendation

For MVP, keep SLA simple but real.

### Recommended first-response targets

- `CRITICAL`: within 5 to 10 minutes
- `HIGH`: within 15 to 30 minutes
- `MEDIUM`: within 2 hours
- `LOW`: within 24 hours

### Recommended resolution targets

- active delivery issues: same session / immediate handling
- post-delivery item issues: within 24 hours
- payment or refund issues: within 24 to 72 hours
- settlement disputes: within 2 to 5 business days

## Issue Creation Rules

## Customer complaint timing

Recommended default:

- active delivery issues can be reported during live order flow
- post-delivery complaints should be raised within a reasonable complaint window

### Suggested complaint window

- missing item / wrong item / quality issue: within 24 hours
- payment dispute: within 72 hours

## Rider issue reporting

Rider should be able to report issues during active assignment immediately.

These should not depend on support form completion only.
Use fast issue triggers in delivery app and create support records behind the scenes.

## Restaurant issue reporting

Restaurant should be able to quickly raise operational issues tied to active orders.

## Common Operational Scenarios

## 1. Customer unreachable

### Trigger

- rider reaches destination
- customer does not answer calls or messages

### Handling

1. rider attempts contact
2. system logs attempts if possible
3. rider reports issue
4. admin or support reviews
5. final decision: wait, retry, cancel, or return

### Financial impact

- refund decision depends on policy and stage
- settlement may go on hold

## 2. Wrong address

### Trigger

- rider or customer identifies location mismatch

### Handling

- admin checks whether revised location is serviceable
- business may allow continued delivery or deny based on distance and policy

### Important rule

Do not let riders privately renegotiate delivery terms outside system logic.

## 3. Restaurant closed after acceptance

### Handling

- restaurant or rider reports issue
- admin verifies
- order may be cancelled
- prepaid refund likely required
- restaurant incident should be recorded

## 4. Rider unavailable after assignment

### Handling

- rider rejects before pickup or reports issue
- system/admin reassigns rider
- if delay becomes severe, admin may cancel by policy

## 5. Wrong item delivered

### Handling

- customer raises ticket
- admin reviews order snapshot and evidence if needed
- resolution may be:
  - rejection of invalid claim
  - partial refund
  - coupon compensation
  - full refund only in severe cases

## 6. Missing item

### Handling

- customer raises ticket
- admin compares complaint with order snapshot
- likely resolution:
  - partial refund
  - compensation coupon

## 7. Damaged order

### Handling

- customer raises ticket
- admin may request proof if policy requires
- resolution depends on severity

## 8. Payment issue

### Examples

- duplicate payment concern
- payment marked failed but money deducted
- COD collection mismatch

### Handling

- support creates or escalates ticket
- finance/admin reviews payment record
- settlement adjustment or refund may follow

## 9. Settlement dispute from restaurant

### Handling

- restaurant raises concern
- admin/finance reviews settlement record
- adjustment may be applied if valid

## Resolution Types

Recommended resolution outcomes:

- `NO_ACTION`
- `APOLOGY_ONLY`
- `COUPON_COMPENSATION`
- `PARTIAL_REFUND`
- `FULL_REFUND`
- `REDELIVERY_LATER` if business supports it later
- `SETTLEMENT_ADJUSTMENT`
- `ACCOUNT_WARNING`

## Resolution Ownership

### Admin/support

- issue triage
- evidence collection
- initial decision

### Finance

- refund processing
- settlement adjustment
- COD mismatch review

### Restaurant

- factual clarification when food preparation issue is involved

### Rider

- factual clarification when delivery issue is involved

## Evidence and Audit

Support ticket may store:

- order reference
- actor statements
- call attempt notes
- photo proof if later supported
- timeline events
- resolution notes
- refund reference
- settlement adjustment reference

## Abuse Prevention

Support system should help detect repeated abuse patterns:

- customer repeatedly claiming missing items
- rider repeatedly reporting unreachable customer
- restaurant repeatedly causing rejection or closure issues

## Suggested warning signals

- repeated complaints from same account
- repeated COD failure patterns
- repeated settlement disputes from same restaurant

## Admin Workflow Recommendation

Recommended support workflow:

1. ticket created
2. priority assigned
3. owner assigned
4. evidence reviewed
5. decision made
6. refund / adjustment / resolution action executed
7. ticket closed with clear reason

## Support and Financial Linkage

Support outcomes may trigger:

- refund workflow
- settlement hold
- settlement adjustment
- rider earning adjustment if policy later supports

## Customer Communication Rules

Customer-facing communication should be:

- simple
- respectful
- not overly technical
- clear on next step

Examples:

- "We are reviewing your complaint"
- "Your refund is being processed"
- "We could not verify this claim based on the order details"

## Restaurant Communication Rules

Restaurant should see:

- dispute type
- affected order
- required action if any
- final outcome if it affects settlement

## Rider Communication Rules

Rider should see:

- issue acknowledged
- next operational instruction
- whether reassignment or closure happened

## Suggested Ticket Fields

Support ticket fields may include:

- id
- category
- priority
- status
- sourceActorType
- sourceActorId
- orderId
- restaurantId
- riderId
- customerId
- assignedAdminId
- description
- evidenceRefs
- resolutionType
- resolutionNote
- refundReference
- settlementAdjustmentReference
- createdAt
- updatedAt

## MVP Recommendation

To keep support manageable in the first version:

- standardize categories early
- standardize resolution types early
- keep active-order issue reporting fast
- route money-impact issues to admin/finance flow

## Production Recommendations

- support tickets must be first-class operational records
- active delivery issues need faster workflow than post-order complaints
- link support results to payment and settlement systems
- keep dispute outcomes audited
- use ticket data later for abuse detection and quality reporting

## Notes For Future Documents

This document must stay aligned with:

- `payment-cancellation-refund.md`
- `settlement-and-payouts.md`
- `order-lifecycle.md`
- `roles-permissions.md`
- future admin operations and realtime event docs
