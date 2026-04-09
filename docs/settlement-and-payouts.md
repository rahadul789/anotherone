# Settlement and Payouts

## Purpose

This document defines how money moves across the platform after an order is placed and completed.

It answers:

- how restaurant payout is calculated
- how platform commission is handled
- how rider earnings are tracked
- how COD cash is reconciled
- how vouchers and discounts affect settlement
- how settlement statuses should behave

This document is the financial operations source of truth for the platform.

## Core Principles

- financial records must be auditable
- settlement logic must be explicit
- completed delivery does not automatically mean payout completed
- COD and prepaid orders need different reconciliation handling
- discounts must clearly define who bears the cost

## Main Financial Actors

- Customer
- Platform
- Restaurant
- Rider
- Admin / Finance operations

## Money Components

Each order may include:

- item subtotal
- item-level discount
- voucher discount
- delivery fee
- service fee if enabled later
- platform commission
- rider earning
- restaurant net payout

## Main Business Recommendation For MVP

Keep settlement logic simple and explicit.

Recommended model:

- platform earns commission from restaurant
- delivery fee belongs to platform first
- rider earning is paid from platform delivery economics
- restaurant payout is based on food sale portion, adjusted by commission and discount share

## Settlement Calculation Model

## Base Definitions

- `grossFoodAmount` = item subtotal after item-level pricing
- `voucherDiscount` = discount given by promo logic
- `deliveryFee` = customer-paid delivery charge
- `tax` = not modeled yet unless needed later
- `platformCommission` = agreed commission on eligible food amount
- `riderEarning` = delivery earning for the rider
- `restaurantNetPayout` = final amount owed to restaurant

## Recommended MVP Formula

```txt
eligibleFoodAmount = grossFoodAmount - restaurantBorneDiscount
platformCommission = eligibleFoodAmount * commissionRate
restaurantNetPayout = eligibleFoodAmount - platformCommission
```

Delivery fee is handled separately from restaurant payout.

## Important Rule

Do not mix restaurant food payout and rider delivery earning into one unclear value.

Keep these clearly separated.

## Discount Share Policy

Voucher discount must define who bears the cost.

## Recommended discount share types

- `PLATFORM_BEAR`
- `RESTAURANT_BEAR`
- `SHARED`

## Examples

### Platform-borne voucher

- customer gets 100 BDT off
- restaurant should not lose that 100 BDT
- platform absorbs the discount

### Restaurant-borne voucher

- discount reduces restaurant payout base

### Shared voucher

- discount is split by configured ratio

## Recommended MVP Decision

For simplicity, start with:

- global vouchers = mostly `PLATFORM_BEAR`
- restaurant-specific vouchers = usually `RESTAURANT_BEAR` or configurable

## Delivery Fee Handling

Customer-paid delivery fee does not automatically belong to restaurant.

Recommended rule:

- delivery fee is a platform-controlled component
- rider earning is paid out from platform side
- restaurant payout should be based on food revenue, not customer delivery fee

## Rider Earnings

## Purpose

Track how much the rider earns for each completed delivery.

## Recommended MVP Rule

Use per-order rider earning records.

Each completed delivery should create:

- rider earning record
- earning status
- reconciliation reference if needed later

## Suggested rider earning inputs

- base delivery earning
- distance consideration if business adds later
- bonus or penalty if business adds later

## Recommendation

For MVP, keep rider earning simple and fixed-rule based.
Do not make it too dynamic too early.

## Restaurant Payout Logic

## Prepaid Order

If customer paid digitally:

- platform receives money first
- restaurant payout becomes payable after successful completion and settlement processing

## COD Order

If customer paid cash on delivery:

- rider may collect cash from customer
- platform must reconcile collected cash against order and rider account
- restaurant payout must not be treated as settled until cash reconciliation is confirmed

## Important Rule

COD creates operational finance risk and needs explicit reconciliation state.

## COD Reconciliation Model

## Recommended MVP Rule

When rider collects cash:

1. order marked delivered
2. payment status marked paid
3. COD reconciliation record is still pending until platform confirms rider cash submission

## Why this matters

Delivered and paid by customer does not guarantee platform has physically received the cash from rider yet.

## Recommended COD states

```ts
type CodReconciliationStatus =
  | "NOT_APPLICABLE"
  | "PENDING_RIDER_SUBMISSION"
  | "SUBMITTED_BY_RIDER"
  | "VERIFIED_BY_ADMIN"
  | "DISPUTED";
```

## Settlement Status Model

Recommended settlement status values:

```ts
type SettlementStatus =
  | "PENDING"
  | "READY_FOR_PAYOUT"
  | "PAID_OUT"
  | "ON_HOLD"
  | "DISPUTED"
  | "ADJUSTED";
```

## Meaning

### `PENDING`

- order completed but finance processing not finalized

### `READY_FOR_PAYOUT`

- settlement verified and queued for restaurant payout

### `PAID_OUT`

- restaurant payout completed

### `ON_HOLD`

- payout blocked due to reconciliation or operational issue

### `DISPUTED`

- payout blocked due to financial disagreement or issue

### `ADJUSTED`

- original settlement needed correction

## When Settlement Record Is Created

Recommended rule:

- create initial settlement record when order reaches successful delivery or valid financial completion milestone

### Prepaid

- settlement can move toward payout after delivery completion

### COD

- settlement should remain more cautious until cash reconciliation is verified

## Payout Cycle Recommendation

For MVP, use simple batch payout cycles.

Recommended options:

- daily
- every 2 days
- weekly

## Strong recommendation

Start with `daily or every 2 days` operational reporting, but actual payout can still be manual or semi-manual in early phase.

## Restaurant Payout Status Does Not Equal Order Payment Status

Important distinction:

- `paymentStatus = PAID` means customer-side payment recognized
- `settlementStatus = PAID_OUT` means restaurant has received its payout

These must not be merged.

## Refund Impact On Settlement

## If order is cancelled before completion

- settlement should not proceed normally

## If prepaid refund happens

- finance records must reflect refund
- restaurant payout must be blocked or reversed depending on timing

## If partial refund happens after delivery

- adjustment entry may be required
- settlement may move to `ADJUSTED`

## Manual Adjustment Cases

Admin or finance may need manual adjustment for:

- wrong payout amount
- partial refund after completion
- rider cash shortage
- restaurant dispute
- duplicate settlement entry

All such actions must be audited.

## Suggested Settlement Fields

Settlement record may include:

- id
- orderId
- restaurantId
- customerPaymentMethod
- grossFoodAmount
- voucherDiscountTotal
- restaurantBorneDiscount
- platformBorneDiscount
- sharedDiscountRestaurantPart
- sharedDiscountPlatformPart
- platformCommissionRate
- platformCommissionAmount
- deliveryFeeAmount
- riderEarningAmount
- restaurantNetPayout
- settlementStatus
- codReconciliationStatus
- payoutBatchId
- payoutReference
- createdAt
- updatedAt

## Suggested Rider Earnings Fields

Rider earnings record may include:

- id
- riderId
- orderId
- earningAmount
- earningType
- status
- payoutBatchId
- createdAt

## Restaurant Reporting Impact

Restaurant-owner web should later show:

- completed orders revenue
- expected payout
- paid-out amount
- on-hold settlement amount
- refunded or adjusted impact

For MVP, this can start as summary reporting before full payout tooling.

## Admin / Finance Operational Responsibilities

Admin or finance should be able to:

- view settlement entries
- mark COD cash as verified
- move payout batches forward
- place settlements on hold
- resolve disputes
- apply audited adjustments

## Example Settlement Scenarios

## 1. Prepaid successful order

- customer pays online
- order delivered
- settlement created
- restaurant payout becomes ready

## 2. COD successful order

- rider collects cash
- order delivered
- COD reconciliation pending
- settlement on hold or pending until admin verifies cash submission

## 3. Restaurant-specific voucher

- voucher discount may reduce restaurant payout according to bearer rule

## 4. Platform global voucher

- platform absorbs discount
- restaurant payout base should remain protected if policy says platform bears it

## Production Recommendations

- keep settlement records separate from order records
- keep COD reconciliation explicit
- separate payment status from settlement status
- define discount bearer clearly for each voucher
- treat rider earnings as first-class financial records
- allow manual adjustments only with audit trail

## Notes For Future Documents

This document must stay aligned with:

- `payment-cancellation-refund.md`
- `pricing-and-serviceability.md`
- `entities-relationships.md`
- `restaurant-owner-web-spec.md`
- future admin finance operations docs
