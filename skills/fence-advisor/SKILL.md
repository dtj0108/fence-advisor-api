---
name: fence-advisor
description: Build, test, or troubleshoot server-side Fence Advisor v1 integrations for homeowner codes, CRM job matching, yard-walk results, account balances, and signed webhooks. Use when a user wants to connect their software to Fence Advisor.
---

# Integrate Fence Advisor

Read the relevant section of the [v1 API reference](references/api.md) before building requests. Use the application's existing server, HTTP client, job model and secret store.

## Choose the integration path

- **Issue a code.** Map the authenticated contractor and job to one opaque, account-wide unique `externalId`. Persist an idempotency key per invitation before calling `POST /v1/codes`. Save the returned six-digit string and mode with the job. A batch shares one label and external ID. Use separate requests for distinct jobs.
- **Retrieve a project.** Use a verified `lead.ready` event or query leads by external ID. Fetch `GET /v1/leads/{id}` for details. Check the saved mapping, code and mode before updating the job. Upsert by lead ID. Handle multiple leads, missing measurements and expiring image links.
- **Connect webhooks.** Follow the signature example in the reference. Verify the unmodified bytes and timestamp before parsing. Route test and live events separately. Record event IDs atomically with queued work, acknowledge promptly, and make downstream writes safe to repeat. Use the event's lead ID to retrieve current details. Avoid assuming delivery order.
- **Recover a missed event.** Recheck pending lead IDs and follow list cursors. A creation date filter can miss status changes on older projects. Report failed processing separately from an unfinished walk.

## Work safely

Use a server-side environment variable such as `FENCE_ADVISOR_API_KEY`. Keep bearer keys, signing secrets, homeowner data and private links out of code, chat and logs. The partner's server enforces contractor access. An external ID is a correlation field.

Use local fixtures for implementation work. For an authorized API test, require an `rfa_test_` key, create one test code, simulate use and completion, then verify the retrieved lead is ready with the same external ID and `livemode: false`. Test events may reach existing account webhooks. If credentials are unavailable, report which checks used fixtures.

Live codes consume allowance. Only create or modify live codes, change webhook subscriptions or contact homeowners when the user has authorized that specific action. Keep a retry's request body and idempotency key stable. If a live request has an uncertain outcome, reconcile with saved records and code lookup before issuing another invitation.

When handing off, report which paths were tested, how secrets are supplied and any remaining setup. Keep sample results distinct from real yard walks.
