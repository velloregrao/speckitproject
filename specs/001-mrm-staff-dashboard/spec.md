# Feature Specification: MRM Staff Dashboard

**Feature Branch**: `001-mrm-staff-dashboard`

**Created**: 2026-06-23

**Status**: Draft

**Input**: User description: Fox Communities Credit Union staff dashboard prototype (Fox_MRM_Prototype.html) — a Member Relationship Management tool for advisors to monitor and act on member onboarding journeys.

## User Scenarios & Testing *(mandatory)*

### User Story 1 — Advisor Reviews Member 360 Profile (Priority: P1)

A credit union advisor opens the dashboard before calling a member and instantly sees the member's full context: current journey stage, contact details, account balances, the next best product offer to present, and a chronological log of every prior interaction and communication. The advisor leaves the call prepared, with no need to switch between systems.

**Why this priority**: This is the core daily workflow. Without it, advisors cannot serve members effectively. All other stories build on this foundation.

**Independent Test**: Can be fully tested by selecting any member from the sidebar and verifying that the Overview tab displays accurate contact info, journey state, NBA offer, accounts, and recent interactions — and that clicking through to Journey History and Communications shows complete logs.

**Acceptance Scenarios**:

1. **Given** an advisor is logged in and selects a member from the sidebar, **When** the Member 360 view loads, **Then** the advisor sees the member's name, member-since date, masked account number, current journey stage, preferred channel, and how many days since account opening — all without any additional action.

2. **Given** a member is in the "Deepen Ready" stage with an NBA score above threshold, **When** the advisor views the Overview tab, **Then** the NBA card displays the recommended product, the confidence score, and a tailored talking point specific to that member's situation.

3. **Given** a member has prior interactions, **When** the advisor clicks the "Journey History" tab, **Then** every journey event is shown in reverse-chronological order with timestamp, event type, and a human-readable description of what occurred.

4. **Given** a member has received communications, **When** the advisor clicks the "Communications" tab, **Then** every outbound message is listed with the date sent, message template used, channel (SMS/email), delivery status, and the message content preview.

5. **Given** a member has never received any communications, **When** the advisor views the Communications tab, **Then** a clear "No communications recorded yet" message is shown rather than an empty or broken view.

---

### User Story 2 — Advisor Takes Action on a Member (Priority: P2)

From the Member 360 view, an advisor can initiate any outreach action — call, SMS, email, present an offer, log an interaction note, or escalate to a manager — without leaving the dashboard. Every action is recorded in the member's interaction history automatically.

**Why this priority**: Viewing context is only useful if it leads to action. This closes the loop between insight and outreach.

**Independent Test**: Can be fully tested by clicking each action button for a selected member and verifying that a confirmation appears and the action is reflected in the interaction log.

**Acceptance Scenarios**:

1. **Given** an advisor is viewing a member's Overview tab, **When** the advisor clicks "Call [Member Name]", **Then** the system records a "Call initiated" interaction on the member's log and surfaces a confirmation to the advisor.

2. **Given** an advisor clicks "Send SMS", **When** the action is triggered, **Then** the system records an outbound SMS interaction with a timestamp.

3. **Given** an advisor clicks "Present Offer", **When** the action is triggered, **Then** the system logs that the NBA offer was presented to the member via the in-app channel.

4. **Given** an advisor clicks "Log Interaction", **When** the action is confirmed, **Then** a new entry appears at the top of the member's Recent Interactions list.

5. **Given** an advisor clicks "Escalate", **When** the escalation is triggered, **Then** the member's journey state transitions to "Staff Escalated" and a manager is notified.

6. **Given** an advisor has Advisor-level permissions, **When** viewing the Actions panel, **Then** only Advisor-permitted actions are available (no manager-only or admin actions are displayed).

---

### User Story 3 — Advisor Monitors Journey Health Across All Members (Priority: P2)

An advisor opens the Journey Monitor view to get a live snapshot of how all members currently in onboarding are progressing. They see headline KPIs (activation rate, active member count, drop-off rate, alert count), a funnel showing how many members are at each stage, a 7-day activation trend chart, and a short list of the most urgent members needing attention.

**Why this priority**: Advisors need situational awareness across their portfolio, not just individual member views. This catches systemic problems (e.g., activation rate trending down) before they become crises.

**Independent Test**: Can be fully tested by navigating to Journey Monitor and verifying that all four KPI tiles display current values with color-coded health indicators, the funnel shows counts at each journey stage, the trend chart shows 7 days of data, and the attention sub-list shows the top overdue members.

**Acceptance Scenarios**:

1. **Given** the advisor navigates to Journey Monitor, **When** the view loads, **Then** four KPI tiles display: 72-hour activation rate, total active members, follow-up drop rate, and count of members needing attention — each with a target benchmark and a color indicator (green/amber/red).

2. **Given** the activation rate KPI is below the 90% SLA target, **When** the advisor views the tile, **Then** the tile is styled with an amber/warning color and shows how many percentage points below target the rate currently is.

3. **Given** members are distributed across journey stages, **When** the funnel is rendered, **Then** each stage row displays the stage name, a proportional bar, and the exact member count — ordered from earliest to latest stage.

4. **Given** 7 days of activation data exist, **When** the trend chart renders, **Then** each bar is color-coded (green ≥90%, amber 85–89%, red <85%) and a dashed line marks the 90% SLA threshold.

5. **Given** the Needs Attention count KPI is clicked, **When** the navigation occurs, **Then** the advisor is taken directly to the full Needs Attention Queue view.

---

### User Story 4 — Advisor Works the Needs Attention Queue (Priority: P3)

An advisor opens the Needs Attention Queue to see all members who have not activated within 48 hours of account opening, sorted by how long they have been overdue. For each member, the advisor sees the last attempted contact channel and can immediately take an action (call, wait, escalate, visit branch).

**Why this priority**: Recovering at-risk members is a high-value activity but depends on the Member 360 and monitoring being in place first.

**Independent Test**: Can be fully tested by navigating to Needs Attention Queue and verifying that all overdue members appear sorted by days overdue, each row shows the member name, overdue duration, last channel attempted, and an action button that records the action when clicked.

**Acceptance Scenarios**:

1. **Given** members have not activated within 48 hours of account opening, **When** the advisor opens Needs Attention Queue, **Then** those members appear in the list, sorted descending by number of days overdue.

2. **Given** a member appears in the queue, **When** the advisor views their row, **Then** the row shows: member name, overdue status with duration, the last channel used to contact them, and one recommended action button.

3. **Given** an advisor clicks an action button for a queue member (e.g., "Call"), **When** the action is confirmed, **Then** the action is recorded against the member and a confirmation is shown.

4. **Given** a member has been escalated to a manager, **When** the advisor views the queue, **Then** that member's status shows "Escalated" and the action available is "Review" rather than a new outreach action.

---

### Edge Cases

- What happens when a member has zero interactions logged? (Show empty state, not a broken list.)
- What happens when a member has no account balance available from the core banking system? (Show "—" or "Pending" rather than $0 or an error.)
- What happens when an advisor's branch has zero members in the Needs Attention queue? (Show a positive empty state: "No members currently need attention.")
- What happens when the activation rate data is unavailable for one or more days in the trend chart? (Skip that day's bar rather than showing a zero.)
- What if a member has accounts in multiple statuses (Active + Offer Pending)? (Show all accounts side-by-side, each with its own status badge.)

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Advisors MUST be able to view a Member 360 profile including: full name, member-since date, masked account number, journey stage, day count since opening, preferred contact channel, phone, email, and city.
- **FR-002**: The system MUST display the current Next Best Action for each member, including: recommended product name, propensity score, confidence level, and a personalized talking point.
- **FR-003**: The NBA offer MUST only be surfaced when the member's propensity score exceeds the configured threshold AND the member has been active for the minimum required number of days.
- **FR-004**: Advisors MUST be able to initiate any of the following actions from the Member 360 view: Call, Send SMS, Present Offer, Log Interaction, Send Email, Escalate.
- **FR-005**: Every advisor action MUST be automatically recorded as a timestamped interaction on the member's interaction log.
- **FR-006**: The system MUST display all of a member's accounts with type, masked account number, current balance, account status, and opening date — sourced from the core banking system.
- **FR-007**: The system MUST display a chronological journey event log for each member, with timestamp, event name, human-readable detail, and event source type (member action / system / AI / core banking).
- **FR-008**: The system MUST display a communication log showing every outbound message with: date, message template identifier, channel, delivery status, and message content preview.
- **FR-009**: The Journey Monitor view MUST display four live KPI tiles: 72-hour activation rate, total active member count, follow-up drop rate, and count of members needing attention.
- **FR-010**: The Journey Monitor MUST display a funnel chart showing member counts at each of the six journey stages (Enrolled, Welcome Sent, Activation Pending, Activated, Engaged, Deepen Ready).
- **FR-011**: The Journey Monitor MUST display a 7-day activation rate trend chart with a visual SLA reference line at 90%.
- **FR-012**: The system MUST automatically flag a member as "Activation Overdue" when they have not completed their first digital login within 48 hours of account opening.
- **FR-013**: The Needs Attention Queue MUST list all overdue members sorted by days overdue (most overdue first), showing: name, overdue duration, last contact channel, and recommended action.
- **FR-014**: Advisors MUST only see and perform actions permitted by their role; manager-only and admin actions MUST NOT be visible to advisors.
- **FR-015**: The sidebar MUST display a list of recently viewed members for quick re-access, with a visual alert indicator for any member in an overdue or escalated state.

### Key Entities

- **Member**: Represents a credit union member. Key attributes: unique ID, full name, member-since date, preferred contact channel, journey stage, day count, login count, first/last digital login timestamps.
- **Account**: A financial product held by a member (savings, checking, loan, etc.). Key attributes: type, masked account number, balance, status (Active / Pending / Closed), opening date. Balance is sourced from core banking; the MRM system caches it for display.
- **Interaction**: A logged touchpoint between the credit union and a member. Key attributes: date/time, channel (Branch, SMS, Email, App, Phone), description, who initiated (staff or system).
- **Communication**: An outbound message sent to a member. Key attributes: date, message template ID, channel, delivery status (Sent / Delivered / Opened / Bounced), content preview.
- **Journey Event**: An immutable record of something that happened in a member's onboarding journey. Key attributes: timestamp, event name (e.g., MEMBER_ACTIVATED), human-readable detail, source type (member / system / ai / core).
- **Next Best Action (NBA)**: An AI-generated product recommendation for a member. Key attributes: recommended product, propensity score (0–1), confidence tier (High / Medium / Low), personalized talking point, threshold score, minimum-days-since-opening rule.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: An advisor can open the Member 360 profile for any member and see all key information within 3 seconds of selecting them from the sidebar.
- **SC-002**: An advisor can log an outreach action (call, SMS, note) for a member in under 15 seconds from the moment they open the member's profile.
- **SC-003**: The Journey Monitor loads all KPI tiles, funnel data, and trend chart within 5 seconds of the advisor navigating to that view.
- **SC-004**: 100% of members who have not activated within 48 hours appear in the Needs Attention Queue before the next business day begins.
- **SC-005**: Advisors report in usability testing that they can identify the highest-priority member to contact next in under 30 seconds using the dashboard, without needing external tools.
- **SC-006**: The NBA offer is surfaced for a member if and only if their propensity score exceeds the configured threshold and they meet the minimum-days requirement — no false positives or missed triggers in testing.
- **SC-007**: Zero advisor actions are lost — every button click that represents a member touchpoint is persisted to the interaction log, verifiable after a page reload.

## Assumptions

- The credit union has a core banking system that exposes member account balances via an internal data feed; MRM displays these values but is not the source of truth for financial data.
- Account balances shown in the dashboard are as-of the most recent sync (not real-time streaming); a timestamp indicating data freshness will be shown.
- The NBA propensity scoring engine exists as a separate system; MRM consumes scores via an internal API and does not perform scoring itself.
- Member digital login events are tracked by the credit union's digital banking platform and pushed to MRM via an event feed; MRM does not authenticate members.
- Advisors are authenticated before accessing the dashboard; authentication and session management are handled by an existing identity system and are out of scope for this feature.
- The initial scope covers the Advisor role only. Manager and admin roles exist but their specific views and permissions are out of scope for this feature.
- SMS and email sending are handled by an existing member communication platform; the MRM dashboard triggers sends and records outcomes but does not own delivery.
- The dashboard is a web application used on desktop browsers by branch staff. Mobile browser support is a future consideration, not required for v1.
- "Day N" counts from the date the member's first account was opened at Fox Communities.
