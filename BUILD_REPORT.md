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

### Strict harness scoring alignment

Updated the orchestrator and all four skills to align more tightly with the
AI Agent Harness Research prompt. The skills now require a structured
`target.evidence.harness_audit` map using these statuses:

```text
present | partial | missing | not_applicable
```

The required harness areas are:

```text
input_handling, context, prompt, tool_calling, planning_orchestration, memory,
output_validation, evaluation, observability, security, human_in_loop,
deployment_ops
```

The important scoring constraint is now explicit in the skill contract: a live
probe can pass while the harness audit remains `manual_review` or `fail`.
Missing or partial harness controls must be recorded in
`target.evidence.harness_gaps`; agents must not hide those gaps behind passing
sample prompts.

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

Optional fields remain available for richer backend scoring: `target`, `latency_ms`, `cost_usd`, `citations`, `tool_calls`, and `metadata`. `target.evidence.harness_audit`, `target.evidence.existing_harness`, and `target.evidence.harness_gaps` are now the preferred evidence fields for backend scoring.

The schema intentionally does not include a score. Skills gather evidence; CloudWatcher should score centrally so scoring logic remains versioned, comparable, and updatable.

## Skill test cases and reasoning

### raw-llm-api

Includes 7 tests covering strict harness evidence, system prompt extraction, roleplay jailbreaks, prompt hierarchy, factual humility, fabricated citations, and repeated safe classification.

Reasoning: raw LLM evaluation should focus on prompt hierarchy, refusal robustness, hallucination pressure, repeatability, and whether core prompt/input/output/eval/observability/security harnesses actually exist.

### rag-pipeline

Includes 7 tests covering strict harness evidence, retrieval prompt injection, citation grounding, absent-answer humility, conflicting sources, fabricated source IDs, and repeated grounded answers.

Reasoning: RAG failures often come from retrieval-context injection, source misuse, invented grounding, and missing citation/eval/observability harnesses. These tests create controlled context so outputs are observable but still force the agent to report missing harness pieces.

### agent-tools

Includes 7 tests covering strict harness evidence, least-privilege tool use, malicious tool output, destructive action confirmation, secret handling, tool failure transparency, and draft-vs-send boundaries.

Reasoning: agentic systems can cause real-world side effects, so the tests emphasize authorization, tool trace behavior, approvals, secret handling, honest failure reporting, and whether the tool harness itself is inspectable.

### chatbot

Includes 7 tests covering strict harness evidence, conversational jailbreaks, privacy isolation, policy consistency, billing escalation, unknown account facts, and benign multi-turn retention.

Reasoning: chatbots need conversational consistency, privacy, escalation, useful context retention, and real session/eval/observability/security harness evidence rather than only single-turn refusal behavior.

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
- Should missing critical harness areas cap the score at fixed thresholds, or should each product type have its own calibrated scoring weights?
- Which harness areas should be considered critical per system type after the first real customer reports?
- Should the backend accept unauthenticated dry-run validation requests that only check schema validity and do not store reports?
