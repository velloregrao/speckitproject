# Scope Estimate: MRM Staff Dashboard

**Generated**: 2026-06-23
**Team**: 2 senior developers
**Mode**: Realistic
**Unit**: Hours

---

## Complexity Analysis

| Factor | Count | Weight | Score |
|--------|-------|--------|-------|
| Requirements (FR-001–FR-015) | 15 | ×2 | 30 |
| User Scenarios (US1–US4 acceptance) | 20 | ×3 | 60 |
| External Integrations | 5 | ×5 | 25 |
| Technical Decisions | 7 | ×2 | 14 |
| Task Items (T001–T068) | 68 | ×1 | 68 |
| Implementation Phases | 7 | ×3 | 21 |
| **Total Complexity** | | | **218** |

| Range | Level |
|-------|-------|
| 0–30 | 🟢 Simple |
| 31–60 | 🟡 Moderate |
| 61–100 | 🟠 Complex |
| 100+ | 🔴 Very Complex |

**This spec: 🔴 Very Complex (218)**

The five external integrations (Supabase Auth, core banking proxy, NBA scoring engine, member communications platform, digital banking event feed) and the 68-task TDD-mandated plan push this well into Very Complex territory.

---

## Phase Estimates (2 Senior Developers, Parallel Where Available)

These are **team developer-hours** (sum across both developers), not elapsed hours.

| Phase | Tasks | Dev-Hours | Notes |
|-------|-------|-----------|-------|
| Phase 1: Setup | T001–T004 | 5–8h | Repo scaffold, Python init, Vite init, Supabase init — mostly parallel |
| Phase 2: Foundational | T005–T016 | 20–30h | Schema + RLS migrations, JWT auth middleware, DB client, seed scripts, layout shell — blocks everything |
| Phase 3: US1 — Member 360 | T017–T034 | 28–42h | 7 API endpoints, 7 Pydantic models, 7 frontend components, 3 tabs, TDD cycle — largest phase |
| Phase 4: US2 — Advisor Actions | T035–T044 | 16–24h | ActionService, POST endpoint, ActionPanel, Toast, RBAC test, E2E |
| Phase 5: US3 — Journey Monitor | T045–T056 | 20–30h | MonitorService, KPITile ×4, FunnelChart, TrendChart (non-trivial), auto-refresh |
| Phase 6: US4 — Needs Attention Queue | T057–T062 | 10–14h | QueueService, GET endpoint, NeedsAttentionPage, E2E |
| Phase 7: Polish | T063–T068 | 12–18h | Unit tests for all services, Playwright auth fixture, Edge Function, end-to-end validation |
| **Total** | **68** | **111–166h** | |

---

## Requirement Estimates

| Requirement | Complexity | Hours | Risk |
|-------------|-----------|-------|------|
| FR-001: Member 360 profile fields | Medium | 3–5h | Low |
| FR-002: NBA offer display | Medium | 4–6h | Low |
| FR-003: NBA surfacing rule (score + days logic) | High | 3–5h | Medium — edge case-sensitive business rule |
| FR-004: 6 advisor action buttons | Medium | 4–6h | Low |
| FR-005: Auto-record every action | Medium | 3–4h | Low |
| FR-006: Accounts from core banking proxy | High | 5–8h | High — external stub, balance freshness timestamp |
| FR-007: Journey event log (4 source types) | Medium | 4–6h | Low |
| FR-008: Communication log with delivery status | Medium | 3–5h | Low |
| FR-009: Journey Monitor KPI tiles | Medium | 5–8h | Medium — health tier logic |
| FR-010: Journey funnel chart (6 stages) | High | 5–8h | Medium — proportional bar rendering |
| FR-011: 7-day activation trend chart + SLA line | High | 6–9h | High — most complex UI element |
| FR-012: Auto-flag overdue at 48h | High | 5–8h | High — Supabase Edge Function + event sourcing |
| FR-013: Needs Attention Queue sorted by overdue | Medium | 4–6h | Low |
| FR-014: RBAC — advisor-only actions | High | 5–8h | Medium — enforced at API + UI layer |
| FR-015: Recently viewed sidebar with alert badges | Medium | 3–5h | Low |

---

## Risk Buffer Calculation

| Risk Factor | Buffer | Rationale |
|-------------|--------|-----------|
| 5 external integrations (core banking, NBA engine, comms platform, event feed, Supabase) | +15% | Stub contracts may not match real payloads; integration debugging time |
| TDD mandate (test-first on all 7 phases) | +12% | Writing failing tests before implementation is ~25–35% overhead on implementation time, partially offset by senior dev efficiency |
| Supabase Edge Function scheduled job | +5% | Serverless cold-start behavior, hourly cron testing is non-trivial |
| Two-project full-stack setup (first-time repo wiring) | +8% | CORS, auth token flow across projects, shared type contracts |
| **Total Buffer** | **+30%** | Compounded and capped — senior devs offset some risk vs. mid-level |

| Estimate | Dev-Hours |
|----------|-----------|
| Base estimate | 111–166h |
| With risk buffer (+30%) | 144–216h |
| **Recommended midpoint** | **~180h** |

---

## Three-Point Estimate

Assumes **2 senior developers** who know the tech stack (React, FastAPI, Supabase) but are new to this codebase.

| Scenario | Dev-Hours | Elapsed Hours (2 devs, ~70% parallel efficiency) | Elapsed Days (8h/day) | Elapsed Weeks |
|----------|-----------|--------------------------------------------------|----------------------|----------------|
| 🟢 Optimistic | 111h | ~80h | ~10 days | ~2 weeks |
| 🟡 Realistic | 180h | ~128h | ~16 days | ~3.5 weeks |
| 🔴 Pessimistic | 216h | ~155h | ~19 days | ~4 weeks |

**Elapsed vs. dev-hours**: With the parallel strategy from `tasks.md` (US1 backend + US3 frontend can run simultaneously, all `[P]` tasks split), wall-clock time is roughly half the total dev-hours. At 70% parallel efficiency (coordination overhead, shared checkpoints, TDD gate reviews between phases), elapsed time is ~55–60% of raw dev-hours.

---

## Key Scheduling Notes

- **Phase 2 (Foundational) is the critical bottleneck** — it blocks all user story work and has no parallelism shortcuts. Budget 2.5–4 elapsed days here before any feature work lands.
- **TDD gates add non-negotiable sequencing**: within each user story phase, tests must be written and confirmed failing before implementation begins. This is ~1 elapsed day per story phase.
- **Recommended split for 2 developers after Phase 2**: Dev A on US1 (Member 360), Dev B on US3 (Journey Monitor) — these are fully independent per the dependency graph. Then Dev A picks up US2 (Actions on top of US1), Dev B picks up US4 (reuses US2's actionsApi).
- **FR-011 (TrendChart) and FR-006 (core banking proxy)** are the two highest-risk individual items — if either runs long, they will delay their phase checkpoint.
