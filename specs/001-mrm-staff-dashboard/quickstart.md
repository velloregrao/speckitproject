# Quickstart: MRM Staff Dashboard Validation Guide

**Purpose**: Verify the feature works end-to-end after implementation. Run these scenarios
in order after each user story phase completes.

**Prerequisites**:
- Backend running locally (`uvicorn src.main:app --reload`, port 8000)
- Frontend running locally (`npm run dev`, port 5173)
- Supabase local dev stack running (`supabase start`)
- Test fixtures seeded: `cd backend && python -m scripts.seed_fixtures`
- Test advisor account created: email `advisor@test.foxcu.com`, password `TestAdvisor1!`

**Fixture data includes**:
- 3 members: Maria Chen (DEEPEN_READY, Day 23), Johnson T. (ACTIVATION_OVERDUE, Day 4), Patel A. (ACTIVATION_OVERDUE, Day 2)
- Maria has: 2 accounts, 5 interactions, 8 journey events, 3 communications, NBA offer (score 0.84)
- Johnson and Patel: 1 account each, no NBA offer surfaced (score below threshold or min_days not met)

---

## Phase 1: Member 360 Read-Only (User Story 1)

### S1.1 — Sidebar loads member list

1. Open `http://localhost:5173` and log in as `advisor@test.foxcu.com`
2. **Expect**: Sidebar shows 3 members. Johnson T. and Patel A. have a red `!` alert indicator.
3. **Expect**: Maria Chen shows stage "Deepen Ready"; Johnson shows "Activation Overdue".

### S1.2 — Member 360 overview loads correctly

1. Click "Maria Chen" in the sidebar.
2. **Expect**: Member header shows: "Maria Chen", "Member since March 2026", "Day 23", "Digital channel", journey progress bar with 5 of 6 stages filled.
3. **Expect**: Contact card shows phone, email, city, channel.
4. **Expect**: NBA card shows "Auto Loan Refinance", score 0.84, confidence "HIGH", talking point text.
5. **Expect**: Accounts card shows Savings account "••••8472" with a dollar balance and "ACTIVE" badge. Balance freshness timestamp is visible.
6. **Expect**: Recent Interactions shows 5 entries, most recent first (Today → Jun 14 → Jun 10 → ...).

### S1.3 — Journey History tab

1. With Maria selected, click the "Journey History" tab.
2. **Expect**: 8 events shown, most recent first. First event: `NBA_SCORE_THRESHOLD_MET`.
3. **Expect**: Event source types are color-coded (ai / system / member / core).

### S1.4 — Communications tab

1. Click the "Communications" tab.
2. **Expect**: 3 communications listed. First: `ONBOARDING_NUDGE_SMS_V1`, status "DELIVERED", content preview visible.
3. Switch to Johnson T. and click Communications tab.
4. **Expect**: "No communications recorded yet." message shown.

### S1.5 — Overdue member 360

1. Click "Johnson, T." in the sidebar.
2. **Expect**: Journey card shows amber "Activation Overdue" warning block.
3. **Expect**: NBA card shows "Digital Banking Enrollment" (score 0.91 ≥ threshold, but day_count = 4 < min_days) → `offer_available: false` → NBA card is hidden or shows no offer. (Verify against NBA contract §GET /api/members/{id}/nba.)

---

## Phase 2a: Advisor Actions (User Story 2)

### S2.1 — Call action logged

1. Select Maria Chen, Overview tab.
2. Click "📞 Call Maria".
3. **Expect**: Toast confirmation appears: "Called Maria — re: auto loan offer" (or similar).
4. **Expect**: Recent Interactions card refreshes within 3 seconds and shows a new "Phone" interaction at the top.
5. Verify via API: `GET /api/members/{id}/interactions` — new entry with `action_type: "call"` present.

### S2.2 — Escalate action changes journey stage

1. Select Johnson T., Overview tab.
2. Click "🚨 Escalate".
3. **Expect**: Toast confirmation appears.
4. **Expect**: Member header's status chip changes from "Activation Overdue" to "Staff Escalated".
5. Verify via API: `GET /api/members/{id}` → `journey_stage: "STAFF_ESCALATED"`.
6. Verify via API: `GET /api/members/{id}/journey-events` → top event is `STAFF_ESCALATED`.

### S2.3 — Action buttons respect Advisor role (RBAC)

1. Inspect the Action panel for any member.
2. **Expect**: Only the 6 Advisor-permitted buttons are visible: Call, SMS, Present Offer, Log Interaction, Email, Escalate.
3. No admin or manager-only controls are present.

---

## Phase 2b: Journey Monitor (User Story 3)

### S3.1 — KPI tiles render with correct health colors

1. Click "Journey Monitor" in the sidebar nav.
2. **Expect**: Activation Rate tile shows 87% with amber/warn styling (below 90% target).
3. **Expect**: Active Members tile shows 142 with teal/good styling.
4. **Expect**: Drop Rate tile shows 3.2% with green/good styling (below 5% target).
5. **Expect**: Needs Attention tile shows 8 with red/alert styling.

### S3.2 — Funnel and trend render

1. **Expect**: Funnel shows 6 stages with proportional bars and member counts.
2. **Expect**: Trend chart shows 7 bars (Mon–Sun), each color-coded. A dashed line marks the 90% SLA.
3. Bars below 90% are red/amber; the 90% SLA dashed line is visible.

### S3.3 — Needs Attention KPI tile navigates to queue

1. Click the "Needs Attention" KPI tile.
2. **Expect**: View switches to "Needs Attention Queue".

### S3.4 — Auto-refresh

1. Stay on Journey Monitor for 35 seconds (or manually trigger a refetch via browser DevTools).
2. **Expect**: KPI tile timestamps update; no page reload required.

---

## Phase 3: Needs Attention Queue (User Story 4)

### S4.1 — Queue renders sorted by days overdue

1. Click "Needs Attention" in the sidebar nav.
2. **Expect**: 8 members listed. Johnson T. (4 days) appears before Garcia M. (1 day).
3. Kim S. (STAFF_ESCALATED) shows "Escalated" badge and "Review" action button.

### S4.2 — Queue action taken

1. Click "Call" on the Johnson T. row.
2. **Expect**: Toast confirmation appears.
3. Verify via API: `GET /api/members/{johnson_id}/interactions` → new `call` interaction at top.

---

## Cross-Cutting Validation

### Auth and RBAC

1. Clear session cookies / local storage.
2. Navigate directly to `http://localhost:5173`.
3. **Expect**: Redirected to login page. No member data visible.
4. Log in with wrong role (if a test manager account exists): **Expect** that the MRM dashboard does not load or shows an access denied message.

### Data freshness indicator

1. On Member 360 → Accounts card.
2. **Expect**: "Balance as of [time] today · Source: Core Banking" text is visible and correct.

### Empty / error states

1. Seed a member with zero interactions, zero communications, and no NBA record.
2. Load their Member 360.
3. **Expect**: Interactions card shows empty state (not blank). Communications tab shows "No communications recorded yet." NBA card is hidden (no offer surfaced).
