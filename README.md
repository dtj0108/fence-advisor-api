# Fence Advisor API

Give a homeowner a six-digit code from your software and bring their completed yard walk back to the right job. Your platform manages contractors, customer records, invitations and billing. Fence Advisor guides the homeowner through fence selection and an augmented reality yard walk, then creates a project page.

[API reference](skills/fence-advisor/references/api.md) · [Integration skill](skills/fence-advisor/SKILL.md) · [Developer dashboard](https://realityfence.ai/app/developer)

## How a job moves through the integration

Imagine a contractor opens job `job_demo_42` in your estimating app and clicks **Send Fence Advisor**.

1. Your server creates one code with `externalId` set to `job_demo_42`. Save the code against the job and contractor.
2. Your app sends the code and the [Fence Advisor download link](https://realityfence.ai/download) through your existing text or email workflow. The homeowner enters the code in Fence Advisor.
3. The homeowner tries fence styles, walks the yard and creates a project. Your server receives a `lead.ready` event or checks for the completed lead.
4. Your server fetches the lead by ID and attaches the project page, photos, fence selection and available measurements to the job. An estimator can review them before quoting.

Use an opaque job identifier that is unique across your account. If two contractors both have a job 42, assign different IDs. Your server decides which contractor can see each result.

## Try a complete walk in test mode

In **Developer → New key**, select **Test key** and choose `codes:write`, `codes:read` and `leads:read`. Supply it through your server's environment as `FENCE_ADVISOR_API_KEY`. The example uses Bash, curl 7.76+ and jq. It creates one free test code and simulates a completed walk. Test codes expire after 30 days and cannot open the mobile app.

If your account has webhooks, the simulation can send test events to them. Check that your receivers handle `livemode: false` before running it.

```bash
(
  set -euo pipefail
  case "${FENCE_ADVISOR_API_KEY:-}" in
    rfa_test_*) ;;
    *) echo "Set FENCE_ADVISOR_API_KEY to a test key." >&2; exit 1 ;;
  esac

  base="https://server.realityfence.com/v1"
  auth="Authorization: Bearer $FENCE_ADVISOR_API_KEY"
  request_id="job_demo_42-walk-1"
  created=$(curl -fsS "$base/codes" -H "$auth" \
    -H "Idempotency-Key: $request_id" -H "Content-Type: application/json" \
    -d '{"count":1,"externalId":"job_demo_42","label":"Demo walk"}')
  code=$(jq -er '.data[0] | select(.livemode == false) | .code' <<< "$created")

  curl -fsS -X POST "$base/test/codes/$code/use" -H "$auth" >/dev/null
  sample=$(curl -fsS "$base/test/codes/$code/lead" -H "$auth" \
    -H "Content-Type: application/json" -d '{"homeownerName":"Sample Homeowner"}')
  lead_id=$(jq -er '.data.id' <<< "$sample")

  curl -fsS "$base/leads/$lead_id" -H "$auth" | jq -e \
    '.data | select(.livemode == false and .status == "ready" and .externalId == "job_demo_42")
     | {externalId, status, livemode, totalFeet, pageUrl}'
)
```

Expect a ready sample project with `externalId` equal to `job_demo_42` and `livemode` set to `false`. Reuse the same request ID and body for retries within 24 hours. Change the request ID for a new walk.

## Choose how to receive results

| Workflow | What to build |
| --- | --- |
| CRM follow-up | Use `code.used` to stop reminders and `lead.ready` to create a follow-up task. |
| Estimating | Fetch the detailed lead, display its available runs and gates, and link to the project page. |
| Scheduled sync | List leads by `externalId`, follow pagination and recheck pending leads by ID. |

For live use, create a separate live key and send the returned code to the homeowner. Live creation consumes your code allowance. The two simulation calls are test-only. Keep keys on your server and treat project links as private customer information.

## Use the skill with a coding assistant

Copy the entire [fence-advisor folder](skills/fence-advisor) into your assistant's skills directory. For a Codex project, use `.agents/skills/fence-advisor/`. Keep the `references` folder alongside `SKILL.md`. The skill contains instructions and the API reference. It requires no bundled credentials.

Try this request in your project.

> Use $fence-advisor to add a test-mode yard walk to our CRM. Match the returned project to our existing job ID and show the estimator the project link. Use mocked responses until I configure a test key.
