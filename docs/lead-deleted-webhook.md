---
title: Lead deleted webhook
---

Subscribe to **Lead deleted** on **Settings > API** in the Portal to hear when a lead is removed from Boom, so you can remove or close the matching record in your own system.

Delivery, the `X-API-KEY` header, `request_id` and retries work exactly as for every other [Boom webhook](https://docs.boompay.app/webhooks). Every attempt, successful or failed, appears in the webhook's delivery history in the Portal.

## Event

| Event | Sent when |
|---|---|
| `lead_deleted` | A lead is deleted. |

- **Every way a lead is deleted.** From the lead's page, from the Inbox, or from the selected rows in the Leads table, and when Boom removes a duplicate lead that it joined into another.
- **Once per lead.** Deleting several leads at once sends one event for each.
- **Deleting is not archiving.** Moving a lead to the Archived stage sends `lead_status_changed` and not this event.
- **No showing events.** A deleted lead's showings are removed with it, and no showing webhook is sent for them.
- **Order is not guaranteed.** Do not assume this event arrives after every other event about the same lead. Treat a later delivery about a deleted lead as stale.

## Payload

Every field is always present. The IDs are the same ones the other webhooks and the Partner API return, so you can match the event to a lead, property and unit you already have. The lead's name, email and phone are not sent.

| Field | Type | Description |
|---|---|---|
| `event` | string | Always `lead_deleted`. |
| `request_id` | string | Unique ID of this delivery. The same on every retry of it. |
| `lead_id` | string | The deleted lead. |
| `lead_type` | string | `tenant`, `owner` or `realtor`. |
| `property_id` | string or null | The lead's property. `null` when it had none. |
| `property_name` | string or null | The property's name. |
| `unit_id` | string or null | The lead's unit. `null` when it had none. |
| `unit_name` | string or null | The unit's name. |
| `deleted_at` | string | When the lead was deleted (ISO 8601). |

### Example

```json
{
  "event": "lead_deleted",
  "lead_id": "k3w9pq7lmz2xv8rt",
  "lead_type": "tenant",
  "property_id": "b610f1pr02xt5fgf",
  "property_name": "Maple Court",
  "unit_id": "lvg3v2gj40ogv4ir",
  "unit_name": "212",
  "deleted_at": "2026-12-22T21:05:55+00:00",
  "request_id": "<request id>"
}
```
