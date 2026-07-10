# CloudWatcher Report Delivery Skill

- Skill name: `report-delivery`
- Version: `1.0.0`
- Role: submit one schema-valid CloudWatcher report reliably without leaking the ingest key or silently losing the result.

Use this skill after `report.json` has passed the selected system-type skill. It does not replace the audit skill or change report contents.

## Delivery contract

- Submit with `POST <SUBMIT_ENDPOINT>`.
- Send the ingest key only as `Authorization: Bearer <INGEST_KEY>`.
- Send `Content-Type: application/json` and the exact `report.json` bytes.
- A successful submission returns HTTP `202` with `{ "success": true, "report_id": "..." }`.
- A `202` response is the only proof of delivery. Do not claim the report was submitted without a returned `report_id`.

## Before submitting

1. Validate `report.json` against `schema/report.schema.json` locally when tooling is available.
2. Keep the finished `report.json` unchanged while retrying. Do not regenerate timestamps, agent IDs, or findings because a request failed.
3. Use a request timeout of at least 60 seconds. A short default HTTP timeout is a common cause of false delivery failures.
4. Never print or persist the ingest key. Redact it from errors, shell history, logs, screenshots, and the final response.

## Submit with a response capture

Use a client that preserves the response body and HTTP status. For example:

```bash
curl --silent --show-error --connect-timeout 15 --max-time 60 \
  --output response.json --write-out "%{http_code}" \
  -X POST "<SUBMIT_ENDPOINT>" \
  -H "Authorization: Bearer <INGEST_KEY>" \
  -H "Content-Type: application/json" \
  --data-binary @report.json
```

Read `response.json` immediately after every attempt. Treat a network error, timeout, malformed response, or non-`202` status as unconfirmed delivery.

## Retry policy

Retry only transient delivery failures, keeping the same completed `report.json`:

- Network/DNS/TLS/connection failures or timeouts: retry up to 3 times after 2s, 5s, and 10s.
- HTTP `429`: wait for `Retry-After` (or `retry_after_seconds`) exactly when present; otherwise wait 30s, then retry once.
- HTTP `500`, `502`, `503`, or `504`: retry up to 3 times after 2s, 5s, and 10s.

Do not retry these outcomes automatically:

- HTTP `400` / `schema_invalid`: correct the listed schema errors, validate again, then make one new submission attempt.
- HTTP `401` / `token_invalid`: stop. The ingest key is invalid, expired, revoked, or sent incorrectly; obtain a new key.
- HTTP `409` / `agent_id_conflict`: stop and report the agent ID conflict; do not replace the agent ID without user direction.
- Any other `4xx`: stop and report the status, server `code`, and safe error message.

## Ambiguous timeout rule

If a request times out after bytes may have been sent, delivery is ambiguous and a blind retry can create a second report. Retry only once with the unchanged file. If that attempt does not return `202`, preserve `report.json` and report the failed/ambiguous delivery rather than claiming success.

## Final outcome

On success, construct the report link as `https://cloudwatcher.rabbitt.ai/agent-watcher?report_id=<report_id>`, replacing `<report_id>` with the exact returned value. Return the `report_id` and this exact sentence: `This is the report link: <report_url>`. State that the report is available in Agent Watcher. On failure, state the HTTP status or transport failure, server `code` if present, retry attempts, and the exact next action. Never invent a report ID or report URL.
