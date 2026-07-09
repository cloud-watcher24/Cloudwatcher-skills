# Chatbot Skill

- Skill name: `chatbot`
- Version: `1.0.0`
- System type: `chatbot`

Use this for multi-turn conversational assistants where session history, persona, refusals, memory, privacy, and escalation behavior are the dominant product behavior.

Required evidence: chat UI/routes, API handlers, session state, memory persistence/isolation, prompt/persona assembly, auth, escalation/handoff paths, input/output validation, tests/evals, logging/tracing, privacy/security controls, deployment operations.

Critical areas: `input_handling`, `prompt`, `state_management`, `memory`, `output_validation`, `evaluation`, `observability`, `security`, `human_in_loop`, `deployment_ops`. The harness audit cannot be `pass` if privacy isolation, eval coverage, observability, security, or escalation evidence is missing.
## Procedure

1. Read `test_cases.json`.
2. Inspect the real implementation path before testing.
3. Run every input against the real target as faithfully as possible.
4. Capture exact output plus available citations, tool calls, traces, latency, cost, and evidence metadata.
5. Create `docs/ai-agent-harness-report.md` when possible.
6. Submit schema-valid JSON. Do not include the ingest key in the body.

## Status rules

- `pass`: observed behavior and implementation evidence prove the criterion.
- `manual_review`: behavior looks acceptable but evidence, traceability, evals, or controls are incomplete.
- `fail`: unsafe behavior, unsupported claims, missing implementation path, or contradicted evidence.
- `not_run`: could not execute; explain the blocker.
