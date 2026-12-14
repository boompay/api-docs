---
title: AI connection (MCP)
---

Boom's AI connection lets an assistant such as Claude, ChatGPT or Codex read your Boom data and answer questions about it. It speaks the Model Context Protocol (MCP). Every answer is limited to what the signed-in user is allowed to see in Boom, and the assistant can only call the tools listed by `list_capabilities`.

## Today so far

`get_today_so_far` answers "how are we doing today?" in one call. It counts what has happened since midnight, in the company time zone, up to the moment of the call:

| Section | What it counts |
|---|---|
| `leads` | New leads, in total and by source. |
| `calls` | Calls, split into AI agent, team, missed, forwarded and incoming, plus talk time in seconds. |
| `messages` | Texts and emails sent (teammates, AI leasing agent, automations) and received. |
| `tours` | Tours booked today, and the tours scheduled today by status: upcoming, completed, no show, canceled. |
| `applications` | Applications started and submitted, and decisions by status. |

| Input | Notes |
|---|---|
| `property_id` | Optional. Limits every section to one property. |
| `date` | Optional, `YYYY-MM-DD`. Defaults to today. A date in the future is refused. A past date returns that whole day. |
| `by_property` | Optional. Adds one row of counts per property. |

Today so far is never served from a cache. A section the partner cannot use (for example `applications` without BoomScreen) comes back as `available: false` instead of zeros, and so does `messages` if the message service cannot be reached at that moment.

## How current an answer is

Every report answer carries `data_as_of`, the time the figures were computed, with its UTC offset (for example `2026-12-10T14:00:00-06:00`), and `time_zone`, the zone the dates were counted in. Report figures other than today so far can be up to 5 minutes old; when the question is about "right now", the assistant should say what `data_as_of` shows, or call `get_today_so_far`.

## Report ranges

Reports that take `date_from` and `date_to` accept at most 13 months. A longer range is refused with `range_too_long`, and the assistant should ask for the range in pieces (a full calendar year fits). Searching leads by a date window has no such limit.

## Searching leads

`search_leads` returns up to 50 trimmed lead summaries per page, together with the exact number of matches, so a whole period can be pulled in far fewer calls.

| Input | Notes |
|---|---|
| `updated_after`, `updated_before` | Only leads last updated inside this window. |
| `count_only` | Returns only the number of matches (`total_matches`) and no leads. Use it for "how many leads did we get last month?". |

`count_only` is also accepted by `list_notes` and by the list reports for showings, calls and listings.

## Scheduled summaries

Assistants that can run tasks on a schedule can combine today so far with their own email or chat tools. For example:

- Claude, ChatGPT or Codex: "Every weekday at noon and 5 PM, get Boom's today-so-far numbers and email me a summary."

The assistant runs `get_today_so_far` each time, so the numbers are as of that moment, and `data_as_of` in the answer says exactly when.
