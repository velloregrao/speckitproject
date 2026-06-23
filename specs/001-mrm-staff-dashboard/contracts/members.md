# API Contract: Members

**Base path**: `/api/members`
**Auth**: All endpoints require `Authorization: Bearer <supabase_access_token>` with `role: advisor`.

---

## GET /api/members

Returns a compact list of members for the sidebar. Scoped to the authenticated
advisor's branch.

### Query Parameters

| Param | Type | Default | Description |
|---|---|---|---|
| `limit` | integer | 20 | Max members returned |
| `offset` | integer | 0 | Pagination offset |

### Response 200

```json
{
  "members": [
    {
      "id": "uuid",
      "external_id": "M-001247",
      "full_name": "Maria Chen",
      "initials": "MC",
      "journey_stage": "DEEPEN_READY",
      "day_count": 23,
      "is_overdue": false,
      "is_escalated": false
    }
  ],
  "total": 142
}
```

### Response 401 / 403

```json
{ "detail": "Not authenticated" }
{ "detail": "Insufficient role" }
```

---

## GET /api/members/{id}

Returns the full Member 360 profile for a single member.

### Path Parameters

| Param | Type | Description |
|---|---|---|
| `id` | uuid | Member's internal UUID |

### Response 200

```json
{
  "id": "uuid",
  "external_id": "M-001247",
  "full_name": "Maria Chen",
  "member_since": "2026-03-02",
  "day_count": 23,
  "phone": "+19208675309",
  "email": "maria.chen@email.com",
  "city": "Appleton, WI 54911",
  "preferred_channel": "Digital",
  "journey_stage": "DEEPEN_READY",
  "login_count": 12,
  "first_login_at": "2026-03-03T18:22:00Z",
  "last_seen_at": "2026-06-23T09:14:00Z"
}
```

### Response 404

```json
{ "detail": "Member not found" }
```

---

## GET /api/members/{id}/accounts

Returns the member's accounts with cached balances from the core banking proxy.

### Response 200

```json
{
  "accounts": [
    {
      "id": "uuid",
      "account_type": "Savings",
      "masked_number": "••••8472",
      "balance_display": "$4,280.33",
      "status": "ACTIVE",
      "opened_at": "2026-03-02",
      "balance_as_of": "2026-06-23T09:14:00Z"
    }
  ],
  "balance_as_of": "2026-06-23T09:14:00Z"
}
```

**Note**: `balance_display` is formatted for display; `balance_as_of` indicates data
freshness. If no balance data is available, `balance_display` is `"—"`.

---

## GET /api/members/{id}/interactions

Returns the member's interaction log, most recent first.

### Query Parameters

| Param | Type | Default | Description |
|---|---|---|---|
| `limit` | integer | 10 | Max interactions returned |
| `offset` | integer | 0 | Pagination offset |

### Response 200

```json
{
  "interactions": [
    {
      "id": "uuid",
      "occurred_at": "2026-06-23T09:08:00Z",
      "channel": "SMS",
      "description": "Welcome nudge — Day 23 (automated)",
      "initiated_by": "system",
      "action_type": "sms"
    }
  ],
  "total": 5
}
```

---

## GET /api/members/{id}/journey-events

Returns the member's full journey event log, most recent first.

### Response 200

```json
{
  "events": [
    {
      "id": "uuid",
      "occurred_at": "2026-06-23T09:08:00Z",
      "event_name": "NBA_SCORE_THRESHOLD_MET",
      "detail": "AUTO_LOAN_REFINANCE score crossed 0.72 → journey → DEEPEN_READY",
      "source_type": "ai"
    }
  ]
}
```

---

## GET /api/members/{id}/communications

Returns all outbound communications sent to the member, most recent first.

### Response 200

```json
{
  "communications": [
    {
      "id": "uuid",
      "sent_at": "2026-06-23T09:08:00Z",
      "template_id": "ONBOARDING_NUDGE_SMS_V1",
      "channel": "SMS",
      "delivery_status": "DELIVERED",
      "content_preview": "Hi Maria, your Fox account is all set..."
    }
  ]
}
```

---

## GET /api/members/{id}/nba

Returns the current Next Best Action for a member, if the surfacing rule is met.

### Response 200 — offer surfaced

```json
{
  "offer_available": true,
  "product_name": "Auto Loan Refinance",
  "score": 0.84,
  "confidence": "HIGH",
  "talking_point": "Maria has a Chase auto loan. Fox rate beats Chase by 1.2%...",
  "computed_at": "2026-06-23T06:00:00Z"
}
```

### Response 200 — offer not surfaced

```json
{
  "offer_available": false,
  "reason": "score_below_threshold"
}
```

`reason` values: `score_below_threshold`, `min_days_not_met`, `no_nba_record`.
