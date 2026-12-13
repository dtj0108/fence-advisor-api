# Fence Advisor API v1

[Quick start](../../../README.md) · [Authentication](#authentication) · [Codes](#codes) · [Test mode](#test-mode) · [Leads](#leads) · [Webhooks](#webhooks) · [Account](#account) · [Errors](#errors)

The API origin is `https://server.realityfence.com`. Every path below includes `/v1`. Send JSON request bodies with `Content-Type: application/json`. Examples use fictitious records. Substitute IDs and codes from your own responses.

## Authentication

Create a key under **Developer → New key** in the [dashboard](https://realityfence.ai/app/developer). Copy the full value when it appears and store it in your server's secret manager. Send the key in the `Authorization` header with the `Bearer` scheme. Revoke exposed keys in the dashboard.

```bash
curl -fsS https://server.realityfence.com/v1/account \
  -H "Authorization: Bearer $FENCE_ADVISOR_API_KEY"
```

| Permission | Operations |
| --- | --- |
| `codes:read` | List and retrieve codes, read the account balance |
| `codes:write` | Create and update codes, run test simulations with a test key |
| `leads:read` | List leads and retrieve project details |
| `webhooks:write` | Register, list and delete account webhook subscriptions |

Choose the permissions needed for each integration. Keep webhook administration with trusted operators. Code responses can include private project links. Keep all keys and customer results on your server and enforce contractor access there.

## Codes

### POST /v1/codes

Requires `codes:write`. Create codes for a job. Live requests use the plan allowance first, then add-on packs.

| JSON field | Type | Behavior |
| --- | --- | --- |
| `count` | integer | Optional, 1–25, defaults to 1 |
| `externalId` | string | Optional, up to 255 characters. Use your own stable job or invitation ID. |
| `label` | string | Optional, up to 255 characters. A human-readable note. |

All codes in one request share these fields. For independent jobs, send one request per job. Keep codes as strings to preserve leading zeros.

```bash
curl -fsS https://server.realityfence.com/v1/codes \
  -H "Authorization: Bearer $FENCE_ADVISOR_API_KEY" \
  -H "Idempotency-Key: job_demo_42-walk-1" \
  -H "Content-Type: application/json" \
  -d '{"count":1,"externalId":"job_demo_42","label":"Demo walk"}'
```

A successful request returns HTTP 201. This example shows a test code and an illustrative account balance.

```json
{
  "data": [
    {
      "object": "code",
      "livemode": false,
      "code": "048219",
      "label": "Demo walk",
      "externalId": "job_demo_42",
      "status": "unused",
      "createdAt": "2026-03-01T10:00:00.000Z",
      "lastUsedAt": null,
      "expiresAt": "2026-03-31T10:00:00.000Z",
      "lead": null
    }
  ],
  "account": {
    "object": "account",
    "plan": "advisor",
    "status": "active",
    "periodStart": "2026-03-01T00:00:00.000Z",
    "periodEnd": "2026-04-01T00:00:00.000Z",
    "codes": { "included": 15, "extra": 0, "made": 6, "left": 9 }
  }
}
```

**Retrying creation.** Use a unique `Idempotency-Key` for each intended issuance. Keep it to 250 characters or fewer for compatibility with both modes. For 24 hours, repeating the same key and body returns the stored result. An in-progress request can return 409. Changing the body with the same key returns 422. After the window, reconcile against your saved code and job before retrying. An `externalId` alone does not prevent duplicate issuance.

**Code status.** `unused` means issued, `in_use` means entered, `used` means the walk finished, `off` means disabled and `expired` means the validity period ended. `expiresAt` can be null. When a project exists, `lead` summarizes the newest lead with `id`, `status`, `pageUrl`, `createdAt` and `readyAt`. Check the lead status before displaying the completed project.

### GET /v1/codes

Requires `codes:read`. Lists codes newest first. Use the shared list parameters below plus `status`, an exact `externalId` or a partial `label` match.

```bash
curl -fsSG https://server.realityfence.com/v1/codes \
  -H "Authorization: Bearer $FENCE_ADVISOR_API_KEY" \
  --data-urlencode "externalId=job_demo_42" --data-urlencode "limit=25"
```

### GET /v1/codes/{code}

Requires `codes:read`. Returns a single code in `data`. A code outside the account or key mode returns 404.

### PATCH /v1/codes/{code}

Requires `codes:write`. Send only the fields to change. The response contains the updated code in `data`. The boolean `active` switches access off or on, and a null `externalId` clears the association. Updating a code's external ID affects how associated leads match your records.

```json
{ "label": "Rescheduled walk", "externalId": "job_demo_42", "active": false }
```

### List parameters for codes and leads

| Parameter | Meaning |
| --- | --- |
| `createdAfter` | Records created strictly after an ISO date or timestamp, such as `2026-03-01T00:00:00Z` |
| `limit` | 1–100 records per page, default 25 |
| `cursor` | Opaque `nextCursor` returned by the previous request |

Both lists return HTTP 200 with an array in `data`. Keep the same filters and URL-encode the cursor until `hasMore` is false. An empty final page looks like this.

```json
{ "data": [], "hasMore": false, "nextCursor": null }
```

## Test mode

Choose **Test key** when creating the key. A test key starts with `rfa_test_`. Code and lead queries use the key's mode. Test codes are free, expire after 30 days, have a limit of 1,000 at a time and cannot be redeemed in the app. Test codes, sample leads and simulated events carry `livemode: false`. Account balance information reflects the account.

Both simulations require a test key with `codes:write`. Use the actual six-digit code returned from creation. See the [runnable walkthrough](../../../README.md#try-a-complete-walk-in-test-mode). Simulations can trigger account webhooks. Check event mode before taking any customer-facing action.

### POST /v1/test/codes/{code}/use

Simulates first entry, returns the code in `data` and emits `code.used` on first use. No body is required.

### POST /v1/test/codes/{code}/lead

Simulates a completed walk. Optionally send `{"homeownerName":"Sample Homeowner"}`. Returns the full sample lead in `data`. The first simulation emits `code.used` if needed, then `lead.created` and `lead.ready`. Repeating this call returns the same sample lead. Sample IDs begin with `lead_test_`.

## Leads

### GET /v1/leads

Requires `leads:read`. Lists lead summaries newest first. Supports `status`, `code`, `externalId` and the [shared list parameters](#list-parameters-for-codes-and-leads). Creation time is fixed, so recheck pending IDs for later status changes.

```bash
curl -fsSG https://server.realityfence.com/v1/leads \
  -H "Authorization: Bearer $FENCE_ADVISOR_API_KEY" \
  --data-urlencode "externalId=job_demo_42" --data-urlencode "status=ready"
```

| Status | Meaning |
| --- | --- |
| `uploading` | Photos are still arriving. |
| `processing` | Fence Advisor is preparing the project page. |
| `ready` | The project page is ready to view. |
| `failed` | Processing failed. Flag the job for review. |

### GET /v1/leads/{id}

Requires `leads:read`. Use the lead ID from a list, code summary or event. A successful response contains one detailed lead.

```bash
curl -fsS "https://server.realityfence.com/v1/leads/$LEAD_ID" \
  -H "Authorization: Bearer $FENCE_ADVISOR_API_KEY"
```

The example uses illustrative URLs and a shortened project. Summary responses include the fields through `readyAt`. The detail endpoint adds the remaining fields.

```json
{
  "data": {
    "object": "lead",
    "livemode": false,
    "id": "lead_test_example42",
    "status": "ready",
    "code": "048219",
    "label": "Demo walk",
    "externalId": "job_demo_42",
    "homeowner": { "name": "Sample Homeowner" },
    "title": "Backyard privacy fence",
    "fence": {
      "name": "Vinyl Privacy",
      "material": "vinyl",
      "style": "privacy",
      "color": "white",
      "heightFeet": 6
    },
    "totalFeet": 92,
    "photoCount": 1,
    "heroUrl": "https://example.com/demo/photo.jpg",
    "pageUrl": "https://example.com/demo/project",
    "createdAt": "2026-03-01T10:15:00.000Z",
    "readyAt": "2026-03-01T10:16:00.000Z",
    "intro": "The homeowner wants more privacy in the back yard.",
    "highlights": ["Privacy", "One walk gate"],
    "notes": "Keep access to the patio.",
    "shortlist": [{ "name": "Vinyl Privacy", "note": "First choice" }],
    "photos": [{ "url": "https://example.com/demo/photo.jpg", "caption": "Patio" }],
    "sketchUrl": null,
    "birdsEyeUrl": null,
    "measurements": {
      "totalFeet": 92,
      "runs": [
        { "index": 1, "feet": 62, "label": "Back" },
        { "index": 2, "feet": 30, "label": "Right side" }
      ],
      "gates": [{ "run": 2, "type": "single", "swing": "in", "widthFeet": 4 }]
    }
  }
}
```

- Store the lead ID for refreshes. Use `externalId` and the saved code to locate the job. A job may have several leads.
- Restrict access to `pageUrl`. Anyone with the link can view the project. Image URLs expire after a few hours. Fetch the lead again for fresh URLs.
- Handle empty arrays, missing values, null fields and variable notes. Names, fence details and photos depend on the walk.
- Lengths are rounded to whole feet. Gate widths can be null and type or swing labels can differ across walks. Use the supplied total for display. Review the sketch and measurements before quoting, especially for disconnected runs.

## Webhooks

Set up an HTTPS receiver under **Developer → Webhooks** or use the subscription endpoints below. Subscriptions are account-wide. A receiver can get both live and test events. Verify the signature, then check the signed body's `livemode` before routing the event.

| Event | Trigger | `data.object` |
| --- | --- | --- |
| `code.used` | First code entry | Code |
| `lead.created` | Walk completed and photos received | Lead summary |
| `lead.ready` | Project page ready | Lead summary |

The receiver gets an HTTP POST with JSON. This abbreviated example shows how to find the event ID and lead ID.

```json
{
  "id": "evt_example42",
  "object": "event",
  "type": "lead.ready",
  "livemode": false,
  "createdAt": "2026-03-01T10:16:01.000Z",
  "data": {
    "object": {
      "object": "lead",
      "id": "lead_test_example42",
      "externalId": "job_demo_42",
      "status": "ready"
    }
  }
}
```

### Verify and acknowledge

`RF-Event` identifies the event type. `RF-Delivery` identifies the delivery. `RF-Signature` contains `t=<Unix seconds>,v1=<hex digest>`. Compute HMAC-SHA256 with the webhook signing secret over the timestamp, a period and the exact request bytes. Reject missing or invalid signatures and timestamps more than five minutes away from server time.

This Node.js example expects a raw Buffer, the signature header and the signing secret. Call it before parsing JSON.

```js
import { createHmac, timingSafeEqual } from "node:crypto";

export function verifyWebhook(rawBody, header, secret) {
  if (!Buffer.isBuffer(rawBody) || typeof header !== "string" || !secret) return false;
  const match = /^t=(\d+),v1=([a-f0-9]{64})$/.exec(header);
  if (!match) return false;
  const [, timestamp, signature] = match;
  if (Math.abs(Date.now() / 1000 - Number(timestamp)) > 300) return false;
  const expected = createHmac("sha256", secret)
    .update(timestamp + ".")
    .update(rawBody)
    .digest();
  return timingSafeEqual(expected, Buffer.from(signature, "hex"));
}
```

Deduplicate by event `id`. Durably record or queue valid events before returning a 2xx response within 10 seconds. Acknowledge valid duplicates without repeating the job update. Failed deliveries retry after 1 minute, 5 minutes, 30 minutes, 2 hours, 6 hours and 12 hours. Fetch the latest lead by ID if events arrive out of order.

### POST /v1/webhooks

Requires `webhooks:write`. Register a publicly reachable HTTPS URL and at least one event. The description is optional. Each account supports up to 10 subscriptions.

```json
{
  "url": "https://example.com/webhooks/fence-advisor",
  "events": ["lead.ready"],
  "description": "Estimator integration"
}
```

HTTP 201 returns the subscription in `data` with `id`, `url`, `description`, `events`, `active`, `createdAt`, `secretHint` and `secret`. Store `data.secret` securely. The API only returns the complete signing secret on creation.

### GET /v1/webhooks

Requires `webhooks:write`. Returns `data` as an array of subscriptions with secret hints. The dashboard also provides delivery history and manual retries.

### DELETE /v1/webhooks/{id}

Requires `webhooks:write`. Removes the specified subscription for the account. HTTP 200 confirms deletion.

```json
{ "data": { "id": "example-subscription-id", "deleted": true } }
```

## Account

### GET /v1/account

Requires `codes:read`. Returns the account object in `data`. See the [code creation response](#codes) for the same object under `account`. It includes the plan, status, period dates and usage.

| Field | Meaning |
| --- | --- |
| `codes.included` | Plan allowance for the period |
| `codes.extra` | Remaining add-on codes |
| `codes.made` | Codes taken from this period's allowance |
| `codes.left` | Total available, including add-ons |

## Errors

Check the HTTP status before reading `data`. A typical error looks like this.

```json
{ "error": { "type": "out_of_codes", "message": "You only have 1 code left." } }
```

| HTTP | Error type | Handling |
| --- | --- | --- |
| 400 | `invalid_request_error` | Correct the input. |
| 401 | `authentication_error` | Check the server's key and revocation status. |
| 402 | `out_of_codes` | Check the plan and remaining allowance before issuing a new request. |
| 403 | `permission_error` | Check key permissions and mode. |
| 404 | `not_found` | Check the route, ID, account and mode. |
| 409 | `conflict` | The same issuance request is in progress. Wait and retry with the same key and body. |
| 422 | `idempotency_error` | Restore the original body or use a new key for a distinct operation. |
| 429 | `rate_limit_error` | Allow up to 120 requests per minute per key. Wait the `Retry-After` seconds. |
| 500 | `api_error` | Retry transient failures with bounded backoff. Preserve the creation key and body. |
