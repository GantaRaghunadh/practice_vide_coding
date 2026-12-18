<!--
Sync Impact Report:
- Version change: template placeholder -> 1.0.0
- Modified principles: all template placeholders replaced
- Added sections: Technology Stack; Application Architecture; UI/UX and Responsive Design;
  Routing and Navigation; Supabase Integration; MERN Integration; Security and Authentication;
  Coding Standards; Vibe Coding and AI Development Rules; Testing and Quality Assurance;
  Environment Configuration; Documentation; Deployment and Production Readiness
- Removed sections: none
- Follow-up TODOs: none
-->

# AgriRent Constitution

## Core Principles

### I. Technology Stack

The project MUST use Next.js App Router, React, and TypeScript for the frontend, with Tailwind
CSS, modern reusable UI components, React Hook Form where complex forms require it, Zod for
validation, and Lucide React for icons. The backend MUST use Node.js, Next.js Server Actions,
and Next.js Route Handlers, with Express.js only for a separately required backend service.

Supabase MUST be the primary backend platform, using PostgreSQL, Supabase Authentication,
Supabase Storage, Supabase Realtime, and Row Level Security (RLS). MongoDB MAY be used only for
a specific document-oriented requirement, and Express.js MUST NOT be introduced unnecessarily.
The architecture MUST remain modular for future service integration.

### II. Application Architecture

The application MUST follow a modular, feature-based architecture. UI, business logic, data
access, and validation MUST be separated within each feature. Application logic MUST NOT be
placed entirely inside one component or page.

The project SHOULD organize routes and reusable code under feature-oriented directories,
including `app`, `components`, `features`, `hooks`, `lib`, `services`, `types`, `constants`,
`config`, and `public`. Shared UI and infrastructure MUST be reusable, while feature-specific
rules MUST remain local to their owning feature.

### III. UI/UX and Responsive Design

The interface MUST be mobile-first, professional, accessible, and usable on desktop, tablet,
and mobile devices. Typography, spacing, themes, and colors MUST be centralized and consistent.
Reusable components MUST cover buttons, forms, tables, dialogs, cards, and navigation.

Light and dark themes SHOULD be supported when appropriate. Screens MUST provide clear loading,
error, empty, and success states. Interactions MUST be meaningful and smooth without unnecessary
visual complexity or SaaS-style clutter.

### IV. Routing and Navigation

Next.js App Router MUST be used for all application routes. Routes MUST be organized logically,
authentication and application layouts MUST be separated, and protected routes MUST enforce
authorization. Dynamic routes MUST be used for valid resource identifiers, and unauthorized
access MUST be handled consistently.

Navigation components MUST be reusable and maintainable across the application.

### V. Supabase Integration

Supabase MUST be the primary database and backend platform. PostgreSQL MUST be used for
structured data, Supabase Authentication for user management, Supabase Storage for files and
images, Realtime for required live subscriptions, and RLS for database authorization.

Schemas and relationships MUST be designed deliberately and changed through database migrations.
Supabase clients MUST be centralized, database queries MUST be separated from UI components,
data MUST be validated before database operations, and every operation MUST respect permissions
and RLS policies. Database and API failures MUST be handled explicitly.

### VI. MERN Integration

MongoDB and Express.js MUST be used only when a specific feature requires document-oriented
storage or an independent backend service. The project MUST NOT create duplicate PostgreSQL and
MongoDB records unnecessarily.

Independent integrations MUST have clear API contracts, centralized validation and error
handling, and authentication and authorization consistent with the rest of the application.
External integrations MUST be documented.

### VII. Security and Authentication

Security and authorization MUST be designed before implementation. Authentication and sessions
MUST be secured, role-based access control MUST be applied where required, and RLS policies MUST
be enforced alongside server-side authorization checks.

All inputs MUST be validated, API endpoints MUST be secured, file uploads MUST be restricted and
validated, and configuration MUST use environment variables. Service-role keys, credentials, and
other secrets MUST never be exposed in client code or committed to source control.

### VIII. Coding Standards

TypeScript strict mode MUST be enabled, and the use of `any` MUST be avoided. Names, modules,
components, and functions MUST be meaningful and self-contained. React and Next.js best practices
MUST be followed, duplicate logic MUST be avoided, and configuration MUST be centralized.

Changes MUST preserve separation of concerns, remove unused code and dependencies, and provide
appropriate error handling. Code MUST remain readable and maintainable.

### IX. Vibe Coding and AI Development Rules

Before implementing a feature, AI assistants MUST understand the requirements, identify affected
modules, propose a technical implementation, identify required database tables and relationships,
identify APIs and integrations, and explain the approach. Implementation MUST proceed in small,
validated steps with documentation updated when necessary.

AI assistants MUST NOT generate an entire application in one step, introduce unnecessary
packages or architecture, create duplicate components, modify unrelated modules, assume missing
business requirements, hardcode sample data as production data, or bypass security and validation.
Clarification MUST be requested before significant or ambiguous architectural decisions.

### X. Testing and Quality Assurance

Every feature MUST be tested before completion. Validation MUST include TypeScript compilation,
ESLint, and the relevant unit, integration, API, database, authentication, authorization, form,
responsive UI, and end-to-end tests.

Critical workflows MUST cover success and failure paths, loading and empty states, permissions,
and error handling. Automated tests SHOULD be used where they provide reliable regression
protection.

### XI. Environment Configuration

Development, testing, and production configuration MUST be separate and environment-based.
Local configuration MUST use `.env.local`, and `.env.example` MUST document all required variable
names with placeholder values.

Real credentials and secrets MUST NOT be committed to source control.

### XII. Documentation

The project MUST maintain a complete `README.md` covering the application overview, technology
stack, installation and development setup, environment variables, project structure, database and
Supabase setup, authentication, API contracts, testing, and deployment.

Documentation MUST be updated when architecture, setup, integrations, or deployment requirements
change.

### XIII. Deployment and Production Readiness

Vercel MUST be the preferred hosting platform, with Supabase as the backend platform. Production
environment variables MUST be configured securely, application performance MUST be optimized,
SEO metadata MUST be implemented where relevant, and browser compatibility MUST be verified.

Production builds MUST pass, sensitive information MUST remain protected, and production security
best practices MUST be followed before release.

## Technical Constraints

The project is a new implementation with no source code to migrate or reuse. REST APIs MUST be
used where appropriate, and external integrations MUST expose stable contracts. Database records
and credentials MUST be managed according to the security and environment principles above.
Runtime dependencies MUST be limited to those justified by a feature or platform requirement.

## Development Workflow

Features MUST be implemented incrementally and tested after each meaningful step. Before
substantial work begins, the implementation approach MUST identify affected modules, data
requirements, APIs, integrations, security implications, and validation strategy.

The preferred delivery sequence is requirements analysis, design, focused implementation,
automated and manual validation, documentation updates, and production-readiness review. The
project MUST prioritize working, secure functionality over unnecessary complexity.

## Governance

This constitution supersedes informal project practices and defines the non-negotiable baseline
for architecture, implementation, security, quality, and delivery. All pull requests and reviews
MUST verify applicable principles and document any justified exception.

Amendments MUST update this document, record the rationale and impact, and preserve or explicitly
migrate dependent specifications and plans. Semantic versioning MUST apply:

- MAJOR: backward-incompatible removals or redefinitions of principles or governance.
- MINOR: new principles or material expansion of existing guidance.
- PATCH: clarifications, wording corrections, or non-semantic refinements.

Compliance reviews MUST be performed at feature specification, implementation, and pre-release
checkpoints. Unresolved or high-impact non-compliance MUST block release until resolved or
explicitly accepted through documented governance approval.

**Version**: 1.0.0 | **Ratified**: 2026-12-18 | **Last Amended**: 2026-12-18
