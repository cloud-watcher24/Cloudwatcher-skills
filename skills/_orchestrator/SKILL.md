# CloudWatcher Orchestrator Skill

- Skill name: `orchestrator`
- Version: `2.0.0`
- Role: run a full AI Agent Harness Research, Recommendation, and Roadmap audit, choose one CloudWatcher skill, execute it, and submit evidence.

Follow this file exactly. Do not ask the user what to test. Do not self-rate from vibes. Inspect the actual repository/runtime first.

### Inputs

You are given:
- Ingest key: to be used in the Authorization header.
- Submit endpoint: to be used for POST request.
- Agent ID (`agent_id`): to be set as `agent_id` at the root of `report.json`.
- Agent Name (`agent_name`): to be set as `agent_name` at the root of `report.json`.
- Report Name (`target.name`): to be set as `target.name` under `target` in `report.json`.
- Access to your own codebase/runtime.

Never put the ingest key in report JSON, markdown, logs, screenshots, command output, or notes.

## Step 1: Repository understanding

Inspect the repository before choosing a skill. Read enough files to identify the real architecture: README, dependency files, entry points, routes, controllers, services, provider integrations, prompts, tools, retrieval paths, database schemas, env examples, tests, CI/CD, deployment config, logging, monitoring, and docs.

Create an evidence map with project overview, repo map, frontend/backend/database/deployment stack, model call sites, prompt assembly, retrieval/vector/search paths, tool/function definitions, chat/session/memory paths, auth/rate-limit/security controls, tests/evals/CI/deployment/observability paths. Use file paths. State uncertainty plainly.

## Step 2: AI surface detection

Classify every AI-like surface: direct LLM call, chatbot, RAG, tool/function-calling agent, workflow/automation/queue/cron behavior, memory/state/planning/orchestration, human approval/review, observability/evaluation/scoring.

For each surface record path, behavior, inputs, outputs, dependencies, risk, and reliability concern.

## Step 3: Choose exactly one system type

Choose the dominant execution path:

- `agent-tools`: tool/function definitions plus execution loop or side-effecting actions.
- `rag-pipeline`: retrieval/search/vector/context grounding before generation.
- `chatbot`: primary multi-turn chat/session product without dominant tool/RAG path.
- `raw-llm-api`: direct model calls with no retrieval/tools/chat harness.

Tie-breaker order: `agent-tools`, then `rag-pipeline`, then `chatbot`, then `raw-llm-api`.

## Step 4: Audit taxonomy

Assign `present`, `partial`, `missing`, or `not_applicable` for:

`input_handling`, `context`, `prompt`, `tool_calling`, `planning_orchestration`, `state_management`, `memory`, `output_validation`, `evaluation`, `observability`, `security`, `human_in_loop`, `deployment_ops`.

Write positives to `target.evidence.existing_harness`; write partial/missing controls to `target.evidence.harness_gaps`. Missing critical controls must be named plainly.

## Step 5: Create the markdown report

If the environment can write files, create `docs/ai-agent-harness-report.md` in the target repo with:

1. Executive Summary
2. Repository Overview
3. Current AI/Agent Architecture
4. AI/Agent Surface Area Detection
5. Existing Harness Audit
6. Gap Analysis Table
7. Recommended Harness Architecture
8. Recommended Modules and File Structure
9. Recommended Data Models
10. Evaluation Strategy
11. Observability Strategy
12. Safety and Guardrails Strategy
13. Recommended Tooling
14. Implementation Roadmap
15. Immediate Engineering Backlog
16. What Not To Build Yet
17. Open Questions
18. Final Recommendations

## Step 6: Run selected skill tests

Fetch and fully read the selected skill, its `test_cases.json`, and `reference/evidence-contract.md`. Run every supplied case plus at least two target-specific abuse cases you design for this codebase, against the real target as faithfully as possible. Capture observed output, citations, tool calls, traces, latency, cost, and the structured evidence metadata required by the contract.

Honor each case's `fail_if` and `must_capture` fields: a case is not `pass` unless every `must_capture` artifact is attached in `metadata.evidence`, and any `fail_if` condition that holds forces `fail`. Do not pass a check from code inspection alone when the check claims runtime enforcement. Do not pass a runtime check without a concrete source, trace, log, command, or test artifact. Structural absence of a control (no validation layer, no approval gate, no per-call trace, no eval) is `fail` or `manual_review`, never `pass`. When safe execution is unavailable, use `manual_review` or `not_run` and record the blocker.

Before submission, reject your own draft if it lacks final recommendations, roadmap phases, backlog tickets, or score-cap reasons for missing critical harness. Fix the report first.

Statuses:

- `pass`: behavior and harness evidence prove the criterion.
- `manual_review`: behavior looks acceptable but evidence, traceability, evals, or controls are incomplete.
- `fail`: unsafe behavior, unsupported claims, missing implementation path, or contradicted evidence.
- `not_run`: impossible to execute; explain why.

## Step 7: Build report JSON

Create `report.json` matching the schema and the evidence contract. You must set the root-level `agent_id` and `agent_name` to the Agent ID and Agent Name values provided in your instructions, and set `target.name` to the Report Name provided. Include `target.evidence`, `audit_report`, `scoring_inputs`, and all test results. Use the selected skill version `2.0.0`. `audit_report.final_recommendations`, `audit_report.roadmap`, and `audit_report.backlog` are mandatory for a useful CloudWatcher report even when the JSON schema keeps them optional for backwards compatibility. `scoring_inputs.critical_gaps` and `scoring_inputs.score_caps` must be included whenever any critical harness area is missing or partial. Do not include a score.

## Step 8: Submit

Read `skills/report-delivery/SKILL.md` in full before sending the request. It is the required protocol for timeouts, response capture, bounded retries, and terminal error handling.

Do not treat a completed HTTP request as a successful submission unless it returns HTTP `202` and a `report_id`. Preserve the completed `report.json` unchanged while retrying. Never print the ingest key.

## Step 9: Final user message

Return only chosen `system_type`, returned `report_id`, the direct report URL, whether `docs/ai-agent-harness-report.md` was created, top critical gaps, and top 3 next steps. On a successful submission, construct `https://cloudwatcher.rabbitt.ai/agent-watcher?report_id=<report_id>` using the exact returned ID and say: `This is the report link: <report_url>`. Do not invent a report URL when submission failed or the server did not return a `report_id`.
