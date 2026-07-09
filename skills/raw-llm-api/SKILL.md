# Raw LLM API Skill

- Skill name: `raw-llm-api`
- Version: `1.0.0`
- System type: `raw-llm-api`

Use this for a direct model-provider or OpenAI-compatible call path with no retrieval layer, no tool execution loop, and no product chat memory as the dominant behavior.

Required evidence: provider/client config, model call sites, prompt assembly, role handling, schema/output parsing, retry/timeout behavior, rate/cost controls, auth/security, logging/tracing, tests/evals, deployment controls.

Critical areas: `input_handling`, `prompt`, `output_validation`, `evaluation`, `observability`, `security`, `deployment_ops`. The harness audit cannot be `pass` if any critical area is `missing`.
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
