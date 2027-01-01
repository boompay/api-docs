---
title: Showing availability
---

`GET /partner/v1/units/{id}/showing_availability` returns the open tour times for a unit: the same times Boom's Schedule a tour page offers for it at that moment. It is read-only. Nothing is booked, held or reserved, and no time is hidden from anyone else.

## Request

| Parameter | In | Notes |
|---|---|---|
| `id` | path | Unit ID from `GET /partner/v1/units`. |
| `start_date` | query, optional | `YYYY-MM-DD` in the property's local time zone. Defaults to today. A past date is treated as today. |
| `end_date` | query, optional | `YYYY-MM-DD`, inclusive. Defaults to `start_date` plus 13 days (14 days in total). |

Date range rules:

- At most 14 days, both ends included. A longer range, a `start_date` after `end_date`, or an `end_date` before today returns 400 `invalid_date_range`.
- A badly formatted date returns 400 `validation_error`.
- Days past the partner's booking window simply have no times. That is not an error.

Authentication is the same as every Partner API endpoint, and read-only keys work. A key scoped to owners or property groups gets 404 for units outside its properties.

## Which times are returned

- Guided or self-guided follows the unit's listing template, and `showing_type` says which.
- Times respect the showing duration (they never overlap), booking window, minimum notice, and the maximum visits per unit per day and per week.
- Guided times come from the agents who can show the property: weekly hours, blocked days, date overrides, buffers and busy times on connected calendars. Agent names are never included.
- Self-guided times come from the self-guided hours on the listing template.
- A time already booked on the unit (including showings awaiting confirmation) or held by another renter on the Schedule a tour page is not offered.
- When the partner lets leads book into scheduled showings, booked times that still have room are included with `joins_existing_showing: true`.
- Recommended and suggested times from intelligent scheduling are not included.

Times can be up to about 30 seconds old, and a time can be taken by someone else before it is booked.

## Response

```json
{
  "unit_id": "Xk2pQ9rT4mN8bV1c",
  "showing_type": "guided",
  "time_zone": "America/Chicago",
  "duration_minutes": 30,
  "range": { "start_date": "2026-10-22", "end_date": "2026-11-04" },
  "booking_window_ends_on": "2027-01-20",
  "times": [
    { "date": "2026-10-23", "start": "2026-10-23T10:00:00-05:00", "end": "2026-10-23T10:30:00-05:00", "joins_existing_showing": false },
    { "date": "2026-10-23", "start": "2026-10-23T10:30:00-05:00", "end": "2026-10-23T11:00:00-05:00", "joins_existing_showing": true }
  ],
  "next_available": null,
  "empty_reason": null
}
```

| Field | Meaning |
|---|---|
| `showing_type` | `guided` or `self_guided`. |
| `time_zone` | IANA time zone of the property. All dates are local to it. |
| `duration_minutes` | Tour length. |
| `range` | The dates actually covered, after defaults and clamping. |
| `booking_window_ends_on` | The last date anyone can book the unit right now; `null` when no one can show it. |
| `times[]` | `date` (local), `start` and `end` (date-time with offset), `joins_existing_showing`. |
| `next_available` | Only when `times` is empty: the first open time after the range, within the booking window, or `null`. |
| `empty_reason` | Only when `times` is empty: `no_times_in_range`, `beyond_booking_window` or `no_open_times`. |

A self-guided unit returns the same shape with `"showing_type": "self_guided"`. An empty range looks like:

```json
{
  "unit_id": "Xk2pQ9rT4mN8bV1c",
  "showing_type": "guided",
  "time_zone": "America/Chicago",
  "duration_minutes": 30,
  "range": { "start_date": "2026-10-22", "end_date": "2026-10-28" },
  "booking_window_ends_on": "2027-01-20",
  "times": [],
  "next_available": { "date": "2026-11-12", "start": "2026-11-12T14:00:00-06:00", "end": "2026-11-12T14:30:00-06:00", "joins_existing_showing": false },
  "empty_reason": "no_times_in_range"
}
```

## Errors

All errors use the standard envelope (see Errors). `code` is the machine-readable reason.

| Status | `code` | When |
|---|---|---|
| 400 | `invalid_date_range` | Range longer than 14 days, start after end, or end before today. |
| 400 | `validation_error` | A date is not `YYYY-MM-DD`. |
| 401 | `unauthenticated` | Missing, expired or invalid token. |
| 404 | `not_found` | Unknown unit, another partner's unit, outside a scoped key's properties, or the unit is unlisted. |
| 422 | `showings_not_enabled` | Showings are off for the partner or on the listing template, the unit has no listing template, or Boom can't work out the property's time zone. |
| 422 | `unit_on_waitlist` | The unit is on the waitlist. |
| 422 | `showings_paused` | The unit's showings are paused with no resume date. |
| 429 | `rate_limited` | Partner API rate limit (see Rate limits). |

## Listing sites

Listing sites that receive a Boom listing feed (for example AffordableHousing.com) read the same times through their own endpoint:

```
GET /listing_sites/v1/listings/{listing_id}/showing_availability
Authorization: Bearer lsk_...
```

- **Key.** Boom staff issue each listing site its own key. Boom can revoke it at any time, and it stops working immediately. It only works on the listing site endpoints; it cannot reach any Partner API data, and Partner API tokens don't work here. A missing, invalid or revoked key returns 401 `unauthenticated`.
- **Which units.** Only listings currently in your site's Boom feed, at any Boom partner. Any other listing (unchecked by the partner, over your site's rent cap, removed from the feed, or nonexistent) returns 404 `not_found`, and the response never says whether it exists elsewhere in Boom.
- **Identifier.** `listing_id` is the `id` of the `<Listing>` element in your feed (in the Apartments.com feed, its `<ListingID>` element), the same ID you send back with each lead.
- **Request, response and errors** are the same as above, with `listing_id` (a number) in place of `unit_id`.
- **Sites that book tours** can also send `tour_type`, and get 404 for a home that can't be booked. See below.
- **Rate limit.** 600 requests per minute per key. Over the limit returns 429 `rate_limited` with `Retry-After`. Repeated requests with an invalid key (30 in a minute from one IP) are also throttled.
- Times can be up to about 30 seconds old, and a time can be taken before it is booked.

## Listing sites that book tours

A site whose renters book tours on the site itself (for example Apartments.com) uses the same key for two more requests. Other listing sites get 404 on both. The key is separate from any key your site sends leads with.

1. `GET /listing_sites/v1/listings`: which homes can be booked, and their tour type.
2. `GET /listing_sites/v1/listings/{listing_id}/showing_availability?tour_type=in_person`: the open times.
3. `POST /listing_sites/v1/listings/{listing_id}/tours`: book one.

A home can be booked while it is in your Boom feed (for Apartments.com, the single family feed only), showings and tour scheduling are on for it, it is not on the waitlist, its showings are not paused without a resume date, and it has no lockbox marked inactive. Anything else returns 404 `not_found` on requests 2 and 3, the same answer as for a home that does not exist.

### List bookable homes

```json
{
  "listings": [
    { "listing_id": 48213, "tour_type": "in_person" },
    { "listing_id": 48377, "tour_type": "self_guided" }
  ]
}
```

The list holds every bookable home at every partner and is not paginated. A change to a home's showing settings shows on the next request. A listing entering or leaving your feed can take about 30 seconds.

| `tour_type` | `showing_type` in open times | Meaning |
|---|---|---|
| `in_person` | `guided` | An agent meets the renter at the home. |
| `self_guided` | `self_guided` | The renter visits alone. |

Each home offers one type. Video tours are never offered. Asking for the other type returns 422 `tour_type_not_offered`.

### Book a tour

```http
POST /listing_sites/v1/listings/48213/tours
Authorization: Bearer lsk_...
Content-Type: application/json

{
  "first_name": "Dana",
  "last_name": "Reed",
  "email": "dana@example.com",
  "phone": "2025550143",
  "tour_type": "in_person",
  "start": "2026-10-23T10:00:00-05:00",
  "desired_move_in_date": "2026-12-01",
  "message": "Is there parking?"
}
```

`desired_move_in_date` (not in the past) and `message` (up to 2,000 characters) are optional. Send `start` exactly as the open times returned it. A `start` without a UTC offset returns 400.

```json
{
  "booking_id": "Xk2pQ9rT4mN8bV1c",
  "listing_id": 48213,
  "status": "confirmed",
  "tour_type": "in_person",
  "date": "2026-10-23",
  "start": "2026-10-23T10:00:00-05:00",
  "end": "2026-10-23T10:30:00-05:00",
  "time_zone": "America/Chicago"
}
```

A new booking returns 201. The same booking sent again (same home and `start`, same email or phone) returns the first one with 200 while that tour is upcoming and not canceled, so it is safe to repeat a request that timed out. After a cancellation, the same request books the time again if it is still open.

### Confirmed or pending

| `status` | What to tell the renter |
|---|---|
| `confirmed` | The tour is booked. |
| `pending` | The time is held, but the tour is not confirmed yet. Either the home asks for pre-screening questions or an ID check first, and Boom sends the renter a link, or the property's team confirms each tour. Boom contacts the renter from there, so ask them to watch for messages. |

A pending tour can still be declined or expire. Renters change or cancel through the links Boom sends them. Your site is not notified of later changes.

### Booking errors

| Status | `code` | When |
|---|---|---|
| 400 | `validation_error` | A required field is missing, or a value is invalid. |
| 401 | `unauthenticated` | Missing, invalid or revoked key. |
| 404 | `not_found` | The home can't be booked, is not in your feed, or does not exist. |
| 409 | `time_not_available` | The time was taken or is not an open time. Fetch the open times again. |
| 409 | `tour_already_booked` | The renter (same email or phone) already has an upcoming tour of this home booked on your site. |
| 409 | `too_many_pending_tours` | The renter already has three pending tours booked on your site. |
| 409 | `booking_in_progress` | Another booking for this renter is being made. Retry after a few seconds. |
| 422 | `tour_type_not_offered` | The home offers the other tour type. |
| 422 | `renter_not_allowed` | "This renter can't book this tour online." No reason is given. |
| 422 | `booking_failed` | Boom could not book the tour. |
| 429 | `rate_limited` | Over 60 booking requests, or 600 requests in total, per minute per key. |
| 503 | `booking_disabled` | Boom turned booking off for your site. The list and open times keep working. |
| 503 | `request_timeout` | The request took too long. The tour may have been booked: send the same request again. |

Nothing is booked when one of these errors is returned, except `request_timeout`. After a `request_timeout`, a 500 or no response at all, the tour may have been booked: send the same request again.
