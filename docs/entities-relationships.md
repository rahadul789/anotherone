# Entities and Relationships

## Purpose

This document defines the core data entities of the platform and how they relate to one another.

It answers:

- What collections or tables exist
- What each entity represents
- Which entities own which data
- Which relationships are one-to-one, one-to-many, or many-to-one
- Which data must be stored as snapshots
- Which data is mutable and which data should be historically preserved

This is a business-oriented data design document, not yet the final database schema.

## Design Principles

- Keep entities separated by business responsibility
- Use snapshots for order history correctness
- Do not rely on mutable live data for historical records
- Avoid deeply nested structures when separate collections are more scalable
- Keep write-heavy and read-heavy concerns practical for MongoDB
- Design entities so frontend dummy JSON can later map cleanly to backend models

## Core Entity List

- User
- Customer Profile
- Address
- Rider Profile
- Restaurant
- Restaurant Branch
- Restaurant Staff
- Restaurant Operating Hours
- Delivery Zone
- Menu Category
- Menu Item
- Menu Variant Group
- Menu Variant Option
- Addon Group
- Addon Option
- Cart
- Checkout Session
- Voucher
- Order
- Order Event
- Payment
- Payment Attempt
- Delivery Assignment
- Rider Earnings Record
- Settlement
- Review
- Support Ticket
- Notification
- Banner / Campaign

## Entity Overview

## 1. User

### Purpose

Represents the authenticated identity in the platform.

### Key responsibility

- login identity
- role assignment
- account status

### Typical fields

- id
- phone
- email
- role
- status
- isVerified
- createdAt
- updatedAt

### Relationships

- one `User` may have one `CustomerProfile`
- one `User` may have one `RiderProfile`
- one `User` may own one or more `Restaurant`
- one `User` may be linked to one or more `RestaurantStaff` records depending on model

### Notes

Authentication identity should stay separate from domain-specific profile details.

## 2. Customer Profile

### Purpose

Stores customer-specific information.

### Typical fields

- userId
- fullName
- defaultAddressId
- savedAddressIds
- avatar
- referralCode
- loyaltyState if added later

### Relationships

- belongs to one `User`
- has many saved addresses
- has many `Order`
- has many `Review`
- has many `SupportTicket`

## 3. Address

### Purpose

Stores customer delivery locations and map-selected coordinates.

### Typical fields

- id
- customerId
- label
- addressLine
- area
- city
- lat
- lng
- contactName
- contactPhone
- deliveryNote
- isDefault

### Relationships

- belongs to one `CustomerProfile`

### Rules

- customer may save up to 3 addresses
- coordinates are mandatory for saved delivery locations

## 4. Rider Profile

### Purpose

Stores rider operational and delivery-related information.

### Typical fields

- userId
- fullName
- phone
- vehicleType
- vehicleNumber
- currentStatus
- currentLat
- currentLng
- zoneIds
- walletBalance if needed later
- onboardingStatus

### Relationships

- belongs to one `User`
- has many `DeliveryAssignment`
- has many `RiderEarningsRecord`

### Notes

If live location updates are frequent, consider keeping rider live presence in a separate fast-changing structure later.

## 5. Restaurant

### Purpose

Represents a restaurant business entity.

### Typical fields

- id
- ownerUserId
- name
- brandSlug
- cuisineTypes
- description
- logo
- coverImage
- status
- approvalStatus
- primaryPhone
- settlementProfileId
- createdAt
- updatedAt

### Relationships

- belongs to one `User` as owner
- has one or more `RestaurantBranch`
- has many `MenuCategory`
- has many `MenuItem`
- has many `AddonGroup`
- has many `Order`
- has many `Review`
- has many `RestaurantStaff`

### Notes

If you start with a single-branch mental model, still leave room for multi-branch support in naming and structure.
Restaurant must not go live before admin approval.

## 6. Restaurant Branch

### Purpose

Represents a physical operating branch for order preparation and pickup.

### Typical fields

- id
- restaurantId
- branchName
- phone
- addressLine
- area
- city
- lat
- lng
- isActive
- acceptsOrders
- prepTimeMin
- deliveryZoneIds

### Relationships

- belongs to one `Restaurant`
- has one `RestaurantOperatingHours`
- has many `Order`
- may have many assigned `RestaurantStaff`

### Notes

Branch should be the operational unit for order fulfillment.

## 7. Restaurant Staff

### Purpose

Represents non-owner team members working under a restaurant.

### Typical fields

- id
- restaurantId
- branchId
- userId
- roleTitle
- permissions
- isActive

### Relationships

- belongs to one `Restaurant`
- may belong to one `RestaurantBranch`
- belongs to one `User`

## 8. Restaurant Operating Hours

### Purpose

Defines open/close schedule.

### Typical fields

- branchId
- dayOfWeek
- openTime
- closeTime
- isClosed
- specialHours

### Relationships

- belongs to one `RestaurantBranch`

## 9. Delivery Zone

### Purpose

Defines areas a branch can serve or where pricing/availability differs.

### Typical fields

- id
- name
- city
- polygon or supported simplified area definition
- deliveryFeeRule
- minOrderAmount
- isActive

### Relationships

- linked to many `RestaurantBranch`
- linked to many `RiderProfile`

### Notes

For MVP, you may start with simpler area-based service rules instead of full map polygons.

## 10. Menu Category

### Purpose

Groups menu items inside a restaurant.

### Typical fields

- id
- restaurantId
- branchId optional if branch-specific menu is needed
- name
- sortOrder
- isActive

### Relationships

- belongs to one `Restaurant`
- has many `MenuItem`

## 11. Menu Item

### Purpose

Represents a purchasable food or beverage item.

### Typical fields

- id
- restaurantId
- branchId optional
- categoryId
- name
- description
- image
- basePrice
- discountPrice optional
- isAvailable
- isVegetarian optional
- prepTag optional
- variantGroupIds
- addonGroupIds
- tags

### Relationships

- belongs to one `Restaurant`
- belongs to one `MenuCategory`
- may reference many `MenuVariantGroup`
- may reference many `AddonGroup`

### Notes

Menu item data is mutable.
Order item snapshot is immutable after order creation.

## 12. Menu Variant Group

### Purpose

Defines variant choices that change the base purchasable form of an item.

### Typical fields

- id
- restaurantId
- name
- selectionType
- variantOptions
- isActive

### Relationships

- belongs to one `Restaurant`
- may be attached to many `MenuItem`

### Notes

Examples include size, portion, or flavor base options.

## 13. Menu Variant Option

### Purpose

Represents a selectable option inside a variant group.

### Typical fields

- id
- groupId
- name
- priceDelta
- isDefault
- isAvailable

### Relationships

- belongs to one `MenuVariantGroup`

## 14. Addon Group

### Purpose

Defines groups of optional or required additions for menu items.

### Typical fields

- id
- restaurantId
- name
- selectionType
- minSelect
- maxSelect
- addonOptions
- isActive

### Relationships

- belongs to one `Restaurant`
- may be attached to many `MenuItem`

## 15. Addon Option

### Purpose

Represents a selectable option inside an addon group.

### Typical fields

- id
- groupId
- name
- price
- isAvailable

### Relationships

- belongs to one `AddonGroup`

## 16. Cart

### Purpose

Stores the in-progress shopping state before order creation.

### Typical fields

- id
- customerId
- restaurantId
- branchId
- items
- pricingPreview
- selectedAddressId
- selectedPaymentMethod
- appliedVoucherId
- updatedAt

### Relationships

- belongs to one customer
- references one restaurant branch at a time in a normal food delivery flow

### Notes

Do not preserve cart as authoritative history after order creation.
Cart item should support both selected variant and selected addons.

## 17. Checkout Session

### Purpose

Represents validated pre-order checkout state before active order conversion.

### Typical fields

- id
- customerId
- restaurantId
- branchId
- status
- verifiedPhoneSnapshot
- addressSnapshot
- itemsSnapshot
- pricingSnapshot
- paymentMethod
- expiresAt
- convertedOrderId optional
- createdAt

### Relationships

- belongs to one customer
- may convert into one `Order`
- may have one or more `PaymentAttempt`

### Notes

Checkout session is not an active operational order.
Restaurants should not see it in incoming orders.

## 18. Voucher

### Purpose

Represents discount or promotional rule.

### Typical fields

- id
- code
- type
- value
- threshold
- maxDiscount
- validFrom
- validTo
- usageLimit
- perUserLimit
- usedCount
- scopeType
- restaurantIds
- eligibilityRules
- isActive

### Relationships

- may apply to many customers or restaurants depending on rule design

### Notes

Voucher should support:

- flat discount
- percentage discount
- free delivery
- global scope
- restaurant-specific scope

## 19. Order

### Purpose

Represents the central business transaction.

### Typical fields

- id
- orderCode
- customerId
- restaurantId
- branchId
- riderId optional
- status
- paymentStatus
- fulfillmentStatus
- deliveryStatus
- cancellationStage
- pricing
- timeline
- paymentMethod
- customerSnapshot
- addressSnapshot
- restaurantSnapshot
- itemsSnapshot
- notes

### Relationships

- belongs to one customer
- belongs to one restaurant
- belongs to one branch
- may belong to one rider through active assignment
- has many `OrderEvent`
- has one or more `Payment` records depending on payment model
- may be created from one `CheckoutSession`
- has one current `DeliveryAssignment`
- may have one `Review`
- may have one or more `SupportTicket`

### Snapshot Requirements

The order must store immutable snapshots for:

- customer display name and phone
- delivery address
- restaurant name and branch info
- ordered items
- selected variant names and price deltas
- selected addon names and prices
- final pricing breakdown

### Notes

This is the most important entity in the system.

## 20. Order Event

### Purpose

Provides timeline and audit trail of order changes.

### Typical fields

- id
- orderId
- type
- actorType
- actorId
- previousState
- nextState
- reason
- metadata
- createdAt

### Relationships

- belongs to one `Order`

### Notes

This should exist even if the order document also stores a simplified timeline.

## 21. Payment

### Purpose

Represents payment attempt or settlement capture for an order.

### Typical fields

- id
- orderId
- customerId
- method
- provider
- amount
- status
- gatewayTransactionId
- gatewayPayloadReference
- paidAt
- refundAt
- failureReason

### Relationships

- belongs to one `Order`
- belongs to one customer

### Notes

If you want strong auditability, payment should not be just embedded inside order.

## 22. Payment Attempt

### Purpose

Represents a specific payment try linked to a checkout session or order flow.

### Typical fields

- id
- checkoutSessionId
- orderId optional
- customerId
- method
- provider
- amount
- status
- gatewayTransactionId
- gatewayPayloadReference
- initiatedAt
- completedAt
- failureReason

### Relationships

- belongs to one `CheckoutSession`
- may later relate to one `Order`
- belongs to one customer

### Notes

Multiple payment attempts may exist for one checkout session, but only one session may convert to one active order.

## 23. Delivery Assignment

### Purpose

Represents rider dispatch linkage for an order.

### Typical fields

- id
- orderId
- riderId
- assignmentStatus
- assignedAt
- acceptedAt
- arrivedAtRestaurantAt
- pickedUpAt
- arrivedAtCustomerAt
- completedAt
- rejectedAt
- issueReason
- liveTrackingEnabled

### Relationships

- belongs to one `Order`
- belongs to one `RiderProfile`

### Notes

Useful for dispatch history and reassignment tracking.
Live rider location should be available only for active delivery windows.

## 24. Rider Earnings Record

### Purpose

Tracks what the rider earned for a completed delivery.

### Typical fields

- id
- riderId
- orderId
- amount
- earningType
- status
- createdAt

### Relationships

- belongs to one rider
- belongs to one order

## 25. Settlement

### Purpose

Tracks money owed to or from restaurant and platform at financial reporting level.

### Typical fields

- id
- restaurantId
- orderId optional if per-order settlement
- grossAmount
- commissionAmount
- deliveryFeeAmount
- discountShare
- netPayout
- settlementStatus
- payoutReference

### Relationships

- belongs to one restaurant
- may reference one order or a payout batch

### Notes

Even if full settlement logic comes later, design for it now.

## 26. Review

### Purpose

Stores customer feedback after successful order delivery.

### Typical fields

- id
- orderId
- customerId
- restaurantId
- rating
- comment
- createdAt

### Relationships

- belongs to one order
- belongs to one customer
- belongs to one restaurant

## 27. Support Ticket

### Purpose

Tracks post-order or operational issues.

### Typical fields

- id
- orderId optional
- customerId optional
- restaurantId optional
- riderId optional
- category
- status
- priority
- description
- resolution
- assignedAdminId
- createdAt
- updatedAt

### Relationships

- may relate to one order
- may relate to one customer, restaurant, or rider

### Notes

Support ticket should support more than just customer complaints.

## 28. Notification

### Purpose

Tracks push, in-app, SMS, or email notifications.

### Typical fields

- id
- recipientType
- recipientId
- channel
- templateKey
- title
- body
- relatedOrderId optional
- status
- sentAt
- readAt
- notificationType

### Relationships

- may belong to any user-facing actor
- may reference one order

## 29. Banner / Campaign

### Purpose

Supports promotional content shown in apps or web dashboards.

### Typical fields

- id
- title
- image
- linkedEntityType
- linkedEntityId
- validFrom
- validTo
- isActive

## Relationship Summary

### User-centered

- `User` -> `CustomerProfile` = one-to-one
- `CustomerProfile` -> `Address` = one-to-many, max 3
- `User` -> `RiderProfile` = one-to-one
- `User` -> `Restaurant` = one-to-many
- `User` -> `RestaurantStaff` = one-to-many

### Restaurant-centered

- `Restaurant` -> `RestaurantBranch` = one-to-many
- `Restaurant` -> `MenuCategory` = one-to-many
- `Restaurant` -> `MenuItem` = one-to-many
- `Restaurant` -> `AddonGroup` = one-to-many
- `Restaurant` -> `RestaurantStaff` = one-to-many
- `Restaurant` -> `Order` = one-to-many
- `Restaurant` -> `Review` = one-to-many

### Menu-centered

- `MenuCategory` -> `MenuItem` = one-to-many
- `MenuItem` -> `MenuVariantGroup` = many-to-many by reference
- `MenuVariantGroup` -> `MenuVariantOption` = one-to-many
- `MenuItem` -> `AddonGroup` = many-to-many by reference
- `AddonGroup` -> `AddonOption` = one-to-many

### Order-centered

- `CustomerProfile` -> `CheckoutSession` = one-to-many
- `CheckoutSession` -> `PaymentAttempt` = one-to-many
- `CheckoutSession` -> `Order` = one-to-one after successful conversion
- `CustomerProfile` -> `Order` = one-to-many
- `Order` -> `OrderEvent` = one-to-many
- `Order` -> `Payment` = one-to-many or one-to-one depending on future retry model
- `Order` -> `DeliveryAssignment` = one-to-many historically, one active at a time
- `Order` -> `Review` = one-to-one in normal rule
- `Order` -> `SupportTicket` = one-to-many

### Rider-centered

- `RiderProfile` -> `DeliveryAssignment` = one-to-many
- `RiderProfile` -> `RiderEarningsRecord` = one-to-many

## Mutable vs Immutable Data

## Mutable Data

- user profile
- rider profile
- restaurant info
- restaurant open/close state
- menu item availability
- addon availability
- delivery fee rules
- voucher validity

## Immutable Or Historically Preserved Data

- order item snapshots
- order pricing snapshot
- delivery address snapshot used in the order
- payment attempt history
- order event log
- settlement records

## Snapshot Strategy

### Must snapshot inside order

- item name
- item unit price
- addon names and prices
- quantity
- restaurant name
- branch name
- customer name
- delivery address
- phone relevant for that order
- final fee breakdown

### Should not rely on live source after ordering

- menu item current price
- menu item current name
- restaurant current address
- customer current profile name

## Recommended MongoDB Direction

- Use separate collections for high-value entities
- Embed small stable substructures inside order when they are order-specific snapshots
- Avoid giant embedded arrays for frequently changing operational histories if they grow too much
- Index `orderCode`, `customerId`, `restaurantId`, `riderId`, `status`, and timestamps
- Index payment transaction references
- Index support ticket status and priority

## Dummy Data Recommendation

Use shared global dummy JSON grouped by domain:

- `users.json`
- `restaurants.json`
- `menu-categories.json`
- `menu-items.json`
- `addon-groups.json`
- `orders.json`
- `order-events.json`
- `payments.json`
- `riders.json`
- `delivery-assignments.json`
- `reviews.json`
- `support-tickets.json`
- `notifications.json`

This will help all apps use the same fake data model before real APIs.

## Production Recommendations

- Keep `Order`, `OrderEvent`, `Payment`, and `DeliveryAssignment` as first-class entities
- Build for auditability from the beginning
- Leave room for restaurant multi-branch support
- Keep customer-facing data model simple, but admin/backoffice model explicit
- Design dummy data in backend-ready shape to reduce refactor later

## Notes For Future Documents

This document should stay aligned with:

- `platform-foundation.md`
- `roles-permissions.md`
- `order-lifecycle.md`
- `order-status-rules.md`
- upcoming payment, refund, and restaurant-owner web documents
