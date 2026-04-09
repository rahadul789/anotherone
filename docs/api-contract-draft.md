# API Contract Draft

## Purpose

This document defines the current backend API contract direction for the platform.

It aligns with the latest decisions for:

- checkout-session-first orchestration
- verified phone gating
- voucher validation
- branch-aware operations
- settlement-aware admin workflows

This is a draft contract for engineering alignment, not the final implementation spec.

## API Design Principles

- keep resource naming predictable
- keep response envelopes consistent
- enforce business rules in backend
- prefer lightweight list responses and richer detail responses
- expose only role-appropriate data
- return stable error codes from the beginning

## Base Path

```txt
/api/v1
```

## Main API Groups

- auth
- users
- checkout
- vouchers
- restaurants
- branches
- menu
- orders
- payments
- delivery
- staff
- reviews
- support
- notifications
- reports
- admin

## Standard Response Envelope

### Success

```json
{
  "success": true,
  "message": "Request successful",
  "data": {},
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "hasNextPage": true
  }
}
```

### Error

```json
{
  "success": false,
  "message": "Phone verification is required",
  "error": {
    "code": "PHONE_VERIFICATION_REQUIRED",
    "details": {}
  }
}
```

## Common Query Rules

### Pagination

- `page`
- `limit`

### Sorting

- `sortBy`
- `sortOrder`

### Filtering

- `status`
- `paymentStatus`
- `dateFrom`
- `dateTo`
- `search`
- `branchId`
- `restaurantId`
- `riderId`

## Authentication APIs

## Customer auth

### `POST /api/v1/auth/customer/google`

Customer login or signup with Google.

### `POST /api/v1/auth/customer/phone/request-otp`

Request OTP for customer phone login or signup.

### `POST /api/v1/auth/customer/phone/verify-otp`

Verify customer OTP and complete login or signup.

### `POST /api/v1/auth/customer/phone/change/request-otp`

Request OTP for customer phone change.

### `POST /api/v1/auth/customer/phone/change/verify-otp`

Verify changed customer phone number.

## Non-customer auth

### `POST /api/v1/auth/phone/request-otp`

Request OTP for rider, restaurant owner, restaurant staff, admin, or super admin.

### `POST /api/v1/auth/phone/verify-otp`

Verify OTP and complete phone-based login.

## Shared auth endpoints

### `POST /api/v1/auth/refresh-token`

Refresh access token.

### `POST /api/v1/auth/logout`

Invalidate current session.

## User APIs

### `GET /api/v1/users/me`

Return current authenticated user context.

### `PATCH /api/v1/users/me`

Update allowed profile fields.

## Customer Address APIs

### `GET /api/v1/users/me/addresses`

List saved customer addresses.

### `POST /api/v1/users/me/addresses`

Create a new saved address.

### Important rule

- max 3 saved addresses
- coordinates required

### `PATCH /api/v1/users/me/addresses/:addressId`

Update address.

### `DELETE /api/v1/users/me/addresses/:addressId`

Delete address.

## Checkout APIs

## `POST /api/v1/checkout/session`

### Purpose

Create validated checkout session.

### Backend must validate

- verified customer phone
- address ownership and coordinates
- branch serviceability
- item availability
- variant and addon validity
- voucher validity if provided
- final totals

### Example request

```json
{
  "restaurantId": "res_001",
  "branchId": "br_001",
  "addressId": "addr_001",
  "paymentMethod": "BKASH",
  "voucherCode": "SAVE20",
  "items": [
    {
      "menuItemId": "itm_001",
      "quantity": 2,
      "selectedVariantId": "var_002",
      "selectedAddonOptionIds": ["addo_001", "addo_005"]
    }
  ]
}
```

## `GET /api/v1/checkout/session/:sessionId`

Return checkout session details and current status.

## `POST /api/v1/checkout/revalidate`

Recalculate totals before final confirmation.

## `POST /api/v1/checkout/session/:sessionId/confirm-cod`

Convert valid COD session to active order if your flow keeps this explicit.

## Voucher APIs

### `POST /api/v1/vouchers/validate`

Validate voucher for current checkout context.

### Response should include

- voucher validity
- calculated discount
- applied scope
- rejection reason if invalid

## Restaurant Discovery APIs

### `POST /api/v1/discovery/restaurants/by-location`

List serviceable restaurants for selected location.

### Request should include

- lat
- lng

### Response should include

- serviceable restaurants
- estimated delivery fee
- estimated delivery time
- unavailable reason where relevant

## Restaurant APIs

### `GET /api/v1/restaurants/my`

Return restaurant context for owner or staff.

### `PATCH /api/v1/restaurants/:restaurantId`

Update restaurant profile.

### `POST /api/v1/restaurants`

Create restaurant profile for owner onboarding.

### `PATCH /api/v1/restaurants/:restaurantId/availability`

Update restaurant-level availability state.

## Branch APIs

### `GET /api/v1/restaurants/:restaurantId/branches`

List restaurant branches.

### `GET /api/v1/branches/:branchId`

Return branch details.

### `PATCH /api/v1/branches/:branchId`

Update branch details.

### `PATCH /api/v1/branches/:branchId/hours`

Update operating hours.

### `PATCH /api/v1/branches/:branchId/availability`

Update branch accepting-orders or busy mode state.

## Menu APIs

### `GET /api/v1/restaurants/:restaurantId/menu-categories`

List categories.

### `POST /api/v1/restaurants/:restaurantId/menu-categories`

Create category.

### `PATCH /api/v1/menu-categories/:categoryId`

Update category.

### `GET /api/v1/restaurants/:restaurantId/menu-items`

List menu items with filters.

### `POST /api/v1/restaurants/:restaurantId/menu-items`

Create menu item.

### `GET /api/v1/menu-items/:itemId`

Return item detail.

### `PATCH /api/v1/menu-items/:itemId`

Update menu item.

### `PATCH /api/v1/menu-items/:itemId/availability`

Quick toggle item availability.

### `GET /api/v1/restaurants/:restaurantId/addon-groups`

List addon groups.

### `POST /api/v1/restaurants/:restaurantId/addon-groups`

Create addon group.

### `PATCH /api/v1/addon-groups/:addonGroupId`

Update addon group.

### `GET /api/v1/restaurants/:restaurantId/variant-groups`

List variant groups.

### `POST /api/v1/restaurants/:restaurantId/variant-groups`

Create variant group.

### `PATCH /api/v1/variant-groups/:variantGroupId`

Update variant group.

## Payment APIs

### `POST /api/v1/payments/initiate`

Initiate bKash payment for a checkout session.

### Example request

```json
{
  "checkoutSessionId": "chk_001",
  "method": "BKASH"
}
```

### `POST /api/v1/payments/verify`

Verify bKash result on backend and convert session to active order on success.

### `GET /api/v1/payments/:paymentId`

Return payment record details.

### `POST /api/v1/payments/:paymentId/refund`

Initiate refund according to policy.

## Orders APIs

### Important rule

`POST /api/v1/orders` is not the primary checkout entrypoint anymore.
Active orders are normally created from validated checkout-session conversion.

### `GET /api/v1/orders`

List orders scoped by authenticated role.

### `GET /api/v1/orders/:orderId`

Return full order details.

### Should include

- snapshots
- payment summary
- rider summary
- timeline
- available actions

### `POST /api/v1/orders/:orderId/accept`

Restaurant accepts order.

### `POST /api/v1/orders/:orderId/reject`

Restaurant rejects order with reason.

### `POST /api/v1/orders/:orderId/start-preparing`

Restaurant marks preparing.

### `POST /api/v1/orders/:orderId/mark-ready`

Restaurant marks ready.

### `POST /api/v1/orders/:orderId/cancel`

Cancel by allowed role and policy.

### `GET /api/v1/orders/:orderId/events`

Return order event timeline.

## Delivery APIs

### `GET /api/v1/delivery/assignments/me`

Return rider assignments.

### `POST /api/v1/delivery/assignments/:assignmentId/accept`

Rider accepts assignment.

### `POST /api/v1/delivery/assignments/:assignmentId/reject`

Rider rejects assignment.

### `POST /api/v1/delivery/assignments/:assignmentId/arrived-restaurant`

Rider marks arrival at restaurant.

### `POST /api/v1/delivery/assignments/:assignmentId/picked-up`

Rider confirms pickup.

### `POST /api/v1/delivery/assignments/:assignmentId/arrived-customer`

Rider marks arrival near customer.

### `POST /api/v1/delivery/assignments/:assignmentId/delivered`

Rider confirms delivery.

### `POST /api/v1/delivery/assignments/:assignmentId/report-issue`

Rider reports issue.

## Staff APIs

### `GET /api/v1/restaurants/:restaurantId/staff`

List restaurant staff.

### `POST /api/v1/restaurants/:restaurantId/staff`

Add restaurant staff.

### `PATCH /api/v1/staff/:staffId`

Update staff permissions or status.

### `PATCH /api/v1/staff/:staffId/deactivate`

Deactivate staff access.

## Review APIs

### `GET /api/v1/restaurants/:restaurantId/reviews`

List restaurant reviews.

## Support APIs

### `GET /api/v1/support/tickets`

List support tickets by role scope.

### `POST /api/v1/support/tickets`

Create support ticket.

### `PATCH /api/v1/support/tickets/:ticketId`

Update ticket state, resolution, or notes.

## Notification APIs

### `GET /api/v1/notifications`

List notifications for current user.

### `PATCH /api/v1/notifications/:notificationId/read`

Mark notification as read.

## Reports APIs

### `GET /api/v1/restaurants/:restaurantId/dashboard`

Return owner dashboard summary.

### `GET /api/v1/restaurants/:restaurantId/reports/sales`

Return sales report.

### `GET /api/v1/restaurants/:restaurantId/reports/orders`

Return order report.

### `GET /api/v1/restaurants/:restaurantId/reports/items`

Return item performance report.

### `GET /api/v1/restaurants/:restaurantId/reports/settlements`

Return payout and settlement-facing report summary.

## Admin APIs

### `GET /api/v1/admin/orders`

Admin platform-wide order visibility.

### `POST /api/v1/admin/orders/:orderId/cancel`

Admin cancel order.

### `POST /api/v1/admin/orders/:orderId/reassign-rider`

Admin reassign rider.

### `GET /api/v1/admin/payments`

Admin payment visibility.

### `POST /api/v1/admin/payments/:paymentId/refund`

Admin initiate refund.

### `GET /api/v1/admin/restaurants`

List restaurants for oversight and approval.

### `PATCH /api/v1/admin/restaurants/:restaurantId/status`

Approve, suspend, or update restaurant operational status.

### `GET /api/v1/admin/riders`

List riders for oversight and approval.

### `PATCH /api/v1/admin/riders/:riderId/status`

Approve, suspend, or update rider status.

### `GET /api/v1/admin/delivery-zones`

List delivery zones.

### `POST /api/v1/admin/vouchers`

Create voucher.

### `PATCH /api/v1/admin/vouchers/:voucherId`

Update voucher.

### `GET /api/v1/admin/settlements`

View settlements and payout queues.

## Error Code Direction

Recommended stable codes:

- `UNAUTHORIZED`
- `FORBIDDEN`
- `VALIDATION_ERROR`
- `NOT_FOUND`
- `RESOURCE_CONFLICT`
- `PHONE_VERIFICATION_REQUIRED`
- `ADDRESS_COORDINATES_REQUIRED`
- `CHECKOUT_ITEM_CHANGED`
- `ORDER_TRANSITION_NOT_ALLOWED`
- `PAYMENT_VERIFICATION_FAILED`
- `PAYMENT_REFUND_NOT_ALLOWED`
- `VOUCHER_INVALID`
- `STAFF_PERMISSION_DENIED`

## Realtime Direction

Realtime should later use:

- primary: WebSocket
- fallback: polling

Business-critical screens should also support REST refetch recovery.

## Production Recommendations

- keep checkout orchestration in service layer
- keep payment verification idempotent
- keep list endpoints paginated
- add `availableActions` in business-critical detail responses
- keep role scopes strict
- align API implementation with checkout-session-first flow, not old order-first checkout

## Notes For Future Documents

This draft must stay aligned with:

- `checkout-and-payment-orchestration.md`
- `pricing-and-serviceability.md`
- `settlement-and-payouts.md`
- `support-and-dispute-operations.md`
- `branch-operations-spec.md`
- `realtime-events-spec.md`
