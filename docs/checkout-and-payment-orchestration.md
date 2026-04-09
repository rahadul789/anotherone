# Checkout and Payment Orchestration

## Purpose

This document defines the exact orchestration flow from checkout submission to active order creation.

It resolves ambiguity around:

- when an order actually becomes active
- when restaurant can see the order
- how bKash and COD differ
- how verified phone requirement affects checkout
- how retries and payment failures should be handled

This document should be treated as the source of truth for checkout sequencing.

## Core Decision

Do not expose unpaid bKash orders to restaurants as active incoming orders.

Recommended orchestration model:

1. Customer prepares checkout
2. Backend validates checkout
3. Backend creates a `checkout session` or `order intent`
4. Payment happens if needed
5. Only after payment verification or COD validation, backend creates the active order
6. Restaurant receives the order only after the active order exists

## Why This Approach Is Better

- prevents fake unpaid orders from reaching restaurants
- avoids duplicate restaurant notifications
- keeps payment retry flow clean
- separates checkout intent from fulfillment order
- keeps reporting cleaner

## Main Concepts

## 1. Checkout Session

Temporary pre-order state used during checkout and payment.

### Purpose

- hold validated checkout data
- hold pricing snapshot candidate
- hold selected address
- hold payment method
- hold verification state
- coordinate payment flow before order activation

### Lifecycle

- created at final checkout submission
- expires after short timeout if unused
- converted into active order after success path

## 2. Active Order

Real fulfillment order that restaurants, riders, and admin operate on.

### Important rule

Restaurant sees only active orders, never incomplete checkout sessions.

## Verified Phone Requirement

## Customer rule

- customer may sign in with Google or phone
- order placement requires a verified phone number
- if phone is missing, customer must add and verify it before checkout can complete
- if phone changed recently, only the newly verified number is valid for new orders

## Non-customer rule

- rider, restaurant owner, restaurant staff, admin, and super admin use phone-number-based auth only
- OTP verification is required for phone-based registration or sensitive number change

## Checkout Preconditions

Before checkout session creation, backend must validate:

- authenticated user exists
- customer account is active
- customer has verified phone number
- selected address exists and belongs to customer
- selected address contains valid coordinates
- restaurant is active and serviceable
- branch is accepting orders
- items are available
- selected variant selections are valid
- selected addon selections are valid
- totals are recalculated on backend
- payment method is allowed

## Address Rule

- customer may save up to 3 addresses
- every order must use one validated address snapshot
- coordinates are mandatory because map-based delivery is part of the product

## Checkout Flow Overview

1. Customer builds cart
2. Customer selects one saved address or a new map-selected address
3. Customer confirms verified phone requirement
4. Customer selects payment method
5. Customer taps place order
6. Backend validates request
7. Backend creates checkout session
8. Payment flow proceeds depending on method
9. Backend either creates active order or closes session

## COD Orchestration

## Flow

1. Customer submits checkout
2. Backend validates checkout preconditions
3. Backend creates checkout session
4. Since no prepaid verification is needed, backend immediately creates active order
5. Active order starts at `PLACED`
6. Backend moves order to `PENDING_RESTAURANT_CONFIRMATION`
7. Restaurant receives incoming order notification

## Important note

COD does not need a payment gateway step, but it still requires verified phone and valid address coordinates.

## bKash Orchestration

## Flow

1. Customer submits checkout
2. Backend validates checkout preconditions
3. Backend creates checkout session
4. Backend creates payment attempt tied to checkout session
5. Customer completes bKash gateway flow
6. Backend verifies gateway result
7. If payment verified:
   - payment record becomes `PAID`
   - backend creates active order
   - active order starts at `PLACED`
   - backend moves order to `PENDING_RESTAURANT_CONFIRMATION`
   - restaurant receives notification
8. If payment fails:
   - payment record becomes `FAILED`
   - no active restaurant order is created
   - checkout session stays retryable for a short period or expires by policy

## Important rule

For bKash, payment verification happens before restaurant visibility.

## Recommended State Model

## Checkout Session Status

```ts
type CheckoutSessionStatus =
  | "PENDING_PAYMENT"
  | "PAYMENT_IN_PROGRESS"
  | "PAYMENT_FAILED"
  | "PAYMENT_VERIFIED"
  | "EXPIRED"
  | "CONVERTED_TO_ORDER"
  | "ABANDONED";
```

## Payment Attempt Status

```ts
type PaymentAttemptStatus =
  | "INITIATED"
  | "PROCESSING"
  | "PAID"
  | "FAILED"
  | "CANCELLED"
  | "REFUND_PENDING"
  | "REFUNDED";
```

## Active Order Status

Use the existing order status system from `order-status-rules.md`.

## What Gets Snapshotted At Checkout Session Time

To avoid revalidation drift, checkout session should already carry:

- customer ID
- verified phone snapshot
- address snapshot
- restaurant ID
- branch ID
- items with selected variants
- items with selected addons
- backend-calculated pricing
- payment method

## What Gets Copied Into Active Order

After success path:

- all checkout snapshot fields
- payment summary reference
- new order ID
- order timeline
- order event creation

## Failure Scenarios

## 1. Phone not verified

### Result

- checkout session should not be created
- API returns verification-required response

### Recommended error code

- `PHONE_VERIFICATION_REQUIRED`

## 2. Address coordinates missing

### Result

- checkout blocked

### Recommended error code

- `ADDRESS_COORDINATES_REQUIRED`

## 3. Item changed before checkout

### Result

- checkout blocked until customer reviews latest price or availability

### Recommended error code

- `CHECKOUT_ITEM_CHANGED`

## 4. bKash payment failed

### Result

- no active order
- payment attempt marked failed
- session may allow retry by policy

## 5. bKash callback uncertain

### Result

- payment stays unresolved
- order not created yet
- backend verification retry needed

## 6. Checkout session expired

### Result

- customer must retry checkout
- stale price snapshot is discarded

## Retry Rules

## bKash retry

- allowed only while checkout session is still valid
- should reuse the same session but create a new payment attempt if needed
- must never create multiple active orders from one session

## COD retry

- not applicable as a payment retry concept

## Duplicate Prevention Rules

- one checkout session can convert to only one active order
- payment verification webhook must be idempotent
- manual retry must check whether the session was already converted
- restaurant should receive only one incoming order notification per active order

## Customer Experience Rules

### For customer app

- show clear blocking message if verified phone is missing
- guide customer to add and verify phone before checkout completes
- show payment progress for bKash
- after successful conversion, route customer to active order tracking screen
- show live rider tracking only after delivery assignment becomes active

### Nearby rider notification

Customer should receive a nearby notification when:

- rider has active assigned delivery
- rider is close to drop-off threshold defined later
- delivery is still in progress

## Restaurant Visibility Rules

- restaurant never sees checkout sessions
- restaurant sees only active orders
- bKash unpaid or failed attempts are invisible to restaurant operational lists
- COD active orders appear immediately after backend validation

## Admin Visibility Rules

- admin may view unresolved checkout sessions in an operational tool later
- admin may view failed payment attempts
- admin may view converted session to order mapping for dispute resolution

## API Direction

Recommended contract direction:

### `POST /api/v1/checkout/session`

Creates validated checkout session.

### `POST /api/v1/payments/initiate`

Initiates bKash attempt for checkout session.

### `POST /api/v1/payments/verify`

Verifies payment and triggers conversion to active order on success.

### `POST /api/v1/checkout/session/:sessionId/confirm-cod`

Optional explicit endpoint if you want COD finalization separate from generic session creation.

## Better API Recommendation

Compared to the previous draft, this is cleaner than:

- creating `/orders` first
- then attaching payment later

Because the order should represent fulfillment truth, not incomplete payment intent.

## Entity Impact

This document introduces or clarifies:

- `CheckoutSession`
- `PaymentAttempt`
- verified phone gating on checkout
- session-to-order conversion mapping

## Production Recommendations

- keep checkout orchestration logic in dedicated service layer
- keep payment verification idempotent
- never notify restaurant before active order creation
- require verified customer phone before order creation
- require coordinates on the order address snapshot

## Notes For Future Documents

This document must stay aligned with:

- `order-lifecycle.md`
- `order-status-rules.md`
- `payment-cancellation-refund.md`
- `entities-relationships.md`
- `api-contract-draft.md`
