# Payment, Cancellation, and Refund Rules

## Purpose

This document defines how money-related flow works in the platform and how cancellation and refund decisions should be handled.

It answers:

- How bKash and COD orders behave
- When an order can be cancelled
- Who can cancel at each stage
- When refund is required
- When refund is not required
- Which actions must be audited

This document is a business policy document and should stay aligned with backend implementation, support workflow, and admin operations.

## Payment Methods In Scope

- bKash
- Cash on Delivery (COD)

## Core Principles

- Payment must always be verified on backend
- Cancellation policy must be stage-aware
- Refund policy must be tied to payment capture state
- Operational actions must not silently change financial truth
- Exceptional cases must be auditable

## Payment Model Overview

## 1. bKash

### Nature

- Digital prepaid flow
- Customer attempts payment during checkout
- Order should move into active restaurant flow only after backend verification

### Business implication

- Lower fake-order risk than COD
- Requires payment verification and refund handling

## 2. COD

### Nature

- No money collected at checkout
- Cash is collected at delivery completion

### Business implication

- Higher fake-order and failed-delivery risk
- Simpler checkout experience
- No standard refund needed if delivery never completed

## bKash Payment Flow

## Stage 1: Customer chooses bKash

- Customer selects bKash in checkout
- System creates or prepares payment attempt context

## Stage 2: Gateway initiation

- Customer is redirected to or connected with bKash payment flow
- Gateway returns success, failure, cancellation, or timeout behavior

## Stage 3: Backend verification

- Backend verifies payment with trusted gateway response
- Frontend callback alone is not sufficient

## Stage 4: Result handling

### If verified successful

- paymentStatus becomes `PAID`
- order may proceed into restaurant confirmation flow

### If failed

- paymentStatus becomes `FAILED`
- order must not appear as a valid active restaurant order

### If uncertain or timeout

- payment remains unresolved until verification completes
- order should not proceed into active fulfillment until resolved

## COD Payment Flow

## Stage 1: Customer chooses COD

- Customer selects COD during checkout
- No digital payment capture happens

## Stage 2: Order proceeds

- order goes directly into restaurant confirmation flow
- paymentStatus becomes `COD_PENDING`

## Stage 3: Delivery completion

- Rider delivers order
- Rider collects cash if that is the business model
- System marks paymentStatus as `PAID` after delivery confirmation and cash collection confirmation

## Stage 4: Failed collection handling

If the rider could not collect cash but the order reached the customer:

- do not silently mark payment as paid
- mark issue for admin review
- use explicit reconciliation flow later if needed

## Cancellation Philosophy

- Cancellation rules must depend on order stage
- Customer freedom should be balanced with business loss prevention
- Restaurant should not have unlimited post-acceptance cancellation power
- Rider should report issues, not directly cancel customer orders
- Admin handles exception-heavy cancellations

## Cancellation Ownership By Role

## Customer

### Default recommendation

- Can cancel before restaurant acceptance
- Cannot cancel freely after restaurant acceptance

### Optional advanced policy

- Allow a very short grace period after acceptance only if preparation has not started

## Restaurant

### Allowed

- Reject only during restaurant confirmation stage

### Not allowed

- Restaurant should not directly cancel after acceptance
- After acceptance, the restaurant must escalate problem to admin

## Rider

### Allowed

- Can reject assignment before pickup
- Can report delivery issue

### Not allowed

- Should not directly cancel customer order
- Should not control refund decisions

## Admin

### Allowed

- Can cancel at almost any stage when policy or operational necessity requires
- Must record reason
- Must trigger follow-up financial actions when applicable

## Cancellation Windows By Order Stage

## 1. Before payment verification completes

### bKash

- If payment not verified yet, order should not proceed
- If customer exits or fails payment, order may close without refund because money was not captured

### COD

- Normal checkout abandonment means no order

## 2. `PENDING_RESTAURANT_CONFIRMATION`

### Customer cancellation

- Allowed by default

### Restaurant rejection

- Allowed

### Admin cancellation

- Allowed

### Refund implication

- If bKash prepaid and captured: refund required
- If COD: no refund needed

## 3. `RESTAURANT_CONFIRMED`

### Customer cancellation

- Normally not allowed

### Admin cancellation

- Allowed in exceptional or policy-defined cases

### Refund implication

- If admin cancels prepaid order: refund usually required
- If cancellation is due to customer fraud or abuse, refund policy may differ

## 4. `PREPARING`

### Customer cancellation

- Not allowed by default

### Restaurant cancellation

- Not direct; must escalate to admin

### Admin cancellation

- Allowed if severe issue exists

### Refund implication

- Usually refund for prepaid if platform or restaurant cannot fulfill
- COD order closes without refund because no money collected

## 5. `READY_FOR_PICKUP`

### Customer cancellation

- Not allowed

### Admin cancellation

- Only exceptional

### Refund implication

- Prepaid refund usually required if platform cannot complete delivery

## 6. After pickup: `PICKED_UP`, `ON_THE_WAY`, `ARRIVED_AT_CUSTOMER`

### Customer cancellation

- Not allowed

### Rider cancellation

- Not allowed directly

### Admin cancellation

- Exceptional only, usually due to delivery failure, fraud, safety, or unreachable customer

### Refund implication

- Depends on failure reason and business policy

## 7. `DELIVERED`

- Cancellation no longer applies
- Post-delivery complaint and compensation flow may still apply

## Refund Policy By Payment State

## When refund is generally required

- bKash payment captured successfully
- order later gets cancelled by restaurant, system, or admin
- delivery fails and policy supports refund
- duplicate charge or payment error occurs

## When refund is generally not required

- COD order that never collected cash
- bKash payment attempt failed and was never captured
- customer abuse or fraud case where policy denies refund

## Refund Policy By Cancellation Reason

## 1. Restaurant rejected after prepaid success

- Refund required

## 2. Auto-cancel due to no restaurant response after prepaid success

- Refund required

## 3. Platform or rider delivery failure after prepaid success

- Refund usually required
- Partial or full refund depends on outcome and support policy

## 4. Customer changes mind before restaurant acceptance on prepaid order

- Refund required if payment was captured

## 5. Customer unreachable after pickup

- Business policy needed
- Do not assume automatic full refund
- This may become support-led decision

## 6. Wrong or missing item complaint after delivery

- Usually not automatic full refund
- Admin investigates
- Possible partial refund, coupon compensation, or rejection of claim

## Full vs Partial Refund

## Full refund recommended when

- order never fulfilled
- restaurant rejected order
- payment captured but no valid order completion happened
- system or operational failure made order impossible to complete

## Partial refund may apply when

- missing item
- wrong addon
- major quality issue on part of the order
- promo or fee adjustment after complaint resolution

## Refund Workflow

## Stage 1: Refund trigger

- Order cancellation or complaint outcome creates refund need

## Stage 2: Admin or system initiates refund

- paymentStatus becomes `REFUND_PENDING`
- refund reason and actor must be recorded

## Stage 3: Gateway or finance completion

- refund is processed
- paymentStatus becomes `REFUNDED`

## Stage 4: User communication

- customer is notified that refund is completed or in progress

## Important production rule

Refund state must not be hidden inside generic order notes.
It must be explicit in payment records and event logs.

## Recommended Policy For COD

COD has different risk than prepaid.

### If order is cancelled before delivery

- no refund needed

### If rider delivers but cash issue exists

- do not treat it as normal refund flow
- treat it as collection failure or reconciliation case

### If customer claims payment issue after COD

- support and admin investigation required

## Chargeback / Dispute Readiness

Even if initial bKash integration is simple, keep records for:

- payment attempt time
- payment verification result
- gateway reference
- refund reference
- actor who initiated refund

This will matter later for dispute resolution and accounting.

## Recommended Business Rules For MVP

To keep the first version controlled and operationally safe:

1. Customer can cancel only before restaurant acceptance
2. Restaurant can reject only before acceptance
3. After acceptance, only admin can cancel
4. Rider can reject assignment before pickup, but cannot cancel the order
5. Prepaid cancellation triggers refund workflow
6. COD cancellation before delivery does not trigger refund
7. All exceptional money actions require audit logging

## Abuse Prevention Recommendations

Because COD increases fake-order risk, plan for these later:

- repeated cancellation tracking
- suspicious customer flags
- COD eligibility limitation for abusive accounts
- address verification confidence

## Audit Requirements

The following actions must create explicit audit events:

- payment verification success
- payment verification failure
- refund initiation
- refund completion
- admin cancellation
- restaurant rejection
- delivery failure closure
- manual reconciliation

## Customer Communication Rules

Customer-facing messaging must be simple and trust-building.

Examples:

- "Payment successful, waiting for restaurant confirmation"
- "Payment failed, please try again"
- "Order cancelled and refund is being processed"
- "Refund completed"
- "Cash payment due on delivery"

Do not expose raw internal financial states directly as-is.

## Production Recommendations

- Keep payment logic isolated from general order UI logic
- Store payment attempts as first-class records
- Build cancellation policy as backend-enforced rules
- Make refund handling explicit and auditable
- Let admin tools focus on exceptional financial cases, not only successful orders

## Notes For Future Documents

This document must stay aligned with:

- `order-lifecycle.md`
- `order-status-rules.md`
- `roles-permissions.md`
- `entities-relationships.md`
- admin operations design
