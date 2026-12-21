---
title: Errors and request IDs
---

Every error from the Partner API uses one JSON envelope, whatever produced it (parameter validation, authentication, rate limiting, a business rule, or an unexpected failure):

```json
{
  "error": {
    "message": "Customer can not be enrolled",
    "status": 422,
    "code": "validation_error",
    "request_id": "4f0d8c1e-2b1a-4a5e-9c3d-7e6f5a4b3c2d"
  }
}
```

| Field | Always present | Meaning |
|---|---|---|
| `message` | yes | Human-readable explanation. Wording may change; do not branch on it. |
| `status` | yes | The HTTP status, repeated in the body. |
| `code` | almost always | Stable machine-readable code. Branch on this. A few legacy business-rule errors return only `message`; treat a missing `code` as `bad_request`. |
| `request_id` | yes | Correlation id for the request. Also sent as the `X-Request-Id` response header. |
| `user_message` | no | Human-readable explanation safe to show to your users. Sent only for some codes; wording may change. |

Some codes add fields:

- `validation_error` adds `errors`, an array of one string per failing parameter.
- `api_error` adds `error_id` (unique to this failure) and `error_signature` (identical for repeats of the same underlying bug).
- `POST /partner/v1/customers/check` adds `details`, a map of field → reason.
- `pms_controlled_fields` adds `fields`, the refused fields named like the `pms_overrides` keys: a pet change is listed as `cats_allowed`, `dogs_allowed` or `dog_size`, and an owner change as `property_owner_name`, `property_owner_email` or `property_owner_phone`.
- `unknown_amenities` adds `amenities`, the names that match no amenity.
- `single_family_without_unit` adds `fields`, the refused fields (`description`, `amenities`).
- `invalid_units` (v2 only) adds `fields`, each refused unit once as `units[<index>]`, and `errors`, one `{ field, error }` item per failed check (so a unit that fails two checks appears twice), with `amenities` on an `unknown_amenities` item.
- `missing_landlord_details` adds `fields`, the landlord fields a `Rent` housing history address is missing: `landlord_name`, `landlord_email` or `landlord_phone`.

## Error codes

| HTTP | `code` | When |
|---|---|---|
| 400 | `validation_error` | A parameter is missing, has the wrong type, or fails a documented constraint. `errors` lists each problem. |
| 400 | `invalid_request_body` | The body is not valid JSON for the declared `Content-Type`. |
| 400 | `bad_request` / *(none)* | A business rule rejected the request, for example `Customer already have active enrollment`. |
| 400 | `invalid_owner` | v2 Create or Update a property: `owner` is not an object of `name`, `email` and `phone` strings. |
| 401 | `unauthenticated` | Missing, malformed, expired or revoked bearer token, or the partner has no API access. Request a new token with `POST /partner/v1/authenticate`. |
| 402 | `stripe_card_error` | A card payment failed. `stripe_code` and `stripe_decline_code` carry Stripe's reason. |
| 403 | `forbidden` | The key is read-only and the request is a write, or the user role does not permit the action. |
| 404 | `not_found` | No such record for this partner. Also returned for records outside a scoped key's owners or property groups. |
| 404 | `housing_history_verification_not_found` | A housing history endpoint for an applicant who has no housing history. |
| 404 | `address_not_found` | Update a landlord's contact or Re-send the landlord survey: no address of the applicant's housing history has this `id`. Take the ids from the housing_history report. |
| 405 | `method_not_allowed` | The path exists but not for this HTTP method. |
| 409 | `invalid_state_transition` | The record is not in a state that allows this action, for example approving an application that is already approved. Fetch the record and inspect its `status`. |
| 409 | `lock_failed` | The record changed while your request was in flight. Fetch it again and retry. |
| 409 | `application_on_hold` | The application is on hold, so the action isn't available. Resume the application first. |
| 409 | `application_closed` | Update a landlord's contact or Re-send the landlord survey on an application that is canceled, rejected or merged. Nothing is changed. |
| 409 | `no_survey_sent` | Re-send the landlord survey: Boom hasn't sent a survey for this address yet. Add the landlord's name and email first. |
| 409 | `survey_completed` | Re-send the landlord survey: the landlord has already answered. |
| 409 | `survey_canceled` | Re-send the landlord survey: the survey was canceled. |
| 409 | `inactive_rental_verification` | Re-send the landlord survey: the application's screening template doesn't include rental verification. |
| 409 | `max_auto_send_attempts_reached` | Re-send the landlord survey: the survey has already been sent the maximum number of times. Contact the landlord directly, or change their email to send a fresh survey. |
| 412 | `precondition_failed` | The lead changed since the `ETag` you sent in `If-Match` was read. Nothing was saved. Fetch it again and retry with the new `ETag`. |
| 422 | `validation_error` / *(none)* | The request was understood but cannot be processed, for example a customer that fails eligibility. |
| 422 | `application_not_placed` | `POST /partner/v1/leads/{lead_id}/apply` for a lead whose application is a generic application that has no unit yet. Nothing was changed. Set the application's unit in Boom, then apply again. |
| 422 | `invalid_tag_name` | A tag name is empty, longer than 30 characters, or uses characters other than letters, numbers, spaces and common punctuation. The message quotes the name. |
| 422 | `tag_added_and_removed` | The same tag is in both `add_tags` and `remove_tags`. The message quotes the tag. |
| 422 | `tag_limit_reached` | The change would leave a lead with more than 20 tags. |
| 422 | `partner_tag_limit_reached` | A new tag name was sent, but the account already has 200 tags. |
| 422 | `tag_not_found` | A tag was deleted in the Portal while the request was adding it. Retry the request. |
| 422 | `listed_requires_available_for_application` | A unit is created or updated with `listed: true` and `available_for_application: false`. Nothing was changed. On v2 Create property, this code is in the `error` of each `invalid_units` entry. |
| 422 | `waitlist_requires_boom_crm` | `waitlist: true` was sent for a company without Boom CRM. Nothing was changed. On v2 Create property, this code is in the `error` of each `invalid_units` entry. |
| 422 | `pms_controlled_fields` | An update to a property or unit synced from a PMS changes fields the PMS controls (PMS sync on in `pms_overrides`, and the PMS has sent a value). `fields` lists each one and nothing in the request is saved. Send `pms_overrides` with `false` for those fields to change them. `external_id` of a unit with a `pms_id`, and in v2 of a property with one, always follows the PMS and has no override key, so it can't be changed through the API; v1 still lets partners whose PMS units come through integration credentials change a unit's. A unit's `waitlist` is the same when the PMS fills it through a custom field (UDF) mapping. |
| 422 | `unknown_amenities` | An amenity name matches none of Boom's amenities or your own. `amenities` lists those names; nothing is saved and no amenity is created. |
| 422 | `single_family_without_unit` | Create or Update a single-family property: a single-family property keeps its `description` and `amenities` on its only unit, and the property has no unit to hold them (Create with `units` empty or, in v1, with every unit skipped; Update of a property with no unit, including one the same request makes single family). `fields` lists them; nothing is saved. Add the unit first, or send them on the unit. An unchanged `description` or an empty `amenities` list is accepted. |
| 422 | `unknown_prescreening_template` | `prescreening_template_id` names no pre-screening template of your account. |
| 422 | `invalid_custom_button_link` | `custom_button_link` of a property is not a valid `http` or `https` URL. |
| 422 | `owner_name_required` | v2: an `owner` with `email` or `phone` but no `name`, on a property that has no owner name yet. Nothing is saved. |
| 422 | `invalid_owner_email` | v2: `owner.email` is not a valid email address. Nothing is saved. |
| 422 | `invalid_units` | v2 Create a property: units in `units` break a business rule (for example home and lot rent not adding up to the monthly rent). `fields` and `errors` name them; nothing is created. v1 skips such units instead. |
| 422 | `not_adjustable` | Add a housing history address while the applicant hasn't submitted, or the application is on hold, canceled, merged or decided; or Update a landlord's contact of an address the partner added once the application can no longer be changed. Nothing is saved. |
| 422 | `missing_landlord_details` | Add a housing history address: a `Rent` address without the landlord's name, email or phone. `fields` lists the missing ones; nothing is added. |
| 422 | `no_landlord_details_provided` | Update a landlord's contact with none of `landlord_name`, `landlord_email` and `landlord_phone`. |
| 422 | `not_a_rent_address` | Update a landlord's contact or Re-send the landlord survey for an address whose `housing_type` isn't `Rent`. |
| 429 | `rate_limited` | Rate limit exceeded. Honour the `Retry-After` header. See [Rate limits](rate-limits.md). |
| 500 | `api_error` | Unexpected server error. Quote `request_id` and `error_id` to support. |
| 502 | `survey_email_not_sent` | Update a landlord's contact: the new details were saved, but the survey couldn't be sent to the new email. Check the email, then re-send the survey. |
| 502 | `email_not_sent` | Re-send the landlord survey: Boom couldn't send the survey email. Check the landlord's email and try again in a few minutes. |
| 503 | `request_timeout` | The request exceeded the server's processing time. Safe to retry GETs; for writes, fetch the record first to see whether the change was applied. |

Codes are stable: a code is never renamed or removed within `/partner/v1/`. New codes may be added at any time, so treat an unknown code by its HTTP status.

## Request IDs

Every response, success or failure, carries an `X-Request-Id` header. Error bodies repeat it as `request_id`.

- **Send your own.** If you include an `X-Request-Id` header of 1–128 characters from `A–Z a–z 0–9 _ . -`, it is used as-is and echoed back, so you can correlate with your own logs. Anything else is replaced with a generated UUID.
- **Log it.** Store the id with every request you make.
- **Quote it.** Include the `request_id` (and `error_id` for a 500) when contacting support@boompay.app. It lets us find the exact request in our logs.

## Retrying

- `GET` requests are safe to retry.
- On `429` wait for `Retry-After` seconds before retrying; see [Rate limits](rate-limits.md) for a backoff recipe.
- On `5xx` or a network failure after a write, **read the record back before retrying**. `POST /partner/v1/enrollments/{id}/report_rental_payments` and application decisions have real-world side effects, and the API does not yet accept an idempotency key.
