---
title: Lead updated webhook
---

Know when an owner lead's property addresses change, so your team or your CRM always has the current list.

Subscribe to **Lead updated** on **Settings > API > Webhooks** in the Portal, or with `POST /portal/v1/webhooks` and `event_name: "lead_updated"`. Only active webhooks receive the event, and only for your own leads.

Delivery, the `X-API-KEY` header, `request_id` and retries work exactly as for every other [Boom webhook](https://docs.boompay.app/webhooks).

## Event

| Event | Sent when |
|---|---|
| `lead_updated` | The property addresses of an existing owner lead change. They can be edited in the Portal, changed with `PATCH /partner/v1/owner_leads/{lead_id}` or a connected AI assistant, or added when the same owner inquires again. |

- **Owner leads' property addresses only.** Changes to other fields, and to tenant and realtor leads, do not send this event. A stage change sends `lead_status_changed`, and a new assignee sends `lead_assigned_to_user`.
- **Only real changes.** Saving a lead without changing its addresses, or a repeat inquiry with an address the lead already has, sends nothing.
- **Not sent at creation.** A new lead sends [`lead_created`](https://docs.boompay.app/lead-created-webhook), which carries its first addresses.

## Payload

The same fields as [`lead_created`](https://docs.boompay.app/lead-created-webhook) except `assigned_users`, with their current values, plus `updated_at`.

| Field | Description |
|---|---|
| `event` | Always `lead_updated`. |
| `property_addresses` | The full current list, in the order the addresses were added; an empty list when all were removed. Replace your stored list with it. |
| `updated_at` | When the lead was last updated (ISO 8601). |

### Example

```json
{
  "event": "lead_updated",
  "lead_id": "<lead id>",
  "first_name": "Olivia",
  "last_name": "Owner",
  "email": "olivia@example.com",
  "phone": "15551234567",
  "lead_type": "owner",
  "source": "API",
  "property_id": null,
  "property_name": null,
  "unit_id": null,
  "unit_name": null,
  "property_addresses": ["12 Oak St, Tulsa, OK 74103", "9 Elm Ave, Tulsa, OK 74104"],
  "created_at": "2026-12-21T09:30:00+00:00",
  "updated_at": "2026-12-28T14:05:00+00:00",
  "request_id": "<request id>"
}
```

## Retries

A retried delivery repeats the same event. Deduplicate with the `X-Boom-Idempotency-Key` header or the body's `request_id`, which carry the same value.
