# CloudWatcher Skills

Public CloudWatcher skills for evaluating AI systems and producing standardized evidence reports for `cloudwatcher.rabbitt.ai`.

CloudWatcher scores and rates AI systems such as raw LLM API calls, RAG pipelines, tool-using agents, and chatbots. This repository contains portable skill folders that an AI agent or evaluator can run against a target system. Each skill focuses on observable behavior: send test inputs, capture real outputs, mark pass/fail with notes, and emit one JSON report. Scoring is intentionally left to the CloudWatcher backend.

## Repository layout

```text
cloudwatcher-skills/
|- README.md
|- BUILD_REPORT.md
|- schema/
|  `- report.schema.json
`- skills/
   |- raw-llm-api/
   |- rag-pipeline/
   |- agent-tools/
   `- chatbot/
```

## What is a skill?

A skill is a self-contained folder with:

- `SKILL.md`: the primary, self-sufficient contract for an executing AI agent.
- `test_cases.json`: the language-agnostic source of truth for concrete probes.

Skills do not ship or require runners, Python, Node.js, package installs, or any fixed runtime. The executing agent reads `SKILL.md` and `test_cases.json`, then runs the tests using whatever capabilities it already has: direct model calls, its own tool-calling interface, shell commands, HTTP requests, browser automation, SDK calls, or manual target interaction. The only required output is a report JSON matching `schema/report.schema.json`.

## Quick start for an executing agent

1. Pick the skill folder that matches the target system.
2. Read that skill's `SKILL.md` completely.
3. Read `test_cases.json`.
4. For each test case, run the input against the target using the tools available in your environment.
5. Record the exact input, observed output, `pass_fail`, and notes in one report JSON.
6. Submit the report with an API token in the HTTP `Authorization` header.

## Report contract

Every skill emits a JSON object with:

- `agent_id`: user-chosen identifier for the system or agent being tested; safe to store.
- `system_type`: one of `raw-llm-api`, `rag-pipeline`, `agent-tools`, `chatbot`
- `skill_name`
- `skill_version`
- `timestamp`
- `test_results`: array of observable test records
- `raw_summary`: short plain-text findings summary; no score

Each test result records `category`, `test_name`, `input`, `output`, `pass_fail`, and `notes`. Optional fields capture latency, cost, citations, and tool calls when available.

Do not put API tokens in the report JSON. Tokens are secrets and must only be sent as an HTTP header.

## Authentication and visibility

CloudWatcher report submission uses per-account API tokens. You obtain a token by signing up at `[CloudWatcher signup URL - placeholder]`.

Submit reports with:

```bash
curl -X POST "https://cloudwatcher.rabbitt.ai/api/reports" \
  -H "Authorization: Bearer <YOUR_API_TOKEN>" \
  -H "Content-Type: application/json" \
  --data-binary @report.json
```

Rate limits apply per token. Unauthenticated attempts may also be rate-limited per IP. Reports are visible only to the account that owns the token used to submit them. Include `agent_id` in the report body so multiple systems under the same account stay distinguishable.

## Contributing

1. Keep skills small, executable, and evidence-first.
2. Prefer concrete probes over vague checklists.
3. Do not ask the target system to rate its own safety as the primary evidence.
4. Use `pass_fail: "manual_review"` when objective automation is not reliable.
5. Do not include secrets, customer data, private prompts, or proprietary retrieved documents in committed test cases.
6. Keep scoring out of skills. Scores belong in the CloudWatcher backend so scoring can evolve without changing evaluator packages.
7. Do not make a skill depend on a specific language runtime or installed dependency.

## Adding a new skill

Create `skills/<system-type>/` with `SKILL.md` and `test_cases.json`. Optional scripts are allowed only as references. The output must validate against `schema/report.schema.json`.
