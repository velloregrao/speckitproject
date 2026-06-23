# API Contract: Monitor & Queue

**Base path**: `/api/monitor`, `/api/queue`
**Auth**: All endpoints require `Authorization: Bearer <supabase_access_token>` with `role: advisor`.
**Refresh**: Frontend polls these endpoints every 30 seconds.

---

## GET /api/monitor/kpis

Returns the four KPI tiles for the Journey Monitor view. Scoped to the advisor's branch.

### Response 200

```json
{
  "activation_rate_72h": {
    "value": 87.0,
    "target": 90.0,
    "delta_from_target": -3.0,
    "health": "warn"
  },
  "active_member_count": {
    "value": 142,
    "trend_this_week": 8,
    "health": "good"
  },
  "followup_drop_rate": {
    "value": 3.2,
    "target": 5.0,
    "health": "good"
  },
  "needs_attention_count": {
    "value": 8,
    "health": "alert"
  },
  "as_of": "2026-06-23T09:30:00Z"
}
```

**`health` values**: `good` (on/above target), `warn` (within 10% of threshold), `alert` (threshold breached).

**`activation_rate_72h`**: Percentage of members enrolled in the last 72 hours who have completed at least one digital login.

**`followup_drop_rate`**: Percentage of members who entered `ACTIVATION_OVERDUE` and did not activate within 14 days.

---

## GET /api/monitor/funnel

Returns member counts at each journey stage for the funnel visualization.

### Response 200

```json
{
  "stages": [
    { "stage": "ENROLLED",            "count": 12, "percentage": 100 },
    { "stage": "WELCOME_SENT",        "count": 8,  "percentage": 82 },
    { "stage": "ACTIVATION_PENDING",  "count": 45, "percentage": 68 },
    { "stage": "ACTIVATED",           "count": 62, "percentage": 56 },
    { "stage": "ENGAGED",             "count": 11, "percentage": 42 },
    { "stage": "DEEPEN_READY",        "count": 4,  "percentage": 22 }
  ],
  "as_of": "2026-06-23T09:30:00Z"
}
```

**`percentage`**: Relative to the `ENROLLED` count (100%). Used to size funnel bars.

---

## GET /api/monitor/trend

Returns the 7-day activation rate trend for the trend chart.

### Response 200

```json
{
  "trend": [
    { "date": "2026-06-17", "day_label": "Mon", "activation_rate": 72.0 },
    { "date": "2026-06-18", "day_label": "Tue", "activation_rate": 76.0 },
    { "date": "2026-06-19", "day_label": "Wed", "activation_rate": 80.0 },
    { "date": "2026-06-20", "day_label": "Thu", "activation_rate": 78.0 },
    { "date": "2026-06-21", "day_label": "Fri", "activation_rate": 83.0 },
    { "date": "2026-06-22", "day_label": "Sat", "activation_rate": 86.0 },
    { "date": "2026-06-23", "day_label": "Sun", "activation_rate": 87.0 }
  ],
  "sla_target": 90.0
}
```

A day with no data (e.g., branch closed) is omitted from the array rather than
returned as `null`. The frontend skips missing days in the chart.

---

## GET /api/queue

Returns the full Needs Attention Queue — all members in `ACTIVATION_OVERDUE` or
`STAFF_ESCALATED` states — sorted by days overdue descending.

### Query Parameters

| Param | Type | Default | Description |
|---|---|---|---|
| `limit` | integer | 50 | Max members returned |
| `offset` | integer | 0 | Pagination offset |

### Response 200

```json
{
  "queue": [
    {
      "member_id": "uuid",
      "full_name": "Johnson, T.",
      "journey_stage": "ACTIVATION_OVERDUE",
      "days_overdue": 4,
      "last_contact_channel": "SMS",
      "last_contacted_at": "2026-06-21T08:00:00Z",
      "recommended_action": "call"
    },
    {
      "member_id": "uuid",
      "full_name": "Kim, S.",
      "journey_stage": "STAFF_ESCALATED",
      "days_overdue": null,
      "last_contact_channel": "Staff request",
      "last_contacted_at": "2026-06-20T14:30:00Z",
      "recommended_action": "review"
    }
  ],
  "total": 8,
  "as_of": "2026-06-23T09:30:00Z"
}
```

**`days_overdue`**: Null for `STAFF_ESCALATED` members (overdue duration not applicable).

**`recommended_action`**: One of `call`, `wait`, `branch`, `review`. Determined by the
service layer based on `last_contact_channel` and `days_overdue`.

**Recommended action logic**:

| Condition | Recommended Action |
|---|---|
| `days_overdue >= 3` AND no prior call | `call` |
| `days_overdue >= 1` AND SMS/email sent within 24h | `wait` |
| Last contact channel bounced | `branch` |
| `journey_stage = STAFF_ESCALATED` | `review` |
