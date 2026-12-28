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
| `assigned_users` | The users assigned to the lead as it was created, each with `id`, `email` and `name`; an empty list when there are none. See [Assigned users](#assigned-users). |

### Example: a lead created with an assignee

```json
{
  "event": "lead_created",
  "lead_id": "k3w9pq7lmz2xv8rt",
  "first_name": "Sam",
  "last_name": "Lee",
  "email": "sam.lee@example.com",
  "phone": "+15125550123",
  "lead_type": "tenant",
  "source": "Walk-in",
  "property_id": "b610f1pr02xt5fgf",
  "property_name": "Maple Court",
  "unit_id": "lvg3v2gj40ogv4ir",
  "unit_name": "212",
  "created_at": "2026-12-22T21:05:55+00:00",
  "assigned_users": [
    {
      "id": "u72hd0w4ns9cqe1j",
      "email": "alex@example.com",
      "name": "Alex Rivera"
    }
  ],
  "request_id": "<request id>"
}
```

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
  "assigned_users": [],
  "request_id": "<request id>"
}
```

## Assigned users

`assigned_users` is filled when the lead is created and assigned at the same time, without a Workflow: someone picks a user in **Assigned to** while creating the lead, an applicant invites a co-applicant whose new lead takes the same assignees, or the AI agent creates a lead and sets its assignee. Otherwise it is an empty list.

**Lead assigned to user** (`lead_assigned_to_user`) is not sent for an assignee already included in `lead_created`. It is still sent when a Workflow assigns the lead, even right after it is created, and for every later assign, reassign or unassign.

**Exception:** if you have a webhook for Lead assigned to user but none for Lead created, `lead_assigned_to_user` is still sent for that first assignment.

## Property addresses on later changes

When an owner lead's property addresses change after it was created, Boom sends the [Lead updated webhook](https://docs.boompay.app/lead-updated-webhook) with the current list.

## Retries

A retried delivery repeats the same event. Deduplicate with the `X-Boom-Idempotency-Key` header or the body's `request_id`, which carry the same value.
