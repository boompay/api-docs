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

The application fields are the same as in the other application webhooks, plus `applicant_id`, `pms_push_status`, `error_message` and `failed_at`. Every key below is always present, except an applicant's `middle_name`, which is left out when the applicant has none; any other missing value is `null`, never an absent key.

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
| `error_message` | A short reason the push failed, written for your team (see [Reasons](#reasons)). Always present: when Boom has no specific reason, it says so in a generic sentence. Show it to your team, but do not build rules on its wording, which can change. |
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
      "middle_name": "Marie",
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
  "error_message": "Boom could not send the application to your property management system.",
  "failed_at": "2026-12-04T16:15:00+00:00",
  "created_at": "2026-12-01T09:30:00+00:00",
  "application_updated_at": "2026-12-04T16:14:58+00:00",
  "request_id": "<request id>"
}
```

## Reasons

`error_message` is one of these sentences. It never carries Boom's internal error text; the full detail stays on the application's activity log for Boom support.

| When | `error_message` |
|---|---|
| The property has no PMS ID in Boom (PMSs reached through the integration service) | The property is not linked to your property management system in Boom. |
| The integration service accepted the push and reported that it failed | Boom could not send the application to your property management system. |
| The property has no Rent Manager connection | The property is not connected to Rent Manager. Connect it in Boom's integration settings. |
| Rent Manager does not respond, times out or is overloaded | Rent Manager is not responding. |
| The Rent Manager record Boom was updating was deleted | The Rent Manager record Boom was updating no longer exists. |
| Rent Manager does not accept Boom for the company | Rent Manager did not accept Boom for this company. Check the company code and that Boom is enabled as an integration partner in Rent Manager. |
| The Rent Manager user Boom connects as lacks a privilege | The Rent Manager user Boom connects as is missing the "&lt;privilege&gt;" privilege. Grant it in Rent Manager. |
| The Rent Manager company code is invalid | The Rent Manager company code is not valid. Correct it in the integration settings. |
| Rent Manager has no company with the company code | Rent Manager has no company with this company code. Correct it in the integration settings. |
| A charge type is missing in Rent Manager | Rent Manager has no charge type &lt;code&gt;. Add it in Rent Manager or change the charge code in Boom's integration settings. |
| Rent Manager rejects the data Boom sent | Rent Manager rejected what Boom sent: &lt;Rent Manager's reason&gt; |
| Boom's own access to Rent Manager is not set up | Boom's access to Rent Manager is not configured. |
| Any other cause, for example the integration service rejects the request or cannot be reached | Boom could not send the application to your property management system. |

## When the event is sent

For PMSs that Boom reaches through its integration service, a push can fail in two places:

- **The integration service accepts the push and reports that it failed.** The event is sent as soon as that result comes back.
- **The push never reaches the integration service's queue.** Boom cannot build the push (for example, the application's property is not linked to a property in your PMS), the integration service rejects the request up front (for example, a repush of an application it still holds as pending), or Boom cannot reach the integration service. Boom retries the push in the background for about 11 hours, then sends the event. These failures do not send `push_applicants_to_property_management_system`.

Rent Manager pushes skip the integration service. Boom keeps an application in step with Rent Manager through separate syncs: pushing the application when it is created, updated or repushed; adding, updating or removing an applicant; updating a verification; and merging or splitting applications. Each sync that fails after Boom's retries sends one event, whatever the cause (for example, the property has no Rent Manager connection), along with `push_applicants_to_property_management_system`. The rest of that sync is canceled, so there is no event per step. One application can get several events: group them by `id` and order them by `failed_at`.

## When the event is not sent

- If the integration service accepts a push but never reports a result, no event is sent.
- Delivery is best effort: if Boom cannot enqueue the webhook, the failure is still recorded on the application's activity log but no event is sent.
- A retried delivery repeats the same event. Deduplicate with the `X-Boom-Idempotency-Key` header or the body's `request_id`, which carry the same value.
