# Order Lifecycle

## Purpose

This document defines the complete end-to-end lifecycle of an order across the platform.

It answers:

- What happens from order placement to completion
- Which actor owns each step
- What the system should do automatically
- Where exceptions and decisions can happen

This document is business-flow focused.
Detailed status naming and transition constraints will be finalized in `order-status-rules.md`.

## Actors In The Lifecycle

- Customer
- System
- Restaurant
- Rider
- Admin
- Payment gateway

## Lifecycle Overview

1. Customer discovers restaurant and menu
2. Customer builds cart
3. Customer selects address and payment method
4. Customer places order
5. Payment is processed if required
6. Restaurant receives order request
7. Restaurant accepts or rejects order
8. Restaurant prepares order
9. System assigns rider
10. Rider reaches restaurant
11. Rider picks up order
12. Rider delivers order
13. Customer receives order
14. Payment and settlement are finalized
15. Review, support, refund, or issue resolution may happen afterward

## Stage 1: Discovery

### Primary actor

- Customer

### Flow

- Customer opens app
- Customer allows location access or selects address manually
- System shows nearby or serviceable restaurants
- Customer browses categories, restaurant cards, deals, and menus

### System responsibility

- Show only currently serviceable restaurants
- Respect opening hours
- Respect temporary unavailability
- Show estimated delivery time and fees

### Important production rule

Do not show a restaurant as orderable if:

- it is closed
- it is out of delivery range
- it is paused by admin
- it is not accepting orders

## Stage 2: Cart Building

### Primary actor

- Customer

### Flow

- Customer adds menu items
- Customer selects variants or addons if any
- Customer adds notes if needed
- Customer updates quantity
- Customer sees cart summary

### System responsibility

- Validate item availability
- Calculate subtotal
- Apply discount if valid
- Calculate delivery fee
- Calculate service fee if used
- Calculate final total

### Important production rule

The cart is editable.
The order is not yet committed.

## Stage 3: Checkout Preparation

### Primary actor

- Customer

### Flow

- Customer selects delivery address
- Customer confirms phone number
- Customer selects payment method: bKash or COD
- Customer reviews final amount and estimated delivery time
- Customer taps place order

### System responsibility

- Revalidate cart before final submission
- Revalidate restaurant serviceability
- Revalidate menu item availability
- Freeze checkout totals for the order snapshot

### Important production rule

Final checkout validation must happen at submission time, not only when cart was built.

## Stage 4: Checkout Session Creation

### Primary actor

- System

### Flow

- System creates checkout session
- System stores validated snapshots for items, customer, address, restaurant, and pricing
- System stores selected payment method
- System marks the session as ready for payment or conversion

### Created business state

- Checkout session exists
- Active order may or may not exist yet depending on payment method
- Restaurant is not notified yet for unpaid bKash flow

### Important production rule

After checkout session creation, displayed item names, prices, and address should come from snapshot data, not live mutable menu/profile data.

## Stage 5: Payment Processing

## A. bKash Flow

### Primary actors

- Customer
- Payment gateway
- System

### Flow

- Customer initiates bKash payment
- System redirects or starts gateway flow
- Gateway returns success, failure, or timeout result
- System verifies result

### Outcomes

- If successful:
  - checkout session converts into active order
  - active order then proceeds to restaurant confirmation
- If failed:
  - active order should not be created
- If timeout / uncertain:
  - system marks payment as unresolved and must not create active order until verification succeeds

### Important production rule

Never trust only frontend payment callback.
Always verify payment on backend.

## B. COD Flow

### Primary actors

- Customer
- System

### Flow

- Customer selects COD
- No payment is collected at checkout
- Checkout session converts directly to active order after validation
- Active order proceeds to restaurant confirmation

### Important production rule

COD creates fulfillment risk.
Later, customer abuse controls may be needed for repeated fake orders.

## Stage 6: Restaurant Confirmation Window

### Primary actors

- Restaurant
- System

### Flow

- Active order exists
- Restaurant receives new order notification
- Order appears in active incoming orders list
- Restaurant reviews items, notes, and address summary
- Restaurant accepts or rejects order within a defined response time

### Restaurant can do

- Accept order
- Reject order with reason

### Restaurant cannot do at this stage

- Change item price
- Partially edit the order silently
- Accept unavailable items and fix later without trace

### Possible outcomes

#### Outcome 1: Accepted

- Order moves to confirmed / preparing pipeline
- Customer is notified

#### Outcome 2: Rejected

- Order closes
- Customer is notified with reason if appropriate
- Refund workflow starts if prepaid

#### Outcome 3: No response in time

- System auto-cancels according to business policy
- Customer is notified
- Refund workflow starts if prepaid

### Important production rule

Restaurant response time should be measurable and reportable in admin analytics.

## Stage 7: Preparation

### Primary actor

- Restaurant

### Flow

- Restaurant starts preparing order
- Restaurant may update estimated ready time if allowed
- Kitchen prepares items

### System responsibility

- Show progress to customer
- Keep dispatch logic informed
- Prepare rider assignment timing based on estimated readiness

### Important production rule

Rider assignment should not be too early or too late.
Dispatch timing should consider prep time and distance.

## Stage 8: Rider Assignment

### Primary actors

- System
- Rider
- Admin in exceptional cases

### Flow

- System looks for suitable nearby rider
- Rider gets delivery request
- Rider accepts or rejects assignment

### System assignment considerations

- Distance to restaurant
- Rider online status
- Rider active load
- Area / zone
- Potential service-level impact

### Possible outcomes

#### Outcome 1: Rider accepts

- Rider is attached to order
- Customer and restaurant can see assignment status

#### Outcome 2: Rider rejects

- System offers task to another rider

#### Outcome 3: No rider available

- System keeps retrying within policy
- Admin may intervene if delay exceeds threshold

### Important production rule

The restaurant should not need to manually find riders in the normal flow.
Dispatch should be system-managed with admin support only when needed.

## Stage 9: Order Ready For Pickup

### Primary actor

- Restaurant

### Flow

- Restaurant marks order as ready
- System prioritizes immediate pickup if rider not already near

### System responsibility

- Notify assigned rider
- Update customer tracking

### Important production rule

If the restaurant marks ready too early or too late repeatedly, this should become visible in operations reporting.

## Stage 10: Rider Arrives At Restaurant

### Primary actor

- Rider

### Flow

- Rider reaches restaurant
- Rider marks arrival
- Restaurant hands over correct package

### Restaurant responsibility

- Verify order code
- Hand over correct packed items

### Rider responsibility

- Confirm correct order before pickup

### Important production rule

Pickup handover should be traceable by order code and rider identity.

## Stage 11: Pickup Confirmation

### Primary actors

- Rider
- Restaurant

### Flow

- Rider confirms pickup
- Restaurant considers order handed over
- Customer sees order is on the way

### Important production rule

After pickup, restaurant can no longer reject the order.
Any issue after this point becomes a support or admin resolution case.

## Stage 12: Last-Mile Delivery

### Primary actor

- Rider

### Flow

- Rider travels to customer location
- Rider may call customer if needed
- Customer tracks live progress if live tracking exists

### Possible complications

- Customer unreachable
- Wrong address
- Rider delayed
- Delivery accident or vehicle issue
- Unsafe conditions

### Admin involvement

- Required for unresolved delivery exception handling

## Stage 13: Rider Arrives At Customer

### Primary actors

- Rider
- Customer

### Flow

- Rider reaches destination
- Rider contacts customer if needed
- Customer receives order

### For COD

- Rider collects payment if business model uses rider cash collection

### Important production rule

Delivery cannot be marked completed if COD cash collection is still unresolved, unless specific policy allows post-reconciliation.

## Stage 14: Delivery Completion

### Primary actors

- Rider
- System
- Customer optionally

### Flow

- Rider marks delivered
- System marks order complete
- Customer receives completion notification
- Review prompt may be shown later

### Completion effects

- Order moves to history
- Operational tracking ends
- Settlement pipeline may begin

### Important production rule

Completion timestamp must be auditable because it affects support, SLA, and settlement.

## Stage 15: Post-Order Activities

### Customer actions

- Rate order
- Review restaurant
- Raise support complaint
- Reorder

### Admin actions

- Handle complaint
- Investigate refund claim
- Review fraud or abuse

### Restaurant actions

- View order outcome in history and reports

## Exception Flows

## 1. Payment Failure

### When it can happen

- During bKash payment
- During gateway callback uncertainty

### Handling

- Active order should not reach restaurant as a valid incoming order until payment is verified
- Customer should get retry path
- Admin may need visibility for unresolved cases

## 2. Restaurant Rejection

### Reasons may include

- Item unavailable
- Restaurant too busy
- Store closing
- Operational issue

### Handling

- Order closes
- Customer notified
- Refund starts if prepaid

## 3. Auto-Cancellation Due To No Restaurant Response

### Handling

- System cancels after timeout
- Customer notified
- Refund starts if prepaid

## 4. No Rider Available

### Handling

- System keeps assigning
- Customer may see delayed state
- Admin escalation if threshold exceeded
- Business policy decides whether order continues or cancels

## 5. Customer Cancels

### Recommended default rule

- Allowed before restaurant confirmation
- Restricted after restaurant has begun fulfillment

### Handling

- If prepaid, refund depends on policy and stage
- If COD, close order directly if allowed

## 6. Rider Fails To Deliver

### Possible reasons

- Customer unreachable
- Wrong location
- Safety issue
- Technical issue

### Handling

- Rider reports issue
- Admin decides retry, return, cancel, or alternate resolution

## 7. Wrong / Missing Item Complaint

### Handling

- Customer raises support ticket
- Admin investigates
- Refund or compensation may be applied according to policy

## Ownership Summary By Stage

- Discovery: customer + system
- Cart: customer + system
- Checkout validation: customer + system
- Checkout session creation: system
- Payment: customer + gateway + system
- Active order creation: system
- Confirmation: restaurant + system
- Preparation: restaurant
- Dispatch: system + rider
- Pickup: rider + restaurant
- Delivery: rider
- Exception resolution: admin
- Post-order support: admin + customer + restaurant where needed

## Production Recommendations

- Keep each lifecycle stage visible in admin operations
- Track timestamps for every critical milestone
- Maintain event log for all critical actions
- Do not depend on frontend-only state for important transitions
- Separate normal flow from exception flow clearly
- Build customer trust through transparent progress messaging

## Notes For Future Documents

This lifecycle must remain consistent with:

- `roles-permissions.md`
- `order-status-rules.md`
- `payment-cancellation-refund.md`
- restaurant-owner operational UX
