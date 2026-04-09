# Food Delivery Platform Foundation

## Product Context

- Platform type: food delivery ecosystem similar to Foodpanda
- Current scale target: around 4500 users, around 350 daily orders
- Primary audience: Gen-Z in Bangladesh
- Design direction: colorful, charming, modern, highly understandable, tasteful animation
- Payments: bKash, Cash on Delivery

## Agreed Tech Stack

### Mobile

- Customer app: React Native Expo
- Delivery app: React Native Expo
- Routing: Expo file-based routing
- Global state: Zustand

### Web

- Restaurant-owner web: React + Vite
- Admin web: React + Vite
- Routing: React Router DOM
- UI system: shadcn/ui
- Server data fetching: TanStack Query

### Backend

- Node.js
- Express.js
- MongoDB
- Live realtime transport: Socket.IO

## Working Rules

- Use global dummy JSON data first, later replace with backend APIs
- Use optimistic updates only where rollback behavior is well-defined
- Add vibration/haptics only where it improves feedback, not for decoration
- Prefer fast rendering and avoid unnecessary re-renders
- Keep lists virtualized or paginated where needed
- Keep state normalized and scoped to avoid broad rerenders

## Core Applications

1. Customer app
2. Delivery app
3. Restaurant-owner web
4. Admin web
5. Backend

## Shared Domain Modules

- User
- Auth identity
- Address
- Restaurant
- Restaurant operating hours
- Menu category
- Menu item
- Addon group
- Menu variant group
- Cart
- Voucher / discount
- Delivery zone
- Order
- Order item
- Payment
- Delivery assignment
- Rider earnings
- Payout / settlement
- Notification
- Review
- Issue / support ticket

## Roles

- Customer
- Rider
- Restaurant owner
- Restaurant staff
- Admin
- Super admin

## Newly Confirmed Product Rules

### Menu modeling

- Restaurant menu will support both `variants` and `addons`
- Variants and addons must be modeled separately
- Variants affect the base purchasable choice, such as size or portion
- Addons are extra optional or required selections, such as toppings or extras

### Location and address

- Customer will choose location from map on app open
- Customer address must support `lat` and `lng`
- Customer may save up to 3 locations

### Voucher and delivery pricing

- The app will support multiple voucher types, including flat discount, percentage discount, and free delivery
- Vouchers may have code-based validation, threshold rules, max discount, total usage limit, and per-user usage limit
- Admin can create vouchers for all restaurants or specific restaurants
- Delivery fee rule:
  - up to 2 km = 25 BDT
  - every additional 500 meters = +5 BDT
- Until a routing API is added, delivery distance may be estimated with Haversine-based calculation plus a practical adjustment factor

### Authentication and verification

- Customer can sign in with Google or phone number
- Customer phone number must be verified by OTP
- If customer changes phone number, the new number must be re-verified by OTP
- Order placement requires a verified phone number
- If verified phone number is missing, customer must add and verify it before placing order
- Rider, restaurant owner, restaurant staff, admin, and super admin use phone-number-based auth only
- OTP verification logic applies to all phone-based authentication flows

### Restaurant onboarding

- Restaurant owner creates account first
- Restaurant owner submits restaurant profile for approval
- Restaurant can proceed to live operational use only after admin approval

### Customer tracking

- Customer can see all order status updates
- Customer can see rider live location during active delivery
- Customer should receive a nearby notification before the rider reaches the drop-off point

## High-Level Order Flow

1. Customer browses restaurants
2. Customer adds items to cart
3. Customer places order
4. Restaurant receives and accepts or rejects order
5. Restaurant prepares order
6. Rider gets assigned
7. Rider picks up order
8. Rider delivers order
9. Customer receives order
10. Payment and settlement are finalized
11. Review / support flow may happen afterward

## Design Principle For Statuses

- Keep one main order status for business readability
- Keep specialized sub-status fields for payment, preparation, delivery, and cancellation
- Never overload one field to mean many unrelated things
- Every status must have a clear owner and next possible transition

## Recommended Order Data Structure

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

## Recommended Order Document Shape

```ts
type Order = {
  id: string;
  orderCode: string;
  customerId: string;
  restaurantId: string;
  riderId?: string | null;

  status: OrderStatus;
  paymentStatus: PaymentStatus;
  fulfillmentStatus: FulfillmentStatus;
  deliveryStatus: DeliveryStatus;
  cancellationStage: CancellationStage;

  timeline: {
    placedAt: string;
    confirmedAt?: string;
    rejectedAt?: string;
    preparationStartedAt?: string;
    readyAt?: string;
    riderAssignedAt?: string;
    pickedUpAt?: string;
    arrivedAtCustomerAt?: string;
    deliveredAt?: string;
    cancelledAt?: string;
  };

  pricing: {
    subtotal: number;
    discount: number;
    deliveryFee: number;
    serviceFee: number;
    total: number;
    currency: "BDT";
  };

  payment: {
    method: "BKASH" | "COD";
    transactionId?: string | null;
    paidAmount: number;
    dueAmount: number;
  };

  customerSnapshot: {
    name: string;
    phone: string;
  };

  deliveryAddressSnapshot: {
    label: string;
    addressLine: string;
    area: string;
    city: string;
    lat: number;
    lng: number;
    contactName: string;
    contactPhone: string;
    deliveryNote?: string;
  };

  restaurantSnapshot: {
    name: string;
    branchName?: string;
    phone: string;
    addressLine: string;
    lat: number;
    lng: number;
    estimatedPrepTimeMin: number;
  };

  items: Array<{
    id: string;
    menuItemId: string;
    name: string;
    selectedVariant?: {
      id: string;
      name: string;
      priceDelta: number;
    };
    quantity: number;
    unitPrice: number;
    totalPrice: number;
    notes?: string;
    addons: Array<{
      id: string;
      name: string;
      price: number;
    }>;
  }>;

  flags: {
    isScheduled: boolean;
    isPrepaid: boolean;
    needsCutlery: boolean;
  };
};
```

## Full Order Lifecycle

### 1. Cart Stage

- Customer adds items
- Customer selects address
- Customer selects payment method
- Customer sees fees, delivery estimate, and unavailable items warnings

### 2. Place Order Stage

- Main order status: `PLACED`
- Payment status:
  - `PENDING` for bKash before payment confirmation
  - `COD_PENDING` for cash on delivery
- Fulfillment status: `UNCONFIRMED`
- Delivery status: `UNASSIGNED`

System actions:

- Create immutable item and price snapshots
- Reserve the order for restaurant response
- Start restaurant confirmation timer

### 3. Restaurant Confirmation Stage

- Main order status: `PENDING_RESTAURANT_CONFIRMATION`

Possible outcomes:

- Restaurant accepts:
  - status -> `RESTAURANT_CONFIRMED`
  - fulfillmentStatus -> `CONFIRMED`
  - timeline.confirmedAt set
- Restaurant rejects:
  - status -> `RESTAURANT_REJECTED`
  - cancellationStage -> `RESTAURANT_REJECTED`
  - timeline.rejectedAt set
- Restaurant does not respond in time:
  - status -> `CANCELLED`
  - cancellationStage -> `AUTO_CANCELLED`

### 4. Preparation Stage

- Main order status: `PREPARING`
- Fulfillment status: `PREPARING`

Restaurant actions:

- Mark order as preparing
- Adjust estimated ready time if needed
- Mark item unavailable only before acceptance, not after

### 5. Ready Stage

- Main order status: `READY_FOR_PICKUP`
- Fulfillment status: `READY`
- Delivery status: `ASSIGNING` or `ASSIGNED`

System actions:

- Begin or continue rider assignment
- Prioritize nearby active riders

### 6. Rider Assignment Stage

- Main order status may remain `READY_FOR_PICKUP` or move to `RIDER_ASSIGNING`
- Recommended readable approach:
  - status: `RIDER_ASSIGNING` before rider accepts
  - status: `RIDER_ASSIGNED` after rider accepts

Delivery status transitions:

- `UNASSIGNED` -> `ASSIGNING` -> `ASSIGNED`

### 7. Rider Reaches Restaurant

- Main order status: `RIDER_ARRIVED_AT_RESTAURANT`
- Delivery status: `ARRIVED_AT_RESTAURANT`

### 8. Pickup Stage

- Main order status: `PICKED_UP`
- Fulfillment status: `HANDED_TO_RIDER`
- Delivery status: `PICKED_UP`

### 9. On The Way Stage

- Main order status: `ON_THE_WAY`
- Delivery status remains `PICKED_UP`

### 10. Arrived At Customer Stage

- Main order status: `ARRIVED_AT_CUSTOMER`
- Delivery status: `ARRIVED_AT_CUSTOMER`

### 11. Delivery Complete Stage

- Main order status: `DELIVERED`
- Fulfillment status: `COMPLETED`
- Delivery status: `DELIVERED`
- Payment status:
  - COD -> `PAID` after rider collects cash
  - bKash -> remains `PAID`

### 12. Post-Delivery Stage

- Review allowed
- Support ticket allowed
- Refund may still happen through admin for special cases

## Cancellation Flow

### Customer cancellation

Allowed only before restaurant confirms by default.

Transitions:

- status -> `CANCELLED`
- cancellationStage -> `CUSTOMER_REQUESTED`

### Restaurant rejection

- status -> `RESTAURANT_REJECTED`
- then business treats order as closed / cancelled

### Admin cancellation

Possible if fraud, outage, restaurant issue, rider issue, or duplicate order.

Transitions:

- status -> `CANCELLED`
- cancellationStage -> `ADMIN_CANCELLED`

### Rider cancellation

Rider should not directly cancel the order.
Rider may reject assignment or report issue.
Admin/system then reassigns rider or cancels.

## Payment Flow

### COD

1. Customer places order
2. paymentStatus = `COD_PENDING`
3. Restaurant prepares
4. Rider delivers
5. Rider collects cash
6. paymentStatus = `PAID`

### bKash

Recommended flow:

1. Customer initiates payment
2. Gateway returns success or failure
3. On success:
   - paymentStatus = `PAID`
   - order may proceed to restaurant confirmation
4. On failure:
   - paymentStatus = `FAILED`
   - order should not proceed

Refund flow:

1. Order cancelled after successful bKash payment
2. paymentStatus = `REFUND_PENDING`
3. refund completed
4. paymentStatus = `REFUNDED`
5. main status remains `CANCELLED`

## App Responsibility Matrix

### Customer app

- Browse restaurants
- Manage cart
- Place order
- Track order
- Cancel order before allowed cutoff
- Pay with bKash
- Confirm receipt
- Review and support

### Restaurant-owner web

- Manage restaurant profile
- Manage hours and availability
- Manage menu, addons, pricing
- Accept or reject orders
- Update prep progress
- Mark ready for pickup
- View sales and settlement

### Delivery app

- Accept or reject delivery task
- Navigate to restaurant
- Confirm pickup
- Navigate to customer
- Confirm delivery
- Report issue

### Admin web

- Manage users, restaurants, riders
- Configure zones, fees, campaigns
- Monitor live orders
- Intervene in disputes
- Handle refunds
- View reports

### Backend

- Authentication and authorization
- Order orchestration
- Payment verification
- Notifications
- Analytics
- Audit logs

## Notifications By Stage

- Order placed: customer, restaurant
- Restaurant confirmed: customer
- Restaurant rejected: customer, admin if needed
- Rider assigned: customer, rider
- Pickup complete: customer
- Arriving soon: customer
- Delivered: customer, restaurant, admin reporting

## Recommended Optimistic Updates

- Cart item increment/decrement
- Favorite toggle
- Restaurant open/close switch in owner dashboard
- Menu item stock toggle

Use cautious optimistic updates for:

- Order accept/reject
- Mark ready
- Rider assignment actions

These need visible rollback messaging if API fails.

## Performance Rules

- Keep Zustand slices separated by domain
- Use selectors instead of subscribing to whole stores
- Normalize menu and order entities
- Avoid passing large objects through deep component trees
- Use `FlashList` or equivalent optimized lists on mobile if list size grows
- Paginate owner and admin order lists
- Debounce search and filtering
- Use skeletons instead of heavy loaders
- Keep animation purposeful and GPU-friendly

## Gen-Z UI Direction

- Bright but disciplined color system
- High readability first, then delight
- Rounded components and strong hierarchy
- Friendly illustration or icon accents
- Fast, playful microinteractions
- Motion should clarify state change, not distract

## Immediate Recommendation Before Building

Build in this order:

1. Shared product spec and dummy data schema
2. Restaurant-owner web information architecture
3. Restaurant-owner UI design system and page routes
4. Restaurant-owner dashboard screens using dummy data
5. Backend contract draft
6. Customer and delivery apps

## Implementation Direction Confirmed

- Build `Restaurant-owner web` first using dummy data
- Build backend after restaurant-owner web foundation is validated
- After backend is ready, later applications should use real backend data instead of long-term dummy data
- Use `TanStack Query` for server-state fetching and caching across applications
- Use `Socket.IO` for live tracking and realtime operational updates

## My Suggestion

Before writing UI, define these collections carefully:

- users
- restaurants
- menuCategories
- menuItems
- addonGroups
- orders
- orderEvents
- payments
- riders
- deliveryAssignments
- reviews
- supportTickets

Also keep an `orderEvents` collection or array for a full timeline audit trail.
This will make admin debugging and customer support much easier.
