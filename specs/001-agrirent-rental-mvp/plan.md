# Implementation Plan: AgriRent Rental Management MVP

**Branch**: `001-agrirent-rental-mvp` | **Date**: 2026-12-18 | **Spec**: [spec.md](./spec.md)

## Summary

Build AgriRent as a mobile-first Next.js App Router application with Supabase for authentication,
PostgreSQL, Storage, and RLS. Separate feature modules from shared UI and infrastructure. Use
Server Actions for owner mutations and Route Handlers only for downloads and response-only flows.
Protect financial and availability operations with database transactions, constraints, audit
history, and immutable snapshots.

## Technical Context

**Language/Version**: TypeScript strict mode; Next.js 16 App Router; React 19

**Primary Dependencies**: Tailwind CSS, Zod, React Hook Form, Lucide React, Supabase libraries,
and browser/PDF export support. No Express.js or MongoDB.

**Storage**: Supabase PostgreSQL for structured business data; Supabase Storage for persisted
receipt/report files where required.

**Testing**: ESLint, TypeScript compilation, unit tests, integration tests, RLS tests, and
Playwright end-to-end tests.

**Target Platform**: Responsive browser application supporting Android Chrome, desktop
Chrome/Edge, Safari, iPadOS, and 360-pixel mobile widths.

**Project Type**: Single Next.js web application with server-side application workflows.

**Performance Goals**: User feedback within 3 seconds for typical workflows; no data-integrity loss
at the MVP concurrency target of 10,000 concurrent sessions.

**Constraints**: MVP excludes external payment gateways, maps, SMS, email, WhatsApp, GPS, offline
synchronization, customer/operator logins, permanent transaction deletion, and platform administration.

**Scale/Scope**: Independent owner businesses, 13 core modules, and future-role-ready architecture.

## Constitution Check

- **Technology gate:** PASS. The stack follows the constitution.
- **Architecture gate:** PASS. Feature modules remain independent and reusable components are shared.
- **Security gate:** PASS only when RLS and server-side authorization are implemented before feature access.
- **Scope gate:** PASS. Deferred integrations remain outside the MVP.
- **Data integrity gate:** PASS if financial/availability mutations use transactions and constraints.
- **Quality gate:** PASS with unit, integration, RLS, responsive, localization, and end-to-end tests.

No Constitution exception is required.

## Project Structure

### Documentation

```text
specs/001-agrirent-rental-mvp/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── owner-workflows.md
└── tasks.md
```

### Source Code

```text
src/
├── app/
│   ├── (auth)/
│   ├── (dashboard)/
│   ├── api/
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── ui/
│   ├── common/
│   └── layout/
├── features/
│   ├── authentication/
│   ├── business/
│   ├── customers/
│   ├── machinery/
│   ├── operations/
│   ├── rates/
│   ├── bookings/
│   ├── payments/
│   ├── receipts/
│   ├── reports/
│   └── settings/
├── hooks/
├── lib/
│   ├── supabase/
│   ├── validation/
│   ├── localization/
│   ├── financial/
│   ├── exports/
│   └── errors/
├── services/
├── types/
├── constants/
├── config/
└── utils/

supabase/
├── migrations/
├── seeds/
└── tests/

public/
├── images/
├── icons/
└── fonts/

tests/
├── unit/
├── integration/
├── rls/
├── contract/
└── e2e/
```

**Structure Decision**: Use a single Next.js application with feature modules under `src/features`.
Shared UI, Supabase access, validation, localization, financial calculations, exports, and error
handling remain centralized. Supabase migrations own schema and RLS policy changes.

## Architecture Decisions

### Authentication and Authorization

- Use Supabase Auth for sessions and password storage.
- Map a normalized mobile number to an owner account and store the mobile number as business data.
- Protect App Router layouts and re-check authorization in every mutation.
- Derive business membership from the authenticated identity; never accept `business_id` as proof
  of ownership.
- RLS is the final database boundary. Server authorization prevents unauthorized work before data
  access.

### Supabase Access

- Separate browser and server Supabase clients.
- Browser access is used only for supported user/session operations and RLS-readable queries.
- Mutations use validated Server Actions or narrowly scoped Route Handlers.
- Environment variables keep public and server credentials separate.
- Service-role credentials are never used in client code.

### Error Handling

- Use Zod for all external input and form data.
- Map database, validation, authorization, conflict, and not-found errors to stable user-safe
  outcomes.
- Log structured operational errors without credentials or sensitive fields.
- Provide loading, empty, success, validation, and recoverable error states in every feature.

### Localization

- Centralize English, Telugu, and Hindi catalogs.
- Persist the owner preferred language.
- Localize UI, validation, notifications, reports, and receipts.
- Render approved Unicode fonts and never hardcode user-facing copy in feature components.

## Database Strategy

Use PostgreSQL migrations for all schema changes. Every business-owned record has `business_id`
and a foreign key to the business. UUID primary keys, timezone-aware timestamps, integer minor
units or fixed-precision money, unique constraints, indexes, and append-only audit records are
required. Financial and conflict operations run in database transactions.

Core tables are documented in [data-model.md](./data-model.md).

## Core Workflow Strategy

1. **Setup:** create identity/business, initialize settings, and prepare master data.
2. **Master data:** create customers, machinery, operation types, and effective rates.
3. **Bookings:** validate machine availability and reject overlap.
4. **Operations:** start/end transaction, enforce one active machine operation, calculate duration,
   and snapshot billing.
5. **Payments:** insert immutable payments with idempotency keys and atomic balance recalculation.
6. **Adjustments:** add linked reversal/refund records and enforce cumulative limits.
7. **Receipts:** snapshot transaction/payment details and render A4 or thermal layouts.
8. **Reporting:** reconcile totals from immutable underlying records and export filtered data.

## Financial Rules

- Store original payment records unchanged.
- Use separate reversal/refund records linked to original payment and rental.
- Require a reason and positive eligible amount for every adjustment.
- Prevent cumulative adjustments from exceeding an original payment.
- Classify reversal and refund separately.
- Recalculate paid, refunded, reversed, and outstanding balances transactionally.
- Preserve completed rental billing snapshots regardless of later rate changes.
- Use integer minor units or fixed precision for every money calculation.

## Implementation Phases

1. Foundation and environment setup.
2. Authentication, business profile, RLS, and shared UI/localization.
3. Customers, machinery, operation types, and rates.
4. Booking and rental operation lifecycle.
5. Payment, reversal/refund, audit, and receipt workflows.
6. Dashboard, history, reports, CSV/PDF exports.
7. End-to-end validation and production-readiness review.
