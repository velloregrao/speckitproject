---

description: "Task list for MRM Staff Dashboard implementation"
---

# Tasks: MRM Staff Dashboard

**Input**: Design documents from `specs/001-mrm-staff-dashboard/`

**Prerequisites**: plan.md ✅ | spec.md ✅ | research.md ✅ | data-model.md ✅ | contracts/ ✅

**TDD Mandate** (Constitution §I — NON-NEGOTIABLE): Within every user story phase,
test tasks MUST be completed and confirmed to FAIL before any implementation task begins.

**Organization**: Tasks are grouped by user story to enable independent implementation
and validation of each story.

## Format: `[ID] [P?] [Story?] Description`

- **[P]**: Can run in parallel (different files, no blocking dependencies)
- **[Story]**: Which user story this task belongs to (US1–US4)
- Exact file paths are included in every task description

## Path Conventions (from plan.md)

- Backend source: `backend/src/{core,models,services,api}/`
- Backend tests: `backend/tests/{contract,integration,unit}/`
- Frontend source: `frontend/src/{components,pages,services,types}/`
- Frontend tests: `frontend/tests/{unit,e2e}/`
- Database: `supabase/migrations/`, `supabase/functions/`
- Fixtures: `backend/fixtures/`

---

## Phase 1: Setup (Project Initialization)

**Purpose**: Repository scaffolding. No feature logic.

- [ ] T001 Create backend directory tree: `backend/src/{core,models,services,api}` and `backend/tests/{contract,integration,unit}` and `backend/{scripts,fixtures}`
- [ ] T002 [P] Initialize backend Python project: create `backend/pyproject.toml` with dependencies fastapi, pydantic[v2], python-jose, httpx, supabase-py, pydantic-settings; dev deps pytest, pytest-asyncio, httpx, ruff, mypy
- [ ] T003 [P] Initialize frontend project: run `npm create vite@latest frontend -- --template react-ts` then add @tanstack/react-query, react-router-dom, axios; configure ESLint and Prettier in `frontend/`
- [ ] T004 [P] Configure Supabase local dev: run `supabase init` at repo root; verify `supabase/config.toml` is created and `supabase start` succeeds

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Infrastructure that ALL user stories depend on. No story work until this phase is complete.

**⚠️ CRITICAL**: No user story work may begin until T005–T016 are all complete.

- [ ] T005 Create Supabase migration for complete schema: `supabase/migrations/001_initial_schema.sql` — tables: `branches`, `staff`, `members`, `accounts`, `interactions`, `journey_events`, `communications`, `next_best_actions` with all columns, types, FKs, and CHECK constraints per data-model.md
- [ ] T006 [P] Create Supabase RLS migration: `supabase/migrations/002_rls_policies.sql` — enable RLS on all member-data tables; authenticated reads only; service-role writes only (see research.md §2)
- [ ] T007 [P] Implement backend environment config using pydantic-settings in `backend/src/core/config.py` — fields: SUPABASE_URL, SUPABASE_KEY, SUPABASE_JWT_SECRET, CORS_ORIGINS
- [ ] T008 Implement Supabase client singleton in `backend/src/core/database.py` — returns async supabase-py client initialized from config (depends T007)
- [ ] T009 Implement Supabase JWT validation and `get_current_advisor` FastAPI dependency in `backend/src/core/auth.py` — validates Bearer token with python-jose, asserts role == "advisor", raises HTTP 401/403 on failure (depends T008)
- [ ] T010 Create FastAPI main app in `backend/src/main.py` — register CORS middleware, inject auth dependency globally, register router stubs for api/members, api/actions, api/monitor (depends T009)
- [ ] T011 [P] Implement stub CoreBankingAdapter: define `CoreBankingAdapter` Protocol and `StubCoreBankingAdapter` in `backend/src/services/core_banking.py`; create fixture data in `backend/fixtures/accounts.json` with realistic account records (see research.md §3)
- [ ] T012 [P] Create fixture seed script `backend/scripts/seed_fixtures.py` — inserts Maria Chen (DEEPEN_READY, Day 23), Johnson T. (ACTIVATION_OVERDUE, Day 4), Patel A. (ACTIVATION_OVERDUE, Day 2) with all related records per quickstart.md prerequisites
- [ ] T013 [P] Configure React Router 6 in `frontend/src/App.tsx` — define routes for `/`, `/monitor`, `/queue`; add auth guard that redirects unauthenticated users to login
- [ ] T014 [P] Implement frontend API client base in `frontend/src/services/api.ts` — axios instance with `Authorization: Bearer <token>` header injected from Supabase Auth session; centralized error handling for 401/403
- [ ] T015 [P] Define all TypeScript interfaces in `frontend/src/types/index.ts` — Member, MemberSummary, Account, Interaction, Communication, JourneyEvent, NextBestAction, KPIs, FunnelStage, TrendPoint, QueueEntry (matching backend response shapes in contracts/)
- [ ] T016 [P] Implement AppHeader and Sidebar shell components in `frontend/src/components/layout/` — AppHeader shows logo, branch name, user avatar, live pill; Sidebar shows nav items (Journey Monitor, Member 360, Needs Attention) with active state and nav badge

**Checkpoint**: Auth works, DB tables exist, FastAPI app starts, frontend dev server starts with routing. Ready for user story phases.

---

## Phase 3: User Story 1 — Member 360 Read-Only (Priority: P1) 🎯 MVP

**Goal**: Advisor can select any member and view their full 360 profile across all tabs.

**Independent Test**: S1.1–S1.5 in `quickstart.md` — select Maria Chen, verify all cards, all tabs, and overdue member empty states.

### Tests for User Story 1 ⚠️ TDD GATE — Write and confirm FAIL before T019

- [ ] T017 [P] [US1] Write contract tests for all 7 GET `/api/members/*` endpoints in `backend/tests/contract/test_members_contract.py` — verify response schemas match contracts/members.md, assert 401 without token, 403 with wrong role
- [ ] T018 [US1] Write integration test for Member 360 load flow in `backend/tests/integration/test_member360_flow.py` — seed Maria Chen, call all member endpoints, assert all expected fields present

### Implementation for User Story 1

- [ ] T019 [P] [US1] Implement `Member` and `MemberSummary` Pydantic v2 models in `backend/src/models/member.py` — all fields from data-model.md including `day_count`, `journey_stage`
- [ ] T020 [P] [US1] Implement `Account`, `Interaction`, `Communication`, `JourneyEvent`, `NextBestAction` Pydantic v2 models in `backend/src/models/{account,interaction,communication,journey_event,nba}.py`
- [ ] T021 [US1] Implement `MemberService` in `backend/src/services/member_service.py` — methods: `get_member_list(branch_id)`, `get_member_by_id(id)`, `get_accounts(id)`, `get_interactions(id)`, `get_journey_events(id)`, `get_communications(id)` (depends T019, T020)
- [ ] T022 [US1] Implement `NBAService.get_nba_for_member(member_id)` in `backend/src/services/nba_service.py` — reads `next_best_actions` table, applies surfacing rule `score >= threshold AND day_count >= min_days`, returns offer or `offer_available: false` with reason (depends T020)
- [ ] T023 [US1] Implement all 7 GET `/api/members/*` endpoints in `backend/src/api/members.py` — inject `get_current_advisor`, call MemberService/NBAService, return typed responses per contracts/members.md (depends T021, T022)
- [ ] T024 [P] [US1] Implement `membersApi.ts` in `frontend/src/services/membersApi.ts` — functions for all 7 GET endpoints, typed with interfaces from types/index.ts
- [ ] T025 [P] [US1] Implement `StatusBadge` and `JourneyProgress` shared components in `frontend/src/components/shared/` — StatusBadge renders colored chip for journey stage; JourneyProgress renders segmented progress bar with stage labels
- [ ] T026 [P] [US1] Implement `MemberHeader` component in `frontend/src/components/member/MemberHeader.tsx` — navy banner with member avatar, name, meta, stage chip, day count, channel chip, and JourneyProgress bar
- [ ] T027 [P] [US1] Implement `ContactCard` and `NBACard` components in `frontend/src/components/member/` — ContactCard renders 4 field rows; NBACard renders offer name, score bar, confidence, talking point; NBACard hides entirely when `offer_available: false`
- [ ] T028 [P] [US1] Implement `AccountsCard` in `frontend/src/components/member/AccountsCard.tsx` — renders account grid with type, masked number, balance (or "—"), status badge, and balance freshness timestamp
- [ ] T029 [P] [US1] Implement `InteractionsCard` and `JourneyCard` in `frontend/src/components/member/` — InteractionsCard: channel-colored rows, most recent first; JourneyCard: state banner + overdue warning or success block
- [ ] T030 [P] [US1] Implement Journey History tab content and Communications tab content components in `frontend/src/components/member/` — event log with source-type color coding; comms log with template ID, channel, status, preview; empty states for both
- [ ] T031 [US1] Implement `Member360Page` in `frontend/src/pages/Member360Page.tsx` — tab switcher (Overview / Journey History / Accounts / Communications), TanStack Query hooks for all 7 endpoints as parallel queries, loading and error states per card (depends T026–T030)
- [ ] T032 [US1] Wire `MemberList` sidebar component to `membersApi.getMemberList()` in `frontend/src/components/layout/MemberList.tsx` — renders member rows with initials, name, stage, alert indicator; member selection updates active member state and navigates to Member360Page (depends T031)
- [ ] T033 [P] [US1] Write Vitest unit tests for `NBACard` in `frontend/tests/unit/NBACard.test.tsx` — assert card renders when `offer_available: true`; assert card is absent when `offer_available: false`; assert score bar width matches score percentage
- [ ] T034 [US1] Write Playwright E2E test for scenarios S1.1–S1.5 in `frontend/tests/e2e/member360.spec.ts` — select Maria Chen, assert all cards, switch all tabs, select Johnson T., assert overdue state and empty comms (depends T032)

**Checkpoint**: Member 360 is fully functional and independently testable. US1 acceptance scenarios S1.1–S1.5 all pass.

---

## Phase 4: User Story 2 — Advisor Actions (Priority: P2)

**Goal**: Advisor can log calls, SMS, offer presentations, notes, emails, and escalations from the Member 360 view; every action is persisted to the interaction log.

**Independent Test**: S2.1–S2.3 in `quickstart.md` — click each action, verify toast, verify interaction log updates, verify escalation changes journey stage.

### Tests for User Story 2 ⚠️ TDD GATE — Write and confirm FAIL before T037

- [ ] T035 [US2] Write contract test for `POST /api/members/{id}/actions` in `backend/tests/contract/test_actions_contract.py` — valid action → 201 + interaction_id; invalid action_type → 400; no token → 401; wrong role → 403; escalate → journey_stage_changed: true
- [ ] T036 [US2] Write integration test for action logging and escalation in `backend/tests/integration/test_action_logging_flow.py` — call action → interaction row created; escalate → member.journey_stage = STAFF_ESCALATED; STAFF_ESCALATED journey event appended

### Implementation for User Story 2

- [ ] T037 [US2] Implement `ActionService` in `backend/src/services/action_service.py` — `log_action(member_id, action_type, description, staff_id)`: validates action_type against advisor-permitted list, inserts interaction row, appends STAFF_ACTION_LOGGED journey event, handles escalation stage transition (depends T019, T020)
- [ ] T038 [US2] Implement `POST /api/members/{id}/actions` endpoint in `backend/src/api/actions.py` — inject `get_current_advisor`, delegate to ActionService, return 201 with interaction_id and journey_stage_changed fields per contracts/actions.md (depends T037)
- [ ] T039 [P] [US2] Implement `actionsApi.ts` in `frontend/src/services/actionsApi.ts` — `logAction(memberId, actionType, description)` POST with typed request/response
- [ ] T040 [P] [US2] Implement `Toast` shared component in `frontend/src/components/shared/Toast.tsx` — navy banner with copper left border; shows for 2.8 seconds; exported as `useToast()` hook
- [ ] T041 [US2] Implement `ActionPanel` component in `frontend/src/components/member/ActionPanel.tsx` — 6 advisor action buttons (Call, Send SMS, Present Offer, Log Interaction, Send Email, Escalate); calls actionsApi on click; fires toast on success; only renders advisor-permitted actions (depends T039, T040)
- [ ] T042 [US2] Wire `ActionPanel` into `Member360Page` — on action success, invalidate `['member', id, 'interactions']` query key to trigger interaction log refetch; on escalation success, invalidate `['member', id]` to update journey stage chip (depends T041, T031)
- [ ] T043 [P] [US2] Write Vitest unit test for `ActionPanel` RBAC in `frontend/tests/unit/ActionPanel.test.tsx` — assert exactly 6 buttons render for advisor role; assert no hidden admin/manager buttons present in DOM
- [ ] T044 [US2] Write Playwright E2E test for scenarios S2.1–S2.3 in `frontend/tests/e2e/actions.spec.ts` — call action → toast appears + interaction card shows new entry; escalate → stage chip changes to Staff Escalated (depends T042)

**Checkpoint**: Actions panel functional. Every advisor action is persisted and visible in the interaction log without a page reload. Escalation transitions journey stage.

---

## Phase 5: User Story 3 — Journey Monitor (Priority: P2)

**Goal**: Advisor can see live KPIs, funnel, 7-day trend, and top overdue members across the full branch portfolio, auto-refreshing every 30 seconds.

**Independent Test**: S3.1–S3.4 in `quickstart.md` — navigate to Journey Monitor, verify all 4 KPI tiles with health colors, funnel bars, trend chart with SLA line, and auto-refresh timestamp update.

### Tests for User Story 3 ⚠️ TDD GATE — Write and confirm FAIL before T047

- [ ] T045 [P] [US3] Write contract tests for `GET /api/monitor/kpis`, `/funnel`, `/trend` in `backend/tests/contract/test_monitor_contract.py` — verify response schemas match contracts/monitor.md; verify `health` enum values; verify 401/403 enforcement
- [ ] T046 [US3] Write integration test for monitor aggregation in `backend/tests/integration/test_monitor_flow.py` — seed known fixture data, call all 3 monitor endpoints, assert correct counts and percentages computed from seeded members

### Implementation for User Story 3

- [ ] T047 [P] [US3] Implement `MonitorService` in `backend/src/services/monitor_service.py` — `get_kpis(branch_id)`: compute activation_rate_72h, active_member_count, followup_drop_rate, needs_attention_count with health tier; `get_funnel(branch_id)`: count members per stage with percentages; `get_trend(branch_id)`: last 7 days activation rates (depends T008)
- [ ] T048 [US3] Implement `GET /api/monitor/kpis`, `/funnel`, `/trend` endpoints in `backend/src/api/monitor.py` — inject `get_current_advisor`, delegate to MonitorService, return typed responses per contracts/monitor.md (depends T047)
- [ ] T049 [P] [US3] Implement `monitorApi.ts` in `frontend/src/services/monitorApi.ts` — `getKPIs()`, `getFunnel()`, `getTrend()` functions; each used with TanStack Query `refetchInterval: 30_000`
- [ ] T050 [P] [US3] Implement `KPITile` component in `frontend/src/components/monitor/KPITile.tsx` — renders value, label, target comparison, and applies health color (good=teal, warn=amber, alert=red); hover shadow; clickable variant with `onClick` prop
- [ ] T051 [P] [US3] Implement `FunnelChart` component in `frontend/src/components/monitor/FunnelChart.tsx` — renders one row per stage with stage-colored proportional bar, member count, and stage label
- [ ] T052 [P] [US3] Implement `TrendChart` component in `frontend/src/components/monitor/TrendChart.tsx` — renders 7 vertical bars aligned at bottom, each color-coded by activation rate health; dashed horizontal line at 90% SLA position; day labels below bars
- [ ] T053 [P] [US3] Implement `AttentionQueueMini` component in `frontend/src/components/monitor/AttentionQueueMini.tsx` — renders top 5 overdue members with name, state badge, last channel, and action button linking to queue view
- [ ] T054 [US3] Implement `JourneyMonitorPage` in `frontend/src/pages/JourneyMonitorPage.tsx` — 4 KPI tiles in grid (Needs Attention tile navigates to queue on click), FunnelChart and AttentionQueueMini in 2-col, TrendChart full-width; TanStack Query with `refetchInterval: 30_000`; "last refreshed X seconds ago" indicator in header (depends T050–T053, T049)
- [ ] T055 [P] [US3] Write Vitest unit test for `KPITile` in `frontend/tests/unit/KPITile.test.tsx` — assert teal class when health=good; amber class when health=warn; red class when health=alert; assert click handler fires for clickable variant
- [ ] T056 [US3] Write Playwright E2E test for scenarios S3.1–S3.4 in `frontend/tests/e2e/monitor.spec.ts` — verify all 4 KPI tiles with correct colors, funnel row count, trend bar count, SLA line present, Needs Attention tile navigates to queue (depends T054)

**Checkpoint**: Journey Monitor fully functional with 30-second auto-refresh. KPI health colors correct. S3.1–S3.4 pass.

---

## Phase 6: User Story 4 — Needs Attention Queue (Priority: P3)

**Goal**: Advisor sees all overdue members sorted by days overdue, with per-member action buttons that log actions.

**Independent Test**: S4.1–S4.2 in `quickstart.md` — navigate to Needs Attention Queue, verify sort order, verify action button logs interaction.

### Tests for User Story 4 ⚠️ TDD GATE — Write and confirm FAIL before T059

- [ ] T057 [US4] Write contract test for `GET /api/queue` in `backend/tests/contract/test_monitor_contract.py` — verify response schema matches contracts/monitor.md; verify array sorted by `days_overdue` desc; verify escalated member has `recommended_action: "review"` and `days_overdue: null`
- [ ] T058 [US4] Write integration test for queue sort and recommended_action logic in `backend/tests/integration/test_queue_flow.py` — seed Johnson T. (4d overdue) and Patel A. (2d overdue), assert Johnson appears first; seed Kim S. (STAFF_ESCALATED), assert recommended_action = review

### Implementation for User Story 4

- [ ] T059 [US4] Implement `QueueService.get_needs_attention_queue(branch_id)` in `backend/src/services/queue_service.py` — query members in ACTIVATION_OVERDUE + STAFF_ESCALATED stages; compute days_overdue; apply recommended_action logic per contracts/monitor.md table; sort by days_overdue desc (depends T008)
- [ ] T060 [US4] Implement `GET /api/queue` endpoint in `backend/src/api/monitor.py` — inject `get_current_advisor`, delegate to QueueService, return response per contracts/monitor.md (depends T059)
- [ ] T061 [US4] Implement `NeedsAttentionPage` in `frontend/src/pages/NeedsAttentionPage.tsx` — TanStack Query fetches queue with `refetchInterval: 30_000`; renders full sorted list with member avatar, name, overdue badge, channel, recommended action button; action button calls actionsApi and shows toast on success (depends T039, T040)
- [ ] T062 [US4] Write Playwright E2E test for scenarios S4.1–S4.2 in `frontend/tests/e2e/queue.spec.ts` — verify queue renders, Johnson T. appears before Patel A., click "Call" on Johnson row, assert toast and verify interaction logged via API (depends T061)

**Checkpoint**: All four user stories independently functional and testable.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Improvements and hardening that span multiple user stories.

- [ ] T063 [P] Implement empty-state components for zero interactions, zero communications, and empty queue in `frontend/src/components/shared/EmptyState.tsx` — reusable with customizable icon and message text
- [ ] T064 [P] Write backend unit tests for `MemberService`, `ActionService`, `MonitorService`, `QueueService`, `NBAService` in `backend/tests/unit/` — test business logic (NBA surfacing rule, recommended_action mapping, health tier thresholds) with mocked Supabase client
- [ ] T065 [P] Configure Playwright auth fixture in `frontend/tests/e2e/fixtures.ts` — logs in as `advisor@test.foxcu.com` before each test suite; stores session in `playwright/.auth/advisor.json` to avoid re-login on every test
- [ ] T066 [P] Write Playwright auth test in `frontend/tests/e2e/auth.spec.ts` — verify unauthenticated request redirects to login; verify login succeeds; verify a non-advisor session cannot access dashboard (S_auth scenario from quickstart.md)
- [ ] T067 [P] Implement Supabase Edge Function for ACTIVATION_OVERDUE detection in `supabase/functions/check-activation-overdue/index.ts` — runs hourly, queries members in ACTIVATION_PENDING with `member_since < now() - 48h` and no `first_login_at`, updates their `journey_stage` to ACTIVATION_OVERDUE, appends TIMER_48H_ELAPSED journey event
- [ ] T068 Run quickstart.md validation scenarios end-to-end (S1–S4 + cross-cutting); document any failures as follow-up tickets

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — start immediately
- **Foundational (Phase 2)**: Depends on Phase 1 complete — BLOCKS all user stories
- **US1 (Phase 3)**: Depends on Phase 2 complete — no dependency on US2/US3/US4
- **US2 (Phase 4)**: Depends on Phase 2 + US1 (shares Member360Page, ActionPanel is added to it)
- **US3 (Phase 5)**: Depends on Phase 2 only — fully independent of US1 and US2
- **US4 (Phase 6)**: Depends on Phase 2 + US2 (reuses actionsApi.ts and Toast from US2)
- **Polish (Phase 7)**: Depends on all user story phases complete

### User Story Dependencies

- **US1 (P1)**: Starts after Foundational — no story dependencies
- **US2 (P2)**: Starts after Foundational — requires US1 complete (ActionPanel integrated into Member360Page)
- **US3 (P2)**: Starts after Foundational — fully independent of US1 and US2 (separate page and API routes)
- **US4 (P3)**: Starts after Foundational + US2 — reuses actionsApi.ts and Toast component from US2

### Within Each User Story

1. Tests MUST be written and confirmed to FAIL (Constitution §I)
2. Backend models → services → endpoints
3. Frontend types → services → components → page
4. Tests verified to PASS
5. Checkpoint validated before next story begins

### Parallel Opportunities

- All Setup tasks [P] can run in parallel (T002, T003, T004)
- All Foundational tasks [P] can run in parallel after T005 (T006–T016)
- US3 Journey Monitor can run in parallel with US1 or US2 (separate page/endpoints)
- All component tasks within a user story marked [P] can run in parallel
- Frontend and backend implementation for a story can run in parallel once models are agreed

---

## Parallel Example: User Story 1 Backend + Frontend in Parallel

Once T017–T018 (tests) are written and confirmed failing:

```
Developer A (Backend):
  T019 → T020 → T021 → T022 → T023

Developer B (Frontend, can start after T015):
  T024 [P] + T025 [P] + T026 [P] + T027 [P] + T028 [P] + T029 [P] + T030 [P]
  → T031 → T032 → T033 [P] → T034
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup (T001–T004)
2. Complete Phase 2: Foundational (T005–T016) — **CRITICAL, blocks everything**
3. Write US1 tests (T017–T018) — confirm they FAIL
4. Complete Phase 3: US1 implementation (T019–T032)
5. Complete US1 tests (T033–T034) — confirm they PASS
6. **STOP and VALIDATE**: Run quickstart.md S1.1–S1.5
7. Demo: Advisor can view any member's full 360 profile

### Incremental Delivery

1. Foundation + US1 → Member 360 read-only → Demo (MVP)
2. US2 → Actions panel live → Demo
3. US3 → Journey Monitor live → Demo
4. US4 → Needs Attention Queue live → Demo
5. Polish → Production hardening

### Parallel Team Strategy (2–3 developers)

After Foundational phase completes:
- Developer A: US1 (Member 360)
- Developer B: US3 (Journey Monitor) — fully independent of US1
- Developer A/B complete → Developer A: US2 (Actions on top of US1)
- Developer B: US4 (Queue, needs US2's actionsApi)

---

## Notes

- `[P]` tasks operate on different files with no blocking dependencies — safe to parallelize
- `[USN]` label maps task to its user story for independent tracking
- TDD gate: Tests in each story phase MUST fail before implementation begins (Constitution §I)
- Every story phase ends with a named checkpoint — validate before moving on
- Commit after each task or logical group; prefer one commit per checkpoint
- Avoid: same-file edits in parallel, cross-story state sharing, implementing beyond the spec
