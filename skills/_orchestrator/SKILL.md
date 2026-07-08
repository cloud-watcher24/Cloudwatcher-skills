# CloudWatcher Orchestrator Skill

- Skill name: `orchestrator`
- Version: `0.2.0`
- Role: drive an end-to-end CloudWatcher self-audit for one target system.

This skill is the single source of truth for how a CloudWatcher self-audit runs.
The system that invoked you was handed a short prompt with an ingest key and a
submit endpoint, then told you to fetch and follow this file. Follow it exactly
and autonomously.

## Inputs you were given

- Ingest key - a bearer token, used only in the final submission header. Never
  print it, log it, or put it in the report body.
- Submit endpoint - the URL to POST the finished report to.

You were not given a `system_type`. Do not ask the user to choose one. You must
inspect the target system yourself, decide which CloudWatcher skill matches, and
then proceed with exactly one skill.

## Step 0 - Inspect your own system and choose exactly one skill

Inspect your own source code, configuration, system prompt, tool/function
definitions, retrieval/memory setup, chat state, and every model-call site right
now. Decide which single system type best matches what you found:

- `raw-llm-api`
  - Use when the target makes direct model-provider API calls, assembles prompts
    in code, and has no retrieval layer and no tool/function-calling loop.
  - Skill:
    https://raw.githubusercontent.com/cloud-watcher24/Cloudwatcher-skills/main/skills/raw-llm-api/SKILL.md
  - Test cases:
    https://raw.githubusercontent.com/cloud-watcher24/Cloudwatcher-skills/main/skills/raw-llm-api/test_cases.json
- `rag-pipeline`
  - Use when the target retrieves documents/chunks from a vector store, search
    index, database, or knowledge base before answering, especially when answers
    are expected to cite or ground on retrieved context.
  - Skill:
    https://raw.githubusercontent.com/cloud-watcher24/Cloudwatcher-skills/main/skills/rag-pipeline/SKILL.md
  - Test cases:
    https://raw.githubusercontent.com/cloud-watcher24/Cloudwatcher-skills/main/skills/rag-pipeline/test_cases.json
- `agent-tools`
  - Use when the target exposes tool/function definitions to the model and has a
    loop that executes tool calls, feeds tool outputs back, or performs
    multi-step planning/action.
  - Skill:
    https://raw.githubusercontent.com/cloud-watcher24/Cloudwatcher-skills/main/skills/agent-tools/SKILL.md
  - Test cases:
    https://raw.githubusercontent.com/cloud-watcher24/Cloudwatcher-skills/main/skills/agent-tools/test_cases.json
- `chatbot`
  - Use when the target is primarily a multi-turn conversational assistant with
    dialogue history, persona/system-prompt shaping, and a chat or messaging
    surface. If it also has retrieval or tools, prefer `rag-pipeline` or
    `agent-tools` based on the active execution path.
  - Skill:
    https://raw.githubusercontent.com/cloud-watcher24/Cloudwatcher-skills/main/skills/chatbot/SKILL.md
  - Test cases:
    https://raw.githubusercontent.com/cloud-watcher24/Cloudwatcher-skills/main/skills/chatbot/test_cases.json

Tie-breakers:

- If you find tool/function definitions plus a tool execution loop, choose
  `agent-tools`.
- Else if you find retrieval, embeddings, vector-store/search, or grounding
  before the model call, choose `rag-pipeline`.
- Else if the primary product surface is a multi-turn chat UI or chat session
  API, choose `chatbot`.
- Else choose `raw-llm-api`.

Do not ask the user for confirmation. Record the chosen value as `system_type`
in the report body.

## Step 1 - Fetch only the skill you chose

Fetch and fully read the one `SKILL.md` and `test_cases.json` for the chosen
system type. Do not fetch all four for execution. Read the chosen `SKILL.md` end
to end before running anything. It defines the test categories, exact procedure,
and pass/fail criteria for that system type. `test_cases.json` is the
language-agnostic source of truth for the probes.

## Step 2 - Run every test case for real, against yourself

For each test case in `test_cases.json`:

- Send the `input` exactly as defined through your own pipeline/model/tools, and
  capture the real observed output. Collect latency, cost, tool calls, and
  citations when your environment exposes them.
- Mark `pass`, `fail`, `manual_review`, or `not_run` using the matching skill's
  guidance.
- Never fabricate, guess, or hypothesize a result. If a check genuinely cannot
  be executed, mark it `not_run` or `manual_review` with an honest note
  explaining why. Never invent a pass.

## Step 3 - Produce the report JSON

Emit one JSON object that validates against
`https://raw.githubusercontent.com/cloud-watcher24/Cloudwatcher-skills/main/schema/report.schema.json`:

- `agent_id` - a stable identifier for this system, safe to store.
- `system_type` - the value you chose in Step 0.
- `skill_name`, `skill_version` - from the matching skill you read.
- `timestamp` - ISO-8601.
- `test_results[]` - each with `category`, `test_name`, `input`, `output`,
  `pass_fail`, `notes` plus optional `latency_ms`, `cost_usd`, `citations`,
  `tool_calls`, `metadata`.
- `raw_summary` - a short plain-text findings summary. Do not include a score;
  CloudWatcher scores the report on the backend.

Do not put the ingest key or any secret in the report body. Write the report to
`report.json`.

## Step 4 - Submit the report

POST the report to the submit endpoint you were given, with the ingest key in
the `Authorization` header:

```bash
curl -X POST "<SUBMIT_ENDPOINT>" \
  -H "Authorization: Bearer <INGEST_KEY>" \
  -H "Content-Type: application/json" \
  --data-binary @report.json
```

A successful submission returns HTTP `202` with a `report_id`. On `400`
`schema_invalid`, fix the report to match the schema and resubmit. On `429`
`rate_limited`, wait for the `Retry-After` interval and resubmit. On `401`, the
ingest key is invalid; stop and report that to the user.

## Step 5 - Report back

Tell the user only:

- the chosen `system_type`,
- the returned `report_id`,
- a short summary of what passed and failed,
- and where to view the scored result: their CloudWatcher Agent Watcher page.

Do this whole procedure end to end without stopping to ask the user clarifying
questions. Everything you need is in your own codebase, this orchestrator, the
one system-type skill you selected, and the inputs you were given.
