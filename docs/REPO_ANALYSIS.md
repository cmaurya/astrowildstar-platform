# Astrowildstar Platform - Repository Analysis

## Scope

This analysis reflects the current repository state and the project rules in:

* `docs/PROJECT_MEMORY.md`
* `docs/ARCHITECTURE.md`

The hosted Supabase project is the source of truth for the database schema.
The empty local migration file is not authoritative and should not be used to
recreate existing tables.

---

## Current Repository Structure

```text
astrowildstar-platform/
+-- apps/
|   +-- client-app/
|   +-- astrologer-app/
|   +-- admin-web/
+-- packages/
|   +-- constants/
|   +-- services/
|   |   +-- supabase/
|   +-- types/
|   +-- ui/
|   +-- utils/
+-- docs/
+-- supabase/
|   +-- migrations/
|   +-- policies/
|   +-- seed/
+-- .gitignore
```

The repository is a monorepo with separate apps for users, astrologers, and
admins, plus shared packages for services, types, UI, constants, and utilities.

---

## Existing Apps

### Client App

Location:

```text
apps/client-app
```

Technology:

* Expo
* React Native
* TypeScript

Current state:

* Contains a default Expo starter screen in `App.tsx`.
* Has Supabase environment variables configured in `.env`.
* No application navigation, auth screens, listing screens, booking flow, payment
  flow, profile flow, or review flow are implemented yet.

Primary responsibility:

* User authentication
* Browse astrologers
* View astrologer profiles
* Book sessions
* Make payments
* Leave reviews
* Request notification when an astrologer becomes available

### Astrologer App

Location:

```text
apps/astrologer-app
```

Technology:

* Expo
* React Native
* TypeScript

Current state:

* Contains a default Expo starter screen in `App.tsx`.
* Has Supabase environment variables configured in `.env`.
* No astrologer auth, profile setup, availability, session management, or
  earnings views are implemented yet.

Primary responsibility:

* Astrologer authentication
* Profile management
* Availability management
* Session management
* Earnings visibility

### Admin Web

Location:

```text
apps/admin-web
```

Technology:

* Next.js
* React
* TypeScript
* Tailwind CSS

Current state:

* Contains the default Next.js starter page in `app/page.tsx`.
* Has Supabase environment variables configured in `.env.local`.
* No admin login, dashboard, astrologer approval, user management, session
  monitoring, or transaction monitoring screens are implemented yet.

Primary responsibility:

* Admin authentication
* Approve astrologers
* Reject astrologers
* Manage users
* Monitor sessions
* Monitor transactions

---

## Existing Supabase Service Files

Location:

```text
packages/services/supabase
```

Files:

```text
client.ts
auth.ts
astrologers.ts
reviews.ts
sessions.ts
transactions.ts
```

Current implementation:

* `client.ts` creates and exports a Supabase client using:
  * `EXPO_PUBLIC_SUPABASE_URL`
  * `EXPO_PUBLIC_SUPABASE_ANON_KEY`
* `auth.ts` is empty.
* `astrologers.ts` is empty.
* `reviews.ts` is empty.
* `sessions.ts` is empty.
* `transactions.ts` is empty.

Architecture rule:

All Supabase access should go through this service layer. UI screens should not
query Supabase directly.

Important technical note:

The current `client.ts` reads Expo-style environment variables. Admin Web uses
Next-style variables:

* `NEXT_PUBLIC_SUPABASE_URL`
* `NEXT_PUBLIC_SUPABASE_ANON_KEY`

The shared Supabase client will need to support both Expo and Next environments
before it can be safely reused across all apps.

---

## Existing Database Tables

The hosted Supabase project already contains the database schema. The local
empty migration file must not be treated as authoritative.

Known existing tables from project memory:

### users

Columns:

* `id`
* `phone`
* `email`
* `name`
* `avatar_url`
* `role`
* `is_blocked`
* `created_at`
* `updated_at`

Purpose:

Stores platform users, astrologers, and future admins.

Known role values:

* `user`
* `astrologer`
* `admin`

Approved MVP additions:

* `date_of_birth` nullable
* `gender` nullable

### astrologers

Columns:

* `id`
* `user_id`
* `bio`
* `expertise[]`
* `languages[]`
* `experience_years`
* `price_per_session`
* `is_online`
* `is_busy`
* `approval_status`
* `rating`
* `total_sessions`
* `created_at`
* `updated_at`

Purpose:

Stores marketplace profiles for astrologers.

Approved MVP additions:

* `certificate_url` nullable
* `rejection_reason` nullable

### sessions

Columns:

* `id`
* `user_id`
* `astrologer_id`
* `session_type`
* `duration_minutes`
* `amount`
* `status`
* `started_at`
* `ended_at`
* `created_at`
* `updated_at`

Purpose:

Stores booking and consultation records.

Known session statuses:

* `created`
* `payment_pending`
* `paid`
* `waiting_for_astrologer`
* `ongoing`
* `completed`
* `cancelled`
* `failed`
* `refunded`

Known session types:

* `chat`
* `voice`
* `video`

### transactions

Columns:

* `id`
* `session_id`
* `razorpay_order_id`
* `razorpay_payment_id`
* `amount`
* `currency`
* `payment_method`
* `status`
* `gateway_response`
* `created_at`
* `updated_at`

Purpose:

Stores payment records.

Known transaction statuses:

* `created`
* `completed`
* `failed`
* `refunded`

### reviews

Columns:

* `id`
* `session_id`
* `user_id`
* `astrologer_id`
* `rating`
* `review`
* `created_at`

Purpose:

Stores user reviews for completed sessions.

### notify_requests

Columns:

* `id`
* `user_id`
* `astrologer_id`
* `notified`
* `created_at`

Purpose:

Stores requests to notify users when an astrologer becomes available.

---

## Current Implementation Status

Completed repository setup:

* Monorepo structure exists.
* Client Expo app exists.
* Astrologer Expo app exists.
* Admin Next.js app exists.
* Shared package folders exist.
* Supabase service folder exists.
* Supabase client file exists.
* Environment variable files exist locally for all apps.
* Project documentation exists for memory, architecture, statuses, and session
  flow.

Not yet implemented in code:

* Supabase auth functions.
* User registration and login.
* Astrologer registration and login.
* User profile management.
* Astrologer profile creation and editing.
* Astrologer approval workflow.
* Astrologer listing and details.
* Booking/session creation.
* Session state transitions.
* Razorpay order/payment integration.
* Transaction recording.
* Review submission.
* Notify request workflow.
* Shared TypeScript database/domain types.
* App navigation stacks.
* Loading, success, and error states for async actions.
* Form validation.

---

## Missing MVP Features

The MVP target is:

```text
User -> Book Session -> Pay -> Complete Session -> Leave Review
```

Required missing user-side features:

* Sign up.
* Login.
* User profile fields required for consultations.
* Browse approved astrologers.
* View astrologer details.
* Book a session.
* Start Razorpay payment.
* Confirm payment and record transaction.
* Track session status.
* Leave a review after completion.

Required missing astrologer-side features:

* Sign up.
* Login.
* Create astrologer profile.
* Upload or save certificate URL if required by verification flow.
* Set expertise, languages, experience, and price.
* Set online/offline availability.
* View incoming sessions.
* Mark or progress session status.

Required missing admin-side features:

* Admin login.
* Dashboard.
* Review pending astrologers.
* Approve astrologers.
* Reject astrologers with rejection reason.
* Block users.
* Monitor sessions.
* Monitor transactions.

Required missing shared/backend features:

* Service functions for all existing Supabase tables.
* Role-aware auth/session helpers.
* Session status transition helpers.
* Razorpay integration boundary.
* Shared constants for roles, approval statuses, session statuses, session
  types, and transaction statuses.
* Shared TypeScript types for database records and input payloads.

---

## Technical Risks

### Empty Local Migration File

`supabase/migrations/001_initial_schema.sql` exists but is empty. This file
should not be used to infer the schema or recreate tables. The hosted Supabase
database is the source of truth.

Risk:

Future agents may mistakenly populate or run migrations that conflict with the
existing hosted schema.

Recommendation:

Document clearly that migrations are not authoritative until a deliberate schema
sync strategy is chosen.

### Shared Supabase Client Environment Variables

The current shared Supabase client uses Expo environment variables only.
Admin Web uses Next public environment variables.

Risk:

Admin Web may fail to initialize Supabase if it imports the shared client
unchanged.

Recommendation:

Create an environment-safe client strategy before wiring admin screens to
Supabase.

### Empty Service Layer

The service files exist but most are empty.

Risk:

UI work may accidentally query Supabase directly, violating architecture rules
and spreading business logic across screens.

Recommendation:

Implement service functions before or alongside UI screens.

### No Shared Domain Types

The `packages/types` folder exists but contains no domain models.

Risk:

Apps may define inconsistent local versions of users, astrologers, sessions,
transactions, and reviews.

Recommendation:

Add shared MVP types derived from the hosted Supabase schema before large UI
implementation begins.

### No Navigation Structure

Both Expo apps still use single starter screens.

Risk:

Feature work may grow in a flat `App.tsx` file and become hard to separate.

Recommendation:

Add minimal app navigation only when starting real screens, following the
documented Auth Stack and Main Stack.

### Auth and Role Handling Not Implemented

Supabase Auth is selected but not wired.

Risk:

Role checks may be implemented inconsistently across apps.

Recommendation:

Centralize auth helpers in `packages/services/supabase/auth.ts` and use
`users.role` as the source of truth.

### Payment Flow Boundary Not Defined

Razorpay is part of the MVP, but no service or flow is implemented.

Risk:

Payment confirmation, transaction recording, and session status updates may
become inconsistent.

Recommendation:

Define the smallest payment flow before building checkout UI.

### Hosted Schema Not Locally Verified

The repository documents known tables and columns, but the local migration is
empty.

Risk:

The documented schema may drift from the hosted Supabase schema.

Recommendation:

Before implementing data services, inspect the hosted schema directly and
confirm actual columns, nullable fields, constraints, policies, and enum/check
values.

---

## Development Recommendations

### 1. Confirm Hosted Supabase Schema

Before writing data access code, inspect the existing hosted schema:

* Tables
* Columns
* Nullable fields
* Foreign keys
* Row Level Security policies
* Storage buckets
* Status constraints or enums

Do not recreate tables from local migrations.

### 2. Stabilize Shared Types and Constants

Add shared types and constants for the current MVP domain:

* User roles
* Astrologer approval statuses
* Session statuses
* Session types
* Transaction statuses
* User, astrologer, session, transaction, review, and notify request records

This should stay small and match the hosted schema.

### 3. Implement Supabase Services Before Screens

Fill the existing service files rather than creating duplicate modules:

* `auth.ts`
* `astrologers.ts`
* `sessions.ts`
* `transactions.ts`
* `reviews.ts`

Each async service should return clear success/error outcomes or throw handled
errors consistently.

### 4. Build MVP Screens in Workflow Order

Recommended implementation order:

1. Auth and role loading.
2. User registration/login.
3. Astrologer registration/login.
4. Astrologer profile creation.
5. Admin astrologer approval.
6. Client astrologer listing.
7. Booking/session creation.
8. Razorpay payment and transaction recording.
9. Session completion.
10. Review submission.

### 5. Keep UI Simple Until Data Flow Works

For the first MVP pass:

* Avoid large custom design systems.
* Reuse native controls and simple reusable components.
* Keep loading, success, and error states visible.
* Build only the screens needed for the paid consultation workflow.

### 6. Avoid New Tables for MVP

Do not add:

* Wallet
* Commission
* Subscription
* Refund system beyond transaction status support
* Chat system
* Video recording
* Call recording
* Multiple certificates table
* Upload tables for palm, forehead, or kundli images
* Loyalty or referral systems

Use existing tables and approved nullable fields unless a new requirement is
explicitly approved.

### 7. Define Session State Transitions in Services

Use the documented session flow:

```text
created
payment_pending
paid
waiting_for_astrologer
ongoing
completed
```

Keep invalid transitions out of UI components. Session status changes should be
centralized in service functions.

### 8. Treat Admin Approval as a Core MVP Gate

Only approved astrologers should appear in the client marketplace and receive
bookings.

The admin approval path should be implemented before exposing astrologers in
the user app.

---

## Summary

The repository currently contains the correct high-level monorepo shape for the
Astrowildstar MVP, but implementation is still near the scaffold stage.

The most important next step is not to create database migrations. Instead,
confirm the hosted Supabase schema, then implement the shared service layer and
MVP screens around the existing tables.
