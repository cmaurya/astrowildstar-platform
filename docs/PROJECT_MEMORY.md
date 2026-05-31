# Astrowildstar Platform - Project Memory

## Project Overview

Astrowildstar is an astrology marketplace platform.

Users can:

* Browse astrologers
* View astrologer profiles
* Book sessions
* Make payments
* Leave reviews

Astrologers can:

* Create profiles
* Define expertise
* Set pricing
* Receive bookings
* Complete sessions

Admins can:

* Approve astrologers
* Reject astrologers
* Block users
* Manage platform activity

---

# Technology Stack

## Frontend

### Client App

Location:

apps/client-app

Technology:

* Expo
* React Native
* TypeScript

Purpose:

User application.

---

### Astrologer App

Location:

apps/astrologer-app

Technology:

* Expo
* React Native
* TypeScript

Purpose:

Astrologer application.

---

### Admin Web

Location:

apps/admin-web

Technology:

* Next.js
* TypeScript

Purpose:

Admin dashboard.

---

## Backend

### Database

Supabase PostgreSQL

### Authentication

Supabase Auth

### Storage

Supabase Storage

### Payments

Razorpay

---

# Repository Structure

astrowildstar-platform/

apps/

* client-app
* astrologer-app
* admin-web

packages/

* services/

docs/

* PROJECT_MEMORY.md

supabase/

* migrations/

---

# Supabase Configuration

Environment variables configured.

Client App:

.env

EXPO_PUBLIC_SUPABASE_URL

EXPO_PUBLIC_SUPABASE_ANON_KEY

---

Astrologer App:

.env

EXPO_PUBLIC_SUPABASE_URL

EXPO_PUBLIC_SUPABASE_ANON_KEY

---

Admin Web:

.env.local

NEXT_PUBLIC_SUPABASE_URL

NEXT_PUBLIC_SUPABASE_ANON_KEY

---

# Supabase Service Layer

Created:

packages/services/supabase/

Files:

* client.ts
* auth.ts
* astrologers.ts
* reviews.ts
* sessions.ts
* transactions.ts

Purpose:

Centralized Supabase access layer.

---

# Database Status

Current Database Exists.

Do NOT recreate tables without review.

Always inspect existing schema before creating anything new.

---

# Existing Tables

## users

Columns:

* id
* phone
* email
* name
* avatar_url
* role
* is_blocked
* created_at
* updated_at

Purpose:

Stores both users and astrologers.

Role values:

* user
* astrologer
* admin (future)

---

## astrologers

Columns:

* id
* user_id
* bio
* expertise[]
* languages[]
* experience_years
* price_per_session
* is_online
* is_busy
* approval_status
* rating
* total_sessions
* created_at
* updated_at

Purpose:

Astrologer marketplace profile.

---

## sessions

Columns:

* id
* user_id
* astrologer_id
* session_type
* duration_minutes
* amount
* status
* started_at
* ended_at
* created_at
* updated_at

Purpose:

Booking and consultation records.

---

## transactions

Columns:

* id
* session_id
* razorpay_order_id
* razorpay_payment_id
* amount
* currency
* payment_method
* status
* gateway_response
* created_at
* updated_at

Purpose:

Payment records.

---

## reviews

Columns:

* id
* session_id
* user_id
* astrologer_id
* rating
* review
* created_at

Purpose:

User reviews.

---

## notify_requests

Columns:

* id
* user_id
* astrologer_id
* notified
* created_at

Purpose:

Notify user when astrologer becomes available.

---

# Approved Database Additions

These are approved for MVP.

## users

Add:

* date_of_birth (nullable)
* gender (nullable)

Reason:

Astrology consultations often require DOB.

---

## astrologers

Add:

* certificate_url (nullable)
* rejection_reason (nullable)

Reason:

Admin verification workflow.

Keep nullable.

Not all astrologers have certificates.

---

# MVP Philosophy

Keep MVP lean.

Avoid creating tables unless absolutely necessary.

Question before every new table:

"Is this required to complete a paid astrology session?"

If answer is no:

Do not build it now.

Move it to Future Enhancements.

---

# Explicitly Rejected For MVP

Do NOT build:

* astrologer_documents table
* wallet system
* commission system
* subscriptions
* refunds
* chat system
* video recording system
* call recording system
* palm reading uploads
* forehead reading uploads
* kundli uploads
* multiple certificates table
* achievement system
* loyalty points
* referral system

These belong to later phases.

---

# Future Enhancements

Possible future additions:

* Multiple certification uploads
* Palm image uploads
* Forehead image uploads
* Kundli uploads
* In-app chat
* Video consultation integration
* Wallet
* Commission management
* Subscription plans

Not MVP.

---

# Current Development Status

Completed:

* Repository setup
* Supabase project created
* Environment variables configured
* Supabase service layer created
* Core database tables created
* Sample data inserted
* GitHub repository updated
* Changes committed and pushed

Current Git Status:

Clean.

---

# Current Focus

Next development tasks:

1. Verify final database columns.
2. Configure Supabase Auth.
3. Connect apps to Supabase.
4. Build user signup flow.
5. Build astrologer signup flow.
6. Build profile creation flow.
7. Build astrologer listing screen.
8. Build booking flow.
9. Connect Razorpay.

---

# Required Reading For Future AI Sessions

Before making any code changes, read:

1. docs/PROJECT_MEMORY.md
2. docs/ARCHITECTURE.md
3. docs/REPO_ANALYSIS.md

Purpose:

* Understand business decisions
* Understand architecture constraints
* Understand current implementation state

Do not start coding until all three documents are reviewed.

---

# Rules For AI Agents

Before making changes:

1. Read PROJECT_MEMORY.md.
2. Inspect existing database.
3. Reuse existing tables.
4. Reuse existing services.
5. Do not create duplicate functionality.
6. Do not redesign architecture.
7. Keep MVP scope small.
8. Prefer nullable fields over new tables.
9. Ask before introducing new modules.
10. Optimize for shipping quickly.

---

# Primary Goal

Launch the smallest useful astrology marketplace MVP.

Success is:

User -> Book Session -> Pay -> Complete Session -> Leave Review

Anything beyond this is secondary.


# AI Decision Rules

If a required field is missing from an existing table:

AI may suggest it.

If a required column is needed for an existing workflow:

AI may add it after approval.

If a new table, module, service, or subsystem is required:

AI must explain why before implementation.

Rule:

Expand existing systems freely.

Create new systems only with approval.
