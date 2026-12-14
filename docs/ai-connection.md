---
title: AI connection
---

Boom's AI connection lets an AI assistant you already use, such as Claude, work with your Boom account. You connect it once, approve the access it asks for, and then ask in plain words. It is separate from the Partner API: it has its own sign-in, and it only does what the tools below do.

Ask the assistant "what can Boom do?" at any time. It answers from the same lists as this page.

## What Boom provides

- **Leads:** find a lead by name, email, phone, ID or lead source; add a lead; change a lead's stage, source or details; add and read notes; list your lead sources and stages.
- **Properties and units:** find a property by name or address; see rent, size, pet policy and amenities for specific units; match a property or unit mentioned in text to real ones.
- **Showing reports:** counts of scheduled, completed, no-show and cancelled showings, and the no-shows with the lead's contact details.
- **Funnel reports:** lead-to-application conversion, time in each stage, applications created on a day, and the application pipeline.
- **Call reports:** call volume, unanswered calls and call summaries for a property.
- **Listing reports:** a snapshot of your portfolio's listings, leads by source, listing views, and stale listings.
- **Sending feedback to Boom:** the assistant can pass a problem or a missing feature to the Boom team.

## What Boom can't provide through the AI connection yet

These are not available yet. They are not blocked on purpose.

- Individual showings and open tour times
- Tags and property groups
- Full property, unit and listing details
- Call recordings and transcripts
- A lead's texts, emails and activity history
- Pre-screening answers
- Applications and applicants
- Reports by teammate
- Texting or emailing leads

## What Boom holds back on purpose

The assistant will tell you when something is held back and why, and it will not look for another way to get it.

| Held back | Why |
|---|---|
| Screening results: credit scores and reports, criminal and eviction records, verified income and assets | Pending legal review |
| Anything calculated from screening results: scores, recommendations, income-to-rent ratios, decline reasons | Pending legal review |
| Fraud flags and ID check results | Pending legal review |
| Government ID numbers: Social Security numbers, driver's license numbers | Never shared, for security |
| Bank account and card details | Never shared, for security |
| Passwords, keys and links that sign someone in | Never shared, for security |
| Vehicle license plates and business owners' details from partner onboarding | Never shared, for security |

When an answer leaves out a field because of this list, the answer says so. For example, a lead search says that approval likelihood and ID check results are not shared through the AI connection.

## When a request fails

Every failure says in plain words what happened and which of seven kinds it is:

| The message starts with | What it means | What to do |
|---|---|---|
| Fix your request and try again | Something in the request wasn't valid, such as a missing value or a date that doesn't exist. | The assistant usually corrects it and tries again. Otherwise, rephrase the request. |
| Not found or no access | The thing doesn't exist, or your Boom user or this connection isn't allowed to see it. | Check the name or ID. If it should be there, ask your Boom admin for access, or reconnect Boom and approve the access it asks for. |
| Not turned on for your company | The feature isn't on for your Boom account. | Contact your Boom customer success manager. Trying again won't help. |
| Not available through the AI connection yet | Boom doesn't offer this through the AI connection yet. | Use Boom directly for now, or send feedback so Boom knows you need it. |
| Held back on purpose | Boom doesn't share this through the AI connection. The message gives the reason. | Use Boom directly if you have access. |
| Temporarily unavailable | Boom couldn't complete the request right now. | Try again in a few minutes. After a request that changes something, check whether it was saved before trying again, so it isn't saved twice. |
| Limit reached | You've reached a limit, such as the number of feedback messages in 24 hours. | Wait, then try again. |

## The reference

Every error ends with a reference that looks like `MCP-7KQ2-9XWD`. It finds your request in Boom's logs.

- Give it to Boom when you ask for help. support@boompay.app can find the exact request from it.
- After any failure other than "Fix your request and try again" or "Limit reached", the assistant may offer to send the failure to Boom. If you agree, it sends the reference and what you were trying to do, and Boom's team sees it next to your message.
- The reference is the `X-Request-Id` of the calls Boom made on your behalf, so it also works the way request IDs do for the Partner API; see [Errors and request IDs](errors.md#request-ids).
