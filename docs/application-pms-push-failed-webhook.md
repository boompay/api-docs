---
title: Failed PMS push webhook
---

Know when Boom could not push an application's applicants to your property management system, so your team can fix the cause (a unit missing in the PMS, a rejected field) and push again before the applicant is held up.

Subscribe to **Application PMS push failed** on **Settings > API > Webhooks** in the Portal, or with `POST /portal/v1/webhooks` and `event_name: "application_pms_push_failed"`. Only active webhooks receive the event, and only for your own applications. It covers PMS integrations and Rent Manager.

Delivery, the `X-API-KEY` header, `request_id` and retries work exactly as for every other [Boom webhook](https://docs.boompay.app/webhooks).

## Event

| Event | Sent when |
|---|---|
| `application_pms_push_failed` | Boom's push of an application's applicants to your PMS fails and Boom has no retries left. |

- **Once per failed push.** An attempt that fails and that Boom will retry sends nothing; the event is sent once the push finally fails.
- **Only failures.** A successful push never sends this event.
- **Again after a repush.** If the application is pushed again later and that push also fails, a new event is sent.
- **Alongside the existing event.** `push_applicants_to_property_management_system` is unchanged and is still sent for every successful and failed push. A company subscribed to both gets two notifications for each failure; subscribe to `application_pms_push_failed` alone to hear only about failures.

## Payload

The application fields are the same as in the other application webhooks, plus `applicant_id`, `pms_push_status`, `error_message` and `failed_at`. Every key below is always present; a missing value is `null`, never an absent key.

| Field | Description |
|---|---|
| `event` | Always `application_pms_push_failed`. |
| `request_id` | Unique ID of this delivery. |
| `id` | The application ID. |
| `lead_id` | The primary applicant's lead ID; `null` when the primary applicant has no lead. |
| `applicant_id` | The primary applicant's ID; `null` when the application has no primary applicant. |
| `applicants` | The applicants: `id`, `first_name`, `middle_name` (only when set), `last_name`, `email`, `phone`, `role`, `is_primary`, `application_status`, `application_started_at`, `lead_id`, `external_customer_id`, `external_id`, `created_at`, `updated_at`. |
| `property` | `{ name, address, external_id }`; `null` for a generic application. |
| `unit`, `unit_object` | The unit's title, and `{ title, external_id }`; `null` for a generic application. |
| `status`, `portal_url`, `external_id`, `created_at`, `application_updated_at` | As in the other application webhooks. |
| `monthly_rent_amount`, `desired_move_in_date`, `pets`, `dependents` | As in the other application webhooks. |
| `reasons`, `recommendation`, `started_at`, `decision_at`, `adverse_action_reasons` | As in the other application webhooks. |
| `utm`, `gclid`, `referrer` | Ad-click attribution, as in the other application webhooks; `null` values when none was recorded. |
| `invited_lead`, `inviting_applicant` | Always `null` for this event. |
| `pms_push_status` | Always `failed`. |
| `error_message` | Why the push failed, as reported by the PMS or the integration; `null` when no reason was given. Show it to your team, but do not build rules on its wording. |
| `failed_at` | When Boom recorded the failure (ISO 8601). |

### Example

```json
{
  "event": "application_pms_push_failed",
  "id": "<application id>",
  "lead_id": "<lead id>",
  "applicant_id": "<applicant id>",
  "invited_lead": null,
  "inviting_applicant": null,
  "applicants": [
    {
      "id": "<applicant id>",
      "first_name": "Jane",
      "last_name": "Doe",
      "email": "jane@example.com",
      "phone": "12125550100",
      "role": "applicant",
      "is_primary": true,
      "application_status": "pending",
      "application_started_at": null,
      "lead_id": "<lead id>",
      "external_customer_id": null,
      "external_id": null,
      "created_at": "2026-12-01T09:30:00+00:00",
      "updated_at": "2026-12-01T09:30:00+00:00"
    }
  ],
  "pets": [],
  "dependents": [],
  "property": { "name": "Maple Court", "address": "100 Maple St, Austin, TX, 78701, US", "external_id": "prop-42" },
  "unit": "2B",
  "unit_object": { "title": "2B", "external_id": "unit-2b" },
  "monthly_rent_amount": "1850.00",
  "desired_move_in_date": "2027-01-01",
  "status": "pending",
  "portal_url": "https://...",
  "reasons": null,
  "started_at": null,
  "recommendation": null,
  "decision_at": null,
  "adverse_action_reasons": [],
  "external_id": null,
  "utm": { "source": null, "medium": null, "campaign": null, "term": null, "content": null },
  "gclid": null,
  "referrer": null,
  "pms_push_status": "failed",
  "error_message": "Unit 2B not found in PMS",
  "failed_at": "2026-12-04T16:15:00+00:00",
  "created_at": "2026-12-01T09:30:00+00:00",
  "application_updated_at": "2026-12-04T16:14:58+00:00",
  "request_id": "<request id>"
}
```

## When the event is sent

For PMSs that Boom reaches through its integration service, a push can fail in two places:

- **The integration service accepts the push and reports that it failed.** The event is sent as soon as that result comes back.
- **The push never reaches the integration service's queue.** Boom cannot build the push (for example, the application's property is not linked to a property in your PMS), the integration service rejects the request up front (for example, a repush of an application it still holds as pending), or Boom cannot reach the integration service. Boom retries the push in the background for about 11 hours, then sends the event. These failures do not send `push_applicants_to_property_management_system`.

Rent Manager pushes skip the integration service: every Rent Manager push that fails after Boom's retries sends the event, whatever the cause (for example, the property has no Rent Manager connection), along with `push_applicants_to_property_management_system`.

## When the event is not sent

- If the integration service accepts a push but never reports a result, no event is sent.
- Delivery is best effort: if Boom cannot enqueue the webhook, the failure is still recorded on the application's activity log but no event is sent.
- A retried delivery repeats the same event. Deduplicate with the `X-Boom-Idempotency-Key` header or the body's `request_id`, which carry the same value.
