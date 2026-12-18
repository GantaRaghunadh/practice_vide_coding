# AgriRent MVP Validation Quickstart

## Prerequisites

- Node.js and the repository package manager
- Supabase project and migration tooling
- Playwright and test database support
- Separate development, test, and production environment variables

## Setup

1. Install dependencies.
2. Configure environment variables.
3. Apply Supabase migrations and RLS policies.
4. Start the Next.js development server.

## Core Journey

1. Register an owner with mobile number and password.
2. Set business details and language.
3. Create a customer.
4. Create machinery and an operation type.
5. Configure a rental rate.
6. Create a booking or immediate operation.
7. Start and end the operation.
8. Verify duration and calculated charge.
9. Record advance or partial payment.
10. Generate and download a receipt.
11. Review history and outstanding balance.

## Required Tests

### Authentication and Isolation

- Reject duplicate owner mobile numbers.
- Reject cross-owner reads and mutations.
- Verify password recovery according to the selected mechanism.
- Verify protected routes block unauthenticated users.

### Operations

- Reject overlapping active operations.
- Reject overlapping bookings.
- Test operations spanning midnight and multiple days.
- Reject invalid start/end chronology.
- Preserve historical rate snapshots.

### Financial Integrity

- Test hourly, per-minute, fixed, per-acre/unit, and daily calculations.
- Test minimum duration and rounding.
- Test partial payments and duplicate submission.
- Reject negative balances.
- Test partial reversal/refund and eligible cumulative limits.
- Reconcile paid, refunded, reversed, and outstanding totals.

### Receipt and Export

- Generate English, Telugu, and Hindi receipts.
- Test A4 and 58mm/80mm layouts.
- Verify CSV/PDF exports contain no unauthorized or duplicate rows.

### Responsive and Accessibility

- Complete core flows at 360-pixel and larger widths.
- Verify loading, empty, validation, success, and error states.
- Verify keyboard focus and readable labels.

## Verification

```text
npm run lint
npm run build
npm run test
npm run test:e2e
```

## Completion Criteria

- Lint and build pass.
- Core owner flow passes end-to-end.
- RLS isolation tests pass.
- Overlapping operation and booking tests pass.
- Financial reconciliation tests pass.
- Receipt and export tests pass.
- Mobile, tablet, and desktop acceptance tests pass.
