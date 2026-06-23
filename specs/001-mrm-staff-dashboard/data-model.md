# Data Model: MRM Staff Dashboard

**Phase**: 1 — Design
**Date**: 2026-06-23
**Source**: spec.md Key Entities + research.md decisions

All tables live in the Supabase PostgreSQL database. The backend API reads/writes via
the `supabase-py` client using the service role key. RLS is enabled on all tables
(see research.md §2 for policy decisions).

---

## Entity: `members`

Represents a credit union member in active onboarding.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `uuid` | PK, default gen | Supabase auto-generated |
| `external_id` | `text` | UNIQUE, NOT NULL | Core banking member ID (e.g., "M-001247") |
| `full_name` | `text` | NOT NULL | Display name |
| `member_since` | `date` | NOT NULL | Date of first account opening |
| `phone` | `text` | NOT NULL | E.164 format (e.g., "+19208675309") |
| `email` | `text` | NOT NULL | Validated email address |
| `city` | `text` | | City and state (display only) |
| `preferred_channel` | `text` | NOT NULL | ENUM: `Branch`, `Digital`, `Phone` |
| `journey_stage` | `text` | NOT NULL | See Journey State Machine below |
| `day_count` | `integer` | NOT NULL, DEFAULT 0 | Days since `member_since` (computed daily) |
| `login_count` | `integer` | NOT NULL, DEFAULT 0 | Total digital logins |
| `first_login_at` | `timestamptz` | | Null until first login |
| `last_seen_at` | `timestamptz` | | Null until first login |
| `branch_id` | `uuid` | FK → `branches.id` | Which branch the advisor belongs to |
| `created_at` | `timestamptz` | NOT NULL, DEFAULT now() | |
| `updated_at` | `timestamptz` | NOT NULL, DEFAULT now() | |

**Journey State Machine**:

Valid `journey_stage` values and transitions:

```
ENROLLED
  └→ WELCOME_SENT          (on: welcome message delivered)
       └→ ACTIVATION_PENDING (on: welcome delivered + waiting for first login)
            ├→ ACTIVATED      (on: first digital login within 48h)
            └→ ACTIVATION_OVERDUE (on: 48h elapsed with no login)
                  ├→ ACTIVATED (on: login after overdue)
                  └→ UNRESPONSIVE (on: 14 days elapsed with no login)
                        └→ STAFF_ESCALATED (on: advisor escalation action)

ACTIVATED
  └→ ENGAGED               (on: ≥3 digital logins or feature usage event)
       └→ DEEPEN_READY     (on: NBA score ≥ threshold AND day_count ≥ min_days)
            └→ COMPLETE    (on: cross-sell offer accepted / journey closed)

STAFF_ESCALATED
  └→ COMPLETE or UNRESPONSIVE (on: manager resolution)
```

---

## Entity: `accounts`

Financial product held by a member. Balance sourced from core banking; cached here
for display. NOT the source of truth for financial data.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `uuid` | PK, default gen | |
| `member_id` | `uuid` | FK → `members.id`, NOT NULL | |
| `account_type` | `text` | NOT NULL | ENUM: `Savings`, `Checking`, `Loan`, `CD` |
| `masked_number` | `text` | NOT NULL | Last 4 digits only (e.g., "••••8472") |
| `balance_cents` | `bigint` | | Null if not yet cached. Stored in cents. |
| `balance_as_of` | `timestamptz` | | When the balance was last synced |
| `status` | `text` | NOT NULL | ENUM: `ACTIVE`, `OFFER_PENDING`, `CLOSED` |
| `opened_at` | `date` | NOT NULL | |
| `created_at` | `timestamptz` | NOT NULL, DEFAULT now() | |

---

## Entity: `interactions`

A logged touchpoint between the credit union (staff or system) and a member.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `uuid` | PK, default gen | |
| `member_id` | `uuid` | FK → `members.id`, NOT NULL | |
| `occurred_at` | `timestamptz` | NOT NULL, DEFAULT now() | |
| `channel` | `text` | NOT NULL | ENUM: `Branch`, `SMS`, `Email`, `App`, `Phone` |
| `description` | `text` | NOT NULL | Human-readable description |
| `initiated_by` | `text` | NOT NULL | ENUM: `staff`, `system` |
| `staff_id` | `uuid` | FK → `staff.id` | Null if system-initiated |
| `action_type` | `text` | | ENUM: `call`, `sms`, `email`, `offer_presented`, `note`, `escalate` |

---

## Entity: `journey_events`

Immutable event-sourced record of everything that happened in a member's journey.
Never updated — only appended.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `uuid` | PK, default gen | |
| `member_id` | `uuid` | FK → `members.id`, NOT NULL | |
| `occurred_at` | `timestamptz` | NOT NULL | |
| `event_name` | `text` | NOT NULL | e.g., `MEMBER_ACTIVATED`, `NBA_SCORE_THRESHOLD_MET` |
| `detail` | `text` | NOT NULL | Human-readable description of the event |
| `source_type` | `text` | NOT NULL | ENUM: `member`, `system`, `ai`, `core` |

---

## Entity: `communications`

An outbound message sent to a member via the member communication platform.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `uuid` | PK, default gen | |
| `member_id` | `uuid` | FK → `members.id`, NOT NULL | |
| `sent_at` | `timestamptz` | NOT NULL | |
| `template_id` | `text` | NOT NULL | e.g., `ONBOARDING_WELCOME_SMS_V1` |
| `channel` | `text` | NOT NULL | ENUM: `SMS`, `Email`, `Push` |
| `delivery_status` | `text` | NOT NULL | ENUM: `SENT`, `DELIVERED`, `OPENED`, `BOUNCED`, `FAILED` |
| `content_preview` | `text` | | First 200 chars of message body (for display) |

---

## Entity: `next_best_actions`

Pre-computed NBA recommendation per member. Written by the external scoring engine.
One active row per member (upserted on each scoring run).

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `uuid` | PK, default gen | |
| `member_id` | `uuid` | FK → `members.id`, UNIQUE, NOT NULL | One active NBA per member |
| `product_name` | `text` | NOT NULL | e.g., "Auto Loan Refinance" |
| `score` | `numeric(4,2)` | NOT NULL | 0.00–1.00 |
| `confidence` | `text` | NOT NULL | ENUM: `HIGH`, `MEDIUM`, `LOW` |
| `talking_point` | `text` | NOT NULL | Personalized advisor talking point |
| `threshold` | `numeric(4,2)` | NOT NULL | Minimum score to surface the offer |
| `min_days` | `integer` | NOT NULL | Minimum day_count to surface the offer |
| `computed_at` | `timestamptz` | NOT NULL | When the score was last computed |

**Surfacing rule**: `score >= threshold AND member.day_count >= min_days` → show offer.

---

## Entity: `staff`

Credit union staff members who use the MRM dashboard. Managed by Supabase Auth.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `uuid` | PK, matches Supabase Auth `user.id` | |
| `full_name` | `text` | NOT NULL | |
| `role` | `text` | NOT NULL | ENUM: `advisor`, `manager`, `admin` |
| `branch_id` | `uuid` | FK → `branches.id` | |

---

## Entity: `branches`

Credit union branches. Used to scope which members an advisor sees.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `uuid` | PK | |
| `name` | `text` | NOT NULL | e.g., "Appleton Main Branch" |
| `city` | `text` | NOT NULL | |

---

## Key Relationships

```
branches (1) ──< staff (N)
branches (1) ──< members (N)
members (1) ──< accounts (N)
members (1) ──< interactions (N)
members (1) ──< journey_events (N)
members (1) ──< communications (N)
members (1) ──1 next_best_actions
staff (1) ──< interactions (N)   [where initiated_by = 'staff']
```

---

## Computed / Derived Values (not stored)

- `member.day_count` — recomputed daily via a Supabase scheduled function:
  `CURRENT_DATE - member.member_since`
- `account.balance` — formatted for display from `balance_cents / 100`
- NBA surfacing — evaluated at read time in `nba_service.py`; not stored as a boolean flag
- Activation overdue — `journey_stage = 'ACTIVATION_OVERDUE'` is set by a scheduled
  Supabase function that runs every hour checking for members in `ACTIVATION_PENDING`
  with `member_since < now() - interval '48 hours'` and no `first_login_at`
