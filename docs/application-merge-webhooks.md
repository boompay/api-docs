---
title: Application merge webhooks
---

Subscribe to **Application merged** and **Application unmerged** on **Settings > API > Webhooks** in the Portal to follow merges of applications: by your team in the Portal, through the Partner API, or by Boom AI, which merges duplicate and separated co-applicant applications where you turn Boom AI on.

Delivery, the `X-API-KEY` header, `request_id` and retries work exactly as for every other [Boom webhook](https://docs.boompay.app/webhooks).

## Events

| Event | Sent when |
|---|---|
| `application_merged` | One or more applications are merged into another one. Their applicants move to the application kept, and each merged application gets status `merged`. |
| `application_unmerged` | A merge is undone. The merged applications are back on their own, each with its status from before the merge, and their applicants are back on them. |

- **Undo is available for merges Boom AI made and merges made from a Boom AI suggestion**, for 30 days and until a decision on either application. Staff merges in the Portal's Merge applicants window and Partner API merges have no undo, so they never send `application_unmerged`.
- **Each application whose applicants changed also sends `application_updated`**, after a merge and after an undo.
- **Subscribe to both events together.** A system that copies merges from `application_merged` keeps a merge Boom AI later undid unless the system also reads `application_unmerged`.
- **A duplicate row of one person.** When Boom AI cancels one person's second row inside one application, or an undo brings that row back, no merge event is sent: the application's `application_updated` covers it.

## `application_merged` payload

| Field | Type | Description |
|---|---|---|
| `event` | string | Always `application_merged`. |
| `request_id` | string | Unique ID of this delivery. The same on every retry. |
| `target_application_id` | string | The application kept. |
| `target_application_url` | string | The kept application in the Portal. |
| `merged_application_ids` | array of strings | The applications merged into the kept application. |
| `merged_at` | string | When the merge ran (ISO 8601). |
| `merged_by` | object or null | `id`, `name` and `email` of the user who merged. `null` for a Partner API merge or a Boom AI merge. |
| `origin` | string | `portal` (a user in the Portal), `partner_api` or `auto` (Boom AI). New: deliveries before December 2026 have no `origin`. |

## `application_unmerged` payload

| Field | Type | Description |
|---|---|---|
| `event` | string | Always `application_unmerged`. |
| `request_id` | string | Unique ID of this delivery. The same on every retry. |
| `target_application_id` | string | The application the others had been merged into. |
| `target_application_url` | string | That application in the Portal. |
| `unmerged_application_ids` | array of strings | The applications back on their own. |
| `merged_at` | string | When the merge ran (ISO 8601). |
| `unmerged_at` | string | When the merge was undone (ISO 8601). |
| `unmerged_by` | object or null | `id`, `name` and `email` of the user who undid the merge. |
| `origin` | string | `origin` of the merge that was undone, as in `application_merged`. |

The IDs are the same application IDs the Partner API returns, so you match both events to applications you already have.
