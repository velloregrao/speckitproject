# Fox MRM Staff Dashboard — Cost Tracker

**Baseline date**: 2026-06-23
**Team**: 2 senior developers
**Blended rate**: $125/hr

---

## Baseline Snapshot

| Metric | Value |
|--------|-------|
| Total budget | 200h |
| Total tasks | 68 |
| Sprints planned | 3 |
| Blended rate | $125/hr |
| Complexity score | 218 (Very Complex) |
| Risk buffer | 30% → 36h |

---

## Three-Point Estimate

| Scenario | Dev-Hours | Cost at $125/hr |
|----------|-----------|-----------------|
| Optimistic | 111h | $13,875 |
| Realistic | 180h | $22,500 |
| Pessimistic | 216h | $27,000 |
| **Baseline budget** | **200h** | **$25,000** |

---

## Phase Budget

| Phase | Tasks | Baseline Hours | Actual Hours | Variance |
|-------|-------|---------------|--------------|----------|
| Phase 1: Setup | T001–T004 | 6h | | |
| Phase 2: Foundational | T005–T016 | 26h | | |
| Phase 3: US1 — Member 360 | T017–T034 | 38h | | |
| Phase 4: US2 — Advisor Actions | T035–T044 | 20h | | |
| Phase 5: US3 — Journey Monitor | T045–T056 | 26h | | |
| Phase 6: US4 — Needs Attention Queue | T057–T062 | 12h | | |
| Phase 7: Polish & Cross-Cutting | T063–T068 | 16h | | |
| Code Review (4 checkpoints) | — | 8h | | |
| Sprint Ceremonies (3 sprints) | — | 12h | | |
| Risk Buffer | — | 36h | | |
| **Total** | **68** | **200h** | | |

---

## Sprint Tracking

| Sprint | Capacity | Planned Hours | Actual Hours | Tasks Completed | Buffer Used |
|--------|----------|---------------|--------------|-----------------|-------------|
| Sprint 1 | 80h | 52h | | | |
| Sprint 2 | 80h | 72h | | | |
| Sprint 3 | 80h | 62h | | | |
| **Total** | **240h** | **186h** | | | |

---

## Scope Change Log

| Date | Change Description | Tasks Added/Removed | Hour Impact | Approved By |
|------|--------------------|---------------------|-------------|-------------|
| | | | | |

---

## Risk Register

| Risk Factor | Buffer | Rationale |
|-------------|--------|-----------|
| 5 external integrations (core banking, NBA engine, comms platform, event feed, Supabase) | +15% | Stub contracts may not match real payloads; integration debugging time |
| TDD mandate (test-first on all 7 phases) | +12% | Failing tests before implementation adds ~25–35% overhead on implementation time |
| Two-project full-stack setup (first-time repo wiring) | +8% | CORS, auth token flow across projects, shared type contracts |
| Edge Function scheduled cron job | +5% | Serverless cold-start behavior, hourly cron testing is non-trivial |
| **Total compounded buffer** | **+30% → 36h** | Capped — senior devs offset some risk vs. mid-level |

---

## Running Totals

*(Update at the end of each sprint)*

| Metric | Value |
|--------|-------|
| Budget consumed | — |
| Budget remaining | — |
| Tasks done | — |
| Tasks remaining | — |
| Projected final cost | — |
| Variance from baseline | — |

---

## Update Instructions

At the end of each sprint:

1. Run `/speckit-scope-compare` to detect scope changes relative to the original spec and quantify any additions or removals.
2. Run `/speckit-scope-creep` to check whether the current spec has drifted from its baseline in git history.
3. Log any scope changes in the **Scope Change Log** table above with the date, description, task delta, and hour impact.
4. Fill in **Actual Hours** for completed phases and the sprint row for the sprint just finished.
5. Update **Running Totals** with the latest actuals.
