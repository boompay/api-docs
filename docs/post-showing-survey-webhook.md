---
title: Post-showing survey webhook
---

Subscribe to **Post showing survey received** on **Settings > API > Webhooks** in the Portal to get a lead's post-showing survey answers the moment they submit them. To pull surveys submitted before you subscribed, or to catch up on missed deliveries, read `survey_response` on `GET /partner/v1/showings` and `GET /partner/v1/units/{unit_id}/showings`; it returns the same `question_id`, `question`, `type` and `answer` values as this webhook.

Delivery, the `X-API-KEY` header, `request_id` and retries work exactly as for every other [Boom webhook](https://docs.boompay.app/webhooks). Every attempt, successful or failed, appears in the webhook's delivery history in the Portal.

## Event

| Event | Sent when |
|---|---|
| `post_showing_survey_received` | A lead submits the post-showing survey for a showing. |

- **Once per showing.** A lead can submit the survey for a showing only once, so there is never a second event for the same showing. Use `showing_id` to recognise a retried delivery.
- **Only when a survey is submitted.** A showing whose Listing Template has no post-showing survey never sends this event, and neither does a lead who opens the survey and leaves without submitting.
- **Every way in.** The event fires whether the lead opened the survey from the text or email sent after the showing or from the **Start survey** button on the check-out page, and for guided and self-guided showings alike.
- **Questions as the lead saw them.** Each question is sent with the wording, type and options it had when the lead submitted. Editing or removing a question on the Listing Template later does not change or resend events already sent.
- **Only new submissions.** Surveys submitted before this event was available are not sent.

## Payload

The showing fields are the same as in the other showing webhooks (`showing_completed`, `showing_no_show` and so on), with the same IDs the Partner API returns, so you can match the event to a lead, property, unit and showing you already have.

| Field | Type | Description |
|---|---|---|
| `event` | string | Always `post_showing_survey_received`. |
| `request_id` | string | Unique ID of this delivery. The same on every retry of it. |
| `showing_id` | string | The showing the survey is about. |
| `lead_id` | string or null | The lead who submitted the survey. |
| `lead_name` | string or null | The lead's full name. |
| `property_id` | string | The showing's property. |
| `property_name` | string | The property's name. |
| `unit_id` | string or null | The showing's unit. |
| `unit_name` | string or null | The unit's name. |
| `showing_type` | string | `guided` (hosted by your team) or `self_guided`. |
| `scheduled_at` | string or null | When the showing was scheduled to start (ISO 8601). |
| `status` | string | The showing's status when the survey was submitted, usually `completed`. A lead can also answer the survey for a showing marked `no_show`. |
| `created_at` | string | When the showing was booked (ISO 8601). |
| `submitted_at` | string | When the lead submitted the survey (ISO 8601). |
| `answers` | array | One entry per question the lead was shown, in survey order. See below. |

### Answers

| Field | Type | Description |
|---|---|---|
| `question_id` | string | Stable ID of the question on the Listing Template. |
| `question` | string | The question text exactly as the lead saw it. |
| `type` | string | `yes_no`, `multiple_choice`, `checkbox` (pick several) or `free_text`. |
| `answer` | see below, or null | The lead's answer. `null` when the lead skipped an optional question. |

| `type` | `answer` |
|---|---|
| `yes_no` | `true` or `false`. |
| `multiple_choice` | The option the lead picked, as a string. |
| `checkbox` | The options the lead ticked, as an array of strings, in the order they appear on the survey. |
| `free_text` | What the lead typed (up to 2,000 characters). |

A skipped optional question is still in the list with `"answer": null`, so you can tell "skipped" apart from "not asked". A follow-up question that only appears after a certain answer is left out when the lead's answers never showed it; when it was shown, it is included like any other question.

### Example

```json
{
  "event": "post_showing_survey_received",
  "showing_id": "<showing id>",
  "lead_id": "<lead id>",
  "lead_name": "Jane Doe",
  "property_id": "<property id>",
  "property_name": "Maple Court",
  "unit_id": "<unit id>",
  "unit_name": "4B",
  "showing_type": "self_guided",
  "scheduled_at": "2026-12-20T16:00:00Z",
  "status": "completed",
  "created_at": "2026-12-18T10:02:11+00:00",
  "submitted_at": "2026-12-20T16:41:05+00:00",
  "answers": [
    { "question_id": "q_1a2b3c4d5e6f7a8b", "question": "Did the home match the listing?", "type": "yes_no", "answer": true },
    { "question_id": "q_2b3c4d5e6f7a8b9c", "question": "How likely are you to apply?", "type": "multiple_choice", "answer": "Very likely" },
    { "question_id": "q_3c4d5e6f7a8b9c0d", "question": "What did you like?", "type": "checkbox", "answer": ["Kitchen", "Yard"] },
    { "question_id": "q_4d5e6f7a8b9c0d1e", "question": "Anything else you want to tell us?", "type": "free_text", "answer": "Great natural light." },
    { "question_id": "q_5e6f7a8b9c0d1e2f", "question": "What would make you apply today?", "type": "free_text", "answer": null }
  ],
  "request_id": "<request id>"
}
```

The last answer is an optional question the lead skipped.
