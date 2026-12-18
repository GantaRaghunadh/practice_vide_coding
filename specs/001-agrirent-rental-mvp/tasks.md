# Tasks: AgriRent Rental Management MVP

**Input**: Design documents from `/specs/001-agrirent-rental-mvp/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Organization**: Tasks are grouped by user story for independent implementation and testing.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Parallelizable when it uses a different file and has no dependency on an incomplete task.
- **[Story]**: Required only for user-story phases.
- Every task includes an exact repository-relative file path.

## Phase 1: Setup (Shared Infrastructure)

- [ ] T001 Create feature directories from `specs/001-agrirent-rental-mvp/plan.md` in `src/app/`,
  `src/components/`, `src/features/`, `src/lib/`, `src/services/`, `src/types/`,
  `src/constants/`, `src/config/`, `src/utils/`, `supabase/`, and `tests/`
- [ ] T002 Install Supabase, Zod, React Hook Form, Lucide, test, and export dependencies in
  `package.json`
- [ ] T003 Configure strict TypeScript compiler options in `tsconfig.json`
- [ ] T004 [P] Configure shared development, test, and production variables in `.env.example`
- [ ] T005 [P] Configure Tailwind theme, typography, and mobile breakpoints in
  `src/app/globals.css`
- [ ] T006 [P] Configure the unit test runner in `vitest.config.ts`
- [ ] T007 [P] Configure Playwright responsive end-to-end tests in `playwright.config.ts`
- [ ] T008 [P] Create shared UI primitives in `src/components/ui/`
- [ ] T009 [P] Create shared layout, loading, empty, and error components in
  `src/components/common/` and `src/components/layout/`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Complete security and infrastructure that blocks every user story.

- [ ] T010 Create the initial schema migration for `business`, `role_assignment`, `customer`,
  `machinery`, `operation_type`, `machinery_operation_rate`, `booking`, `rental_operation`,
  `payment`, `payment_adjustment`, `receipt`, `audit_log`, and `business_setting` in
  `supabase/migrations/`
- [ ] T011 Implement primary keys, ownership foreign keys, timestamps, indexes, unique constraints,
  lifecycle constraints, active-operation constraints, and idempotency constraints from
  `data-model.md` in `supabase/migrations/`
- [ ] T012 Implement owner-membership and RLS helper SQL in `supabase/migrations/`
- [ ] T013 Implement transaction-safe database functions for machine conflicts, payment posting,
  adjustment limits, and balance recalculation in `supabase/migrations/`
- [ ] T014 [P] Implement browser Supabase client configuration in `src/lib/supabase/client.ts`
- [ ] T015 [P] Implement server Supabase client configuration in `src/lib/supabase/server.ts`
- [ ] T016 [P] Implement server owner authorization helpers in `src/lib/supabase/authorization.ts`
- [ ] T017 [P] Implement centralized Zod validation exports in `src/lib/validation/`
- [ ] T018 [P] Implement centralized error mapping in `src/lib/errors/error-handler.ts`
- [ ] T019 [P] Implement structured audit and operational logging in `src/lib/audit/logger.ts`
- [ ] T020 [P] Create English, Telugu, and Hindi catalogs in `src/lib/localization/`
- [ ] T021 [P] Implement locale persistence and server locale resolution in
  `src/lib/localization/`
- [ ] T022 [P] Implement minor-unit money conversion and balance formulas in
  `src/lib/financial/calculations.ts`
- [ ] T023 [P] Implement RLS isolation test fixtures in `supabase/tests/rls/`
- [ ] T024 [P] Implement authentication and route test setup in `tests/e2e/auth.setup.ts`

**Checkpoint**: Foundation ready; user stories may start.

---

## Phase 3: User Story 1 - Set Up the Rental Business (Priority: P1) MVP

**Goal**: An owner can register, sign in, configure the business, machinery, operations, and rates.

**Independent Test**: A new owner completes registration, business setup, one machine, operation,
rate, sign-out, and sign-in.

- [ ] T025 [P] [US1] Add registration and mobile/password integration tests in
  `tests/integration/auth.test.ts`
- [ ] T026 [P] [US1] Add owner isolation RLS tests for `business.owner_auth_id`,
  `business.mobile_number`, and `role_assignment.business_id` per `data-model.md` in
  `supabase/tests/rls/auth.test.sql`
- [ ] T027 [P] [US1] Add setup end-to-end coverage in `tests/e2e/user-story-1.spec.ts`
- [ ] T028 [P] [US1] Implement registration, sign-in, and sign-out validation in
  `src/features/authentication/schemas.ts`
- [ ] T029 [P] [US1] Implement owner sign-in and sign-out Server Actions in
  `src/features/authentication/actions.ts`
- [ ] T030 [P] [US1] Implement forgotten-password recovery UI and action in
  `src/features/authentication/` and `src/app/(auth)/`
- [ ] T031 [P] [US1] Implement owner and business profile types in
  `src/features/business/types.ts`
- [ ] T032 [P] [US1] Implement business validation for `business.owner_name`,
  `business.mobile_number`, `business.business_name`, `business.village`, `business.address`,
  `business.preferred_language`, `business.currency_code`, and `business.receipt_settings` per
  `data-model.md` in `src/features/business/schemas.ts`
- [ ] T033 [US1] Implement business profile and settings Server Actions in
  `src/features/business/actions.ts`
- [ ] T034 [P] [US1] Implement machinery lifecycle UI using `machinery.status`,
  `machinery.registration_number`, and ownership fields per `data-model.md` in
  `src/features/machinery/`
- [ ] T035 [P] [US1] Implement operation-type management using
  `operation_type.normalized_name` uniqueness and `operation_type.status` per `data-model.md` in
  `src/features/operations/`
- [ ] T036 [P] [US1] Implement rate configuration for
  `machinery_operation_rate.billing_method`, `amount_minor`, `minimum_duration`,
  `rounding_policy`, `effective_from`, and `effective_to` per `data-model.md` in
  `src/features/rates/`
- [ ] T037 [US1] Add registration, sign-in, business, machinery, operation, and rate routes in
  `src/app/(auth)/` and `src/app/(dashboard)/`
- [ ] T038 [US1] Add authenticated dashboard navigation, loading, and empty states in
  `src/app/(dashboard)/` and `src/components/layout/`
- [ ] T039 [US1] Persist owner language, currency, and receipt preferences across sessions in
  `src/features/settings/`

**Checkpoint**: User Story 1 complete and independently testable.

---

## Phase 4: User Story 2 - Register and Maintain Customers (Priority: P1)

**Goal**: An owner can create, search, update, deactivate, and review customers.

**Independent Test**: Create a customer, reject an exact duplicate, search/update it, and view
consolidated rental and outstanding-balance data.

- [ ] T040 [P] [US2] Add customer duplicate and owner-isolation integration tests in
  `tests/integration/customers.test.ts`
- [ ] T041 [P] [US2] Add customer end-to-end coverage in `tests/e2e/user-story-2.spec.ts`
- [ ] T042 [P] [US2] Implement customer validation for `customer.name`, `customer.mobile_number`,
  `customer.village`, `customer.address`, `customer.notes`, and `customer.status` per
  `data-model.md` in `src/features/customers/schemas.ts`
- [ ] T043 [P] [US2] Implement create, update, search, view, and deactivate Server Actions in
  `src/features/customers/actions.ts`
- [ ] T044 [US2] Implement normalized duplicate rejection for
  `(customer.business_id, customer.normalized_name, customer.normalized_mobile_number)` in
  `src/features/customers/actions.ts`
- [ ] T045 [P] [US2] Implement customer list and search UI in
  `src/features/customers/components/`
- [ ] T046 [P] [US2] Implement customer form and detail UI in
  `src/features/customers/components/`
- [ ] T047 [US2] Implement customer rental, payment, and outstanding summary queries in
  `src/features/customers/services.ts`
- [ ] T048 [US2] Add customer routes in `src/app/(dashboard)/customers/`

**Checkpoint**: User Story 2 complete and independently testable.

---

## Phase 5: User Story 3 - Record a Rental Operation (Priority: P1)

**Goal**: An owner can create bookings/immediate rentals, prevent conflicts, and calculate charges.

**Independent Test**: Create a booking or immediate rental, start/end it, and verify duration and
historical charge snapshot.

- [ ] T049 [P] [US3] Add booking and active-operation conflict integration tests in
  `tests/integration/rental-operations.test.ts`
- [ ] T050 [P] [US3] Add charge unit tests for hourly, per-minute, fixed, per-acre/unit, and daily
  billing in `tests/unit/rental-charges.test.ts`
- [ ] T051 [P] [US3] Add rental operation end-to-end coverage in `tests/e2e/user-story-3.spec.ts`
- [ ] T052 [P] [US3] Implement booking validation for `booking.work_location`,
  `booking.scheduled_start`, `booking.scheduled_end`, `booking.status`, `booking.notes`, and
  `booking.cancellation_reason` per `data-model.md` in `src/features/bookings/schemas.ts`
- [ ] T053 [P] [US3] Implement booking confirmation and cancellation actions in
  `src/features/bookings/actions.ts`
- [ ] T054 [P] [US3] Implement operation validation for `rental_operation.started_at`,
  `rental_operation.ended_at`, `rental_operation.duration_seconds`,
  `rental_operation.additional_charges_minor`, `rental_operation.discount_minor`, and
  `rental_operation.status` per `data-model.md` in `src/features/operations/schemas.ts`
- [ ] T055 [US3] Implement booking and availability transactions using
  `booking.machinery_id`, `booking.scheduled_start`, and `booking.scheduled_end` in
  `src/features/bookings/services.ts`
- [ ] T056 [US3] Implement transaction-safe start/end actions using
  `rental_operation.machinery_id`, `rental_operation.started_at`,
  `rental_operation.ended_at`, and `rental_operation.status` in
  `src/features/operations/actions.ts`
- [ ] T057 [P] [US3] Implement midnight and multi-day duration calculation in
  `src/lib/financial/duration.ts`
- [ ] T058 [P] [US3] Implement charge snapshots for
  `rental_operation.billing_method`, `rate_snapshot_minor`, `minimum_duration`,
  `rounding_policy`, `calculated_charge_minor`, `total_minor`, additional charges, and discounts
  per `data-model.md` in `src/lib/financial/charges.ts`
- [ ] T059 [P] [US3] Implement active operation list and elapsed-time UI in
  `src/features/operations/components/`
- [ ] T060 [P] [US3] Implement booking and immediate-rental forms in
  `src/features/bookings/components/` and `src/features/operations/components/`
- [ ] T061 [US3] Add booking and operation routes in `src/app/(dashboard)/bookings/` and
  `src/app/(dashboard)/operations/`
- [ ] T062 [US3] Implement authorized operation correction and audit history in
  `src/features/operations/actions.ts` and `src/features/operations/audit.ts`

**Checkpoint**: User Story 3 complete and independently testable.

---

## Phase 6: User Story 4 - Record Payments and Generate Receipts (Priority: P1)

**Goal**: An owner can collect payments, issue reversals/refunds, recalculate balances, and issue
receipts.

**Independent Test**: Record advance/partial payments and a reversal/refund, verify balance, and
preview/download a multilingual receipt.

- [ ] T063 [P] [US4] Add immutable-payment, reversal, refund, and balance integration tests in
  `tests/integration/payments.test.ts`
- [ ] T064 [P] [US4] Add payment idempotency tests in
  `tests/integration/payment-idempotency.test.ts`
- [ ] T065 [P] [US4] Add receipt end-to-end coverage in `tests/e2e/user-story-4.spec.ts`
- [ ] T066 [P] [US4] Implement payment validation for `payment.amount_minor`,
  `payment.payment_method`, `payment.payment_reference`, `payment.paid_at`, `payment.notes`,
  `payment.idempotency_key`, and `payment.status` per `data-model.md` in
  `src/features/payments/schemas.ts`
- [ ] T067 [US4] Implement transaction-safe payment posting using
  `payment.rental_operation_id`, `payment.customer_id`, and `payment.business_id` in
  `src/features/payments/actions.ts`
- [ ] T068 [P] [US4] Implement adjustment validation for
  `payment_adjustment.adjustment_type`, `payment_adjustment.amount_minor`,
  `payment_adjustment.reason`, `payment_adjustment.original_payment_id`, and
  `payment_adjustment.rental_operation_id` per `data-model.md` in
  `src/features/payments/schemas.ts`
- [ ] T069 [US4] Implement reversal/refund actions that reject cumulative over-adjustment and
  preserve original payments in `src/features/payments/actions.ts`
- [ ] T070 [P] [US4] Implement receipt snapshots and number generation using
  `receipt.receipt_number`, `receipt.language_code`, `receipt.layout`,
  `receipt.snapshot_json`, and `receipt.payment_snapshot_json` per `data-model.md` in
  `src/features/receipts/services.ts`
- [ ] T071 [P] [US4] Implement A4 and 58mm/80mm receipt layouts in
  `src/features/receipts/components/`
- [ ] T072 [P] [US4] Implement PDF generation/download and browser print behavior in
  `src/features/receipts/` and `src/app/api/receipts/`
- [ ] T073 [P] [US4] Implement payment history and outstanding-balance UI in
  `src/features/payments/components/`
- [ ] T074 [US4] Add payment and receipt routes in `src/app/(dashboard)/payments/` and
  `src/app/(dashboard)/receipts/`
- [ ] T075 [US4] Record payment, refund, and receipt audit entries using
  `audit_log.previous_value`, `audit_log.new_value`, `audit_log.reason`, and
  `audit_log.actor_auth_id` per `data-model.md` in `src/features/payments/audit.ts`

**Checkpoint**: User Story 4 complete and independently testable.

---

## Phase 7: User Story 5 - Review History and Reports (Priority: P2)

**Goal**: An owner can filter history, reconcile reports, and export records.

**Independent Test**: Filter operations and reports, verify reconciliation, and export exactly the
selected records.

- [ ] T076 [P] [US5] Add report reconciliation integration tests in
  `tests/integration/reports.test.ts`
- [ ] T077 [P] [US5] Add export contract and end-to-end tests in
  `tests/contract/exports.test.ts` and `tests/e2e/user-story-5.spec.ts`
- [ ] T078 [P] [US5] Implement history filters for customer, machinery, operation, date range,
  receipt number, and payment status in `src/features/operations/services.ts`
- [ ] T079 [P] [US5] Implement dashboard totals for customers, machinery, today, active/completed
  operations, revenue, collected amount, and outstanding amount in
  `src/features/reports/services.ts`
- [ ] T080 [P] [US5] Implement daily, weekly, monthly, custom, customer, machinery, operation,
  revenue, collection, and outstanding reports in `src/features/reports/services.ts`
- [ ] T081 [P] [US5] Implement responsive history and dashboard UI in
  `src/features/reports/components/` and `src/features/operations/components/`
- [ ] T082 [P] [US5] Implement CSV/Excel-compatible export in `src/lib/exports/csv.ts`
- [ ] T083 [P] [US5] Implement PDF report export in `src/lib/exports/pdf.ts` and
  `src/app/api/reports/`
- [ ] T084 [US5] Add history and report routes in `src/app/(dashboard)/history/` and
  `src/app/(dashboard)/reports/`

**Checkpoint**: User Story 5 complete and independently testable.

---

## Phase 8: User Story 6 - Correct and Audit Records (Priority: P2)

**Goal**: An owner can make authorized corrections and cancellations without deleting completed
financial records.

**Independent Test**: Edit a completed operation/payment with reason and verify old, new, reason,
actor, and timestamp in append-only audit history.

- [ ] T085 [P] [US6] Add correction and cancellation integration tests in
  `tests/integration/corrections.test.ts`
- [ ] T086 [P] [US6] Add append-only audit RLS tests in `supabase/tests/rls/audit.test.sql`
- [ ] T087 [P] [US6] Add correction end-to-end coverage in `tests/e2e/user-story-6.spec.ts`
- [ ] T088 [P] [US6] Implement correction reason validation in
  `src/features/operations/schemas.ts` and `src/features/payments/schemas.ts`
- [ ] T089 [US6] Preserve `booking.cancellation_reason` and cancelled status in
  `src/features/bookings/actions.ts`
- [ ] T090 [US6] Implement operation time/charge corrections that preserve originals and append
  audit entries in `src/features/operations/actions.ts`
- [ ] T091 [P] [US6] Implement audit UI using `audit_log.entity_type`, `audit_log.entity_id`,
  `audit_log.action`, `audit_log.previous_value`, `audit_log.new_value`, `audit_log.reason`, and
  `audit_log.created_at` per `data-model.md` in `src/features/settings/components/`
- [ ] T092 [US6] Prevent normal workflows from permanently deleting completed operations or
  payments in `src/features/payments/actions.ts` and `src/features/operations/actions.ts`
- [ ] T093 [US6] Add correction and audit routes in `src/app/(dashboard)/audit/` and
  `src/app/(dashboard)/operations/`

**Checkpoint**: User Story 6 complete and independently testable.

---

## Phase 9: Polish and Cross-Cutting Concerns

- [ ] T094 [P] Implement global loading, empty, success, validation, and error patterns in
  `src/components/common/`
- [ ] T095 [P] Complete English, Telugu, and Hindi UI, validation, notification, report, and
  receipt copy in `src/lib/localization/`
- [ ] T096 [P] Add accessibility labels, keyboard focus, contrast, and 360-pixel responsive checks
  in `src/components/` and `src/app/`
- [ ] T097 [P] Add final environment configuration for development, test, and production in
  `.env.example` and `src/config/`
- [ ] T098 [P] Add persisted receipt/report storage integration in
  `src/lib/supabase/storage.ts`
- [ ] T099 [P] Review security and operational logging in `src/lib/audit/logger.ts`
- [ ] T100 Run unit, integration, RLS, responsive, export, and end-to-end validation from
  `specs/001-agrirent-rental-mvp/quickstart.md`
- [ ] T101 Run lint and production build validation in `package.json`
- [ ] T102 Update setup, environment, Supabase, RLS, testing, localization, and deployment
  documentation in `README.md`
- [ ] T103 Run final coverage validation against `specs/001-agrirent-rental-mvp/plan.md` and
  `specs/001-agrirent-rental-mvp/spec.md`

---

## Dependencies and Execution Order

- Setup (Phase 1) starts immediately.
- Foundational (Phase 2) blocks every user story.
- US1-US3 may proceed in parallel after Foundation; US4 follows completed operations in US3.
- US5 follows US2-US4 data. US6 follows US3-US4 correction targets.
- Polish depends on all selected user stories.

## Parallel Example: User Story 1

```text
T025 auth integration tests
T026 owner-isolation RLS tests
T027 setup end-to-end test
T028 registration schema
T029 sign-in actions
T032 business schema
T034 machinery UI
T035 operation-type UI
T036 rate UI
```

## Parallel Example: User Story 3

```text
T049 booking/conflict tests
T050 charge unit tests
T051 operation end-to-end test
T052 booking schema
T054 operation schema
T057 duration calculation
T058 charge calculation
T059 active-operation UI
T060 booking/rental forms
```

## Implementation Strategy

### MVP First

1. Complete Setup and Foundational.
2. Complete US1 owner setup.
3. Complete US2 customer management.
4. Complete US3 operation tracking.
5. Complete US4 payments and receipts.
6. Validate P1 MVP before P2 reporting and corrections.

### Incremental Delivery

1. Foundation → secure application shell.
2. US1 → owner setup.
3. US2 → customer management.
4. US3 → rental billing.
5. US4 → payments and receipts.
6. US5-US6 → reports and corrections.
7. Polish → production validation.
