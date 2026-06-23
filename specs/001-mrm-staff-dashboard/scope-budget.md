# Scope Budget: MRM Staff Dashboard

**Generated**: 2026-06-23
**Team**: 2 senior developers
**Sprint capacity**: 40h per developer × 2 = 80 team-hours per sprint
**Format**: Sprint plan

---

> **Assumption**: "40 hours per sprint" = 40 hours per developer per sprint → **80 team-hours per sprint**. Adjust the sprint count below if you mean 40 total team-hours (that doubles the sprint count to ~5).

---

## Total Budget Summary

| Component | Dev-Hours |
|-----------|-----------|
| Feature implementation (all phases) | 144h |
| Overhead (review, ceremonies, docs) | 20h |
| Risk buffer (25% on feature work) | 36h |
| **Total Budget** | **200h** |

Available (3 sprints × 80 team-hours): **240h**
Utilization: **83%** — fits in 3 sprints with ~40h absorbed by risk

---

## Phase Budget

| Phase | Tasks | Dev-Hours | % of Total | Priority |
|-------|-------|-----------|------------|----------|
| Phase 1: Setup | T001–T004 | 6h | 3% | P1 — repo scaffold, blocking |
| Phase 2: Foundational | T005–T016 | 26h | 13% | P1 — auth + schema, blocks all user stories |
| Phase 3: US1 — Member 360 | T017–T034 | 38h | 19% | P1 — MVP, largest phase |
| Phase 4: US2 — Advisor Actions | T035–T044 | 20h | 10% | P2 — depends on US1 |
| Phase 5: US3 — Journey Monitor | T045–T056 | 26h | 13% | P2 — independent of US1/US2 |
| Phase 6: US4 — Needs Attention Queue | T057–T062 | 12h | 6% | P3 — depends on US2 |
| Phase 7: Polish & Cross-Cutting | T063–T068 | 16h | 8% | P3 — depends on all stories |
| Code Review (4 major checkpoints) | — | 8h | 4% | overhead |
| Sprint Ceremonies (3 sprints) | — | 12h | 6% | overhead |
| Risk Buffer (25%) | — | 36h | 18% | risk |
| **Total** | **68** | **200h** | **100%** | |

---

## Requirement Budget

| Requirement | Dev-Hours | Phase | Blocks |
|-------------|-----------|-------|--------|
| FR-001: Member 360 profile fields | 4h | Phase 3 | FR-002, FR-004 |
| FR-002: NBA offer display | 5h | Phase 3 | FR-003 |
| FR-003: NBA surfacing rule (score + days) | 4h | Phase 3 | none |
| FR-004: 6 advisor action buttons | 5h | Phase 4 | FR-005 |
| FR-005: Auto-record every action | 4h | Phase 4 | none |
| FR-006: Accounts from core banking proxy | 7h | Phase 3 | none |
| FR-007: Journey event log (4 source types) | 5h | Phase 3 | none |
| FR-008: Communication log + delivery status | 4h | Phase 3 | none |
| FR-009: Journey Monitor KPI tiles (×4) | 6h | Phase 5 | none |
| FR-010: Journey funnel chart (6 stages) | 6h | Phase 5 | FR-009 |
| FR-011: 7-day trend chart + SLA reference line | 8h | Phase 5 | FR-009 |
| FR-012: Auto-flag overdue at 48h (Edge Fn) | 7h | Phase 7 | none |
| FR-013: Needs Attention Queue sorted by overdue | 5h | Phase 6 | FR-004 |
| FR-014: RBAC — advisor-only at API + UI layer | 6h | Phase 2 | none |
| FR-015: Recently viewed sidebar + alert badges | 4h | Phase 3 | FR-001 |
| **Total** | **80h** | | |

---

## Overhead Budget

| Category | Hours | Justification |
|----------|-------|---------------|
| Sprint planning (3 sprints × 1.5h/dev) | 9h | 2-week sprint cadence assumed |
| Sprint retros + demos (3 × 1h/dev) | 6h | Checkpoint demos after each sprint |
| Code review (4 major PR checkpoints × 1h/dev) | 8h | Post-checkpoint reviews at each phase gate |
| API documentation | 4h | contracts/ docs already written; quickstart.md finalization |
| Risk buffer (25% of 144h feature work) | 36h | Accounts for core banking stub surprises, TrendChart complexity, auth wiring debugging |
| **Total Overhead** | **63h** | **32% of 200h total** |

---

## Sprint Fit Analysis

| Metric | Value |
|--------|-------|
| Team size | 2 senior developers |
| Sprint capacity | 40h × 2 devs = **80 team-hours/sprint** |
| Total budget required | **200 team-hours** |
| Number of sprints needed | **2.5 → plan 3 sprints** |
| Total available (3 sprints) | 240 team-hours |
| Remaining capacity | +40h (~half a sprint) |
| Status | 🟢 **Fits in 3 sprints with risk absorption headroom** |

---

## Sprint Plan

### Sprint 1 — Foundation + MVP Start (80h available)

**Goal**: Schema in DB, auth working, FastAPI up, frontend routing live, US1 backend complete.

| Work Item | Dev A | Dev B | Team-Hours |
|-----------|-------|-------|------------|
| Phase 1: Setup (T001–T004) | T001, T002 | T003, T004 | 6h |
| Phase 2: Schema + RLS (T005–T006) | T005 → T006 | — | 8h |
| Phase 2: Auth + backend config (T007–T010) | T007→T008→T009→T010 | — | 10h |
| Phase 2: Frontend shell (T013–T016) | — | T013, T014, T015, T016 | 8h |
| Phase 2: Stubs + seed (T011–T012) | — | T011, T012 | 4h |
| Phase 3 US1: Contract + integration tests (T017–T018) | T017 | T018 | 6h |
| Phase 3 US1: Backend models (T019–T020) | T019, T020 | — | 4h |
| Sprint ceremonies + review | — | — | 6h |
| **Sprint 1 Total** | | | **52h** |

**Sprint 1 buffer**: 28h available → absorbs auth debugging, Supabase local setup surprises.
**Checkpoint**: Auth works, DB tables live, FastAPI starts, frontend dev server routes correctly.

---

### Sprint 2 — US1 Complete + US2 + US3 Backend (80h available)

**Goal**: Full Member 360 read-only live; actions panel live; Journey Monitor backend done.

| Work Item | Dev A | Dev B | Team-Hours |
|-----------|-------|-------|------------|
| Phase 3 US1: Backend services + endpoints (T021–T023) | T021→T022→T023 | — | 8h |
| Phase 3 US1: Frontend components (T024–T030) | — | T024, T025, T026, T027, T028, T029, T030 | 14h |
| Phase 3 US1: Member360Page + MemberList (T031–T032) | — | T031→T032 | 6h |
| Phase 3 US1: Unit test + E2E (T033–T034) | T033 | T034 | 4h |
| Phase 4 US2: Contract + integration tests (T035–T036) | T035 | T036 | 4h |
| Phase 4 US2: ActionService + endpoint (T037–T038) | T037→T038 | — | 6h |
| Phase 4 US2: Frontend actions (T039–T042) | — | T039, T040, T041→T042 | 8h |
| Phase 4 US2: Tests (T043–T044) | T043 | T044 | 4h |
| Phase 5 US3: Contract + integration tests (T045–T046) | T045 | T046 | 4h |
| Phase 5 US3: MonitorService + endpoints (T047–T048) | T047→T048 | — | 6h |
| Sprint ceremonies + review | — | — | 8h |
| **Sprint 2 Total** | | | **72h** |

**Sprint 2 buffer**: 8h available → for TDD gate reviews (US1 scenarios S1.1–S1.5 must pass before US2 begins; block ~4h for this validation).
**Checkpoint**: US1 + US2 independently testable. US3 backend done.

---

### Sprint 3 — US3 Frontend + US4 + Polish (80h available)

**Goal**: All four user stories live and independently testable. Edge Function deployed.

| Work Item | Dev A | Dev B | Team-Hours |
|-----------|-------|-------|------------|
| Phase 5 US3: Frontend components (T049–T053) | — | T049, T050, T051, T052, T053 | 10h |
| Phase 5 US3: JourneyMonitorPage + E2E (T054–T056) | — | T054, T055→T056 | 8h |
| Phase 6 US4: Contract + integration tests (T057–T058) | T057 | T058 | 4h |
| Phase 6 US4: QueueService + endpoint (T059–T060) | T059→T060 | — | 6h |
| Phase 6 US4: NeedsAttentionPage + E2E (T061–T062) | — | T061→T062 | 6h |
| Phase 7: EmptyState + unit tests (T063–T064) | T064 | T063 | 6h |
| Phase 7: Playwright auth fixture + auth E2E (T065–T066) | — | T065, T066 | 4h |
| Phase 7: Supabase Edge Function (T067) | T067 | — | 6h |
| Phase 7: End-to-end validation (T068) | T068 | T068 | 4h |
| Sprint ceremonies + review | — | — | 8h |
| **Sprint 3 Total** | | | **62h** |

**Sprint 3 buffer**: 18h remaining → risk buffer for FR-011 (TrendChart complexity), FR-012 (Edge Function cron testing), and any regression fixes from cross-story integration.

---

## Budget Visualization

```
Phase 1 Setup        ██░░░░░░░░░░░░░░░░░░░░░░░░░░░░   6h  ( 3%)
Phase 2 Foundational ████████████░░░░░░░░░░░░░░░░░░  26h  (13%)
Phase 3 US1 (MVP)    ██████████████████░░░░░░░░░░░░  38h  (19%)
Phase 4 US2 Actions  ██████████░░░░░░░░░░░░░░░░░░░░  20h  (10%)
Phase 5 US3 Monitor  ████████████░░░░░░░░░░░░░░░░░░  26h  (13%)
Phase 6 US4 Queue    ██████░░░░░░░░░░░░░░░░░░░░░░░░  12h  ( 6%)
Phase 7 Polish       ████████░░░░░░░░░░░░░░░░░░░░░░  16h  ( 8%)
Code Review          ████░░░░░░░░░░░░░░░░░░░░░░░░░░   8h  ( 4%)
Sprint Ceremonies    ██████░░░░░░░░░░░░░░░░░░░░░░░░  12h  ( 6%)
Risk Buffer          ██████████████████░░░░░░░░░░░░  36h  (18%)
─────────────────────────────────────────────────── ─────  ─────
Total Budget         ████████████████████████████░░ 200h (100%)
Available (3×80h)    ██████████████████████████████ 240h

Headroom: ████░░░░░░░░░░░░░░░░░░░░░░░░░░  40h  (17% slack)
```

---

## Scope Trade-Offs (if budget needs to shrink)

| Option | What to Cut | Hours Saved | Risk |
|--------|-------------|-------------|------|
| Defer FR-012 (Edge Function auto-flagging) | T067 + T068 partial | –10h | Medium — queue still works; overdue detection requires manual trigger or cron via Supabase Dashboard instead |
| Defer FR-011 (TrendChart) | T052, part of T054 | –8h | Low — KPI tiles + funnel still tell the monitoring story; chart is additive |
| Defer Phase 7 unit tests | T064 | –6h | Low — E2E tests remain; unit tests fill gaps |
| Defer US4 entirely (Needs Attention Queue) | Phase 6 (T057–T062) | –12h | Low — Monitor still shows the queue mini-view; full queue page deferred |
| **Aggressive cut: defer US3 + US4** | Phase 5 + Phase 6 | –38h | Medium — ships MVP (Member 360 + Actions) in ~2 sprints |

**Recommended MVP scope** (2 sprints, ~160h): Phase 1 + Phase 2 + Phase 3 (US1) + Phase 4 (US2) — delivers the core advisor workflow. Journey Monitor and Queue become Sprint 3 backlog items.
