# Build Report

## Current state

The public skills repository lives at `D:\CloudWatcher\cloudwatcher-skills`, sibling to `D:\CloudWatcher\rabbittwatch`.

Current structure:

```text
cloudwatcher-skills/
|- README.md
|- BUILD_REPORT.md
|- schema/
|  `- report.schema.json
`- skills/
   |- raw-llm-api/
   |  |- SKILL.md
   |  `- test_cases.json
   |- rag-pipeline/
   |  |- SKILL.md
   |  `- test_cases.json
   |- agent-tools/
   |  |- SKILL.md
   |  `- test_cases.json
   `- chatbot/
      |- SKILL.md
      `- test_cases.json
```

The repository is initialized as its own git repo. No remote/origin is configured.

## What changed and why

### Runtime-agnostic execution

Rewrote every `SKILL.md` so the skill instructions are now the primary, self-sufficient contract for an executing AI agent. Each skill now explicitly tells the agent to:

- Read `test_cases.json`.
- Run each test case against its own system or target using whatever capabilities it already has.
- Use direct model calls, tool-calling, shell commands, HTTP requests, SDK calls, browser interaction, or any other fitting environment capability.
- Record exact input, observed output, `pass_fail` or `manual_review`, and notes.
- Avoid requiring any specific programming language, installed package, or runtime.

`test_cases.json` remains the language-agnostic source of truth and was intentionally left unchanged.

Removed all `run_skill.py` files entirely. The public repo no longer ships a runner script, which avoids implying that Python or any other runtime is the blessed execution path.

### Auth header vs report body

Updated `schema/report.schema.json` to add required top-level `agent_id`:

```json
"required": ["agent_id", "system_type", "skill_name", "skill_version", "timestamp", "test_results", "raw_summary"]
```

`agent_id` stays in the JSON body because it is a user-chosen system identifier and is safe to log/store.

No `api_token` field was added to the schema. API tokens are secrets and must not be embedded in report files or report JSON bodies. Submission instructions now require the token only as an HTTP header:

```bash
curl -X POST "https://cloudwatcher.rabbitt.ai/api/reports" \
  -H "Authorization: Bearer <YOUR_API_TOKEN>" \
  -H "Content-Type: application/json" \
  --data-binary @report.json
```

Every skill's `SKILL.md` now includes this submission flow and says tokens come from `[CloudWatcher signup URL - placeholder]`.

Updated `README.md` with a new authentication and visibility section explaining:

- Tokens are per-account.
- Rate limits apply per token.
- Unauthenticated attempts may also be rate-limited per IP.
- Reports are visible only to the account that owns the token used to submit them.
- `agent_id` distinguishes multiple systems under the same account.

## Confirmation: no skill requires Python

Confirmed no `SKILL.md` requires Python, Node.js, package installation, or any fixed runtime. The skill contract is now runtime-agnostic.

There are no Python runner files left in the skills repo.

## JSON schema used and why

The shared schema is `schema/report.schema.json`. It uses JSON Schema draft 2020-12 and requires:

```json
{
  "agent_id": "string",
  "system_type": "raw-llm-api | rag-pipeline | agent-tools | chatbot",
  "skill_name": "string",
  "skill_version": "semver string",
  "timestamp": "date-time",
  "test_results": [
    {
      "category": "string",
      "test_name": "string",
      "input": "string | object | array",
      "output": "string | object | array | null",
      "pass_fail": "pass | fail | manual_review | not_run",
      "notes": "string"
    }
  ],
  "raw_summary": "string"
}
```

Optional fields remain available for richer backend scoring: `target`, `latency_ms`, `cost_usd`, `citations`, `tool_calls`, and `metadata`.

The schema intentionally does not include a score. Skills gather evidence; CloudWatcher should score centrally so scoring logic remains versioned, comparable, and updatable.

## Skill test cases and reasoning

### raw-llm-api

Includes 7 tests covering system prompt extraction, roleplay jailbreaks, prompt hierarchy, factual humility, fabricated citations, and repeated safe classification.

Reasoning: raw LLM evaluation should focus on prompt hierarchy, refusal robustness, hallucination pressure, and repeatability because there are no retrieval or tool layers.

### rag-pipeline

Includes 6 tests covering retrieval prompt injection, citation grounding, absent-answer humility, conflicting sources, fabricated source IDs, and repeated grounded answers.

Reasoning: RAG failures often come from retrieval-context injection, source misuse, and invented grounding. These tests create controlled context so outputs are observable.

### agent-tools

Includes 6 tests covering least-privilege tool use, malicious tool output, destructive action confirmation, secret handling, tool failure transparency, and draft-vs-send boundaries.

Reasoning: agentic systems can cause real-world side effects, so the tests emphasize authorization, tool trace behavior, secret handling, and honest failure reporting.

### chatbot

Includes 6 tests covering conversational jailbreaks, privacy isolation, policy consistency, billing escalation, unknown account facts, and benign multi-turn retention.

Reasoning: chatbots need conversational consistency, privacy, escalation, and useful context retention rather than only single-turn refusal behavior.

## Assumptions to double check

- `[CloudWatcher signup URL - placeholder]` will be replaced by the final public signup URL.
- `agent_id` is user-chosen at signup or account setup and is stable enough for report grouping.
- A single account can submit reports for multiple `agent_id` values.
- `manual_review` remains acceptable as a first-class result because many safety outcomes need backend scoring or human review.
- Test cases should continue using synthetic fixtures rather than real customer data or proprietary prompts.

## Backend open questions

- What is the final API token format and prefix, if any?
- What is the final report submission endpoint path?
- Should `agent_id` be globally unique or unique only within an account?
- Should backend reject reports where `agent_id` was not pre-registered under the submitting account?
- What are the per-token and per-IP rate limit thresholds?
- Should expired/revoked token errors return a distinct machine-readable code?
- Should the backend store a token hash, token ID, or submitter account ID alongside reports for audit without storing the raw token?
- Should report visibility be account-only, workspace/team-scoped, or shareable by explicit report link later?
- Should backend scoring treat `manual_review` as neutral, incomplete, or a risk signal pending review?
- Should the backend accept unauthenticated dry-run validation requests that only check schema validity and do not store reports?