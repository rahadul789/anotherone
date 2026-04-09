# Realtime Events Specification

## Purpose

This document defines how realtime and near-realtime behavior should work across the platform.

It answers:

- which events should be delivered in realtime
- which actors receive which events
- how rider live location should behave
- when nearby notifications should fire
- what fallback strategy should exist if persistent realtime connection is unavailable

This document is the realtime communication source of truth for the platform.

## Core Principles

- realtime should improve operations, not create noise
- business-critical events must be delivered reliably
- location tracking must be privacy-aware
- fallback behavior must exist when realtime transport is weak
- customer-facing updates should stay understandable

## Main Realtime Consumers

- Customer app
- Delivery app
- Restaurant-owner web
- Admin web

## Recommended Realtime Approach

Recommended future architecture:

- primary: WebSocket-based event delivery
- fallback: short polling where needed

Reason:

- owner web incoming orders benefit strongly from push
- customer tracking benefits strongly from push
- rider status and assignment changes need timely updates

## Realtime Event Categories

Main realtime event groups:

- order lifecycle events
- rider assignment events
- rider live location events
- notification events
- admin operational alerts

## Event Design Rules

- each event must have clear type
- each event should include timestamp
- payload should include relevant entity IDs
- payload should be small and focused
- clients should not need full refetch for every tiny event unless necessary

## Base Event Shape

Recommended event envelope:

```ts
type RealtimeEvent<T> = {
  id: string;
  type: string;
  occurredAt: string;
  entityType: string;
  entityId: string;
  payload: T;
};
```

## Core Event Types

## 1. Incoming Order Events

### Recipient

- restaurant-owner web
- branch staff
- admin web if monitoring

### Event types

- `ORDER_CREATED`
- `ORDER_PENDING_CONFIRMATION`
- `ORDER_ACCEPTED`
- `ORDER_REJECTED`
- `ORDER_AUTO_CANCELLED`

### Purpose

- let restaurant act quickly
- keep admin aware of important operational failures

## 2. Preparation Events

### Recipient

- customer app
- restaurant-owner web
- admin web if needed

### Event types

- `ORDER_PREPARING`
- `ORDER_READY_FOR_PICKUP`

## 3. Rider Assignment Events

### Recipient

- customer app
- restaurant-owner web
- delivery app
- admin web

### Event types

- `RIDER_ASSIGNING`
- `RIDER_ASSIGNED`
- `RIDER_REASSIGNED`
- `RIDER_ARRIVED_AT_RESTAURANT`
- `ORDER_PICKED_UP`

## 4. Delivery Progress Events

### Recipient

- customer app
- delivery app
- admin web

### Event types

- `ORDER_ON_THE_WAY`
- `RIDER_ARRIVED_AT_CUSTOMER`
- `ORDER_DELIVERED`
- `DELIVERY_ISSUE_REPORTED`

## 5. Support and Admin Alert Events

### Recipient

- admin web
- restaurant-owner web in selected cases

### Event types

- `SUPPORT_TICKET_CREATED`
- `PAYMENT_VERIFICATION_FAILED`
- `REFUND_PENDING`
- `SETTLEMENT_ON_HOLD`
- `BRANCH_PAUSED`

## Restaurant-owner Realtime Rules

Restaurant-owner web should receive realtime events for:

- new incoming orders
- order auto-cancel timeout warning if used later
- rider arrived at restaurant
- active order status changes

## Important UX Rule

Incoming order event should be visually impossible to miss.

Recommended behavior:

- visible card insert
- badge count update
- optional sound
- focused urgency styling

## Customer Realtime Rules

Customer app should receive realtime events for:

- order accepted
- order rejected
- preparing
- ready
- rider assigned
- picked up
- on the way
- rider nearby
- delivered
- refund progress where relevant

## Customer Presentation Rule

Do not expose raw event names.
Map them to simple human-readable status messages.

## Delivery App Realtime Rules

Delivery app should receive:

- new assignment offer
- assignment cancellation or reassignment
- order detail updates relevant to assigned job
- support/admin instruction if needed later

## Admin Realtime Rules

Admin web should receive:

- new critical support tickets
- restaurant timeout patterns
- rider issues
- failed payment verification
- settlement holds
- branch pause alerts

## Rider Live Location Tracking

## When live location should be active

Rider live location should be shared only when:

- rider has active assigned delivery
- delivery is after assignment and before completion or cancellation
- tracking permission is active

## When live location should stop

- order delivered
- order cancelled
- assignment removed
- rider goes offline after completion

## Privacy Rule

Customer should see rider location only for the active order being delivered.

## Recommended Location Update Strategy

For MVP, use practical interval-based updates instead of extremely aggressive streaming.

### Suggested interval

- every 8 to 15 seconds during active movement

### Reason

- enough for understandable customer tracking
- lighter on battery
- lighter on network
- acceptable for cycle delivery flow

## Location Payload Example

```ts
type RiderLocationPayload = {
  riderId: string;
  orderId: string;
  lat: number;
  lng: number;
  speedKmh?: number;
  heading?: number;
};
```

## Nearby Notification Rule

Customer should receive a nearby notification before rider reaches the delivery point.

## Recommended MVP Trigger

Trigger nearby notification when:

- order is in active delivery stage
- adjusted rider-to-customer distance falls below threshold
- nearby alert was not already sent

### Suggested threshold

- between `200m` and `300m`

## Recommendation

Start with `250m`.

It is practical for cycle-based delivery and gives the customer enough time to prepare.

## Nearby Notification Event

Recommended event:

- `RIDER_NEARBY`

### Customer-facing message example

- "Your rider is nearby"

## Polling Fallback Strategy

If realtime connection fails or is unavailable:

### Customer app

- poll active order details every 15 to 30 seconds

### Restaurant-owner web

- poll incoming and active orders every 10 to 20 seconds

### Admin web

- poll critical operational queues every 15 to 30 seconds

### Delivery app

- poll assignment state every 10 to 15 seconds if websocket unavailable

## Connection Recovery Rule

When realtime reconnects:

- client should request latest critical state sync
- do not rely only on missed individual events

## Event Delivery Reliability

## Important rule

Realtime events improve freshness, but backend database remains the source of truth.

If event delivery fails:

- client may still recover state by refetch
- no critical action should depend only on frontend event memory

## Suggested Event Priorities

### Critical

- incoming order
- order accepted or rejected
- rider assignment
- picked up
- delivered
- support emergency

### Important

- preparing
- ready for pickup
- rider arrived
- refund pending

### Informational

- badge count updates
- non-urgent analytics notifications

## API / Transport Direction

Possible future socket channels:

- `customer:{customerId}`
- `restaurant:{restaurantId}`
- `branch:{branchId}`
- `rider:{riderId}`
- `admin:ops`

## Recommended transport payload behavior

- use event envelope for push
- use REST refetch for details when screen requires full refresh

## Dummy Data and Simulation Impact

When building with dummy data later, simulate:

- new incoming order push
- order status change push
- rider assigned event
- rider nearby event
- rider location updates
- websocket disconnect and polling fallback

## Production Recommendations

- use WebSocket as primary realtime transport later
- keep polling fallback ready from the beginning
- update rider location at practical intervals, not every second
- send nearby notification once per order
- keep realtime payloads small and backend state authoritative

## Notes For Future Documents

This document must stay aligned with:

- `order-lifecycle.md`
- `order-status-rules.md`
- `restaurant-owner-web-spec.md`
- `support-and-dispute-operations.md`
- future backend architecture docs
