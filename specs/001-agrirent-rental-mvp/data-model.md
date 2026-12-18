# Phase 1 Data Model

## business

- `id`: UUID primary key
- `owner_auth_id`: unique authenticated identity reference
- `owner_name`, `mobile_number`, `business_name`, `village`, `address`
- `preferred_language`, `currency_code`, `receipt_settings`
- `created_at`, `updated_at`

## role_assignment

- `id`, `business_id`, `auth_id`, `role`, `status`, `created_at`, `updated_at`
- MVP stores the owner role only; future roles remain data-model-compatible.

## customer

- `id`, `business_id`, `name`, `mobile_number`, `village`, `address`, `notes`
- `status`, `created_at`, `updated_at`
- Unique constraint: `(business_id, normalized_name, normalized_mobile_number)`

## machinery

- `id`, `business_id`, `name`, `category`, `registration_number`, `description`
- `status`, `created_at`, `updated_at`

## operation_type

- `id`, `business_id`, `name`, `status`, `created_at`, `updated_at`
- Unique constraint: `(business_id, normalized_name)`

## machinery_operation_rate

- `id`, `business_id`, `machinery_id`, `operation_type_id`
- `billing_method`, `amount_minor`, `currency_code`
- `minimum_duration`, `rounding_policy`, `effective_from`, `effective_to`
- `created_at`, `updated_at`

## booking

- `id`, `business_id`, `customer_id`, `machinery_id`, `operation_type_id`
- `work_location`, `scheduled_start`, `scheduled_end`, `status`, `notes`
- `reference_number`, `cancellation_reason`, `created_at`, `updated_at`
- Validation: scheduled end is later than scheduled start when supplied.

## rental_operation

- `id`, `business_id`, `booking_id`, `customer_id`, `machinery_id`, `operation_type_id`
- `work_location`, `started_at`, `ended_at`, `duration_seconds`
- `billing_method`, `rate_snapshot_minor`, `minimum_duration`, `rounding_policy`
- `calculated_charge_minor`, `additional_charges_minor`, `discount_minor`, `total_minor`
- `status`, `charge_confirmed_at`, `created_at`, `updated_at`
- Validation: ended time is later than started time.
- Conflict constraint: only one row per machinery may be active.

## payment

- `id`, `business_id`, `rental_operation_id`, `customer_id`
- `amount_minor`, `payment_method`, `payment_reference`, `paid_at`, `notes`
- `idempotency_key`, `status`, `created_at`, `updated_at`
- Unique constraint: `(business_id, idempotency_key)`

## payment_adjustment

- `id`, `business_id`, `original_payment_id`, `rental_operation_id`
- `adjustment_type`, `amount_minor`, `reason`, `processed_at`
- `actor_auth_id`, `created_at`
- Adjustment types: reversal or refund.
- Cumulative adjustments cannot exceed the eligible original payment amount.

## receipt

- `id`, `business_id`, `rental_operation_id`, `receipt_number`
- `language_code`, `layout`, `snapshot_json`, `payment_snapshot_json`
- `generated_at`, `storage_path`

## audit_log

- `id`, `business_id`, `actor_auth_id`, `entity_type`, `entity_id`
- `action`, `previous_value`, `new_value`, `reason`, `created_at`

Audit entries are append-only for material rate, time, charge, payment, refund, status, cancellation,
and receipt changes.

## business_setting

- `id`, `business_id`, `key`, `value_json`, `created_at`, `updated_at`
- Unique constraint: `(business_id, key)`

## Relationships

- Business has many customers, machinery, operation types, rates, bookings, operations, payments,
  adjustments, receipts, settings, and audit logs.
- Customer has many bookings and operations.
- Machinery has many bookings and operations.
- Operation type has many rates, bookings, and operations.
- Booking may produce one rental operation.
- Rental operation has many payments and receipts.
- Payment has many adjustments.

## Lifecycle States

- Booking: `pending`, `confirmed`, `active`, `completed`, `cancelled`
- Rental operation: `active`, `completed`, `corrected`, `cancelled`
- Customer/machinery/operation type: `active`, `inactive`
- Payment: original records remain posted; reversals/refunds are separate adjustments.

## Balance Formulas

```text
posted_payments = sum(posted payment amounts)
reversed_amount = sum(reversal adjustments)
refund_amount = sum(refund adjustments)
total_paid_and_refunded = posted_payments - reversed_amount - refund_amount
outstanding = max(total_charge_minor - total_paid_and_refunded, 0)
```

Payment status is unpaid at full outstanding, partial between zero and full outstanding, and paid
at zero outstanding.
