---
title: Lead created webhook
---

Know when a lead is created in Boom, with the details your team or your CRM needs to follow up.

Subscribe to **Lead created** on **Settings > API > Webhooks** in the Portal, or with `POST /portal/v1/webhooks` and `event_name: "lead_created"`. Only active webhooks receive the event, and only for your own leads.

Delivery, the `X-API-KEY` header, `request_id` and retries work exactly as for every other [Boom webhook](https://docs.boompay.app/webhooks).

## Event

| Event | Sent when |
|---|---|
| `lead_created` | A new lead is created, from the Portal, a contact form, the Partner API, a call or any other source. |

- **Once per lead.** A repeat inquiry that Boom merges into an existing lead sends nothing.
- **Only what exists at creation.** Verification state and the application a lead later grows into are not part of this event.

## Payload

| Field | Description |
|---|---|
| `event` | Always `lead_created`. |
| `request_id` | Unique ID of this delivery. |
| `lead_id` | The lead ID. |
| `first_name`, `last_name` | The lead's name; an empty string when not known. |
| `email`, `phone` | The lead's primary email and phone; `null` when the lead has none. |
| `lead_type` | `tenant`, `owner` or `realtor`. |
| `source` | The name of the lead's source; `null` when it has none. |
| `property_id`, `property_name` | The property the lead asked about; `null` when none. |
| `unit_id`, `unit_name` | The unit the lead asked about; `null` when none. |
| `property_addresses` | Owner leads only: the free-text property addresses of the homes the owner wants managed, in the order they were added; an empty list when there are none. The key is left out for tenant and realtor leads. |
| `created_at` | When the lead was created (ISO 8601). |

### Example: an owner lead

```json
{
  "event": "lead_created",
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
  "request_id": "<request id>"
}
```

## Property addresses on later changes

Boom has no separate event for a lead being updated. An address added to an existing owner lead, by a repeat inquiry, the Portal or `PATCH /partner/v1/owner_leads/{lead_id}`, is not sent in a webhook. Read it with `GET /partner/v1/owner_leads/{lead_id}`, whose `ETag` changes when the lead does.

## Retries

A retried delivery repeats the same event. Deduplicate with the `X-Boom-Idempotency-Key` header or the body's `request_id`, which carry the same value.
