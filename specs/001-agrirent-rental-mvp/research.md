# Phase 0 Research: AgriRent Technical Decisions

## Authentication

- **Decision:** Use a normalized mobile-number identifier and password for the owner sign-in
  experience. Validate native Supabase mobile/password support during foundation setup; if it is
  unavailable, use a server-managed identity mapping rather than exposing a separate email address
  to the owner.
- **Rationale:** This matches the approved mobile-number-plus-password clarification.
- **Alternatives considered:** OTP-only sign-in, email/password, and mobile-or-email sign-in.
  Rejected because they differ from the approved requirement or add extra providers.

## Password Recovery

- **Decision:** Defer the delivery mechanism. The specification requires forgotten-password recovery
  but does not select SMS, email, or owner-support-assisted reset.
- **Rationale:** Recovery requires a verified channel and a business rule not provided in the spec.
- **Alternatives considered:** SMS OTP, email reset link, and support-assisted reset.

## Database and Ownership

- **Decision:** Use Supabase PostgreSQL and RLS with `business_id` on every business-owned record.
- **Rationale:** PostgreSQL relational constraints fit customers, bookings, operations, payments,
  reversals, receipts, and audit relationships.
- **Alternatives considered:** MongoDB or Express.js. Rejected because no requirement justifies
  them.

## Financial Integrity

- **Decision:** Store integer minor units or fixed-precision decimal values, preserve original
  payment records, and use linked reversal/refund records.
- **Rationale:** Fixed precision avoids rounding surprises and append-style adjustment records
  preserve audit history.
- **Alternatives considered:** Mutable payment edits and floating-point totals. Rejected due to
  audit and rounding risk.

## Concurrency and Availability

- **Decision:** Use database constraints and transaction/row locking for machinery conflicts and
  duplicate submissions.
- **Rationale:** Client checks cannot prevent simultaneous requests across browser sessions.
- **Alternatives considered:** Client-only checks and application-level locks. Rejected as bypassable
  or not durable across application instances.

## Charge Calculation

- **Decision:** Store a billing snapshot on each completed operation and calculate from integer
  minor units after minimum duration, rounding, additional charges, and discounts.
- **Rationale:** Historical operations must remain stable after rate changes.
- **Alternatives considered:** Recalculation from current rates or storing only the final total.
  Rejected because neither preserves a complete billing basis.

## Billing Rounding

- **Decision:** Store owner-configured rounding and minimum duration with the rate and operation
  snapshot. No final rounding default is assumed.
- **Rationale:** The specification supports configurable rounding but does not define a default.
- **Alternatives considered:** Nearest minute/hour or ceiling. Deferred pending business input.

## Localization

- **Decision:** Centralize English, Telugu, and Hindi catalogs and persist owner preference.
- **Rationale:** Central catalogs avoid hardcoded user-facing text and keep receipt content consistent.
- **Alternatives considered:** External translation and hardcoded bilingual components. Rejected.

## PDF and Exports

- **Decision:** Generate browser/server exports on demand and persist a file only when reprint storage
  is required. Support separate A4 and 58mm/80mm layouts.
- **Rationale:** This keeps storage simple while supporting preview, printing, and download.
- **Alternatives considered:** Persist every PDF or integrate an external document service. Deferred
  until storage requirements are proven.

## Retention and Observability

- **Decision:** Never delete completed or corrected financial records through normal workflows.
  Retention duration remains unresolved. Use structured operational and audit logs without secrets.
- **Rationale:** This follows the approved traceability requirement.
- **Alternatives considered:** Time-based deletion. Rejected until retention rules are clarified.
