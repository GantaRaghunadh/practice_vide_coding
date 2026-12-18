# Owner Workflow Contracts

These contracts are implementation-neutral and describe state changes expected by the MVP.

## Register Owner

Input: owner name, normalized mobile number, password, business name, village, preferred language.

Outcome: create authenticated identity and isolated business profile; reject duplicate mobile
numbers; return to setup or dashboard.

## Reset Password

Input: mobile number, verified recovery credential or support token, new password.

Outcome: update password only after recovery verification and revoke stale sessions where required.

## Customer

Create, update, search, view, and deactivate. Reject duplicate normalized name/mobile combinations
within one business. Never expose other-owner records.

## Machinery and Rates

Create/update machinery and operation types. Activate/deactivate records. Configure effective
machine-operation rates and preserve prior effective rates.

## Booking

Create pending or confirmed booking. Confirm or cancel with reason. Reject overlapping booking
ranges for the same machinery. Assign a unique reference number.

## Rental Operation

Create from booking or immediately. Start and end active operations. Reject chronological errors,
overlapping active operations, and overlapping active bookings. Snapshot final billing and preserve
it after later rate changes.

## Payment

Submit advance, partial, full, or later payment. Reject duplicate submission using an idempotency
key and reject payments that create negative outstanding balance.

## Reversal and Refund

Select original payment, adjustment type, amount, reason, and actor. Reject cumulative adjustments
that exceed the eligible original payment amount. Preserve the original payment and recalculate
balances.

## Receipt

Generate, preview, print, reprint, and download PDF. Select A4 or 58mm/80mm layout and English,
Telugu, or Hindi. The receipt snapshot includes business, customer, machinery, operation, duration,
billing, payment, outstanding, status, and language.

## History, Reports, and Exports

Filter rentals and generate dashboard, daily, weekly, monthly, custom, customer, machinery,
operation, revenue, collection, and outstanding reports. Export exactly the selected records to
CSV/Excel-compatible or PDF output.

## Cross-Cutting Rules

Every owner mutation must verify authentication and ownership, validate input, return user-safe
errors, and use an atomic database operation for conflict-sensitive or financial state changes.
