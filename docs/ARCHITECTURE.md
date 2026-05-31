# Astrowildstar Platform - Architecture Guide

## Purpose

This document defines architecture rules for all AI coding agents.

Every AI agent (Codex, ChatGPT, Claude Code, Cursor, Windsurf) must read:

1. PROJECT_MEMORY.md
2. ARCHITECTURE.md

before making changes.

---

# Development Philosophy

Build the smallest useful MVP.

Primary workflow:

User
→ Browse Astrologers
→ Book Session
→ Pay
→ Complete Session
→ Leave Review

Anything not required for this workflow should be postponed.

---

# Monorepo Structure

apps/

* client-app
* astrologer-app
* admin-web

packages/

* services

docs/

* PROJECT_MEMORY.md
* ARCHITECTURE.md

supabase/

* migrations

---

# Application Responsibilities

## Client App

Users

Responsibilities:

* Authentication
* Browse astrologers
* View profiles
* Book sessions
* Payments
* Reviews
* Notify requests

---

## Astrologer App

Astrologers

Responsibilities:

* Authentication
* Profile management
* Availability
* Session management
* Earnings visibility

---

## Admin Web

Admins

Responsibilities:

* Approve astrologers
* Reject astrologers
* User management
* Session monitoring
* Transaction monitoring

---

# Supabase Rules

Single source of truth:

Supabase

Never create local mock databases.

Never duplicate business data.

---

# Service Layer Rule

All Supabase access must go through:

packages/services/supabase/

Files:

* client.ts
* auth.ts
* astrologers.ts
* reviews.ts
* sessions.ts
* transactions.ts

UI components must never directly query Supabase.

Bad:

Screen → Supabase

Good:

Screen → Service → Supabase

---

# Authentication Rules

Provider:

Supabase Auth

Methods:

* Email + Password

Future:

* Google Login
* OTP Login

Not MVP.

---

# User Roles

Supported Roles:

user

astrologer

admin

Role stored in:

users.role

Never create separate auth systems.

---

# Database Rules

Before creating:

* Table
* Column
* Module

Ask:

"Is this required for MVP?"

If no:

Move to Future Enhancements.

---

# Storage Rules

Use Supabase Storage.

Buckets:

avatars

certificates

Rules:

users.avatar_url

stores profile image URL.

astrologers.certificate_url

stores certificate URL.

Never store binary files inside database tables.

Store URL only.

---

# Navigation Rules

Client App

Auth Stack

* Login
* Register

Main Stack

* Home
* Astrologer Details
* Booking
* Reviews
* Profile

---

Astrologer App

Auth Stack

* Login
* Register

Main Stack

* Dashboard
* Profile
* Sessions

---

Admin Web

Pages

* Login
* Dashboard
* Astrologers
* Users
* Sessions
* Transactions

---

# Folder Structure

Client App

src/

* screens/
* components/
* navigation/
* services/
* hooks/
* utils/
* types/

Same structure for:

* astrologer-app

---

Admin Web

src/

* app/
* components/
* services/
* hooks/
* types/
* utils/

---

# Naming Rules

Components

PascalCase

Example:

AstrologerCard.tsx

BookingScreen.tsx

---

Hooks

useSomething

Example:

useAuth.ts

useAstrologers.ts

---

Services

camelCase

Example:

authService.ts

astrologerService.ts

sessionService.ts

---

# State Management

MVP

Use:

* React Context
* React Query

Do NOT introduce:

* Redux
* MobX
* Zustand

unless absolutely required.

---

# API Rules

All data access:

Service Layer

Never write Supabase queries inside UI screens.

---

# Error Handling

Every async action must handle:

* Loading
* Success
* Error

No silent failures.

---

# Form Validation

Required:

Zod

or

React Hook Form

Preferred:

React Hook Form

---

# UI Rules

Keep UI simple.

Use existing components first.

Avoid building custom complex systems.

Focus on functionality over design.

---

# Git Rules

Small commits.

Good:

feat(auth): add user login

feat(profile): create astrologer profile screen

Bad:

final update

misc changes

---

# AI Agent Rules

Before writing code:

1. Read PROJECT_MEMORY.md
2. Read ARCHITECTURE.md
3. Check existing files
4. Reuse existing services
5. Reuse existing tables

Do NOT:

* Create duplicate modules
* Create duplicate tables
* Change architecture
* Introduce new frameworks

without approval.

---

# Current Development Priority

Priority 1

Supabase Auth

Priority 2

User Registration

Priority 3

Astrologer Registration

Priority 4

Profile Creation

Priority 5

Astrologer Listing

Priority 6

Booking Flow

Priority 7

Razorpay Integration

Priority 8

Reviews

Everything else is lower priority.

---

# Definition Of MVP Completion

User can:

* Sign Up
* Login
* Browse Astrologers
* Book Session
* Pay

Astrologer can:

* Login
* Create Profile
* Receive Booking

Admin can:

* Approve Astrologer

Platform can:

* Record Payment
* Store Session
* Store Review

When this works end-to-end:

MVP is complete.
