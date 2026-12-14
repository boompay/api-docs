---
title: AI connection
---

Boom's AI connection (MCP) lets an AI assistant read your Boom data. This page covers the team performance reports: how fast your team reaches new leads and how much work each teammate does.

## Team performance reports

Seven tools report response time, touches, notes, funnel and calls by teammate and by community. They read the same data as the Portal's Analytics and Calls pages, and they need CRM analytics turned on for your company. The calls report also needs phone calls turned on. A teammate who can only see some communities gets numbers for those communities only.

| Tool | Answers |
|---|---|
| `get_team_response_time_report` | How fast the team first reached each new lead: time to first contact, first note and first touch, per teammate and community |
| `list_lead_response_times` | The leads behind those numbers, with the three times for each lead; filter to leads nobody touched or leads not touched within a target |
| `get_team_touches_report` | Texts, emails, connected calls placed, calls answered and notes per teammate and community, with touches per lead |
| `list_lead_touches` | Leads touched in the range, with the count of each touch type and the time of the last touch |
| `get_team_note_activity_report` | Notes added, leads with a note and time to first note per teammate |
| `get_team_funnel_report` | Leads, leads touched, toured, applications started, submitted and approved per assigned teammate, with the rate from each step to the next |
| `get_team_call_report` | Calls placed, connected, answered, rang, missed and talk time per teammate |

Every report takes a start date and an end date. Dates are calendar days in your company time zone, and every reply says which zone it used.

## Assigned to and Done by

Response time and touches can be read two ways, chosen with `view`:

- **Assigned to** credits a lead's numbers to the teammates assigned to the lead. A lead assigned to two teammates counts once for each, so the rows can add up to more than the company total. Leads with nobody assigned appear as Unassigned.
- **Done by** credits each touch to whoever did it, whether or not the lead is theirs.

Both views can be grouped by teammate, by community or by both with `group_by`.

Some work is not a teammate's. It appears as its own Done by row:

- **AI leasing agent**: calls and replies handled by Boom's AI.
- **Automations**: messages sent by workflows and campaigns.
- **Unattributed**: a touch with no recorded author, such as an email sent from the Inbox.

None of these is ever credited to a teammate.

## What counts

- **Time to first contact** is the Analytics rule: the first text, email or connected call a teammate made on the lead.
- **Time to first note** is the first note a teammate added in Boom.
- **Time to first touch** is whichever of the two came first.
- All three are elapsed clock time from when the lead was created, including nights and weekends.
- A touch is a text or email a teammate sent, a connected call a teammate placed, a call a teammate answered, or a note a teammate added. A call logged on several leads with the same phone number counts once per teammate.
- Notes added through the AI connection are not counted for anyone.
- Touch counts use the date of the touch. Response time and funnel use the date the lead was created.
- Rang and missed on the call report come from ring records kept since ring tracking started, and only cover the Portal softphone. They can read low or empty for older calls.

## Former teammates

A teammate removed from the company still appears for the dates they did the work, marked `former_teammate`. If their account was moved to another company, the name is left out.

## Example questions

- "Rank my community managers by time to first touch last month."
- "Which leads did Jackie not touch within 30 minutes this week?"
