# Research: MRM Staff Dashboard

**Phase**: 0 — Pre-Design Research
**Date**: 2026-06-23
**Resolves unknowns from**: plan.md Technical Context

---

## 1. Supabase Auth + FastAPI JWT Validation

**Decision**: Validate Supabase-issued JWTs in FastAPI using `python-jose`. Extract the user's
role from custom JWT claims set by Supabase Auth.

**Rationale**: Supabase Auth issues standard RS256 or HS256 JWTs. FastAPI's dependency
injection system makes it straightforward to add an `get_current_advisor` dependency that
validates the token and asserts the `role` claim equals `"advisor"`. This keeps authorization
logic in Python, visible, and unit-testable — rather than relying solely on database-layer RLS.

**Implementation pattern**:
- Frontend passes `Authorization: Bearer <supabase_access_token>` on every API request.
- FastAPI `auth.py` middleware extracts and validates the JWT using the Supabase JWT secret
  (set as `SUPABASE_JWT_SECRET` environment variable).
- A `get_current_advisor` FastAPI dependency is injected into every protected route; it
  raises HTTP 401 if the token is missing/invalid and HTTP 403 if the role is not `advisor`.

**Alternatives considered**:
- Using Supabase PostgREST directly from the frontend: Rejected — authorization logic would
  be distributed between RLS policies and frontend code, making it hard to test and audit.
- Custom auth system: Rejected — Supabase Auth satisfies the requirement with zero custom
  auth infrastructure.

---

## 2. Row-Level Security (RLS) Policy

**Decision**: Enable Supabase RLS on all member-data tables as a defense-in-depth layer,
but do NOT rely on it as the primary authorization mechanism. The FastAPI `get_current_advisor`
dependency is the primary gate.

**Rationale**: RLS prevents direct database access bypassing the API from accidentally
exposing data. However, complex business authorization (e.g., which branch's members an
advisor can see) is clearer and more testable when expressed in Python service code.

**RLS rules for v1**:
- All reads on `members`, `accounts`, `interactions`, `communications`, `journey_events`,
  `next_best_actions` require an authenticated Supabase session.
- Write operations (inserting interactions) are restricted to the service role key used
  by the backend; the frontend never writes directly to Supabase.

**Alternatives considered**:
- RLS-only approach (PostgREST from frontend): Rejected — see §1 above.
- No RLS (API-only): Rejected — defense-in-depth principle from Constitution §IV.

---

## 3. Core Banking Integration

**Decision**: Implement `core_banking.py` as a thin adapter with a configurable backend.
For v1, the "backend" is a JSON fixture (seeded realistic data). The adapter interface is
defined so that a real HTTP integration can replace the fixture with no changes to calling
code.

**Adapter interface**:
```python
class CoreBankingAdapter(Protocol):
    async def get_accounts(self, member_id: str) -> list[Account]: ...
```

**v1 implementation**: `StubCoreBankingAdapter` reads from `backend/fixtures/accounts.json`.
Returns accounts with a `balance_as_of` timestamp field set to fixture generation time.

**Rationale**: Core banking integration is out of scope for v1 per spec Assumptions. The
stub enables full E2E testing of the dashboard UI without a real core banking dependency.
Defining the Protocol now means the real adapter can be swapped in without rearchitecting.

**Alternatives considered**:
- Hard-coding fixture data in service layer: Rejected — makes future real integration
  require touching service code rather than just swapping an adapter.
- Building a mock HTTP server: Rejected — over-engineered for v1; JSON fixture is sufficient.

---

## 4. NBA Score Consumption

**Decision**: NBA propensity scores are pre-computed by the external scoring engine and
written into the `next_best_actions` Supabase table via a Supabase Edge Function or a
scheduled job. The MRM API reads from this table — it never calls the scoring engine
synchronously.

**Rationale**: Synchronous calls to an external scoring engine would make Member 360 load
time dependent on the engine's latency. Reading pre-computed scores from the database keeps
the MRM API's performance within our <3-second target and eliminates the external dependency
from the critical path.

**Score delivery model**:
- The external NBA engine writes a single row per member to `next_best_actions` containing:
  `member_id`, `product_name`, `score`, `confidence`, `talking_point`, `threshold`,
  `min_days`, `computed_at`.
- MRM reads this row; if `score >= threshold AND member.day_count >= min_days`, the offer
  is surfaced. Otherwise, no NBA is shown.

**Alternatives considered**:
- Real-time scoring API call per page load: Rejected — latency risk, external dependency
  on critical path, complex error handling.
- Storing only the score and computing product/talking point in MRM: Rejected — the scoring
  engine owns the offer selection and personalization logic; MRM is a display consumer only.

---

## 5. "Live" Data Refresh Strategy

**Decision**: The Journey Monitor KPIs and queue refresh via client-side polling every
30 seconds. There is no WebSocket or Server-Sent Events connection in v1.

**Rationale**: The "Live" label in the prototype is aspirational. Staff dashboards for
credit union operations do not require sub-second latency — a 30-second polling cadence
is operationally sufficient and avoids the operational complexity of persistent connections.
React Query's `refetchInterval` option implements this with no additional infrastructure.

**User experience**: A subtle "last refreshed X seconds ago" indicator in the Journey Monitor
header satisfies the spec's freshness transparency requirement without WebSockets.

**Alternatives considered**:
- WebSockets: Rejected — significant infrastructure complexity (connection management,
  reconnection logic, Vercel serverless incompatibility) for no material operational benefit.
- Server-Sent Events (SSE): Rejected — same infrastructure concerns as WebSockets; polling
  is simpler and testable.
- No auto-refresh (manual reload only): Rejected — degrades the "Live" experience the spec
  prototype implies and risks advisors working from stale data.

---

## 6. Frontend Data Fetching Architecture

**Decision**: Use TanStack Query (React Query) v5 for all API calls from the frontend.
No Redux or other global state manager for remote data.

**Rationale**: TanStack Query handles caching, background refetch, loading/error states,
and the 30-second polling interval out of the box. Member 360 data (contact, accounts,
interactions, NBA) is fetched as separate parallel queries so each card loads independently
— no full-page spinner waiting for the slowest data source.

**Query key structure**:
- `['members']` — sidebar member list
- `['member', id]` — member header / summary
- `['member', id, 'accounts']` — accounts card
- `['member', id, 'interactions']` — interactions card
- `['member', id, 'journey-events']` — journey history tab
- `['member', id, 'communications']` — communications tab
- `['member', id, 'nba']` — NBA card
- `['monitor', 'kpis']` — KPI tiles (refetchInterval: 30s)
- `['monitor', 'funnel']` — funnel (refetchInterval: 30s)
- `['monitor', 'trend']` — trend chart (refetchInterval: 30s)
- `['queue']` — needs attention queue (refetchInterval: 30s)

**Alternatives considered**:
- Redux Toolkit Query: Rejected — heavier setup, no material advantage for this use case.
- SWR: Rejected — TanStack Query has stronger TypeScript support and more flexible cache
  invalidation which is needed when an action (POST) must invalidate the interaction cache.

---

## 7. Action Logging and Cache Invalidation

**Decision**: When an advisor triggers an action (call, SMS, present offer, etc.), the
frontend calls `POST /api/members/{id}/actions`. On success, the frontend invalidates the
`['member', id, 'interactions']` query key, triggering a background refetch of the
interaction log to show the new entry.

**Optimistic update**: Show a toast confirmation immediately on POST success, without
waiting for the interaction log refetch to complete. This achieves the <15-second UX target
(SC-002) even on slower connections.

**Alternatives considered**:
- Optimistic UI update (pre-insert the interaction row client-side): Rejected — risk of
  showing a record that failed to persist; unnecessary complexity for this use case.
- Polling for interaction updates: Rejected — query key invalidation on action is more
  precise and avoids unnecessary polling traffic for data that only changes on user actions.
