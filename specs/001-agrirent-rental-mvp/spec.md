# Feature Specification: AgriRent Rental Management MVP

**Feature Branch**: `001-agrirent-rental-mvp`

**Created**: 2026-12-18

**Status**: Draft

**Input**: User description: "Create the first release of AgriRent, an agricultural machinery
rental management system for machinery owners in rural areas."

## Application Overview

AgriRent is a centralized, responsive web application that replaces manual notebooks for
machinery rental businesses. It enables an owner to manage customers, machinery, operation
types and rates, rental bookings and active operations, payments, receipts, rental history,
reports, exports, and business settings.

The initial release is an owner-operated business management application. Customers are
represented as records maintained by the owner and do not receive direct application accounts.

## Clarifications

### Session 2026-12-18

- Q: How should owners sign in and recover their account? → A: Mobile number and password.
- Q: How should the system handle a new customer that appears to duplicate an existing customer by name and mobile number? → A: Block saving when the customer already exists.
- Q: How should an overpayment, incorrect payment, or customer refund be handled after it has been recorded? → A: Record a separate reversal or refund and recalculate the balance.

## Business Objectives

- Reduce manual recordkeeping for rural machinery rental businesses.
- Improve accuracy in recorded working time and rental charges.
- Centralize customer, machinery, rental, and payment records.
- Provide clear customer receipts and complete payment visibility.
- Help owners review business performance and outstanding balances.
- Preserve an audit trail for financial and operational corrections.

## Target Users

- **Primary user:** A machinery owner who manages a rental business independently.
- **Future roles:** Driver/operator accounts, customer access, and platform administration may
  be supported after the MVP.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Set Up the Rental Business (Priority: P1)

As a machinery owner, I can create an account, configure my business details, register machinery,
define operation types and rental rates, and prepare the application for daily use.

**Why this priority**: Account and master-data setup is required before any rental or payment
workflow can operate.

**Independent Test**: A new owner can register, configure the business and one supported machine,
add an operation and rate, and sign out and back in without losing the configuration.

**Acceptance Scenarios**:

1. **Given** an unregistered owner, **When** the owner provides valid registration details and
   selects a supported language, **Then** the system creates an isolated owner account.
2. **Given** an authenticated owner, **When** the owner updates business, language, or receipt
   settings, **Then** the settings are saved and used in subsequent sessions.
3. **Given** an authenticated owner, **When** the owner registers machinery and operation rates,
   **Then** the machinery and rates are available for new rental operations.

---

### User Story 2 - Register and Maintain Customers (Priority: P1)

As a machinery owner, I can create, search, view, and update customer records and view the
customer's rental and payment history.

**Why this priority**: Customer records are reused across bookings, operations, payments, and
receipts.

**Independent Test**: The owner can add a customer, find it by name or mobile number, update it,
and open a consolidated rental and outstanding balance view.

**Acceptance Scenarios**:

1. **Given** a customer record screen, **When** required customer details are valid, **Then** the
   customer is saved under the owner's account.
2. **Given** an existing customer, **When** the owner searches by name or mobile number, **Then**
   matching customers owned by that account are displayed.
3. **Given** a customer, **When** the owner views the customer, **Then** total charges, payments,
   outstanding balance, and rental history are visible.

---

### User Story 3 - Record a Rental Operation (Priority: P1)

As a machinery owner, I can create a booking or immediate rental, start an operation, end it, and
receive an automatically calculated charge.

**Why this priority**: This is the core business workflow and primary source of revenue records.

**Independent Test**: The owner can select a customer, machinery, operation and work location,
start and end the operation, and verify duration and charge.

**Acceptance Scenarios**:

1. **Given** a confirmed or immediate rental, **When** the owner starts the operation, **Then**
   the start time is stored and the operation appears as active.
2. **Given** an active operation, **When** the owner ends it, **Then** the end time and elapsed
   duration are stored and the charge is calculated according to the active rate.
3. **Given** a completed operation, **When** a future rate is changed, **Then** the historical
   transaction retains the original rate and calculated charge.
4. **Given** an active operation, **When** the same machinery is selected for another overlapping
   operation or booking, **Then** the system prevents the overlap.

---

### User Story 4 - Record Payments and Generate Receipts (Priority: P1)

As a machinery owner, I can record one or multiple payments and print or download a clear receipt
in a supported language.

**Why this priority**: Accurate receipting and payment tracking complete the rental transaction
and improve customer trust.

**Independent Test**: The owner can complete an operation, record advance and partial payments,
generate a receipt, and verify that the paid and outstanding amounts are correct.

**Acceptance Scenarios**:

1. **Given** a completed rental, **When** the owner records a payment, **Then** the payment is
   assigned to the rental and the paid and outstanding amounts are recalculated.
2. **Given** a rental with partial payments, **When** a later payment is recorded, **Then** the
   payment history and status reflect the remaining balance.
3. **Given** a completed rental, **When** the owner generates a receipt, **Then** a unique receipt
   number and customer, machinery, operation, duration, charge, payment, and balance details are
   displayed.
4. **Given** a generated receipt, **When** print or PDF download is selected, **Then** a readable
   A4 or thermal layout is available in the selected supported language.

---

### User Story 5 - Review History and Reports (Priority: P2)

As a machinery owner, I can search rental history, view reports, and export records.

**Why this priority**: History and reporting support follow-up collections and business decisions.

**Independent Test**: The owner can filter transactions and reports by date, customer, machinery,
operation and payment status, then export a matching CSV or PDF file.

**Acceptance Scenarios**:

1. **Given** existing transactions, **When** the owner applies valid filters, **Then** only matching
   transactions are displayed.
2. **Given** a reporting period, **When** the owner generates a report, **Then** revenue,
   collected amounts, outstanding amounts, and relevant transaction counts are displayed.
3. **Given** filtered records, **When** export is selected, **Then** the system generates a file
   containing the displayed records.

---

### User Story 6 - Correct and Audit Records (Priority: P2)

As a machinery owner, I can correct authorized operational or financial records without
silently changing or deleting prior information.

**Why this priority**: Corrections are necessary for real-world mistakes while traceability is
required for reliable records.

**Independent Test**: The owner changes an operation time or payment with a reason and can view
the previous value, updated value, reason, user and timestamp.

**Acceptance Scenarios**:

1. **Given** a completed transaction and an authorized owner, **When** the owner submits a
   correction, **Then** the new value is saved and an audit entry preserves the old value.
2. **Given** a pending or confirmed booking, **When** the owner cancels it with a reason, **Then**
   it cannot be started and the cancellation reason is retained.
3. **Given** a completed transaction, **When** the owner attempts normal deletion, **Then** the
   system rejects permanent deletion and offers an authorized correction or reversal process.

---

### Edge Cases

- An operation is started before midnight and ends after midnight.
- An operation spans multiple days.
- A start or end time is entered manually and is outside a valid chronology.
- The selected machinery is already active in an overlapping rental or booking.
- A payment exceeds the rental total.
- A refund or reversal is needed.
- A customer has no mobile number or a duplicate mobile number.
- A record is corrected after a receipt has been generated.
- The owner has no internet connection during a normal web operation.
- A page is opened in a small mobile viewport or with a long village or business name.
- Telugu or Hindi text does not fit a receipt layout.
- A PDF or print request fails.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST allow a machinery owner to register, sign in with a mobile number and
  password, reset a forgotten password, and sign out.
- **FR-002**: The system MUST create and maintain an isolated business account for every owner.
- **FR-003**: The system MUST store the owner's name, mobile number, business name, village,
  address, preferred language, currency, and receipt preferences.
- **FR-004**: The system MUST support English, Telugu, and Hindi for interface labels, validation
  messages, notifications, and receipt content.
- **FR-005**: The system MUST allow an owner to add, edit, view, search, and deactivate customers.
- **FR-006**: The system MUST store customer name, mobile number, village, address, and optional
  notes.
- **FR-007**: The system MUST reject creation of a customer when a customer in the same owner's
  account already has the same name and mobile number.
- **FR-008**: The system MUST allow an owner to register, edit, view, search, activate, and
  deactivate machinery.
- **FR-009**: The system MUST store machinery name, category, registration or reference number,
  description, supported operations, and availability status.
- **FR-010**: The system MUST allow owners to create custom operation types and manage the initial
  operation types provided for cultivation, harvesting, ploughing, rotavating, land preparation,
  excavation, and transportation.
- **FR-011**: The system MUST allow each machinery and operation combination to have a configured
  rental rate.
- **FR-012**: The system MUST support hourly, per-minute, fixed-operation, per-acre or per-unit,
  and daily billing.
- **FR-013**: The system MUST support minimum billing duration, billing rounding, additional
  charges, and discounts.
- **FR-014**: The system MUST preserve the rate and billing configuration used for every completed
  rental operation.
- **FR-015**: The system MUST allow a booking or immediate rental with customer, machinery,
  operation, work location, date, and optional notes.
- **FR-016**: The system MUST assign a unique reference number to each booking and unique receipt
  number to each completed rental.
- **FR-017**: The system MUST prevent overlapping active operations for the same machinery.
- **FR-018**: The system MUST prevent overlapping bookings for the same machinery.
- **FR-019**: The system MUST record operation start and end date-time values and support manual
  entry for authorized corrections.
- **FR-020**: The system MUST calculate elapsed hours and minutes for operations crossing midnight
  or spanning multiple days.
- **FR-021**: The system MUST calculate total charges from duration or units, configured rate,
  minimum duration, rounding, additional charges, and discounts.
- **FR-022**: The system MUST record advance, partial, full, and later payments for a rental.
- **FR-023**: The system MUST support cash, UPI, bank transfer, and configurable other payment
  methods.
- **FR-024**: The system MUST maintain payment date, amount, method, optional reference number,
  optional notes, and the resulting balance.
- **FR-025**: The system MUST classify a rental as unpaid, partially paid, or paid.
- **FR-026**: The system MUST prevent a payment from being accepted if it would create a negative
  outstanding balance.
- **FR-039**: The system MUST handle an incorrect payment or refund as a separate reversal or
  refund entry that preserves the original payment and recalculates the outstanding balance.
- **FR-027**: The system MUST generate a receipt containing business, customer, machinery,
  operation, work location, timing, duration, charge calculation, payment, outstanding, and status
  details.
- **FR-028**: The system MUST preview, print, reprint, and download receipts as PDF in A4 and
  supported 58mm or 80mm thermal layouts.
- **FR-029**: The system MUST allow owners to search and filter rental history by customer,
  machinery, operation, date range, receipt number, and payment status.
- **FR-030**: The system MUST provide dashboard totals for customers, machinery, today's
  operations, active operations, completed operations, revenue, collected amount, and outstanding
  amount.
- **FR-031**: The system MUST generate daily, weekly, monthly, custom date-range, customer,
  machinery, operation, revenue, collection, and outstanding reports.
- **FR-032**: The system MUST export filtered rentals and reports to CSV/Excel-compatible files and
  downloadable PDF reports.
- **FR-033**: The system MUST allow authorized cancellation of pending or confirmed bookings with
  a reason.
- **FR-034**: The system MUST require an authorized correction or reversal process for active or
  completed records and MUST NOT silently delete business or financial records.
- **FR-035**: The system MUST record an audit entry for material changes to rates, operation
  times, charges, payments, booking status, and receipt-related corrections.
- **FR-036**: The system MUST restrict all business records and operations to the authenticated
  owner who created them.
- **FR-037**: The system MUST present loading, empty, validation, success, and recoverable error
  states for all major workflows.
- **FR-038**: The system MUST provide mobile-first, touch-friendly layouts and retain full core
  workflows on supported mobile, tablet, and desktop viewports.

### User Roles and Permissions

- **Owner:** Full management permissions for their own business account, customer records,
  machinery, operations, rates, payments, reports, exports, and settings.
- **Customer:** No separate login in the MVP; the owner maintains customer records and provides
  printed or digital receipts.
- **Driver/operator:** Not included in the MVP.
- **Platform administrator:** Not included in the MVP.

The architecture MUST remain compatible with future operator, customer, and platform
administrator roles without requiring those users to access another owner's records.

### Key Entities

- **Owner/Business:** Identity, owner contact details, business profile, village, language,
  currency, and receipt settings.
- **Customer:** Customer identity and contact details owned by one business.
- **Machinery:** Equipment name, category, reference number, status, description, supported
  operations, and owning business.
- **Operation Type:** Name and settings for an agricultural or construction activity.
- **Rental Rate:** Rate amount, billing method, minimum duration, rounding, machinery, operation,
  and effective period.
- **Booking:** Customer, machinery, operation, work location, schedule, status, notes, and
  reference number.
- **Rental Operation:** Customer, machinery, operation, booking if applicable, start/end time,
  duration, billing snapshot, charges, additional charges, discount, status, and receipt status.
- **Payment:** Rental or customer relationship, amount, date, method, reference, notes, and audit
  state.
- **Receipt:** Unique number, transaction snapshot, payment snapshot, balance, language, and
  layout information.
- **Audit Entry:** Changed entity, previous and new values, reason, actor, and timestamp.

## UI/UX Requirements

- Use a mobile-first responsive layout optimized for Android phones.
- Use large touch targets for start operation, end operation, payment, and receipt actions.
- Keep important actions reachable with minimal navigation.
- Adapt dashboards and tables to mobile-friendly cards or responsive layouts.
- Do not introduce horizontal scrolling for core workflows on small screens.
- Provide consistent navigation, forms, validation feedback, confirmations, and empty states.
- Support light and dark themes where appropriate.
- Provide accessible labels, keyboard navigation, focus indicators, and readable contrast.
- Render English, Telugu, and Hindi text consistently in interface and receipt layouts.

## Integration Requirements

- Secure account authentication, centralized data storage, file storage, and owner data isolation
  are required.
- Reliable application hosting with separate environment configuration is required.
- Browser-based printing and PDF generation are required.
- CSV/Excel-compatible and PDF exports are required.
- No payment gateway is required in the MVP.
- Google Maps or other location services are not required.
- SMS, email, WhatsApp, offline synchronization, GPS tracking, and external translation services
  are out of scope.

## Non-Functional Requirements

- **NFR-001**: The MVP MUST support at least 10,000 concurrent sessions without data integrity
  loss under a representative rental workload.
- **NFR-002**: Typical dashboard, search, operation, and payment actions MUST present feedback
  within 3 seconds under normal network conditions.
- **NFR-003**: The application MUST remain usable on modern Chrome and Edge desktop browsers,
  Android Chrome mobile browsers, Safari on supported iOS and iPadOS, and common tablet viewports.
- **NFR-004**: Core workflows MUST remain understandable and operable on small mobile viewports
  down to 360 CSS pixels wide.
- **NFR-005**: Record updates MUST use safe validation and permission checks so two clients cannot
  create duplicate active assignments for the same machinery.
- **NFR-006**: The application SHOULD be extensible for PWA installation and future offline
  operation without making offline data an MVP requirement.
- **NFR-007**: PDF receipts and exported reports MUST remain readable and complete for supported
  languages and standard printer layouts.

## Security Requirements

- Authenticate every protected action and enforce owner-level data visibility.
- Use server-side authorization and database-level access isolation.
- Protect customer, machinery, rental, payment, receipt, and audit records.
- Apply least privilege to every role and future role extension.
- Never expose confidential credentials or administrative access in client-visible code.
- Validate all input and file content.
- Prevent deletion or modification of another owner's records through direct requests or altered
  identifiers.
- Audit material financial and operational corrections.
- Preserve completed financial records rather than offering permanent deletion through normal
  owner workflows.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 95% of first-time owners can complete account setup and register one machine,
  customer, operation and rate within 15 minutes.
- **SC-002**: An owner can complete customer selection, start, end, charge review, payment entry,
  and receipt preview in under 5 minutes for a typical rental.
- **SC-003**: 99% of test rental operations calculate duration and charge correctly for hourly,
  per-minute, fixed, per-acre or per-unit, and daily billing cases.
- **SC-004**: 100% of tested overlapping active operations and overlapping bookings are rejected
  for the same machinery.
- **SC-005**: 100% of tested corrected operation, charge, or payment records retain the previous
  value, reason, actor and timestamp in an audit record.
- **SC-006**: 95% of test users can complete the core mobile rental flow on their first attempt
  without help.
- **SC-007**: Receipts in English, Telugu and Hindi complete a preview and PDF download within
  10 seconds under normal network conditions.
- **SC-008**: 100% of tested cross-owner access attempts are rejected and return no unauthorized
  business data.
- **SC-009**: CSV and PDF exports include all filtered transaction fields required by the selected
  report with no missing or duplicate rows.
- **SC-010**: Core dashboards and reports accurately reconcile revenue, collected amount and
  outstanding balance for 100% of tested transaction sets.

## Assumptions

- The initial release serves individual machinery owners operating one business account.
- The preferred primary language and receipt language are owner preferences, not customer
  preferences.
- Indian Rupees is the initial currency.
- Owners use browser-based access and have intermittent or normal internet connectivity.
- A fixed operation can use one flat charge rather than duration-based calculation.
- Per-acre and per-unit billing use owner-entered quantities.
- Minimum billing duration and billing rounding are owner-configurable and are captured in the
  transaction snapshot.
- Pending bookings, confirmed bookings, active operations, completed operations, cancelled
  bookings and corrected transactions are the initial lifecycle states.
- Standard session authentication is expected unless a later discovery decision requires another
  sign-in model.
- Future operator, customer portal, payment gateway, notifications, maps, PWA, and offline
  synchronization features remain out of scope until separately specified.

## Out-of-Scope Items

- Separate customer login and customer self-service portal.
- Driver/operator login and assignment management.
- Platform-administration portal.
- Online booking by customers.
- Online payment gateway and direct customer payments.
- SMS, email, WhatsApp and push notifications.
- GPS tracking or live machinery location.
- Offline operation synchronization.
- Advanced predictive analytics or artificial intelligence recommendations.
- External maps and routing.
- Physical Bluetooth printer integration.
