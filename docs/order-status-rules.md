# Order Status Rules

## Purpose

This document defines the exact status system for orders and the rules for moving between statuses.

It answers:

- Which status fields exist
- What each status means
- Who can change which status
- Which transitions are valid
- Which transitions are invalid
- When cancellation and refund logic can happen

This document should be treated as the business source of truth for backend rules, frontend state display, and admin operations.

## Status Design Philosophy

Do not rely on one single status field for everything.

Use separate fields for separate concerns:

- `status`: main business-readable order stage
- `paymentStatus`: payment state
- `fulfillmentStatus`: restaurant preparation state
- `deliveryStatus`: rider and last-mile state
- `cancellationStage`: why and how the order was closed

## Recommended Status Fields

```ts
type OrderStatus =
  | "PLACED"
  | "PENDING_RESTAURANT_CONFIRMATION"
  | "RESTAURANT_CONFIRMED"
  | "RESTAURANT_REJECTED"
  | "PREPARING"
  | "READY_FOR_PICKUP"
  | "RIDER_ASSIGNING"
  | "RIDER_ASSIGNED"
  | "RIDER_ARRIVED_AT_RESTAURANT"
  | "PICKED_UP"
  | "ON_THE_WAY"
  | "ARRIVED_AT_CUSTOMER"
  | "DELIVERED"
  | "CANCELLED";

type PaymentStatus =
  | "PENDING"
  | "COD_PENDING"
  | "PAID"
  | "FAILED"
  | "REFUND_PENDING"
  | "REFUNDED";

type FulfillmentStatus =
  | "UNCONFIRMED"
  | "CONFIRMED"
  | "PREPARING"
  | "READY"
  | "HANDED_TO_RIDER"
  | "COMPLETED";

type DeliveryStatus =
  | "NOT_REQUIRED"
  | "UNASSIGNED"
  | "ASSIGNING"
  | "ASSIGNED"
  | "ARRIVED_AT_RESTAURANT"
  | "PICKED_UP"
  | "ARRIVED_AT_CUSTOMER"
  | "DELIVERED";

type CancellationStage =
  | "NONE"
  | "CUSTOMER_REQUESTED"
  | "RESTAURANT_REJECTED"
  | "AUTO_CANCELLED"
  | "ADMIN_CANCELLED"
  | "DELIVERY_FAILED_CANCELLED";
```

## Main Status Meaning

### `PLACED`

- Order record has been created
- Initial snapshots are saved
- Checkout is complete from the customer side
- Restaurant has not yet acted

### `PENDING_RESTAURANT_CONFIRMATION`

- Order is waiting for restaurant action
- Restaurant must accept or reject within defined response window

### `RESTAURANT_CONFIRMED`

- Restaurant accepted the order
- Order is now committed to fulfillment

### `RESTAURANT_REJECTED`

- Restaurant explicitly rejected the order
- Order is closed for fulfillment

### `PREPARING`

- Restaurant has started preparing items

### `READY_FOR_PICKUP`

- Restaurant has marked the order ready
- Handover to rider is pending

### `RIDER_ASSIGNING`

- System is trying to assign a rider

### `RIDER_ASSIGNED`

- A rider has accepted the task

### `RIDER_ARRIVED_AT_RESTAURANT`

- Assigned rider has reached restaurant

### `PICKED_UP`

- Rider has collected the order

### `ON_THE_WAY`

- Rider is actively traveling toward the customer

### `ARRIVED_AT_CUSTOMER`

- Rider has reached the destination area

### `DELIVERED`

- Order is completed successfully

### `CANCELLED`

- Order is closed without successful completion
- Reason must be reflected in `cancellationStage`

## General Rules

- Every status change must be auditable
- Every status change must store actor and timestamp
- Frontend should not be trusted as the final authority
- Backend must validate transitions before saving
- Closed orders cannot silently re-enter active flow

## Canonical Main Status Flow

Recommended happy path:

`PLACED`
-> `PENDING_RESTAURANT_CONFIRMATION`
-> `RESTAURANT_CONFIRMED`
-> `PREPARING`
-> `READY_FOR_PICKUP`
-> `RIDER_ASSIGNING`
-> `RIDER_ASSIGNED`
-> `RIDER_ARRIVED_AT_RESTAURANT`
-> `PICKED_UP`
-> `ON_THE_WAY`
-> `ARRIVED_AT_CUSTOMER`
-> `DELIVERED`

Recommended cancellation exits:

- `PENDING_RESTAURANT_CONFIRMATION` -> `RESTAURANT_REJECTED`
- `PENDING_RESTAURANT_CONFIRMATION` -> `CANCELLED`
- `RESTAURANT_CONFIRMED` -> `CANCELLED` only by policy or admin
- `PREPARING` -> `CANCELLED` only by policy or admin
- `READY_FOR_PICKUP` -> `CANCELLED` only by admin exceptional handling
- `ON_THE_WAY` -> `CANCELLED` only by admin exceptional handling

## Transition Rules By Main Status

## 1. From `PLACED`

### Allowed next statuses

- `PENDING_RESTAURANT_CONFIRMATION`
- `CANCELLED`

### Who can trigger

- System

### Notes

- `PLACED` can be very short-lived
- After backend validation, it may immediately move to `PENDING_RESTAURANT_CONFIRMATION`
- If payment fails or checkout validation breaks after creation, order may move to `CANCELLED`

## 2. From `PENDING_RESTAURANT_CONFIRMATION`

### Allowed next statuses

- `RESTAURANT_CONFIRMED`
- `RESTAURANT_REJECTED`
- `CANCELLED`

### Who can trigger

- Restaurant: `RESTAURANT_CONFIRMED`, `RESTAURANT_REJECTED`
- Customer: `CANCELLED` if cancellation is still allowed
- System: `CANCELLED` on timeout
- Admin: `CANCELLED`

### Not allowed

- Direct jump to `DELIVERED`
- Direct jump to `PICKED_UP`
- Direct jump to `READY_FOR_PICKUP`

## 3. From `RESTAURANT_CONFIRMED`

### Allowed next statuses

- `PREPARING`
- `RIDER_ASSIGNING`
- `CANCELLED`

### Who can trigger

- Restaurant: `PREPARING`
- System: `RIDER_ASSIGNING` if early dispatch is enabled
- Admin: `CANCELLED`

### Notes

- Some businesses start rider assignment before the food is fully ready
- If your dispatch model is simpler, you can delay `RIDER_ASSIGNING` until later

## 4. From `PREPARING`

### Allowed next statuses

- `READY_FOR_PICKUP`
- `RIDER_ASSIGNING`
- `CANCELLED`

### Who can trigger

- Restaurant: `READY_FOR_PICKUP`
- System: `RIDER_ASSIGNING`
- Admin: `CANCELLED`

### Notes

- `RIDER_ASSIGNING` may happen before or during preparation

## 5. From `READY_FOR_PICKUP`

### Allowed next statuses

- `RIDER_ASSIGNING`
- `RIDER_ASSIGNED`
- `RIDER_ARRIVED_AT_RESTAURANT`
- `CANCELLED`

### Who can trigger

- System: `RIDER_ASSIGNING`, `RIDER_ASSIGNED`
- Rider: `RIDER_ARRIVED_AT_RESTAURANT`
- Admin: `CANCELLED`

### Notes

- If rider was already assigned earlier, order may move directly to `RIDER_ARRIVED_AT_RESTAURANT`

## 6. From `RIDER_ASSIGNING`

### Allowed next statuses

- `RIDER_ASSIGNED`
- `CANCELLED`

### Who can trigger

- System: `RIDER_ASSIGNED`
- Admin: `CANCELLED`

### Not allowed

- Rider cannot set this manually
- Restaurant cannot set this manually

## 7. From `RIDER_ASSIGNED`

### Allowed next statuses

- `RIDER_ARRIVED_AT_RESTAURANT`
- `CANCELLED`

### Who can trigger

- Rider: `RIDER_ARRIVED_AT_RESTAURANT`
- System/Admin: `CANCELLED` in exceptional cases

## 8. From `RIDER_ARRIVED_AT_RESTAURANT`

### Allowed next statuses

- `PICKED_UP`
- `CANCELLED`

### Who can trigger

- Rider: `PICKED_UP`
- Admin: `CANCELLED`

### Notes

- Cancellation here should be very rare and fully audited

## 9. From `PICKED_UP`

### Allowed next statuses

- `ON_THE_WAY`
- `ARRIVED_AT_CUSTOMER`
- `CANCELLED`

### Who can trigger

- Rider: `ON_THE_WAY`, `ARRIVED_AT_CUSTOMER`
- Admin: `CANCELLED` only for exceptional delivery failure handling

### Notes

- `ON_THE_WAY` can be implicit in some products, but keeping it is better for customer clarity

## 10. From `ON_THE_WAY`

### Allowed next statuses

- `ARRIVED_AT_CUSTOMER`
- `CANCELLED`

### Who can trigger

- Rider: `ARRIVED_AT_CUSTOMER`
- Admin: `CANCELLED`

## 11. From `ARRIVED_AT_CUSTOMER`

### Allowed next statuses

- `DELIVERED`
- `CANCELLED`

### Who can trigger

- Rider: `DELIVERED`
- Admin: `CANCELLED`

### Notes

- COD settlement validation may be required before final completion if policy enforces that

## 12. From `RESTAURANT_REJECTED`

### Allowed next statuses

- No active next status

### Notes

- This is a closed state
- Payment refund may still happen in `paymentStatus`

## 13. From `DELIVERED`

### Allowed next statuses

- No active next status

### Notes

- Post-order support and refund may happen, but the main order remains delivered unless a specific business reversal policy exists

## 14. From `CANCELLED`

### Allowed next statuses

- No active next status

### Notes

- Payment refund state may still continue separately

## Payment Status Rules

## `PENDING`

Used for bKash or another digital payment before verification.

Allowed next values:

- `PAID`
- `FAILED`
- `REFUND_PENDING` only if payment was actually captured and later reversed logic is needed

## `COD_PENDING`

Used for cash on delivery orders.

Allowed next values:

- `PAID`
- `FAILED` only if your business chooses to mark failed collection cases

## `PAID`

Means the platform recognized successful payment.

Allowed next values:

- `REFUND_PENDING`
- `REFUNDED`

## `FAILED`

Means payment attempt failed or was not verified.

Allowed next values:

- no active next transition for the same attempt

## `REFUND_PENDING`

Means refund has been initiated but not finalized.

Allowed next values:

- `REFUNDED`

## `REFUNDED`

Closed financial state for returned money.

## Fulfillment Status Rules

Recommended mapping:

- `UNCONFIRMED`: before restaurant acceptance
- `CONFIRMED`: restaurant accepted but preparation not started
- `PREPARING`: kitchen is working
- `READY`: ready for rider pickup
- `HANDED_TO_RIDER`: pickup completed
- `COMPLETED`: delivered successfully

### Who can change it

- Restaurant: `CONFIRMED`, `PREPARING`, `READY`
- System or rider-confirmed handover: `HANDED_TO_RIDER`
- System on success: `COMPLETED`

## Delivery Status Rules

Recommended mapping:

- `UNASSIGNED`: no rider yet
- `ASSIGNING`: system searching
- `ASSIGNED`: rider accepted
- `ARRIVED_AT_RESTAURANT`: rider reached pickup point
- `PICKED_UP`: rider has food
- `ARRIVED_AT_CUSTOMER`: rider reached destination
- `DELIVERED`: rider completed task

### Who can change it

- System: `ASSIGNING`, `ASSIGNED`
- Rider: `ARRIVED_AT_RESTAURANT`, `PICKED_UP`, `ARRIVED_AT_CUSTOMER`, `DELIVERED`
- Admin: exception-only override

## Cancellation Stage Rules

Use `cancellationStage` only when order ends without normal delivery.

### `NONE`

- Default for active orders

### `CUSTOMER_REQUESTED`

- Customer cancelled during allowed window

### `RESTAURANT_REJECTED`

- Restaurant rejected order

### `AUTO_CANCELLED`

- System cancelled due to timeout or automation rule

### `ADMIN_CANCELLED`

- Admin manually cancelled

### `DELIVERY_FAILED_CANCELLED`

- Delivery could not be completed and admin closed the order

## Allowed Cancellation Windows

### Customer

Recommended default:

- Allowed before restaurant acceptance
- Not allowed after `RESTAURANT_CONFIRMED`

Optional advanced policy:

- Allowed for a short grace window after confirmation if restaurant has not begun preparation

### Restaurant

- Can reject only during `PENDING_RESTAURANT_CONFIRMATION`
- Should not cancel directly after accepting
- After accepting, restaurant must escalate issue to admin

### Rider

- Rider should not directly cancel the order
- Rider may reject assignment before pickup
- After pickup, rider must report issue instead of canceling

### Admin

- Can cancel in exception cases at almost any stage
- Must provide reason
- Must create audit event

## Refund Trigger Rules

## Prepaid orders

Refund should be considered when:

- restaurant rejects
- system auto-cancels
- admin cancels after payment capture
- delivery fails and policy supports refund

## COD orders

Refund usually does not apply because payment is not captured at checkout.

Possible exception:

- customer paid partially through another mechanism not yet modeled

## Invalid Transition Examples

- `PENDING_RESTAURANT_CONFIRMATION` -> `DELIVERED`
- `PREPARING` -> `DELIVERED`
- `RESTAURANT_REJECTED` -> `PREPARING`
- `CANCELLED` -> `ON_THE_WAY`
- `DELIVERED` -> `PREPARING`
- Rider sets `RESTAURANT_CONFIRMED`
- Restaurant sets `DELIVERED`
- Customer sets `RIDER_ASSIGNED`

## Event Logging Requirement

Every important transition should create an event record like:

```ts
type OrderEvent = {
  id: string;
  orderId: string;
  type: string;
  actorType: "SYSTEM" | "CUSTOMER" | "RESTAURANT" | "RIDER" | "ADMIN";
  actorId?: string;
  previousStatus?: string;
  nextStatus?: string;
  reason?: string;
  createdAt: string;
};
```

## UI Recommendation

Do not show all internal statuses to customers exactly as raw values.

Use presentation labels.

Example:

- `PENDING_RESTAURANT_CONFIRMATION` -> "Restaurant is reviewing your order"
- `RIDER_ASSIGNING` -> "Looking for a rider"
- `RIDER_ARRIVED_AT_RESTAURANT` -> "Rider reached restaurant"
- `ARRIVED_AT_CUSTOMER` -> "Rider is outside"

## Production Recommendations

- Validate every transition on backend service layer
- Keep transition rules in one dedicated module, not scattered across controllers
- Store timestamps for each milestone
- Store actor and reason for all exceptional actions
- Build admin tools around exception handling, not just happy path visibility

## Notes For Future Documents

This document must stay aligned with:

- `order-lifecycle.md`
- `roles-permissions.md`
- `payment-cancellation-refund.md`
- backend order orchestration design
