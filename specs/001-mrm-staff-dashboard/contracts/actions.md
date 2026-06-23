# API Contract: Actions

**Base path**: `/api/members/{id}/actions`
**Auth**: All endpoints require `Authorization: Bearer <supabase_access_token>` with `role: advisor`.

---

## POST /api/members/{id}/actions

Logs an advisor-initiated action against a member. Persists a new `interactions` row
and, for escalation actions, transitions the member's `journey_stage`.

### Path Parameters

| Param | Type | Description |
|---|---|---|
| `id` | uuid | Member's internal UUID |

### Request Body

```json
{
  "action_type": "call",
  "description": "Called Maria — re: auto loan offer"
}
```

| Field | Type | Required | Valid Values |
|---|---|---|---|
| `action_type` | string | YES | `call`, `sms`, `email`, `offer_presented`, `note`, `escalate` |
| `description` | string | YES | Non-empty, max 500 chars |

### Response 201

```json
{
  "interaction_id": "uuid",
  "occurred_at": "2026-06-23T14:32:00Z",
  "action_type": "call",
  "description": "Called Maria — re: auto loan offer",
  "journey_stage_changed": false,
  "new_journey_stage": null
}
```

When `action_type` is `escalate`:

```json
{
  "interaction_id": "uuid",
  "occurred_at": "2026-06-23T14:32:00Z",
  "action_type": "escalate",
  "description": "Escalated to manager",
  "journey_stage_changed": true,
  "new_journey_stage": "STAFF_ESCALATED"
}
```

### Response 400

```json
{
  "detail": "Validation error",
  "errors": [
    { "field": "action_type", "msg": "must be one of: call, sms, email, offer_presented, note, escalate" }
  ]
}
```

### Response 403

```json
{ "detail": "Action not permitted for role: advisor" }
```

### Business Rules

- The `escalate` action transitions `member.journey_stage` to `STAFF_ESCALATED` and
  appends a `STAFF_ESCALATED` event to `journey_events`.
- All other action types create an `interactions` row only; no journey stage change.
- Advisors MUST NOT be able to perform admin or manager-only actions. The service layer
  validates `action_type` against the advisor's permitted action list.
- Every successful POST also appends a `STAFF_ACTION_LOGGED` journey event for auditability.
