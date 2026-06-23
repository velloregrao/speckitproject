# Implementation Plan: MRM Staff Dashboard

**Branch**: `001-mrm-staff-dashboard` | **Date**: 2026-06-23 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/001-mrm-staff-dashboard/spec.md`

## Summary

Build a browser-based staff dashboard for Fox Communities Credit Union advisors to manage
member onboarding relationships. Advisors need a single workspace where they can review a
member's full 360 profile (contact, accounts, journey stage, NBA offer, interaction history),
take logged actions (call, SMS, present offer, escalate), monitor onboarding health across
all members via live KPIs and a journey funnel, and work through a sorted queue of members
who are overdue for activation.

The system is a two-project web application: a React (Vite/TypeScript) frontend served via
Vercel, backed by a Python FastAPI service backed by Supabase (PostgreSQL + Auth). Account
balance data is proxied from an external core banking system. NBA propensity scores are
pre-computed by an external engine and persisted in the Supabase database. Authentication
uses Supabase Auth with JWT validation in FastAPI middleware.

## Technical Context

**Language/Version**: Python 3.12+ (backend) · TypeScript 5.x (frontend)

**Primary Dependencies**:
- Backend: FastAPI 0.111+, Pydantic v2, python-jose (JWT), httpx (async HTTP), supabase-py
- Frontend: React 18, Vite 5, React Router 6, TanStack Query v5 (data fetching + cache)

**Storage**: PostgreSQL via Supabase (hosted, managed)

**Testing**: pytest + httpx AsyncClient (backend) · Vitest + React Testing Library (frontend unit) · Playwright (E2E)

**Target Platform**: Desktop web browser (Chrome, Firefox, Safari) · Vercel (frontend) · Vercel Serverless Functions or Fly.io container (backend API)

**Project Type**: web-service (two-project: frontend + backend)

**Performance Goals**:
- Member 360 profile load: <3 seconds end-to-end (SC-001)
- Journey Monitor load: <5 seconds (SC-003)
- Action logging round-trip: <15 seconds from click to confirmation (SC-002)

**Constraints**:
- Advisor role only for v1 (Manager/Admin views out of scope)
- Account balances are cached from core banking — not real-time; freshness timestamp required
- No PII or secrets in logs; financial data classified HIGH sensitivity
- "Live" KPI refresh via 30-second polling (not WebSockets for v1)

**Scale/Scope**: Branch-level deployment; ~50–200 staff users per credit union instance;
active onboarding portfolio per branch: ~100–1,000 members at any time

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### Pre-Research Check (Phase 0 gate)

| Principle | Status | Evidence |
|-----------|--------|----------|
| I. Test-First | ✅ PASS | Tasks template enforces tests-first. Every user story phase will include contract + integration tests that must fail before implementation begins. |
| II. User-Centric | ✅ PASS | Spec has 4 user stories (P1–P3) with Given/When/Then scenarios and independent test criteria. No feature exists without a story. |
| III. Simplicity | ✅ PASS | Advisor-only scope. External NBA engine consumed as-is (no in-house scoring). Supabase managed auth used instead of custom solution. Polling instead of WebSockets for v1. |
| IV. Security | ✅ PASS | Supabase Auth + JWT middleware in Foundational phase before any user-facing work. RBAC enforced at API layer. Data sensitivity classified: member PII + account balances = HIGH. |
| V. Independent Deliverability | ✅ PASS | US1 (Member 360 read-only) deployable before US2 (actions). Journey Monitor and Queue are independent views sharing only the data layer. |

**Gate result: PASS — Phase 0 may proceed.**

### Post-Design Re-Check (Phase 1 gate)

| Principle | Status | Notes |
|-----------|--------|-------|
| I. Test-First | ✅ PASS | Contracts defined; contract tests will be written against these before any endpoint is implemented. |
| II. User-Centric | ✅ PASS | All API endpoints trace directly to a user story FR. No speculative endpoints added. |
| III. Simplicity | ✅ PASS | No Repository pattern, no CQRS, no event bus — direct Supabase client in services. NBA and core banking are thin proxy adapters, not full integration layers. |
| IV. Security | ✅ PASS | Auth middleware plan in Foundational phase. RLS enabled in Supabase as defense-in-depth. No member PII in API logs (IDs only). |
| V. Independent Deliverability | ✅ PASS | Frontend routing and backend endpoints per story are non-overlapping. |

**Gate result: PASS — Phase 1 design is compliant.**

## Project Structure

### Documentation (this feature)

```text
specs/001-mrm-staff-dashboard/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output
│   ├── members.md
│   ├── actions.md
│   └── monitor.md
└── tasks.md             # Phase 2 output (/speckit-tasks — NOT created here)
```

### Source Code (repository root)

```text
backend/
├── src/
│   ├── core/
│   │   ├── config.py          # env/settings via pydantic-settings
│   │   ├── auth.py            # Supabase JWT validation middleware
│   │   └── database.py        # Supabase client singleton
│   ├── models/
│   │   ├── member.py          # Member, MemberSummary Pydantic models
│   │   ├── account.py         # Account model
│   │   ├── interaction.py     # Interaction model
│   │   ├── communication.py   # Communication model
│   │   ├── journey_event.py   # JourneyEvent model
│   │   └── nba.py             # NextBestAction model
│   ├── services/
│   │   ├── member_service.py  # Member 360 data aggregation
│   │   ├── action_service.py  # Logging advisor actions
│   │   ├── monitor_service.py # KPIs, funnel, trend aggregation
│   │   ├── queue_service.py   # Needs attention queue
│   │   ├── core_banking.py    # Core banking proxy (stub for v1)
│   │   └── nba_service.py     # NBA score reader
│   └── api/
│       ├── members.py         # GET /api/members, /api/members/{id}/*
│       ├── actions.py         # POST /api/members/{id}/actions
│       └── monitor.py         # GET /api/monitor/kpis|funnel|trend|queue
└── tests/
    ├── contract/
    │   ├── test_members_contract.py
    │   ├── test_actions_contract.py
    │   └── test_monitor_contract.py
    ├── integration/
    │   ├── test_member360_flow.py
    │   ├── test_action_logging_flow.py
    │   ├── test_monitor_flow.py
    │   └── test_queue_flow.py
    └── unit/
        ├── test_member_service.py
        ├── test_action_service.py
        ├── test_monitor_service.py
        └── test_nba_service.py

frontend/
├── src/
│   ├── components/
│   │   ├── layout/            # AppHeader, Sidebar, MemberList
│   │   ├── member/            # MemberHeader, ContactCard, NBACard,
│   │   │                      #   ActionPanel, JourneyCard, AccountsCard,
│   │   │                      #   InteractionsCard
│   │   ├── monitor/           # KPITile, FunnelChart, TrendChart,
│   │   │                      #   AttentionQueue
│   │   └── shared/            # Toast, StatusBadge, JourneyProgress
│   ├── pages/
│   │   ├── Member360Page.tsx
│   │   ├── JourneyMonitorPage.tsx
│   │   └── NeedsAttentionPage.tsx
│   ├── services/
│   │   ├── api.ts             # Axios/fetch base client with auth headers
│   │   ├── membersApi.ts
│   │   ├── actionsApi.ts
│   │   └── monitorApi.ts
│   └── types/
│       └── index.ts           # TypeScript interfaces matching backend models
└── tests/
    ├── unit/                  # Vitest component tests
    └── e2e/                   # Playwright E2E tests

```

**Structure Decision**: Option 2 (Web application) — two-project layout per constitution
Technology Standards. Backend in `backend/`, frontend in `frontend/`, both at repo root.

## Complexity Tracking

> No constitution violations found. Table intentionally empty.
